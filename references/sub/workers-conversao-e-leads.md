# Referência: Conversao, Agendamento e Captura de Leads

Execute este fluxo sempre que a tarefa envolver otimizar funis de contato, agendamento (Calendly/Cal.com/agenda propria), botoes de WhatsApp com mensagem pre-preenchida, formularios de lead, rastreamento de UTMs, envio resiliente com fallback ou proteção anti-spam sem CAPTCHA intrusivo em landing pages e sites de servicos.

**Redirecionamentos criticos:** copy persuasiva -> `sub/workers-copy-e-autoridade.md`; regras de conselhos -> `sub/workers-etica-profissional-e-conselhos.md`; cookies/LGPD -> `sub/workers-termos-e-privacidade.md`.

## 1. Regras Tecnicas de Conversao, Agendamento e Leads

Aplique todas as regras abaixo em conjunto:

### 1.1 WhatsApp Contextual, Agendamento e Navegação Sem Atrito

- **Links de WhatsApp (`wa.me`) validos e contextuais:** use sempre navegação nativa via `<a href="https://wa.me/<ddi_ddd_numero>?text=<encodeURIComponent(...)>" target="_blank" rel="noopener noreferrer">` (ex.: `5511999999999`, apenas digitos, sem `+`, espacos ou parenteses), **sem** `e.preventDefault()` nem `window.open()` assincrono (evitando bloqueio no iOS Safari e popup blockers). Cada CTA de servico ou plano deve pre-preencher uma mensagem específica identificando o servico de interesse e a origem na pagina.
- **Integração limpa com agenda (Calendly/Cal.com/nativa):** carregue embeds pesados de agenda sob demanda (ao abrir modal ou ao entrar na seção via `IntersectionObserver`), resolvendo o fuso horario exclusivamente no cliente após montagem (com fallback seguro como `America/Sao_Paulo` para evitar Hydration Mismatch), coordenando diretivas de CSP (`script-src`, `frame-src`, `connect-src`) para o provedor e exibindo fallback direto para link externo caso o script/iframe seja bloqueado ou não sinalize pronto dentro do timeout de inicializacao.
- **Rastreio de clique nao-bloqueante:** nunca use `await fetch(...)` sincrono nem `e.preventDefault()` antes de abrir WhatsApp, `tel:`, `mailto:` ou agenda externa. No `onClick`, respeitando o consentimento LGPD de cookies/analytics, dispare `const sent = navigator.sendBeacon(...)` e acione `fetch(..., { keepalive: true, signal: AbortSignal.timeout(2000) })` apenas se `sent === false` (ou se `sendBeacon` estiver indisponivel).

### 1.2 Formularios Curtos, Preservacao de Dados e Anti-Spam Invisivel

- **Atrito mínimo e foco no essencial:** limite formularios de primeiro contato a no máximo 3 a 5 campos essenciais (ex.: nome, WhatsApp/e-mail, servico ou mensagem curta), com `inputmode` e `autocomplete` corretos.
- **Persistencia local contra perda de lead:** salve rascunho dos campos nao-sensiveis em `sessionStorage` com debounce durante a digitacao (estritamente necessario ao funcionamento solicitado pelo usuário) para que recarregamento acidental ou troca de aba não apague o texto; limpe o rascunho somente após confirmacao `2xx` do envio. Nunca grave dados sensiveis de saúde ou documentos no `storage`.
- **Prevenção de duplo envio e estados claros:** desabilite o botao de submit imediatamente durante a requisicao em voo exibindo estado de carregamento claro; em caso de falha, mantenha os dados nos campos e exiba erro acionavel com botao de tentar novamente e alternativa direta de WhatsApp.
- **Anti-spam invisivel sem CAPTCHA bloqueante:** proiba CAPTCHAs visuais de quebra-cabeca ou selecao de imagens em landing pages de conversao; utilize campo honeypot oculto blindado contra autofill (`autocomplete="one-time-code"` ou `"new-password"`, `data-lpignore="true"`, `data-1p-ignore="true"`, `aria-hidden="true"`, `tabindex="-1"` e nome não semantico), token de timestamp de inicio assinado no servidor (ajustado/ignorado quando houver restauracao de rascunho do `sessionStorage`) e rate limiting por IP/sessao no endpoint de recebimento. Proiba retornar `200` falso descartando submissao baseada apenas em timing sem sinal forte de bot.

