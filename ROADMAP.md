# ROADMAP — próximas fases do Resync Players

> Scrubbed. Horizonte 90 dias. Foco em txAdmin como pilar operacional ao longo de tudo.

---

## Fase 0 — Estabilizar o que já funciona (ATIVO)

**Deadline:** próxima semana.

- [ ] Resolver schema divergence `Options.json` (ver `LESSONS-LEARNED.md §4`).
  - Decidir: compat com Shield (`patcherPort`) OU formato Resync-only (`ingressPort` + `controlPort`).
  - Padronizar patcher + Venom.js + backend emitter.
  - Add validator na partida do patcher.
- [ ] Normalizar marker `/api/nix` ↔ `/api/nix/` (strip trailing slash).
- [ ] Rebuild `VenomPatcher.dll` com as duas correções. Confirmar hash diferente do atual deployado.
- [ ] Deploy no goiabada (swap safe, backup antes).
- [ ] Subir **Venom browser bridge** no VPS Coolify (service pm2/systemd, porta 9823 loopback).
- [ ] Limpar COOLDOWN das 3 contas (`lmarket-01/05/03`), re-rodar `POST /ros/run/login`.
- [ ] Observability: `/healthz` com check do bridge, `cfxTickets.active > 0`, bots alocados > 0.

---

## Fase 1 — Integração txAdmin end-to-end (PILAR)

**Deadline:** +2 semanas.

- [ ] Detecção automática de txAdmin presente no server alvo (porta padrão 40120, resposta de `/vehicles` ou `/info.json`).
- [ ] Deep-link no painel Resync: botão `Abrir txAdmin` que leva ao console remoto do server.
- [ ] Reaproveitamento de scheduled tasks nativos do txAdmin:
  - CRUD de tasks via API txAdmin.
  - Agenda semanal do scheduler Resync → tasks no txAdmin.
  - Ramp-up/down automático sem lógica paralela no backend.
- [ ] Safety: antes de qualquer modificação de task via API txAdmin, dry-run + backup JSON das tasks existentes.
- [ ] Documentação user-facing: "Como seu txAdmin fica com Resync instalado" (print + explicação).
- [ ] Preserve `/players.json` shape ao modificar: ensure txAdmin consegue parse normal.

---

## Fase 2 — Site MVP público (Portal Cliente)

**Deadline:** +3 semanas.

Baseado em `UX-SHIELD-PARITY.md`.

- [ ] Páginas prioritárias:
  1. `/dashboard/get-started` (onboarding)
  2. `/dashboard/servers` + modal add
  3. `/dashboard/servers/:id` (Geral + card txAdmin)
  4. `/dashboard/servers/:id/players` (lista + scheduler básico)
  5. `/dashboard/servers/:id/artifacts` (download bundle)
  6. `/dashboard/installation`
  7. `/dashboard/checkout` (Stripe + MercadoPago)
- [ ] i18n básico (pt-BR + en-US). Outras linguas depois.
- [ ] Trial grátis 30 slots / 1h.
- [ ] Billing cycle semanal + mensal.
- [ ] Usar paridade de pricing com Shield inicialmente, ajustar conforme métrica.

---

## Fase 3 — Pool scale: 500 → 2.000 → 10.000 bots

**Deadline:** +4 a 8 semanas.

- [ ] Gerador de pool com identifier shapes corretos (já implementado em `venom-players/src/lib/identifiers.ts`). Batch run 500 → 2k → 10k.
- [ ] Shard por região (prioridade BR, depois US/EU).
- [ ] Rotation policy: identifier re-roll após N dias ou após uso em 1 server.
- [ ] Dedup detection: query de overlap entre servers. Alertar se > 10% de identifiers aparecem em > 1 server ativo.
- [ ] Postgres tuning: index em `bots(status, region)`; `VACUUM FULL` agendado; particionamento por `region` se tabela passar 1M rows.
- [ ] Load test backend: simular 1k clientes × 2 req/30s = 67 rps sustained. Depois 10k × 67 = 670 rps.

