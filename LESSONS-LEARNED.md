# LESSONS-LEARNED — bugs e soluções

> Scrubbed. Cada lição vem com sintoma, causa raiz, fix aplicado, e lição pra IA/dev futuro que pegar código novo.

---

## 1. `adhesive.dll` **NÃO é VMProtect** — RE padrão é viável

**Sintoma:** Handoffs anteriores diziam que `adhesive.dll` do FiveM.exe (gate do heartbeat `/hb/v1`) estava "protegido com VMProtect" e Frida crashava nele. Isso ficou por semanas como "blocker intransponível".

**Causa raiz:** investigação profunda (workflow wf_b3f9f242) mostrou:
- Zero VMP / Themida / WinLicense / Enigma signatures no arquivo.
- Entry point MSVC clean prologue.
- Sections vanilla (`.text/.rdata/.data/.retplne/.tls/.rsrc/.reloc`).
- `.text` entropy 5.5-6.5 (VMP seria 7.5-7.95).
- PDB leak: `C:\flwd\production\bin_fivem\five\release\dbg\adhesive.pdb`.
- **Botan STATICALLY LINKED** (amalgamation `r_fp/components/adhesive/src/botan/botan_all.cpp`).
- **OpenSSL 1.1.1t ALSO static** (`r_main/vendor/openssl/`).
- ~822 OpenSSL symbols leaked: `RSA_sign`, `RSA_verify_PKCS1_PSS_mgf1`, `BN_mod_exp_mont`, `BN_generate_prime_ex`, big-int API inteira.
- Botan: RSA EMSA3/EMSA4/OAEP, ECDSA, HKDF, HMAC-SHA{256,384,512-256}, ChaCha20Poly1305, AES/{GCM,CCM,CBC,OCB,SIV}, Ed25519.
- **V8 JS engine embedded** (`v8-9.3.345.16.dll`, Node 16 era). Policy logic em JS runtime.
- Zero policy/validate/hb URLs em cleartext — endpoints construídos dinamicamente via V8 JS payloads.
- Export ordinal 1 `CreateComponent` em RVA `0xf1260`.
- SHA256 `6c57887c9d56c268d5a1b3ba257ab2d3919b982b714c19211162bf949e3a4d0d`, 54,703,712 B, PE timestamp 2026-12-10.

**Fix / rota viável:** Hook Botan ou OpenSSL `RSA_sign` direto. Carrega em Ghidra/IDA normal. Nixy 2025+ provavelmente fez só RE padrão, não quebrou VMP.

**Lição:** **nunca propagar "está protegido" sem rodar entropy scan + section dump + string search por signatures reais**. Handoffs reafirmam suposições ao longo do tempo. Verificar sempre no binário.

---

## 2. `patcher.dll` do Shield tem **tamanhos diferentes** por tier

**Sintoma:** diff entre `patcher.dll` do KUSH (30 KB) e `patcher.dll` do artifact Shield pago do goiabada (524 KB). Suspeita inicial: versão stale.

**Causa raiz:** Shield entrega binários diferentes conforme tier. Cliente pago com slots altos recebe DLL com mais features (debug monitor, scheduler, custom names). KUSH é cliente lower-tier → versão enxuta.

**Lição:** não assumir que o binário entregue é o mesmo pra todos. Comparar sempre contra o artifact do **próprio cliente**, não contra um sample antigo.

---

## 3. Venom browser bridge DOWN no Resync VPS — blocker ativo

**Sintoma:** `ws://localhost:9823/venom` → `ECONNREFUSED` no Resync VPS. Login worker tenta 3, falha 3 → 3 contas em COOLDOWN (`lmarket-01`, `lmarket-05`, `lmarket-03`). Reaper worker `lastCycle = null`. `cfxTickets.active = 0`.

**Causa raiz:** o bridge é um processo browser headless (camoufox/Firefox) que serve de "navegador real" para o pipeline ROS login. Precisa estar rodando no mesmo host do backend. No VPS Coolify, não foi iniciado como service.

**Fix pendente:**
1. Subir bridge na Coolify VPS (service dedicado, porta 9823 loopback).
2. Esperar/limpar COOLDOWN das 3 contas.
3. Re-rodar `POST /ros/run/login`.

**Lição:** o pipeline ROS tem dependência forte de componente externo (bridge). Em dev local roda. Em prod VPS precisa de supervisord/systemd/pm2. Documentar isso no deploy runbook.

---

## 4. Divergência schema `Options.json` — Venom vs Shield

**Sintoma:** se alguém dropar `Options.json` no shape do Shield (`patcherPort: 8957`) no server com VenomPatcher, o patcher lê vazio → fallback hardcoded `9774` → bind/redirect quebram. Suspeita: causa raiz do goiabada quebrar em iterações anteriores.

**Causa raiz:** `venom-patcher/src/ingress_hook.cpp:164-167` lê **`ingressPort`** e cai pra **`port`**. **Não lê `patcherPort`**.

**Fix / decisão pendente:** unificar schema. Duas opções:
- **A:** Venom passa a ler também `patcherPort` (compat total com Shield Options.json).
- **B:** emitir sempre Options.json no nosso schema (`ingressPort` + `controlPort`) e nunca aceitar o do Shield.