### 1.3 Confiabilidade de Entrega, Fallback e Captura de UTMs

- **Zero lead perdido (retry + fallback duravel):** o endpoint ou action de recebimento deve validar os dados no servidor, gerar `idempotencyKey` por submissao e tentar entrega primaria (CRM/webhook/e-mail transacional) com `AbortSignal.timeout` curto por tentativa e orcamento total abaixo do timeout da função serverless (ex.: `< 8s`). Se o provedor externo falhar, persista o lead em armazenamento duravel criptografado (banco de dados ou fila transacional reprocessavel - **proibido** usar logs de aplicacao/stdout como fallback de PII) ou dispare canal secundario antes de retornar erro ao usuario.
- **Captura e repasse de UTMs e origem:** capture `utm_source`, `utm_medium`, `utm_campaign`, `utm_content`, `utm_term`, `document.referrer` e `landing_page` no bootstrap inicial da página antes da hidratacao/navegacao da SPA, preservando-os em `sessionStorage` entre rotas internas sem apagar em navegacoes sem query string e atualizando apenas quando novos parametros chegarem. Condicione a gravacao/uso de identificadores de anuncio (`gclid`/`fbclid`) ao consentimento LGPD. Anexe esses metadados ao payload do formulario sem poluir o texto visível da mensagem de WhatsApp.

## 2. Proibicoes (Gate de Veto)

Nas Ondas 1 e 2, aplique este gate estritamente ao escopo da onda corrente; na Onda 3 e na Passagem Final, aplique de forma integral para bloquear:

- Links `wa.me` com número mal formatado, `text` sem `encodeURIComponent`, `target="_blank"` sem `rel="noopener noreferrer"`, ou interceptacao com `e.preventDefault()` + `window.open()` assincrono.
- Rastreamento sincrono que atrasa a abertura do destino ou uso de `sendBeacon` / captura de `gclid`/`fbclid` ignorando o estado de consentimento LGPD.
- Embed de agenda com `timeZone` resolvido em SSR causando mismatch, CSP bloqueando `frame-src`/`script-src` ou ausência de fallback por timeout.
- Formularios que perdem dados em erro/recarregamento, permitem duplo submit, usam CAPTCHA visual intrusivo, configuram honeypot suscetivel a autofill (`autocomplete="off"`) ou descartam lead com `200` falso baseado apenas em timing.
- Endpoint de lead sem `idempotencyKey`/timeout abaixo do limite serverless, descartando lead quando o webhook falha, ou gravando PII em logs de stdout/agregadores como fallback.
- Perda de `utm_*` durante hidratacao/navegacao em SPA.

## 3. Matriz Obrigatória de Validação e Invariantes

Valide todos os fluxos de conversao nos cenarios abaixo:

| Cenario | Condição / Perfil | Ferramenta | Alvo de Medicao |
|---|---|---|---|
| WhatsApp e links de contato | Clique em todos os CTAs (hero, servicos, rodape, flutuante) | Playwright + parser URL | `<a href="https://wa.me/...">` nativo sem `preventDefault`, texto por servico, `sendBeacon` + fallback `keepalive` respeitando consentimento |
| Agendamento e embed | Carga inicial SSR, 4G lento e iframe bloqueado por CSP/extensao | Playwright (route abort / CSP) | Carga sob demanda, fuso no cliente sem Hydration Mismatch e fallback visível após timeout |
| Persistencia e duplo clique | Digitacao + reload + duplo clique rápido no submit | Playwright | Rascunho restaurado no reload, 1 único POST no duplo clique, rascunho limpo após `200` |
| Resiliencia de entrega e UTMs | Entrada SPA com `?utm_source=google` + falha `500`/timeout no webhook | Teste integração / Playwright | UTMs preservadas após navegar rotas, `idempotencyKey`, fallback duravel em banco/fila sem PII em log |
| Anti-spam invisivel e autofill | Submissao humana com autofill + submissao bot preenchendo honeypot | Teste endpoint / Playwright | Autofill não preenche honeypot; bot com honeypot rejeitado sem disparo ao CRM; humano após reload não sofre falso positivo |

