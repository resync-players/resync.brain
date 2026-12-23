# SHIELD-RE — reverse engineering do concorrente

> Scrubbed. Todos os findings vieram de análise estática de binários públicos (artifact deles baixado após purchase), HAR do próprio navegador do operador, e deobfuscação de JS entregue no artifact. Zero acesso não autorizado à infra deles. **O `serverKey` do goiabada que aparece aqui (`<SHIELD_SERVER_KEY_GOIABADA>`) foi emitido PRA NÓS após compra legítima** — é token nosso, não vazamento.
> Fontes primárias: `projeto-venom/knowledge/13-nixy-re.md`, `17-shield-players-ux.md`, `21-dump-fivem-insession-achados.md`, `nixy/`, workflows wf_4e6c9ab3 / wf_b3f9f242 / wf_224fbe91.

---

## 1. Operador

**Shield Players = cfx.bot = CheapM = Nixy = mesma operação.** Discord guild `849198351500574720`, vanity "shieldplayers", ~13.8k members, criado 2021-06-01 (3+ anos). Non-expiring invite criado por Gabriel / `gabrielthecreator1` (Discord `576881389136379905`, conta 2019-05-11). Autor do patcher (PDB leak): "Zirix" em `D:\Base Zirix\artifacts\nixyPatcher\patcher.pdb`.

Dominio registration:
- `shieldplayers.com` 2026-02-21 GoDaddy
- `cfx.bot` 2024-10-24 Porkbun
- `bg.shieldplayers.com` cert GTS YR2 → origin provavelmente Google Cloud
- Mail: CF Email Routing → ProtonMail em `cfx.bot`
- GitHub org `shield-players` — 1 repo público `fivem-artifacts`

---

## 2. Artifact entregue ao cliente (ZIP 73.7 MB, 2914 entries, 205 MiB descompactado)

```
Base: vanilla FXServer artifact 38781 (todo o citizen/**, DLLs, FXServer.exe) — UNIVERSAL

Mod universal (igual pra todos clientes):
    bootstrap.json   -> {"updateServer":"https://cdn.shieldplayers.com",
                         "resources":["patcher","nixy","monitor","scheduler","sv_playerlist"]}
    components.json  -> lista vanilla + "NixyBootstrap"
    NixyBootstrap.dll         (107,520 B)  -> loader, componente nativo
    nixyPatcher/patcher.dll   (524,800 B)  -> hook binário
    citizen/system_resources/[PLAYERSPOOF]/Nixy/**  -> resource Node (fastify+axios)

Per-customer (único átomo que varia entre clientes):
    nixyPatcher/Options.json                                     (200 B)
    citizen/system_resources/[PLAYERSPOOF]/Nixy/Options.json     (200 B, IDÊNTICO)
```

**Conteúdo de cada `Options.json`:**

```json
{
    "serverKey": "<SHIELD_SERVER_KEY_GOIABADA>",
    "port": 7641,
    "patcherPort": 8957,
    "BlacklistedResources": [],
    "SourceStepVariation": 5,
    "HealthVariation": [100, 100]
}
```

**Insight #1:** o stamp per-customer é trivial — 2 arquivos JSON de 200 B. Os ~26s que o Shield leva no `/v2/artifacts/<v>:download` são ~100% transferência dos 73.7 MB.

**Insight #2:** `bootstrap.json` redireciona `updateServer` do FXServer pra `cdn.shieldplayers.com` → hot-update do patcher.dll nos clientes sem reinstalar.

---

## 3. `NixyBootstrap.dll` (107 KB) — loader `[VERIFICADO via workflow wf_5b76a3d7]`

- Carregado pelo FXServer como **componente nativo** via `components.json` + PE resource `FXCOMPONENT`.
- `DllMain` levanta worker thread (WinHTTP + BCrypt + LoadLibraryW).
- Busca `nixyPatcher/patcher.dll` em disco, verifica integridade, `LoadLibraryExW`.
- Zero injeção externa, zero Frida, zero hijack de DLL do sistema — abuse total do ponto de extensão legítimo de componente nativo do Cfx.

---

## 4. `patcher.dll` (524 KB) — 4 hooks `[VERIFICADO via strings/binário]`