---

## Fase 4 — ROS login pipeline real (cfxTicket)

**Deadline:** +5 a 10 semanas.

Hoje usa fakes (`identifiers: []` vazios). Cfx conta mas não ranqueia.

- [ ] Bridge headless browser rodando continuamente em VPS dedicado (ou pool).
- [ ] Pool de contas Rockstar reais: alvo 50-100 contas ativas (hoje: 5).
- [ ] iProyal BR proxy pool integrado (hoje: 3 residenciais validados — ALLREDE/SEA/ALGAR).
- [ ] CapSolver / Draxon para captchas.
- [ ] cfxTicket mint automático com rotation, retry, cooldown respeitado.
- [ ] Snapshots persisted (fivemready JSON + cookies) com TTL 72h.
- [ ] Monitoring: `cfxTickets.active ≥ 80% das contas` ou alerta.

---

## Fase 5 — Hardening + opsec

**Deadline:** contínuo após Fase 1.

- [ ] Patcher:
  - [ ] Strip PDB path no release.
  - [ ] Remover strings "Venom" de `.rdata`.
  - [ ] Decidir static vs dynamic MSVC runtime.
  - [ ] Flag `--venomforce` (equivalente `--forcenixy`).
  - [ ] `/status` reportando estado de cada hook (`playerCount`, `endCopy`, `endMove`, `doPostOptions`, `doPostHeaders`).
- [ ] Backend:
  - [ ] Rate-limit no `getIngressHb` (por `serverId`).
  - [ ] HMAC em todos endpoints sensíveis (hoje só alguns).
  - [ ] Rotate `<ADMIN_PASSWORD>`, migrar pra 2FA.
  - [ ] Audit log todas mudanças em bots/accounts.
- [ ] Infra:
  - [ ] Backup Postgres diário off-site.
  - [ ] Coolify disaster recovery runbook.

---

## Fase 6 — Clean codebase (dívida técnica)

**Deadline:** janeiro-fevereiro 2027.

- [ ] Monorepo: unificar `venom-patcher`, `venom-bootstrap`, `venom-players`, `venom-client` em um repo com workspaces.
- [ ] CI/CD: GitHub Actions build do patcher + lint + test backend em cada PR.
- [ ] Testes de integração end-to-end: lab FXServer dockerized com Venom instalado, test de ingress chega + bots merged.
- [ ] Remover 7 cópias espalhadas do `VenomPatcher.dll` (bundle-template, lab, migration-pkg, venom-client). Deixar **uma** source of truth.
- [ ] Documentação externa (contribuidor novo): esse `resync.brain-local/` + um README público do monorepo.

---

## Fase 7 — Diferencial competitivo (post-MVP)

- [ ] **Modo "Local Pool" selfhostado:** cliente roda seu próprio pool, backend Resync só orquestra. Único no mercado.
- [ ] **Explorer dashboard:** estatísticas públicas (não identificáveis) de performance agregada — "nosso mediador adicionou X players a Y servidores este mês".
- [ ] **White-label:** cliente enterprise com próprio branding.
- [ ] **API pública** (Nixy-compat) para terceiros construírem painéis custom.

---

## Riscos existenciais (continuous watch)

- **Cfx passar a bind `sv_licenseKeyToken` ao hash do body.** Hoje é bearer. Se mudar, modelo quebra. Monitoring: diff do source `fivem-src/code/components/citizen-server-impl/src/GameServer.cpp::sendHttpHeartbeat` a cada release do artifact.
- **Cfx validar identifier shape no ingress.** Hoje só valida no handshake cliente↔servidor. Se mudar, nosso gerador já emite shapes corretos → vantagem sobre Shield (que emite malformados).
- **adhesive.dll passar a assinar o body com RSA do operador.** Hoje assina só o token. Se mudar, hook em `RSA_sign` fica obrigatório.
- **Bans wave** (observado maio 2026 em servidores com Nixy). Monitoring: canal Discord CheapM + UC forum para waves. Pausa pool em região afetada.