Execute as 5 invariantes deterministicas em cada funil:

1. **CTAs de contato imediatos e nativos:** 100% dos links `wa.me`, `tel:` e agenda funcionam por navegação nativa sem `preventDefault`, com contexto do servico e telemetria nao-bloqueante sob consentimento.
2. **Zero perda de rascunho e zero duplo envio:** dados sobrevivem a recarregamento acidental e erro de rede, e cliques repetidos disparam apenas 1 requisicao em voo.
3. **Resiliencia do backend de leads sem PII em logs:** falha do CRM/webhook externo não descarta o lead, usando `idempotencyKey`, timeout seguro e fallback em banco/fila criptografada.
4. **Rastreabilidade de origem intacta em SPA:** UTMs sobrevivem a hidratacao e navegação de rotas, e `gclid`/`fbclid` respeitam consentimento LGPD.
5. **Anti-spam invisivel sem falso positivo:** honeypot protegido contra autofill e timing assinado bloqueiam bots sem exigir CAPTCHA nem descartar humanos que restauraram rascunho.

## 4. Trabalhadores (Escala Base de 10 Subagentes)

Herdam integralmente o Envelope Autocontido, os Contratos de Saída e a Escala Adaptativa da Seção 3 de `SKILL.md` (definindo `objetivo_refinado` e `blocos_ativos` no Trabalhador 1).

1. **Trabalhador 1 - Mapeador de Funil e Pontos de Conversao (somente leitura):**
   - Entrada: `snap_0/`.
   - Saída: `inventario_conversao.md` listando todos os CTAs (`wa.me`, `tel:`, `mailto:`), embeds/links de agenda, formularios, endpoints de recebimento de lead, regras de CSP e scripts de analytics/UTMs.
2. **Trabalhador 2 - Questionador de Friccao e Perda de Lead (somente leitura):**
   - Entrada: `inventario_conversao.md` e `baseline_onda0.md`.
   - Saída: `perguntas_conversao.md` formulando perguntas diagnosticas fechadas, inclusive obvias e fundamentais de senso comum, cuja resposta no funil/browser/backend define objetivamente se o lead se perde ou sofre bloqueio (ex.: "Se o usuário clicar no botao de WhatsApp no iOS Safari ou o webhook retornar 500, o contato e preservado sem bloqueio ou salvo em fallback?").
3. **Trabalhador 3 - Auditor de WhatsApp, Agenda e Telemetria (somente leitura):**
   - Entrada: `inventario_conversao.md`, `perguntas_conversao.md`, `baseline_onda0.md` e codigo-fonte.
   - Saída: lista priorizada (`arquivo:linha`) respondendo as perguntas diagnosticas e apontando violacoes da Seção 1.1 (`wa.me` mal formatado ou com `preventDefault`, embed sem fallback de timeout/CSP, `timeZone` em SSR, rastreio sincrono ou sem checar consentimento).
4. **Trabalhador 4 - Auditor de Formularios, Anti-Spam, Fallback e UTMs (somente leitura):**
   - Entrada: `inventario_conversao.md`, `perguntas_conversao.md`, `baseline_onda0.md`, componentes de formulario, handlers de API e hooks de sessao.
   - Saída: lista priorizada (`arquivo:linha`) de violacoes das Seções 1.2 e 1.3 (campos em excesso, perda de dados no reload/erro, duplo submit, CAPTCHA intrusivo, honeypot vulneravel a autofill ou timing sem assinatura, perda de lead quando webhook falha, PII em log, falta de `idempotencyKey`/timeout serverless, perda de UTMs na SPA ou `gclid`/`fbclid` sem consentimento).
5. **Trabalhador 5 - Tribunal Pre-Edicao: Advogados RED e BLUE Isolados (filtro arquitetural, somente leitura):**
   - **Título Especialista:** Estrategista de Conversao / Arquiteto de Leads (RED ataca fragilidades, perda de lead, risco LGPD, Hydration Mismatch e falhas de CRM/webhook; BLUE defende pontos solidos e fluidez a preservar, em isolamento estrito entre si -> Juiz Imparcial decide o filtro).
   - Entrada: plano da onda consolidado a partir dos Trabalhadores 2, 3 e 4 + `inventario_conversao.md`.
   - Saída: `APROVADO` ou `VETADO` com prova técnica para qualquer violacao aplicavel da Seção 2, risco de quebrar consentimento LGPD, causar Hydration Mismatch, expor PII em logs ou quebrar integração com CRM/webhook.
