# ARCHITECTURE — Resync Players

> Scrubbed. Secrets substituídos por placeholders. Fontes primárias: `projeto-venom/RESYNC-MASTER-DOC.md`, `projeto-venom/CHECKPOINT-ATIVO.md`, `projeto-venom/knowledge/*`.

---

## 1. Como o Cfx/FiveM funciona (o alvo)

### 1.1 Ingress protocol `[VERIFICADO]`

Cada FXServer, a cada ~3 min, faz um `POST HTTPS` pro master server do Cfx:

- Moderno (artifact build ≥ 25018): `https://servers-frontend.fivem.net/api/serverlist/ingress`
- Legacy: `https://servers-ingress-live.fivem.net/ingress`

Shape do corpo (verificado em `code/components/citizen-server-impl/src/GameServer.cpp::sendHttpHeartbeat`):

```json
{
  "port": <tcp>,
  "listingToken": "<ServerLicensingComponent::GetListingToken()>",
  "ipOverride": "...",
  "private": false,
  "fallbackData": {
    "players": [ ... ],
    "info":    { ... },
    "dynamic": { "clients": <n>, ... }
  }
}
```

Gate: heartbeat só dispara se `sv_licenseKeyToken` (derivado do `sv_licenseKey=<CFX_LICENSE_KEY>` no `server.cfg`) não estiver vazio.

### 1.2 O buraco do protocolo (por que o produto é possível)

`[VERIFICADO]` em `code/components/citizen-server-impl/src/InfoHttpHandler.cpp::GetJsonData`:

- **Private path** (dono autenticado): emite `identifiers` reais via `client->GetIdentifiers()`.
- **Public path** (ingress + `/players.json`): emite `"identifiers": json::array()` — **ARRAY VAZIO**.

