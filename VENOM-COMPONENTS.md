# VENOM-COMPONENTS — nossos binários e código (descrição sem distribuir binários)

> Esta brain **não** contém `.dll`/`.exe`. Binários compilados ficam em `RESYNC-HQ/binarios/`. O que está aqui é a descrição funcional, estrutura de source, hashes públicos para referência e diffs vs Shield.

---

## 1. `venom-patcher/` — patcher C++

### 1.1 Layout

```
venom-patcher/
├── VenomPatcher.sln
├── VenomPatcher.vcxproj
├── src/
│   ├── dllmain.cpp                  # DllMain + bootstrapping da pattern-scan
│   ├── setup.cpp                    # orquestra install de todos os hooks
│   ├── response_end_hook.cpp        # hooks dos dois overloads de HttpResponse::End
│   ├── ingress_hook.cpp             # IAT hook do DoPostRequest + leitura Options.json
│   ├── http_server.cpp              # HTTP control server local (/status, /updateX)
│   └── pattern_scan.hpp             # AOB scanner (header-only)
├── third_party/
│   └── minhook/                     # MinHook submodule
└── build/Release/VenomPatcher.dll   # binário buildado (ver §1.4)
```

### 1.2 Hooks instalados `[VERIFICADO em source]`

Mesmos 4 que o Shield instala (por design — paridade de protocolo):

1. **`citizen-server-impl.dll :: PlayerCount::Find`** via AOB `44 8B B0 ?? ?? ?? ?? 48 8B 5E 08`.
2. **`net-http-server.dll :: net::HttpResponse::End` (const&)** — símbolo mangled `?End@HttpResponse@net@@QEAAXAEBV?$basic_string@D...@Z`.
3. **`net-http-server.dll :: net::HttpResponse::End` (rvalue)** — símbolo mangled `?End@HttpResponse@net@@QEAAX$$QEAV?$basic_string@D...@Z`.
4. **`http-client.dll :: HttpClient::DoPostRequest`** via IAT em `citizen-server-impl`.

**Correção de diagnóstico anterior:** um workflow afirmou (a partir de binary diff de DLL possivelmente stale) que Venom só resolve UM overload de `End`. Lendo o source **isso é incorreto** — `response_end_hook.cpp:296-310` instala ambos:

```cpp
const bool got_const_ref = install_one(
    net_http, "?End@HttpResponse@net@@QEAAX", "AEBV?$basic_string@D",
    reinterpret_cast<void*>(&detour_end_const_ref), g_orig_end_const_ref, "const&");
const bool got_rvalue = install_one(
    net_http, "?End@HttpResponse@net@@QEAAX", "$$QEAV?$basic_string@D",
    reinterpret_cast<void*>(&detour_end_rvalue), g_orig_end_rvalue, "rvalue");
if (!got_const_ref && !got_rvalue) { /* FALHA */ }
```

→ P0 provável já está feito no source. Pergunta real: **o binário no goiabada foi buildado deste source?** Checar hash/data do DLL em produção vs `build/Release/`.

### 1.3 Divergências vs Shield

| Item | Shield `patcher.dll` | Venom `VenomPatcher.dll` | Status |
|------|---------------------|--------------------------|--------|
| Tamanho | 524,800 B | ~704,000 B (23× maior em features se contarmos módulos JS do resource) | esperado |
| Overloads de `End` | 2 (const& + rvalue) | 2 (const& + rvalue, após fix) | paridade |
| Marker anti-reentrância | `/api/nix/` (com barra) | `/api/nix` (sem barra, `ingress_hook.cpp:44,278`) | **divergência, impacto baixo** |
| Options.json schema | `patcherPort` | lê `ingressPort`, fallback `port` | **divergência, causa raiz de bugs** |
| HTTP control routes | `/status`, `/updatePlayers`, `/updateInfo`, `/updateDynamic`, `/setResourceName`, `/Options.json` | mesmo set | paridade |
| Fallback port hardcoded | 8957 | 9774 | divergência (ok) |

### 1.4 Binários buildados (referência)

- `VenomPatcher.dll` v1: 653,824 B, SHA256 `4C9EBB8AD8ECAEF438697381B07F0F2D760D1DBC557840E8E26CD04D817163A4`.
- `VenomPatcher.dll` v2 (End hook ASLR-robust + two-stage mangling + cross-module fallback): 707 KB, SHA256 `E2F7ED8035893120FA8221A62D4A40CF7C30D2350AF80A5A2A2FB963F5C8D949`.

### 1.5 Opsec pendente (ver `ROADMAP.md`)

- Strip do PDB path no release build.
- Remover strings "Venom"/branding de `.rdata`.
- Decidir static vs dynamic MSVC runtime (superfície de signature contra Botan/OpenSSL do `adhesive.dll`).
- Flag `--venomforce` (equivalente ao `--forcenixy` do Shield) para skip de validações de gate em dev.

---

## 2. `venom-bootstrap/` — DLL side-loading

### 2.1 Layout

```
venom-bootstrap/
├── VenomBootstrap.sln
├── VenomBootstrap.vcxproj
├── src/
│   └── (DllMain + LoadLibraryExW do patcher)
└── build/Release/VenomBootstrap.dll
```