6. **Trabalhador 6 - Aplicador de Infraestrutura de Leads, UTMs e Fallback (escrita isolada em `work_conv/`):**
   - Entrada: onda aprovada da Onda 1 (bootstrap de UTMs pre-hidratacao com consentimento para `gclid`/`fbclid`, helper `wa.me` + `sendBeacon`/fallback `keepalive`, handler backend com validação, honeypot/timing assinado, `idempotencyKey`, timeouts curtos e fallback duravel em banco/fila sem PII em logs) e limpeza final na Onda 3.
   - Saída: pipeline resiliente de captura e entrega de leads na Onda 1 e remoção de endpoints/scripts legados na Onda 3.
7. **Trabalhador 7 - Aplicador de UI de Conversao, Formularios e Agenda (escrita isolada em `work_conv/`):**
   - Entrada: onda aprovada das Ondas 2 e 3 (Seções 1.1, 1.2 e 1.3: atualização de todos os CTAs `<a href="https://wa.me/...">` nativos sem `preventDefault`, lazy load + fuso client-side + fallback por timeout de agenda/Calendly, formulario curto com persistencia em `sessionStorage`, trava de duplo envio, honeypot anti-autofill, erro com retry + WhatsApp e remoção de CAPTCHA visual).
   - Saída: interface de conversao sem atrito conectada ao pipeline da Onda 1.
8. **Trabalhador 8 - Verificador de Matriz Real (execução deterministica):**
   - Entrada: `work_conv/` (ou `snap_0/` na Onda 0; `snap_final_vK/` em eventual onda corretiva) e `baseline_onda0.md`.
   - Saída: `baseline_onda0.md` (Onda 0) ou `validacao_onda.md` (Ondas 1 a 3 e eventuais corretivas) executando todos os 5 cenarios da Matriz.
9. **Trabalhador 9 - Tribunal dos Trabalhadores: Advogados RED e BLUE Isolados -> Juiz Imparcial (auditoria pos-edicao, somente leitura):**
   - **Título Especialista:** Estrategista de Conversao / QA de Funil (BLUE defende o que esta solido no funil; RED ataca qualquer perda de lead, atrito ou violacao; Juiz Imparcial inicia em `VETADO` e decide apenas com base nas provas brutas).
   - Entrada exclusiva: diff real (`snap_{N-1}` vs `work_conv` por onda, ou `snap_0` vs `snap_final` (ou `snap_final_vK` mais recente) na passagem final), `baseline_onda0.md`, `validacao_onda.md` e registro factual de pendencias humanas. Proibido ler explicacoes dos Trabalhadores 6 e 7.
   - Saída: `APROVADO` ou `VETADO` com prova de linha/log/trace para qualquer violacao da Seção 2 no escopo da onda (ou integral na Onda 3 e passagem final).
10. **Trabalhador 10 - Consolidador de Evidências (somente leitura):**
    - Entrada: `baseline_onda0.md`, `validacao_onda.md`, veredito do Trabalhador 9 e registro de pendencias humanas.
    - Saída: decisão de ciclo (promover snapshot, rollback ou passagem final) e relatorio final no formato obrigatorio.

## 5. Fluxo em Ondas, Rollback e Passagem Final

Execute a Onda 0 em `snap_0/` e depois as Ondas 1 a 3 nesta ordem, promovendo `work_conv/` para `snap_N/` em cada onda de edição apenas após aprovacao simultanea dos Trabalhadores 8 e 9:

0. **Onda 0 - Baseline Obrigatório:** execute Trabalhador 1 (`inventario_conversao.md` com `objetivo_refinado` e `blocos_ativos`), Trabalhador 8 diretamente em `snap_0/` (`baseline_onda0.md`), Trabalhador 2 (`perguntas_conversao.md`) e **em seguida** Trabalhadores 3 e 4 sobre `snap_0/` usando `perguntas_conversao.md`, sem criar `work_conv/` nem promover snapshot.
1. **Onda 1 - Infraestrutura de UTMs, Telemetria e Resiliencia de Leads:** implemente bootstrap de UTMs com consentimento, helper `wa.me`/`sendBeacon` e backend com `idempotencyKey`, timeouts curtos, fallback duravel (sem PII em log) e verificação anti-spam assinada (Trabalhador 6).
2. **Onda 2 - CTAs, Agenda e Formularios Sem Atrito:** atualize links `wa.me` nativos contextuais, aplique lazy load + fuso client-side + fallback por timeout na agenda, conecte persistencia `sessionStorage`, honeypot anti-autofill, trava de duplo envio e remova CAPTCHAs intrusivos (Trabalhador 7).
3. **Onda 3 - Fluxos de Erro, Integração End-to-End e Limpeza Final:** valide recuperacao em erro de rede com alternativa direta de WhatsApp e injecao de UTMs em SPA (Trabalhador 7); em seguida, remova handlers antigos e scripts de tracking sincronos obsoletos (Trabalhador 6).

### Sequência por Onda, Rollback e Passagem Final

Siga a Sequência Padrão, Onda Única (`<= 3` arquivos), Pulo de Onda Vazia, Teto de 2 Rollbacks por onda e Teto de 2 Ondas Corretivas (`snap_final_vK/`) da Seção 4 de `SKILL.md`. Na Onda 3 e em eventual Onda Corretiva, valide 100% da matriz e das invariantes do dominio.

## 6. Critérios de Conclusao do Dominio

Encerre com um dos dois estados de dominio abaixo (interrupcao manual e teto global seguem `SKILL.md`):

- **APROVADO:** 100% da matriz de cenarios e das 5 invariantes aprovadas sem regressoes, zero violacoes da Seção 2 no diff acumulado e 1 passagem final limpa sobre `<snap_final | snap_final_vK>` sem edicoes pendentes (reaproveitando `validacao_onda.md` + T9/T10 quando `snap_final/` for promocao bit-a-bit da ultima onda, conforme `SKILL.md` Seção 4).
- **PRONTO_COM_PENDENCIAS_HUMANAS:** toda a implementacao de CTAs, agenda, formularios, UTMs, anti-spam e fallback aprovada em passagem final limpa, restando apenas configuração externa de credenciais/webhooks de CRM, número definitivo de WhatsApp ou conta ativa do Calendly/provedor de e-mail.

## 7. Formato Obrigatório de Entrega

```markdown
# Resultado Conversao, Agendamento e Leads: <APROVADO | PRONTO_COM_PENDENCIAS_HUMANAS>

- Snapshot final: `<snap_final | snap_final_vK>`
- Escala utilizada: <N> trabalhadores
- Ondas executadas: Onda 0, Onda 1, Onda 2, Onda 3, Passagem Final
- Rollbacks registrados: <quantidade>
- Passagem final imparcial (Trabalhadores 8, 9 e 10): <LIMPA | PENDENTE | REPROVADA>

## Comparativo Contra `baseline_onda0.md`

- Links `wa.me` nativos contextuais e validos: <antes -> depois>
- Tracking nao-bloqueante sob consentimento e agenda com fallback por timeout: <antes -> depois>
- Formularios com persistencia de rascunho e trava de duplo envio: <antes -> depois>
- Resiliencia de entrega (`idempotencyKey`/fallback sem PII em log) e UTMs em SPA: <antes -> depois>
- Anti-spam invisivel anti-autofill sem CAPTCHA visual: <antes -> depois>

## Matriz de Validacao Final

| Ponto de Conversao | `wa.me` / Agenda | Persistencia / Duplo Submit | Fallback Backend / UTMs | Anti-Spam Invisivel | Status |
|---|---|---|---|---|---|

## Verificacao de Proibicoes

- Secao 2 (`wa.me` invalido/preventDefault, tracking sincrono/sem consentimento, perda de rascunho, duplo submit, CAPTCHA intrusivo, honeypot autofill, PII em log, perda silenciosa de lead/UTMs): <0 ocorrencias>

## Pendencias Humanas

- <Nenhuma | `integracao/webhook/numero` | motivo objetivo | acao requerida>
```
