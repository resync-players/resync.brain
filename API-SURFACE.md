# API-SURFACE — rotas do backend `app.resync.com.br`

> Scrubbed. Secrets em placeholders. Bodies abaixo são shapes documentais — valores reais e tokens nunca aqui.
> Backend: Fastify + Prisma + Postgres, deployed em Coolify (`venom-api`).
> Fontes: `venom-players/src/routes/*.ts`, workflows wf_f64a8329 / wf_5e4251cd / wf_175df917.

---

## Convenções

- **Auth:** header `Authorization: Bearer <SERVER_KEY_UUID>` para Nixy-compat; HMAC-SHA256 (header `X-Resync-Signature: <hex>`) para endpoints sensíveis onde o cliente tem `<CLIENT_HMAC_SECRET>`; Basic (`admin:<ADMIN_PASSWORD>`) para `/admin/*`.
- **Content-Type:** `application/json` exceto onde dito.
- **Prefixos:**
  - `/api/*` — rotas Nixy-compat (shape idêntico ao `bg.shieldplayers.com` para que clientes do Shield possam migrar mudando só `apiEndpoint`).
  - `/painel/api/*` — rotas do dashboard do cliente Resync.
  - `/admin/*` — console admin interno.
  - `/ros/*` — ROS login pipeline (worker interno; **não exposto publicamente**, só loopback).

---

## 1. Nixy-compat (control plane para o resource no cliente)

### `GET /api/server/bots/getIngressHb?serverId=<serverId>`

- **Auth:** none (serverId funciona como bearer-lite — equivalente ao Shield).
- **Resposta 200:**
  ```json
  {
    "botGracePeriod": 60000,
    "heartbeatInterval": 30000,
    "ingressUrl": "https://servers-frontend.fivem.net/api/serverlist/ingress",
    "bots": [
      {
        "id": "<BOT_UUID>",
        "name": "sample_nick",
        "identifiers": [
          "license:<40 hex>",
          "license2:<40 hex>",
          "steam:<16 hex>",
          "xbl:<16-19 decimal>",
          "discord:<snowflake>",
          "live:<15 hex>",
          "fivem:<decimal>"
        ],
        "ping": 42,
        "endpoint": "<IP>"
      }
    ]
  }
  ```

### `POST /api/server/bots/heartbeat/batch`

- **Auth:** `X-Resync-Signature` (HMAC do body com `<CLIENT_HMAC_SECRET>`).
- **Body:**
  ```json
  {
    "cfxLicense": "<CFX_LICENSE_KEY>",
    "bot_ids": ["<BOT_UUID>", "<BOT_UUID>"],
    "first_heartbeat": false,
    "sv_licenseKeyToken": "<SV_LICENSE_KEY_TOKEN>"
  }
  ```
- **Resposta 200:** `{ "ok": true, "renewedBots": 10 }`.

---

## 2. Painel do cliente

### `POST /painel/api/auth/login`
Body: `{ "email": "...", "password": "..." }` → `{ "token": "<JWT>" }`.

### `GET /painel/api/me`
Auth: Bearer JWT. → `{ "id", "email", "plan", "slots", "serversCount" }`.

### `GET /painel/api/servers`
Lista servidores do cliente. Shape idêntico ao Shield (ver `UX-SHIELD-PARITY.md §2`).

### `POST /painel/api/servers`
Body: `{ "name": "Meu Servidor", "cfxCode": "abc123" }` → cria servidor, resto enrich via Cfx API server-side.

### `GET /painel/api/servers/:id`
Detalhe + status (equivalente à página "Geral" do Shield).

### `GET /painel/api/servers/:id/players`
Lista bots assigned + agendamento.

### `GET /painel/api/servers/:id/resources`
Lista resources detectados no server (do `/info.json`).

### `GET /painel/api/servers/:id/artifacts`
Lista artifacts disponíveis para download.

