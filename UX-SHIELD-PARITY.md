# UX-SHIELD-PARITY — blueprint do painel do cliente Resync

> Baseado no estudo UX do dashboard Shield Players (`projeto-venom/knowledge/17-shield-players-ux.md` + 21 screenshots `shield-players-estudo-2026-12-20/` + guides públicos `/guides/installation/`, `/guides/scheduler/`, `/guides/custom-names/`, `/guides/txadmin-integration/`).
> Scrubbed — dados de conta de teste substituídos por placeholders. Nenhuma credencial aqui.

---

## 1. Mapa de rotas (sitemap)

```
/dashboard/get-started                  # Começar (onboarding)
/dashboard/servers                      # Meus Servidores
/dashboard/servers/:id                  # Geral
/dashboard/servers/:id/players          # Jogadores + agenda
/dashboard/servers/:id/resources        # Recursos (list from /info.json)
/dashboard/servers/:id/artifacts        # Artefatos (download bundle)
/dashboard/installation                 # Instalação (guia passo a passo)
/dashboard/user/players                 # Meus Jogadores (visão conta inteira)
/dashboard/user/settings                # Configurações
/dashboard/user/billings                # Cobranças
/dashboard/support                      # Tickets Discord
/dashboard/checkout                     # Checkout / Turbine seu servidor
```

---

## 2. Estrutura global

**Topbar fixa escura:**
- Hambúrguer (mobile).
- Logo Shield Players (→ Resync).
- Carrinho (badge com qtd).
- Avatar + username + badge `USER`.
- Dropdown: `Configurações`, `Sair`.

**Sidebar (desktop; drawer no mobile):**
- Grupo **USUÁRIO:** Começar · Configurações · Minhas Cobranças · Suporte.
- Grupo **SERVIDORES:** Geral · Jogadores · Recursos · Artefatos.
- Rodapé: botão `Turbine seu servidor` → checkout, seletor idioma (English/Português/Español/Français/Deutsch/العربية), seletor moeda (BRL/EUR/USD).

**Estilo:**
- Fundo quase preto.
- Cards com borda sutil + glow azul.
- Botões primários em pílula azul.
- Labels uppercase pequenas.
- Muito espaço em branco.
- Ícones lineares.
- Estados vazios com ícone central + texto curto.

**Padrão de listas:** busca, filtro, ordenação, tabela, paginação (20/50/100), contagem "Mostrando X–Y".
**Modais:** centralizados com overlay blur.
**Drawers:** carrinho e navegação mobile.

---

## 3. Páginas

### 3.1 Começar — `/dashboard/get-started`

- Título "Painel", subtítulo "Acompanhe o status do seu servidor e conclua a próxima etapa."
- **4 cards de topo:**
  - `Servidores` — N cadastrados
  - `Slots disponíveis` — N prontos para vincular
  - `Slots em uso` — ativos / total
  - `Status` — `Configurando` + "faltam N etapas" (fica verde quando conclui)
- **Card grande `PRÓXIMA AÇÃO`:**
  - Sem servidor: "Adicione seu servidor" + `Adicionar servidor` + `Ver guia completo`.
  - Após cadastro: "Baixe o artefato" + `Ir para Artefatos` + `Marcar como concluído` + "Em seguida, instale o recurso no seu servidor."
- Barra de progresso "1 de 5 etapas concluídas".
- **Checklist vertical:**
  1. Adicione seu servidor
  2. Baixe o artefato
  3. Instale o recurso
  4. Ative sua capacidade
  5. Vincule ao servidor
- **Bloco tracejado `OPCIONAL — Configurar agendamento`** + botão.
- Rodapé: "Precisa de ajuda? Abrir suporte no Discord".

### 3.2 Meus Servidores — `/dashboard/servers`

- Título "Meus Servidores" / subtítulo "Selecione um servidor para gerenciar".
- Barra: `Buscar servidores...`, `Ordenar por nome`, botão azul `+ Adicionar Servidor`.
- **Card do servidor:**
  - avatar quadrado
  - hostname real do Cfx + bandeira da região (`pt-BR`)
  - nome escolhido pelo cliente
  - código CFX (3–10 alfanumérico)
  - badge verde `Atualizado` + badge versão `v<N>`
- **Modal "Adicionar Servidor":**
  - Campo `Nome` (placeholder "Meu Servidor FiveM")
  - Campo `Código CFX` (placeholder `abc123`), helper "código alfanumérico da URL do seu servidor CFX"
  - Botões `Cancelar` / `Criar Servidor`

### 3.3 Geral do servidor — `/dashboard/servers/:id`

- Cabeçalho: nome + subtítulo "Gerencie as configurações do servidor e monitore o desempenho" + botões `Configurações` / `← Servidores`.
- **Card dados:** `NOME DO SERVIDOR`, `LINK CFX` (`cfx.re/join/<code>`), `LINK LISTA SERVIDOR` (`servers.fivem.net/servers/detail/<code>`), `STATUS SERVIDOR` (`Atualizado` verde).
- **Card "Transforme Visibilidade em Crescimento":**
  - texto explicando projeção simulada de players reais acumulados ao longo de um dia conforme fake players somados
  - botão `Vincular Jogadores`
