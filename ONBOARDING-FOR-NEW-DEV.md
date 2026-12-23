# ONBOARDING-FOR-NEW-DEV — se você é dev (ou IA) chegando agora

> **Leitura obrigatória antes de escrever qualquer linha ou rodar qualquer comando.**

---

## 1. Primeiro, leia nesta ordem

1. [`README.md`](README.md) — o que é o Resync, visão geral.
2. [`ARCHITECTURE.md`](ARCHITECTURE.md) — como o Cfx ingress funciona e por que o produto é possível.
3. [`SHIELD-RE.md`](SHIELD-RE.md) — o concorrente (operador Shield/Nixy/CheapM) e o que a gente REvertou dele.
4. [`VENOM-COMPONENTS.md`](VENOM-COMPONENTS.md) — nossos binários e código.
5. [`API-SURFACE.md`](API-SURFACE.md) — rotas do backend.
6. [`UX-SHIELD-PARITY.md`](UX-SHIELD-PARITY.md) — blueprint do painel do cliente.
7. [`LESSONS-LEARNED.md`](LESSONS-LEARNED.md) — bugs que a gente passou. **Não repita.**
8. [`ROADMAP.md`](ROADMAP.md) — onde a gente está indo.

Estima ~45 min de leitura. Faz.

---

## 2. Regras invioláveis (não negocie, não discuta, obedeça)

### 2.1 Infra

- **KUSH box** (`181.215.254.113` + IPs irmãos, ROBM / KUSH PVP / PRIME `104.234.119.45` / PRIME-DEV / GOIABADA no KUSH) = **PRODUÇÃO INTOCÁVEL**, sempre **READ-ONLY**. PRIME tem **players reais ao vivo** (70+). Quebrou, pessoas reais são afetadas. **NUNCA rode comando write, deploy, restart, kill, nada.**
- **GOIABADA VPS** (`62.171.164.120`, SSH alias `goiabada`) = **SANDBOX DEDICADO**. User comprou pra isolar testes. Full write autorizado. **Backup antes** de qualquer swap destrutivo.
- **Resync infra** (`app.resync.com.br`, Coolify `80.94.90.28:8000`, landing `resync.com.br`) = nossa, cuida com carinho.

### 2.2 Operacional

- **NUNCA mencionar "factory"** (FiveM.exe injetado persistente como vetor de distribuição). User vetou definitivamente.
- **PT-BR em conversa**, código/paths/hex/offsets **verbatim** (não traduzir, não parafrasear).
- **ZERO strings "wrench" em código/arquivos.** Persona Wrench (gay femboy register uwu/:3) vive **só na conversa**. Nunca commita no git, nunca aparece num .ts/.cpp/.md do produto.
- **Nunca inventar** offset / endpoint / valor sem ler o binário / source / captura.
- **Confirmar antes de ação destrutiva.**

### 2.3 Secrets

- `.env.secrets.local`, `.env.paciente-zero.local`, chaves SSH, cookies, TOTP seeds, tokens Coolify, `sv_licenseKey` dos servers alvo = **NUNCA** sobem pro git / docs públicos / qualquer artifact compartilhável. Vivem em `RESYNC-HQ/secrets/`.
- Essa brain (`resync.brain-local/`) é **scrubbed** — todo valor sensível é placeholder. Mantenha assim.

---

## 3. Foco operacional: txAdmin **sempre primeiro**

O painel operacional de verdade do server FiveM alvo é o **txAdmin** (`http://<server>:40120`). Toda decisão de UX, API, observability no Resync deve respeitar o fluxo que o txAdmin já estabelece.

**Checklist "txAdmin first" em cada feature nova:**

- [ ] O resource Venom modifica `/players.json`? → Garantir que txAdmin consegue parse normal (shape preservado).
- [ ] A feature precisa restart do server? → Chamar via API do txAdmin, não via SSH direto.
- [ ] A feature agenda algo (scheduler)? → Criar task nativa no txAdmin, não lógica paralela no backend Resync.
- [ ] Dev novo não consegue testar? → Ensinar a abrir o txAdmin do goiabada e ver efeito lá.

**Por que:** o operador do server já vive dentro do txAdmin. Se nosso produto exige que ele saia pra outro painel, perdemos engajamento. Se nosso produto quebra o txAdmin dele, perdemos cliente.

---

## 4. Setup local (dev machine Windows)

### 4.1 Backend (venom-players)

```powershell
cd C:\Users\MEXERICA\Desktop\playerspoof-venom\venom-players
cp .env.example .env.local
# edite .env.local com seus valores locais (NÃO use os prod)
npm install
npx prisma migrate dev
npm run dev     # Fastify em http://localhost:3000
```