### `GET /painel/api/clients/:id/bundle`
- **Auth:** HMAC.
- Gera on-the-fly o ZIP stampado para o cliente: base-pack universal (vanilla FXServer + Bootstrap + Patcher + resource) + `Options.json` stampado com `serverKey` do cliente.
- **Resposta:** `application/zip`, ~422 KB (bundle leve — artifact base é referenciado via `updateServer`, não embutido).
- Ou **73 MB** para "full bundle" com artifact embedded (paridade com Shield `/v2/artifacts/<v>:download`).

### `POST /painel/api/servers/:id/scheduler`
Body: agenda semanal (dias × horas × percentual de slots ativos). Replica scheduler do Shield.

### `GET /painel/api/user/billings`
Lista cobranças.

### `POST /painel/api/checkout`
Body: `{ "plan": "mensal_50", "paymentMethod": "stripe" }` → retorna URL de pagamento.

---

## 3. Admin console

**Base auth:** Basic (`admin:<ADMIN_PASSWORD>`).

### `GET /admin/stats`
`{ "clientsTotal", "botsPool", "botsAssigned", "botsCooldown", "requestsLast24h" }`.

### `GET /admin/clients`
Lista com paginação.

### `POST /admin/clients`
Cria cliente novo: `{ "name", "email", "slots", "plan", "hmacSecret"(auto), "serverKey"(auto) }`.

### `GET /admin/bots?status=<pool|unassigned|assigned|cooldown|retired>`
Lista bots.

### `POST /admin/bots/generate`
Body: `{ "count": 100, "region": "br" }` → gera N bots sintéticos com identifier shapes corretos.

### `POST /admin/bots/:id/retire`
Retira bot do pool (e.g. após detecção de ban).

### `GET /admin/accounts`
Contas Rockstar reais para o ROS pipeline.

### `POST /admin/accounts/import`
Multipart com JSON TOTP seeds + cookies. Importa snapshot.

---

## 4. ROS pipeline (loopback only)

**Não exposto publicamente.** Workers chamam `localhost:3000/ros/*`.

### `POST /ros/run/login`
Body: `{ "accounts": ["lmarket-01", "lmarket-05"] }` → dispara login worker.

### `GET /ros/status`
`{ "cfxTickets": { "active": N, "cooldown": M }, "lastCycle": "2026-12-22T19:57:00Z" }`.

### `POST /ros/bridge/healthcheck`
Verifica Venom browser bridge local (`ws://localhost:9823/venom`). **Blocker atual:** bridge DOWN no Resync VPS → `ECONNREFUSED` → cfxTicket pipeline morto → bots sem identifier verdadeiro (fakes só, que Cfx conta mas não ranquia). Ver `LESSONS-LEARNED.md §3`.

---

## 5. Health / observability

### `GET /healthz`
`{ "ok": true, "db": "up", "redis": "up", "version": "<git sha>" }`.

### `GET /metrics` (Prometheus-compat se habilitado)

---

## 6. Endpoints Shield observados (para paridade)

Extraídos do HAR `shieldplayers.com.har` (105 MB) e de workflows de recon:

| Shield | Resync equivalente |
|--------|---------------------|
| `GET  bg.shieldplayers.com/api/server/bots/getIngressHb` | `GET /api/server/bots/getIngressHb` |
| `POST bg.shieldplayers.com/api/server/bots/heartbeat/batch` | `POST /api/server/bots/heartbeat/batch` |
| `POST api.shieldplayers.com/v2/servers {name, cfx_code}` | `POST /painel/api/servers` |
| `GET  api.shieldplayers.com/v2/servers/:id` | `GET /painel/api/servers/:id` |
| `GET  api.shieldplayers.com/v2/artifacts/:v:download` | `GET /painel/api/clients/:id/bundle` |
| `GET  api.shieldplayers.com/v2/user/billings` | `GET /painel/api/user/billings` |
| `POST api.shieldplayers.com/v2/checkout` | `POST /painel/api/checkout` |

Hipótese **confirmada em workflow wf_5e4251cd**: Shield usa **só `{name, cfx_code}`** como input do cliente. Resto é enrich server-side via Cfx API (`https://servers-frontend.fivem.net/api/servers/single/<cfxCode>`). **Resync adota o mesmo padrão.** Não pede IP, porta, FXServer URL ao cliente.