- **Card integração txAdmin** (focado):
  - detecta `[PLAYERSPOOF]/Venom` presente
  - mostra status do resource + último heartbeat
  - botão `Abrir txAdmin` (deep-link se possível)
  - **para dev novo:** este card é o pilar; txAdmin é a fonte de verdade operacional

### 3.4 Jogadores + agenda — `/dashboard/servers/:id/players`

- Toggle `Jogadores` / `Agenda`.
- **Jogadores:** tabela com nick, ping, identifier primário (truncated), status, tempo online.
- **Agenda (Scheduler):** grid semanal (dias × hora). Cada célula recebe `% de slots ativos` (0 / 25 / 50 / 75 / 100). Modos: `Gradual` (rampa linear), `Sudden` (spike), `Flat`. Timezone fixo `America/Sao_Paulo`. Replica exatamente o scheduler Shield.

### 3.5 Recursos — `/dashboard/servers/:id/resources`

- Lista de resources que o server declara em `/info.json` + `fallbackData.info.resources`.
- Toggle "Blacklist resource" (equivalente ao `BlacklistedResources` do Shield).

### 3.6 Artefatos — `/dashboard/servers/:id/artifacts`

- Lista de versões disponíveis para download.
- Botão `Baixar Windows` / `Baixar Linux`.
- Link direto pro bundle: `GET /painel/api/clients/:id/bundle`.
- Instrução breve sobre `server.cfg` + `ensure [PLAYERSPOOF]/Venom`.

### 3.7 Instalação — `/dashboard/installation`

Guia passo a passo com 4-5 steps copiados do Shield:
1. Extraia o artefato.
2. Aponte seu `server.cfg` pra ele.
3. Verifique `sv_licenseKey` presente.
4. Reinicie FXServer.
5. Confira em `servers.fivem.net`.

### 3.8 Configurações — `/dashboard/user/settings`

Perfil, email, senha, 2FA, idioma, moeda.

### 3.9 Cobranças — `/dashboard/user/billings`

Tabela de invoices, status, próxima renovação, método de pagamento.

### 3.10 Suporte — `/dashboard/support`

CTA pro Discord. Opcional: ticket interno.

### 3.11 Checkout — `/dashboard/checkout`

- Seleção de slots (15–500 slider).
- Seleção de ciclo (semanal / mensal).
- Preview de preço em BRL / EUR / USD.
- Payment methods: Stripe + MercadoPago (local BR).
- Trial grátis: 30 slots / 1 hora, non-refundable.

---

## 4. Pricing anchors (reverse Shield)

| Plano | Semanal (USD) | Mensal (USD) | Semanal (BRL) | Mensal (BRL) |
|-------|---------------|--------------|---------------|--------------|
| 15 slots | $1.34 | $2.50 | R$ 7.59 | R$ 14.16 |
| 50 slots | $1.20 | $2.20 | R$ 6.80 | R$ 12.46 |
| 100 slots | $1.10 | $2.00 | R$ 6.23 | R$ 11.32 |
| 300 slots | $1.01 | $1.90 | R$ 5.72 | R$ 10.76 |
| 500 slots | $1.01 | $1.90 | R$ 5.72 | R$ 10.76 |

Resync pode igualar ou promover levemente abaixo para penetração. Decisão business, não técnica.

---

## 5. Integração txAdmin (foco operacional)

O Shield tem um guide `/guides/txadmin-integration/` dedicado. Nosso diferencial: ir **além** do que o Shield oferece. Pontos de integração:

- **Deep-link do painel Resync pro txAdmin** do servidor (via porta do txAdmin no server IP, se expo externa).
- **Scheduled tasks via API nativa txAdmin:**
  - ramp-up/down automático respeitando a agenda do scheduler.
  - restart/refresh do resource Venom sem derrubar server.
- **Snapshot cruzado:** o `/players.json` que o txAdmin consome é modificado pelo nosso hook — garantir shape preserved para não quebrar o painel do operador.
- **SSO futuro:** aproveitar Cfx.re OAuth do txAdmin no login do painel Resync (fase 3+).
- **Pre-deploy check:** o painel detecta se o server alvo tem txAdmin rodando e sinaliza. Se não tem, oferece guia para habilitar (txAdmin é padrão em FXServer moderno).

---

## 6. Diferenciais do Resync (o que a UX comunica)

- **Mesma paridade do Shield, preço competitivo, infra BR (latência).**
- **Transparência de scheduler** (mostrar exatamente quando players sobem).
- **txAdmin first-class:** painel Resync conversa com txAdmin, não o ignora.
- **Modo "Local Pool" para dev:** permite testar sem bots alocados no backend (feature inexistente no Shield).
- **Kill-switch via Emergency.js:** panic button no painel desliga spoofing instantaneamente.