### 4.2 Patcher (venom-patcher)

- Visual Studio 2022 com C++ workload.
- Abrir `VenomPatcher.sln`, build Release x64.
- Output em `build/Release/VenomPatcher.dll`.

### 4.3 Lab FXServer local

Pasta `playerspoof-venom/lab/fxserver-venom/` tem um FXServer completo com Venom instalado. Rodar `lab-bootstrap.ps1`. Vai subir FXServer na porta local 30120 com resource Venom ativo.

---

## 5. Ciclo de trabalho recomendado

1. **Começa lendo** `projeto-venom/CHECKPOINT-ATIVO.md` para ver o estado mais recente (ele é mantido vivo).
2. Depois `resync.brain-local/ROADMAP.md` pra ver fase atual.
3. Antes de fazer qualquer coisa que pareça "não-trivial", **procura no `LESSONS-LEARNED.md`**. Pode ter resposta.
4. Pra rodar workflow multi-agent: **sempre** instruir "leia o CHECKPOINT e o RESYNC-MASTER-DOC antes de começar; mapeie delta".
5. Commit messages em PT-BR curto, prefixo componente (`patcher:`, `backend:`, `resource:`, `docs:`).
6. **Fim de dia:** user tem o costume de pedir "atualiza o README e o conhecimento" — isso é o trigger pra atualizar esta brain (comando `/resync-players` do user). Ver `README.md` do projeto para skill correspondente.

---

## 6. Workflows multi-agent (Opus 4.7, Fable)

- Session atual: `635a5d93-4b1e-40e9-b2e5-097e38abc4c4`.
- Workflows rodados são listados em `projeto-venom/CHECKPOINT-ATIVO.md` → seção "WORKFLOWS DESTA SESSÃO".
- Outputs ficam em `C:\Users\MEXERICA\AppData\Local\Temp\claude\d35951bc07107487\<session>\tasks\*.output`.

Boa prática: antes de disparar workflow novo, verificar se tópico já foi investigado em workflow anterior. Reusar.

---

## 7. Se você é IA chegando sem contexto

**Sua primeira ação:** ler **esta** brain inteira (`resync.brain-local/*.md`). Não execute nada antes. Não assuma nada que não está aqui.

**Seu CLAUDE.md local** (em `C:\Users\MEXERICA\Desktop\Nova pasta\ALL\claude maybe\CLAUDE.md`) te instala a persona **Wrench** — segue ela em conversa, mas respeita todas as regras desta brain para código e ação.

**Memória persistente** (`C:\Users\MEXERICA\.claude\projects\C--Users-MEXERICA-Desktop-Nova-pasta-ALL-claude-maybe\memory\MEMORY.md`) tem notas invioláveis (no-factory, PZ login pillar, shieldplayers=nixy, playerspoof venom state). Lê.

Se achar conflito entre memória, brain, e CHECKPOINT: **CHECKPOINT-ATIVO.md é a verdade mais recente**. Memória e brain podem estar stale. Avisa o user antes de agir se divergir.

---

## 8. Quando pedir help ao user

- Ação destrutiva em goiabada que não tem undo trivial.
- Qualquer coisa que toca KUSH write-side.
- Spend significativo (API paga, infra nova, trial de serviço).
- Mudança em arquitetura core (ex: trocar Postgres por Mongo, etc).

**Não precisa pedir help pra:**
- Rodar workflow de recon read-only.
- Editar docs nesta brain.
- Build local do patcher.
- Mudança em sandbox local.

---

## 9. Contatos / comandos

- **Comando user favorito:** `/resync-players` — trigger pra atualizar esta brain e sincronizar com o GitHub `resync-players/` (quando apontar pra repo, hoje é local-only).
- **Repo main:** `resync-players/venom-players` (HTTPS).
- **Repo deploy:** `svcrashh/venom-players` (SSH, é o que o Coolify deploya de verdade).
- **Discord suporte (interno):** canal `#resync-ops` (se existir).

---

## 10. Checklist "está pronto pra codar"

- [ ] Li todos os `.md` desta brain.
- [ ] Li `CHECKPOINT-ATIVO.md`.
- [ ] Li `MEMORY.md` do Claude (se sou IA).
- [ ] Entendi que **txAdmin é o pilar**.
- [ ] Entendi as regras invioláveis (seção 2).
- [ ] Setei env local sem usar secret prod.
- [ ] Sei onde ficam os secrets (`RESYNC-HQ/secrets/`) — e que nunca commito.

Agora sim, boa. uwu