### 2.2 Como funciona

1. `components.json` do artifact lista `VenomBootstrap` como componente nativo.
2. FXServer carrega durante startup via PE resource `FXCOMPONENT`.
3. `DllMain(DLL_PROCESS_ATTACH)` levanta worker thread.
4. Worker thread: resolve path do `VenomPatcher.dll` em disco, verifica tamanho mínimo + magic bytes, `LoadLibraryExW(..., DONT_RESOLVE_DLL_REFERENCES=0)`.
5. Deixa o patcher autônomo e termina.

### 2.3 Por que side-loading e não injetor externo

- Legítimo do ponto de vista de Cfx (ele próprio usa esse mecanismo).
- Sobrevive restart do FXServer sem precisar de serviço externo.
- Zero dependência de Frida/gumjs (que crasham no `adhesive.dll` — ver `LESSONS-LEARNED.md`).
- Pattern espelhado do `NixyBootstrap.dll` do Shield (ver `SHIELD-RE.md §3`).

---

## 3. `venom-resource/` (resource Node em `[PLAYERSPOOF]/Venom/`)

### 3.1 Layout

```
venom-client/resources/Venom/
├── __resource.lua              # (ou fxmanifest.lua) — server_only
├── Venom.js                    # entrypoint que boot-straps os módulos
├── Config.js                   # endpoints, intervals, feature flags
├── Server.js                   # listener HTTP local + publishLatestIngressSnapshot
├── Heartbeat.js                # ciclo 30s de get/post pro backend Resync
├── Snapshot.js                 # snapshot atual dos players (reais + fake)
├── IngressClient.js            # POST pro Cfx master direto
├── Identifiers.js              # geradores corretos (NÃO normalizador lossy)
├── JsonUtils.js                # nlohmann-compatible dump + JOAAT
├── Patcher.js                  # comunica com o HTTP server local do patcher
├── Bots.js                     # cache em memória do roster
├── LocalPool.js                # pool local (modo dev / fallback quando bridge down)
├── Emergency.js                # kill-switch
└── Options.json                # per-customer (serverKey, portas, hmacSecret)
```

### 3.2 Diffs chave vs Nixy.js

| Item | Nixy (Shield) | Venom (Resync) |
|------|---------------|----------------|
| Estrutura | monolítico (um Nixy.js obfuscado) | 13 módulos separados |
| HMAC backend auth | não (serverKey bearer-lite) | HMAC-SHA256 do serverKey com `<CLIENT_HMAC_SECRET>` |
| Kill-switch | ausente | `Emergency.js` desliga local + reporta backend |
| LocalPool (modo dev) | ausente | sim (`LocalPool.js`, 92 linhas) — útil quando bridge ROS down |
| `info.version` JOAAT | sim | sim (paridade de protocolo) |
| Identifier generator | `MZfpc` normalizer (lossy, 5 de 7 tipos errados) | gerador correto (ver `ARCHITECTURE.md §4`) |

### 3.3 Options.json (nosso schema)

```json
{
  "serverKey": "<SERVER_KEY_UUID>",
  "hmacSecret": "<CLIENT_HMAC_SECRET>",
  "ingressPort": 9774,
  "controlPort": 3201,
  "apiEndpoint": "https://app.resync.com.br",
  "heartbeatInterval": 30000,
  "botGracePeriod": 60000,
  "useLocalPool": false
}
```

> **Divergência vs Shield resolvida parcialmente:** campos `BlacklistedResources`, `SourceStepVariation`, `HealthVariation` do Shield NÃO estão aqui. Decidir se replica (compat) ou substitui (nosso scheduler lida). Ver `LESSONS-LEARNED.md`.

---

## 4. `venom-injector/` — backup (não usado em prod)

Injetor externo baseado em `CreateRemoteThread` + `LoadLibraryW`, mantido como fallback de desenvolvimento. Em produção o bootstrap carrega direto como componente — zero necessidade deste caminho. Útil só para debugar em lab local sem rebuildar o server completo.

---

## 5. Pseudo-resources Lua (dynamic/info/players)

Além do patcher e do resource Node, o Venom usa **3 pseudo-resources Lua** copiados do padrão KUSH (via workflow a7025458):

- `dynamic.json` resource
- `info.json` resource
- `players.json` resource

Cada um é um resource server-only que registra um handler Lua em cima do endpoint HTTP correspondente do FXServer. Serve de **camada redundante de override** caso o hook C++ do `HttpResponse::End` falhe (graceful degradation). Deployed em goiabada 2026-12-22.

---

## 6. Estado atual de deploy `[VERIFICADO 2026-12-22 ~18:20]`

- **Goiabada FXServer (sandbox) rodando Venom:** PID 7136+, 5 bots públicos no Cfx master (`servers.fivem.net/servers/detail/<GOIABADA_JOIN_ID>`), owner `<GOIABADA_OWNER>`, 5/48 players. Pool local com 10 bots disponíveis. Nunca caem.
- **Backend `app.resync.com.br`:** healthy (Coolify).
- **Bundle ZIP prod:** `GET /painel/api/clients/1/bundle` → 200, 422 KB.
- **5 contas Rockstar snapshots** em prod, válidos até rotation.