Binário **sem crypto, sem JWT lib, sem pool de identifiers embutido, sem RNG além de `std::random_device`** (só pra health jitter). Entropy scan file-wide = 0 janelas ≥ 7.3 bits. **Nenhuma identidade mora no binário** — é só camada de hook + HTTP server local.

### 4.1 Hook 1: `citizen-server-impl.dll :: PlayerCount::Find`

- **Pattern:** `44 8B B0 ?? ?? ?? ?? 48 8B 5E 08`
- **Mask:** `xxx????xxxx`
- String em `.rdata @ 0x6b128`.
- Fail log: `FALHA: PlayerCount::Find nao achou o pattern (PID %lu).`
- Redireciona leitura do contador interno de players.

### 4.2 Hooks 2+3: `net-http-server.dll :: net::HttpResponse::End` (dois overloads)

- Copy: `?End@HttpResponse@net@@QEAAXAEBV?$basic_string@...@Z`
- Move: `?End@HttpResponse@net@@QEAAX$$QEAV?$basic_string@...@Z`
- Troca corpo das respostas de `/players.json`, `/info.json`, `/dynamic.json`.

### 4.3 Hook 4: `http-client.dll :: HttpClient::DoPostRequest` (via IAT em `citizen-server-impl`)

- **URL watch:** `https://servers-frontend.fivem.net/api/serverlist/ingress`
- **Marker anti-reentrância:** `/api/nix/` (**com barra final** — importante: Venom usa sem barra, ver `LESSONS-LEARNED.md`).
- Captura POST de ingress do FXServer e redireciona pro listener local.

### 4.4 HTTP server local

- Porta `patcherPort`, default **8957**.
- Rotas: `/status`, `/updatePlayers`, `/updateInfo`, `/updateDynamic`, `/setResourceName`, `/Options.json`.
- Protocolo HTTP/1.1 hand-rolled (WS2_32).
- Gate: só instala se `citizen-server-impl.dll` presente no processo.

---

## 5. `Nixy.js` (resource Node, `server_only`) `[VERIFICADO via deobfuscação]`

**Config (`Config.js`, texto puro):**
```js
apiEndpoint: 'https://bg.shieldplayers.com',
heartbeatInterval: 30000,   // 30s
botGracePeriod: 60000,       // 60s — bot não visto em 60s = evict
const INGRESS_URL_DEFAULT = "https://servers-ingress-live.fivem.net/ingress";
const INGRESS_URL_UPDATE  = "https://servers-frontend.fivem.net/api/serverlist/ingress";
```

**Deps:** só `axios-minified` + `fastify`. **Zero** puppeteer/playwright/steam-user/discord.js. **Ninguém loga em conta nenhuma**.

**Fluxo end-to-end:**

1. FXServer tenta POST pro Cfx → patcher.dll redireciona pra `127.0.0.1:<patcherPort>/api/nix/`.
2. `Server.js` recebe, chama `publishLatestIngressSnapshot()`:
   - filtra resources,
   - merge dos bots em `fallbackData.players`,
   - sobrescreve `dynamic.clients = realPlayers.length + spoofedCount`,
   - recalcula `info.version = JOAAT(nlohmannDump(info)) & 0x7FFFFFFF`,
   - `queueIngressPayload(state.ingressUrl, JSON.stringify(payload))`.
3. `state.ingressUrl` = **`servers-frontend.fivem.net/...` (Cfx DIRETO)**. **Nunca** `bg.shieldplayers.com`.
4. O `sv_licenseKeyToken` do FXServer vai **byte-por-byte, intacto** no corpo modificado.

---

## 6. Token model: JOAAT keyless, **NÃO HMAC** `[VERIFICADO]`

O que parecia "assinatura HMAC com serverKey" é `computeInfoVersion` — hash **JOAAT (Jenkins One-At-A-Time) SEM CHAVE**, idêntico ao que o FXServer usa internamente pro campo público `info.version`:

```js
function hashRageString(s) {              // JOAAT — SEM CHAVE
  let h = 0;
  for (const b of Buffer.from(s, "utf8")) {
    h = (h + b)       >>> 0;
    h = (h + (h<<10)) >>> 0;
    h = (h ^ (h>>>6)) >>> 0;
  }
  h = (h + (h<<3))  >>> 0;
  h = (h ^ (h>>>11)) >>> 0;
  h = (h + (h<<15)) >>> 0;
  return h;
}
function computeInfoVersion(info) {
  info.version = 0;
  const canonical = nlohmannDump(info);   // JSON canônico (keys ordenadas)
  return hashRageString(canonical) & 0x7FFFFFFF;
}
```

`Options.serverKey` **não é consumido** por nenhuma dessas funções (só logado 4+4 chars). Conclusão: o "re-sign" é pura conformidade de protocolo público, **zero segurança criptográfica**, qualquer um reproduz. Replicação trivial.

---

## 7. `Yyikc` / `listingToken` `[VERIFICADO]`

**JOAAT keyless também.** Não é cripto. Replicação trivial. Nome `Yyikc` é só o símbolo após minification.

---

## 8. Backend `bg.shieldplayers.com` — control plane only `[VERIFICADO]`

**NÃO está no caminho do ingress.** A cada ciclo de 30s por cliente:

- `GET /api/server/bots/getIngressHb?serverId=<id>` — puxa roster de bots atual.
- `POST /api/server/bots/heartbeat/batch` — body: `{ cfxLicense, bot_ids, first_heartbeat, sv_licenseKeyToken }`. Só dispara se há bots.

Carga: ~2 req / 30s / cliente ≈ 0.067 req/s/cliente. 10k clientes = ~670 req/s total, payloads < 1 KB. **Outage do backend não derruba visibilidade**: patcher continua spoofando com último `cachedBots` em memória.

---

## 9. Pricing público do Shield (reverse de dashboard HAR)

- Trial grátis: 30 slots / 1 hora, non-refundable.
- 15–500 slots disponíveis.
- $1.01–1.34 / slot / semana.
- $1.90–2.50 / slot / mês.
- BRL (observado 2026-12): R$ 7.59–5.72/sem, R$ 14.16–10.76/mês (15–300+ slots).
- Payment flow: Stripe + MercadoPago (observado via HAR).

---

## 10. UX do dashboard Shield — ver `UX-SHIELD-PARITY.md`

Mapa completo das 9 páginas, 12 endpoints, modais, scheduler, billing, payment flow, está consolidado em [`UX-SHIELD-PARITY.md`](UX-SHIELD-PARITY.md). Esse mapa é o blueprint do painel do Resync.

---

## 11. Diffs chave: Nixy (deles) vs Venom (nosso)

Ver [`VENOM-COMPONENTS.md`](VENOM-COMPONENTS.md) — tabela completa de divergências: tamanho de binário, modularidade do resource, hooks instalados, HMAC backend auth, kill-switch via `Emergency.js`, in-place binary patch path no `citizen-server-impl.dll v1/v2`.

---

## 12. KUSH box (operador terceiro, SEU mas INTOCÁVEL) — `[VERIFICADO via workflow wf_224fbe91]`

**Não é o Shield.** KUSH é outro servidor FiveM próprio do user, com Nixy rodando como cliente pago do Shield. Serve como lab de observação (read-only).

- Nixy LIVE no KUSH: serverKey `<KUSH_NIXY_SERVER_KEY>`, port 8623, patcherPort 2392.
- **patcher.dll da Nixy só 30 KB** (vs 525 KB do Shield pago) → versões diferentes no mesmo operador (Shield vendido ao cliente VIP tem mais features).
- MariaDB 12.3 em `0.0.0.0:3306` **público** (ops nota: exposição é problema deles, não nosso).
- 18 schemas; `prime_bots.bot_health_samples` tem 992k rows (dá pra correlacionar operacionalmente se precisar).
- **KUSH é multi-server:** ROBM 116, KUSH PVP 118, PRIME `104.234.119.45` (70+ players reais ao vivo), PRIME-DEV, GOIABADA — múltiplos FXServers em produção comercial.
- Regra: **PRIME NUNCA MEXE**. Qualquer dev que entrar no projeto, essa é regra invioável.
