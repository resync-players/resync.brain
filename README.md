# Resync Players — brain (local)

> **Última atualização:** 2026-12-22
> **Escopo:** knowledge base consolidada e **scrubbed** (sem secrets) do projeto Resync Players.
> Foco primário operacional: **integração com txAdmin** (gestão de servidores FiveM via painel).
> Cada doc aqui é auto-suficiente — leia o README e depois salte pro tópico que precisa.

---

## O que é o Resync Players

Plataforma de boost de visibilidade para servidores **FiveM / Cfx.re** via inflação da contagem pública de jogadores (fake players somados aos reais no browser do Cfx), com painel de cliente estilo SaaS e deploy do artifact stampado por servidor. O produto é um **concorrente direto do ShieldPlayers** (operador "cfx.bot / CheapM / Nixy") — a arquitetura, UX e API shape foram reverse-engineered deles para garantir paridade e superar em qualidade técnica.

**Diferencial declarado do Resync:**
- Backend próprio em `app.resync.com.br` (Coolify, Fastify + Prisma + Postgres).
- Patcher superior tecnicamente (`VenomPatcher.dll`, ~704 KB, 23× maior que `patcher.dll` do Shield — ver [`VENOM-COMPONENTS.md`](VENOM-COMPONENTS.md)).
- Identifier shapes **corretos** no wire (Shield gera xbl/steam malformados; nós geramos conforme spec real do FiveM — ver seção 4 de [`ARCHITECTURE.md`](ARCHITECTURE.md)).
- Integração profunda com **txAdmin** como console de gestão primário (foco operacional atual).

---

## Como ler estes docs (ordem sugerida)

1. **[`README.md`](README.md)** — você está aqui.
2. **[`ARCHITECTURE.md`](ARCHITECTURE.md)** — como funciona Cfx ingress, o buraco do protocolo que viabiliza o produto, decisões técnicas, stack.
3. **[`SHIELD-RE.md`](SHIELD-RE.md)** — tudo que a gente REvertou do concorrente (Shield/Nixy): componentes do artifact, hooks, backend, pricing, UX do painel.
4. **[`VENOM-COMPONENTS.md`](VENOM-COMPONENTS.md)** — nossos binários e código: `venom-patcher`, `venom-bootstrap`, `venom-resource`, divergências vs Shield.
5. **[`API-SURFACE.md`](API-SURFACE.md)** — rotas do backend `app.resync.com.br` (Nixy-compat + painel cliente + admin).
6. **[`UX-SHIELD-PARITY.md`](UX-SHIELD-PARITY.md)** — plano do site/painel do cliente reverse-engineered do Shield (mapa completo).
7. **[`LESSONS-LEARNED.md`](LESSONS-LEARNED.md)** — bugs reais que a gente passou e como resolveu (adhesive.dll ≠ VMP, Options.json schema divergence, Venom bridge down, cooldowns, etc).
8. **[`ROADMAP.md`](ROADMAP.md)** — próximas fases (clean codebase, escala 500 → 10k → 50k, hardening).
9. **[`ONBOARDING-FOR-NEW-DEV.md`](ONBOARDING-FOR-NEW-DEV.md)** — se outro dev ou IA pegar esse código amanhã, como começar.

---

## Foco operacional atual: **txAdmin**

Toda vez que o projeto roda, o painel de verdade na frente do operador é o **txAdmin** do servidor FiveM alvo. A integração **Resync ↔ txAdmin** é o pilar: snapshot de players, console remoto, agendamento de capacidade, scheduled tasks, auth nativa. A vast maioria das decisões de UX, API e observability deve respeitar o fluxo do txAdmin como fonte de verdade. Ver `ONBOARDING-FOR-NEW-DEV.md` → seção "Por que txAdmin primeiro".

## O que **não** entra aqui

- **Secrets** de qualquer natureza (`.env`, chaves de API, passwords, sv_licenseKeys, HMAC secrets, cookies de conta, tokens Coolify). Esses ficam em `C:\Users\MEXERICA\Desktop\RESYNC-HQ\secrets\` e **nunca** sobem pro git.
- Binários compilados (`.dll`, `.exe`) — ficam em `C:\Users\MEXERICA\Desktop\RESYNC-HQ\binarios\`.
- HARs e vídeos crus — ficam em `C:\Users\MEXERICA\Desktop\RESYNC-HQ\capturas\`.

## Convenções

- Credenciais e segredos aparecem **só** como placeholders: `<ADMIN_PASSWORD>`, `<CLIENT_HMAC_SECRET>`, `<SERVER_KEY_UUID>`, `<CFX_LICENSE_KEY>`, `<IPROYAL_USER>`, etc.
- Confidence tags em afirmações técnicas: `[VERIFICADO]` (source/binário/captura real), `[ASSUMIDO]` (inferência plausível), `[UNKNOWN]` (precisa teste runtime).
- Datas em formato ISO `YYYY-MM-DD`.