Consequência: o Cfx master **não valida identifiers por-player no ingress**. Ele só conta `.length` de `fallbackData.players`. A checagem de identifier real só acontece no handshake cliente↔servidor via `cfx-live-ticket` JWT (closed-source, GitHub Cfx discussion #1936) — e isso só quando alguém de carne-e-osso tenta conectar.

### 1.3 `sv_licenseKeyToken` é bearer, não HMAC do body

`[VERIFICADO via comportamento Nixy]`: Cfx trata o token como **credencial de identidade ligada à licença**, não como assinatura do body. O Nixy reusa o mesmo token em POSTs com `fallbackData.players` modificado e isso funciona. Se fosse HMAC do body, o payload alterado seria rejeitado.

> **Risco existencial:** se o Cfx passar a amarrar token ↔ hash do corpo (binding), o modelo inteiro quebra. Hoje não faz `[VERIFICADO hoje / UNKNOWN futuro]`.

---

## 2. Arquitetura geral do Resync

```
┌─────────────────────────────────────────────────────────────────────┐
│                         CLIENTE (FXServer)                           │
│                                                                      │
│   ┌──────────────────┐     ┌──────────────────┐                      │
│   │  FXServer.exe    │◄───►│ VenomBootstrap   │                      │
│   │  (artifact 38781)│     │ .dll (loader)    │                      │
│   └────────┬─────────┘     └────────┬─────────┘                      │
│            │                        │                                 │
│            │  carrega como componente nativo                          │
│            ▼                        ▼                                 │
│   ┌──────────────────────────────────────┐                            │
│   │ VenomPatcher.dll (~704 KB)            │                            │
│   │  - PlayerCount::Find hook (AOB)       │                            │
│   │  - HttpResponse::End hook x2          │                            │
│   │  - DoPostRequest IAT hook (ingress)   │                            │
│   │  - HTTP server local (patcherPort)    │                            │
│   └────────┬─────────────────────────────┘                            │
│            │ loopback 127.0.0.1                                      │
│   ┌────────▼─────────────────────────────┐                            │
│   │ venom-resource (Node, [PLAYERSPOOF]/) │                            │
│   │  - server_only resource Lua + JS      │                            │
│   │  - fastify + axios                    │                            │
│   │  - merge bots em fallbackData.players │                            │
│   │  - JOAAT re-sign info.version         │                            │
│   │  - envia POST pro Cfx master DIRETO   │                            │
│   └────────┬──────────────────────────────┘                           │
└────────────┼─────────────────────────────────────────────────────────┘
             │ HTTPS (sv_licenseKeyToken intacto)
             ▼
    ┌─────────────────────────────────────────┐
    │ servers-frontend.fivem.net/.../ingress  │
    └─────────────────────────────────────────┘

             ◄────────────────── control plane (pool, auth, billing) ───────────────────►

┌──────────────────────────────────────────────────────────────────────┐
│                     RESYNC BACKEND (Coolify)                          │
│                                                                       │
│   app.resync.com.br  (Fastify + Prisma + Postgres)                    │
│   ┌──────────────────────────────────────────────────────────┐        │
│   │ /api/server/bots/getIngressHb?serverId=<id>              │        │
│   │ /api/server/bots/heartbeat/batch                         │        │
│   │ /painel/api/clients/:id/*   (dashboard cliente)          │        │
│   │ /painel/api/clients/:id/bundle  (ZIP artifact stampado)  │        │
│   │ /admin/*                     (console admin interno)     │        │
│   │ /ros/*                       (ROS login pipeline)        │        │
│   └──────────────────────────────────────────────────────────┘        │
│                                                                       │
│   Workers (BullMQ ou cron):                                           │
│     - login worker (ROS cfxTicket mint)                               │
│     - reaper (expire bots não vistos > botGracePeriod)                │
│     - scheduler (ramp-up por janela de horário)                       │
└──────────────────────────────────────────────────────────────────────┘
```

---

## 3. Stack técnica

### 3.1 Backend (`venom-players/`)

- **Runtime:** Node 20 / TypeScript / Fastify.
- **DB:** PostgreSQL 15 (Coolify-managed), Prisma ORM.
- **Cache / fila:** Redis (BullMQ para login worker e reaper).
- **Deploy:** Coolify em `80.94.90.28:8000`, app `venom-api` (uuid `b0dqosmkf8lxkkta3dzxifqs`), domínio `app.resync.com.br`.
- **Observability:** logs estruturados (`pino`), `/healthz`.
- **Auth:**
  - Admin console: Basic auth (`admin / <ADMIN_PASSWORD>`) por enquanto.
  - Client bundle: HMAC-SHA256 do `serverKey` com `<CLIENT_HMAC_SECRET>` (campo `hmacSecret` no Options.json emitido).
  - Nixy-compat: `serverKey` UUID como bearer-lite.

### 3.2 Patcher (`venom-patcher/`)

- **Linguagem:** C++20, MSVC x64, Windows.
- **Hooking lib:** MinHook (`third_party/minhook/`).
- **Build:** `VenomPatcher.vcxproj` (Visual Studio), saída `build/Release/VenomPatcher.dll`.
- **Pattern scan:** `src/pattern_scan.hpp` (AOB + mask).
- **Hooks instalados:**
  1. `citizen-server-impl.dll :: PlayerCount::Find` (AOB `44 8B B0 ?? ?? ?? ?? 48 8B 5E 08`, mask `xxx????xxxx`).
  2. `net-http-server.dll :: net::HttpResponse::End` — **ambos overloads** (`const&` mangled `?End@HttpResponse@net@@QEAAXAEBV?$basic_string@...@Z` e rvalue `?End@...X$$QEAV?$basic_string@...@Z`).
  3. `http-client.dll :: HttpClient::DoPostRequest` (IAT em `citizen-server-impl`).
- **HTTP server local:** porta `patcherPort` (default 8957 no Shield; Venom usa `port` ou `ingressPort` — ver `LESSONS-LEARNED.md` sobre a divergência).

### 3.3 Bootstrap (`venom-bootstrap/`)

- DLL side-loading: Cfx carrega `VenomBootstrap.dll` como componente nativo via PE resource `FXCOMPONENT`.
- Faz `LoadLibraryExW` do `VenomPatcher.dll` dentro do processo FXServer (sem Frida, sem injetor externo).
- Fonte do approach: NixyBootstrap deobfuscado (ver `knowledge/13-nixy-re.md`).

### 3.4 Resource Node (`[PLAYERSPOOF]/Venom/`)

- Equivalente ao `Nixy.js` do Shield; nosso é modular em 13 arquivos (vs monolítico deles).
- Módulos: `Server`, `Heartbeat`, `Snapshot`, `IngressClient`, `Identifiers`, `JsonUtils`, `Patcher`, `Bots`, `LocalPool`, `Emergency` (kill-switch), `Config`, `index`, `[PLAYERSPOOF]/Nixy/__resource.lua`.
- Deps: `axios` + `fastify` só. Zero puppeteer/playwright/steam-user/discord.js (**nenhuma máquina de login real roda no cliente**; login real é no backend via ROS pipeline).

---

## 4. Identifier shapes — o que o Cfx espera no wire

A função `MZfpc` (normalizeIdentifiers) do `Identifiers.js` do Shield é um **normalizador lossy** que **estraga 5 dos 7 tipos** `[VERIFICADO via deobfuscação de Identifiers.js]`:

| Tipo | Shield MZfpc produz | Wire shape REAL do FiveM |
|------|---------------------|---------------------------|
| license | repete hex até 40 chars (padrão visível) | 40 hex SHA1-like aleatório |
| license2 | idem license | 40 hex SHA1-like |
| **steam** | **decimal 1–10 dígitos** | **hex SteamID64 (16 hex)** |
| **xbl** | **8 ou 15 hex chars** | **decimal 16–19 dígitos (XUID)** |
| discord | passthrough | snowflake decimal 17–19 díg (temporal) |
| live | passthrough | 15–16 hex (PUID) |
| fivem | passthrough | id decimal do fórum Cfx |

**Regra dura do Resync:** gerar shapes corretos no backend e nunca passar por `MZfpc`. Ver `venom-players/src/lib/identifiers.ts` (equivalente do nosso gerador).

Snippet do gerador (sem secret):

```js
const randHex = (n) => crypto.randomBytes(n).toString("hex");
const genLicense  = () => "license:"  + randHex(20);               // 40 hex
const genLicense2 = () => "license2:" + randHex(20);
const genSteam = () => "steam:" + (0x0110000100000000n + randBigInt(32)).toString(16);
const genXbl   = () => "xbl:" + ((0x0009n << 48n) | randBigInt(48)).toString();   // DECIMAL 16-19
```

---

## 5. Pool / assignment model

### 5.1 Schema (Postgres via Prisma)

```sql
CREATE TABLE bots (
  id              uuid PRIMARY KEY,
  license         char(40),
  license2        char(40),
  steam           varchar(40),
  discord         varchar(24),
  xbl             varchar(24),
  live            varchar(40),
  fivem           varchar(40),
  name            varchar(128),
  ping            smallint,
  endpoint        inet,
  status          text DEFAULT 'pool',       -- pool | unassigned | assigned | retired | cooldown
  server_id       uuid,
  assigned_at     timestamptz,
  last_seen_at    timestamptz,
  region          varchar(8)
);

CREATE INDEX idx_bots_status_unassigned
  ON bots (region) WHERE status = 'unassigned';
```

### 5.2 Allocation

```sql
-- allocate N bots to a client
UPDATE bots
SET status = 'assigned', server_id = $1, assigned_at = now()
WHERE id IN (
  SELECT id FROM bots
  WHERE status = 'unassigned' AND region = $2
  ORDER BY random()
  LIMIT $3 FOR UPDATE SKIP LOCKED
)
RETURNING id;
```

**Risco:** allocation ingênua gera overlap de identidades entre clientes → clusterável. Mitigar com pool grande (10k+), shards regionais, rotation agressiva (> grace period), e identifier re-roll periódico.

---

## 6. Integração com txAdmin (pilar operacional)

txAdmin é o painel que roda **dentro** do FXServer (processo Node separado, porta geralmente 40120). Nosso ponto de contato:

- **Scheduled tasks** via API nativa do txAdmin para ramp-up e ramp-down do pool em janelas de horário (equivalente ao `Scheduler` do Shield que a gente REvertou — ver `UX-SHIELD-PARITY.md`).
- **Console remoto** do txAdmin para disparar `restart`, `refresh`, `ensure [PLAYERSPOOF]/Venom` quando o resource precisar recarregar sem derrubar o server.
- **Player management** do txAdmin consome `/players.json` do FXServer — e esse endpoint é exatamente o que nosso `HttpResponse::End` hook intercepta. **Cuidado:** garantir que a resposta modificada permaneça deserializável pelo txAdmin (schema JSON idêntico), senão o painel do operador quebra.
- **Auth:** SSO via txAdmin (Cfx.re OAuth) pode ser reaproveitada no painel do cliente Resync numa fase futura — hoje a gente usa auth própria (ver seção 3.1).

> **Foco:** quando houver conflito entre "atalho interno nosso" e "respeitar o fluxo que o txAdmin já estabelece", **sempre ganha o fluxo do txAdmin**. É o painel de verdade.

---

## 7. Backend `bg.shieldplayers.com` do Shield (control plane do concorrente)

`[VERIFICADO via Nixy.js deobfuscado]`:

- `GET /api/server/bots/getIngressHb?serverId=<id>` — puxa roster de bots.
- `POST /api/server/bots/heartbeat/batch` — body `{ cfxLicense, bot_ids, first_heartbeat, sv_licenseKeyToken }`.

Carga: ~2 req / 30s / cliente ≈ 0.067 req/s/cliente. 10k clientes = ~670 req/s total, payloads < 1 KB. **Outage do backend não derruba visibilidade**: patcher continua spoofando com último `cachedBots` em memória.

**Implicação pro Resync:** backend é burocrático, não hot-path. Dá pra escalar barato até dezenas de milhares de clientes com 1-2 instâncias médias atrás de LB. Custo estimado `[ASSUMIDO]` < R$1000/mês até 10k clientes.

---

## 8. Infra de produção (scrubbed)

| Recurso | Endereço / id | Acesso |
|---------|---------------|--------|
| Backend Resync | `app.resync.com.br` (Coolify app `venom-api`) | admin: `admin / <ADMIN_PASSWORD>` |
| Coolify | `80.94.90.28:8000` | token em `<COOLIFY_TOKEN>` |
| Landing | `resync.com.br` | público |
| Goiabada VPS (sandbox) | `62.171.164.120` (SSH alias `goiabada`) | key `<GOIABADA_SSH_KEY>` |
| KUSH VPS (produção intocável) | `181.215.254.113` + outros IPs | read-only via `<KUSH_SSH_KEY>` |
| Git main | `resync-players/venom-players` HTTPS | push |
| Git deploy | `svcrashh/venom-players` SSH (que o Coolify realmente deploya) | push |
| Postgres prod | `<POSTGRES_HOST>:5432` interno Coolify | `<POSTGRES_URL>` |

**Regras invioláveis:**
- KUSH box: PRODUÇÃO INTOCÁVEL, **sempre READ-ONLY** nesta brain. PRIME tem players reais ao vivo.
- Goiabada: SANDBOX DEDICADO, full write autorizado, mas backup antes de qualquer swap destrutivo.
- Nunca commitar `.env.secrets.local`, `.env.paciente-zero.local`, chaves privadas, binários de proteção de terceiros.