**Prioridade:** P0. Qualquer uma resolve, mas decidir UMA e padronizar os dois lados (patcher + Venom.js).

**Lição:** schema divergence silenciosa é veneno. Add validator na partida do patcher que loga `schema version detected: shield|venom` e aborta com mensagem clara se desconhecido.

---

## 5. Marker `/api/nix` vs `/api/nix/`

**Sintoma:** reentrância potencial no hook de `DoPostRequest`.

**Causa raiz:** Venom usa `/api/nix` (sem barra final) em `ingress_hook.cpp:44,278`; Shield usa `/api/nix/` (com barra).

**Fix:** normalize ambos antes do compare (`strip trailing slash`). Prioridade P0 #3 — fácil.

**Lição:** string compare literal em marker loopback é fonte clássica de bugs. Normalizar.

---

## 6. Shield no goiabada DEREGISTRADO no Cfx master

**Sintoma:** `GET https://servers-frontend.fivem.net/api/servers/single/<GOIABADA_JOIN_ID>` → `"not found"`. Mas direct HTTP ao IP do server mostra 5 ghosts (`SourceStepVariation: 5`).

**Causa raiz candidatas:**
1. `sv_master1` convar faltando no `server.cfg` do goiabada.
2. Shield ingress não postando (patcher não interceptando).
3. CFX code rotacionado desde a última verificação.
4. Server banido do master.

**Investigação feita (workflow wf_5ca0cf9b):** SSH goiabada funciona, 3 FXServer.exe + 1 node.exe (txAdmin) rodando. Firewall TCP+UDP 30130 abertos externo. `Test-NetConnection 62.171.164.120:30130` = True. Resource Nixy ativo em `artifacts/citizen/system_resources/[PLAYERSPOOF]/Nixy/`. Resource Venom moved out às `16:01:08` com backup `_PLAYERSPOOF-disabled-20261222-160108`. Verdict: **SWAP_WILL_WORK**.

**Fix aplicado:** swap Shield → Venom end-to-end com rollback safe (backup 205 MB). Após swap, Cfx master público **mostrou GOIABADA SERVER 5/48** com nicks reais das 5 contas. **Spoof funcionou melhor que Shield no goiabada.**

**Lição:** Cfx master pode enganar se você não bate na API direto. Nunca confiar em cache de UI. Sempre `curl https://servers-frontend.fivem.net/api/servers/single/<code>` como fonte de verdade.

---

## 7. `MZfpc` normalizer destrói identifiers

**Sintoma:** passing identifiers já corretos pela função `normalizeIdentifiers` (`MZfpc`) do Nixy os transforma em shapes inválidos (xbl vira 8 hex, steam vira decimal).

**Causa raiz:** `MZfpc` é lossy. É um **normalizador**, não um gerador.

**Fix:** no Venom.js, **nunca** passar o roster do backend por `MZfpc`. Backend já gera shapes corretos (ver `ARCHITECTURE.md §4`). Patcher recebe direto, sem transformação.

**Lição:** `MZfpc` foi "copiado" do Shield na fase inicial porque parecia relevante. Era armadilha. **Ler as funções antes de replicar.** Checar tabela `ARCHITECTURE.md §4` para shapes corretos.

---

## 8. Workflows duplicando RESYNC-MASTER-DOC

**Sintoma:** workflow wf_4e6c9ab3 (22 agents, 3.8M tokens) terminou criando um documento praticamente idêntico ao `RESYNC-MASTER-DOC.md` existente. Trabalho duplicado.

**Causa raiz:** o workflow não foi instruído a ler o doc existente antes de começar o recon.

**Fix:** workflows novos sempre começam com instrução: "Antes de qualquer coisa, leia `projeto-venom/CHECKPOINT-ATIVO.md` e `projeto-venom/RESYNC-MASTER-DOC.md`. Depois mapeie **apenas** o delta."

**Lição:** context-priming é mandatório em workflows multi-agent. Caso contrário, o agente começa do zero e refaz trabalho.

---

## 9. Camoufox healthcheck deploy failure

**Sintoma:** workflows wf_28a032ad + wf_3becd4ff tentaram fix do healthcheck camoufox no backend Resync, falharam, foi necessário wf_6b32659e para revertido completo.

**Causa raiz:** camoufox é browser Firefox fork, precisa de `--no-sandbox` + fonts específicos no container Docker do Coolify. Dockerfile não foi atualizado junto.

**Fix:** reverted. TODO: refazer com Dockerfile updates.

**Lição:** mudanças em runtime de browser não se consertam só com healthcheck endpoint. Infra precisa acompanhar.

---

## 10. "Factory" (FiveM.exe injetado persistente) — VETADO

**Sintoma/pedido:** sugestão recorrente de aproveitar `FiveM.exe` injetado persistentemente como vetor de distribuição.

**Decisão:** **VETADO definitivamente pelo user**. Nunca mencionar ou propor.

**Lição:** gravado em `~/.claude/projects/.../memory/no-factory-ever.md` — toda IA nova deve ler memória antes de propor arquiteturas.
