# Referencia: Pagamentos, Assinaturas e Billing

Execute este fluxo sempre que a tarefa envolver arquitetura, implementacao ou auditoria de checkout, pagamentos avulsos ou recorrentes, planos e quotas/entitlements, trials sem abuso, upgrades e downgrades com proration, webhooks financeiros assinados e idempotentes, inadimplencia (dunning), estornos/chargebacks e reconciliacao financeira (Stripe, Mercado Pago, Asaas, Pagar.me, Paddle ou gateways equivalentes). Esta referencia herda integralmente as Secoes 2, 3, 4 e 5 de `SKILL.md` (escala adaptativa, pipeline de snapshots, contrapesos anti-vicio de IA e regra de parada global), especificando abaixo apenas regras, vetos, invariantes e deltas do dominio financeiro; captura de leads e funis de contato ficam em `references/workers-conversao-e-leads.md` e endurecimento geral de seguranca, auth e headers fica em `references/workers-seguranca.md`.

## 1. Regras Tecnicas de Billing e Monetizacao

Aplique todas as regras abaixo em conjunto:

### 1.1 Checkout, Precos Server-Side e Controle de Quotas/Entitlements

- **Catalogo e calculo 100% server-side:** derive `priceId`, moeda, impostos, cupons e valor total exclusivamente do catalogo autoritativo no servidor (ou IDs imutaveis do gateway), ignorando preco, desconto, plano ou status enviados pelo cliente. Represente todo valor monetario em inteiros na menor unidade da moeda (centavos/minor units) ou tipo decimal exato (`NUMERIC`/`Decimal`), jamais em ponto flutuante (`float`/`double`).
- **Checkout sem vazamento PCI e com idempotencia:** utilize sessoes hospedadas (Checkout Session) ou tokenizacao via SDK oficial do gateway sem transitar dados de cartao (PAN/CVV) pelo servidor da aplicacao; vincule a sessao ao `customerId`/`tenantId` autenticado e envie `idempotencyKey` unica por intencao de compra para bloquear cobranca duplicada em retry ou duplo clique.
- **Entitlements autoritativos e quotas atomicas:** derive acesso a recursos de uma fonte autoritativa de `entitlements` no banco (atualizada apenas por confirmacao server-side, nunca por `success_url` nem por claims em cache sem checagem de revogacao) e consuma quotas/creditos via transacao atomica ou update condicional (`WHERE used + delta <= limit`) para eliminar condicoes de corrida (TOCTOU).

### 1.2 Webhooks Idempotentes, Assinaturas, Trials e Proration

- **Assinatura criptografica e idempotencia estrita:** valide a assinatura HMAC e o timestamp do webhook sobre o `rawBody` intacto com comparacao em tempo constante (`timingSafeEqual`) antes de parsear o JSON; persista `event.id` com restricao `UNIQUE` na mesma transacao da mudanca de estado, tratando reenvios duplicados sem efeito colateral, rejeitando regressoes por eventos fora de ordem (`event.created` ou versao monotona) e respondendo `2xx` rapido (desacoplando tarefas pesadas em fila).
- **Maquina de estados de assinatura:** modele explicitamente transicoes validas (`incomplete`, `trialing`, `active`, `past_due`, `unpaid`, `canceled`, `paused`) e conceda acesso pago exclusivamente apos confirmacao server-side de pagamento (`checkout.session.completed` pago ou `invoice.paid`).
- **Trials sem abuso:** exija verificacao de identidade/e-mail canonizado e grave elegibilidade unica de trial por conta/organizacao (e fingerprint do metodo de pagamento quando exposto pelo gateway) no servidor, impedindo que cancelamento e recadastro reiniciem o periodo gratuito.
- **Upgrades, downgrades e proration:** calcule proration no gateway ou de forma deterministica em centavos/`Decimal` no servidor com previa clara ao usuario; em upgrade com cobranca imediata, libere o novo tier apenas apos confirmacao da fatura proporcional; em downgrade, mantenha o plano pago ate o fim do ciclo vigente (`cancel_at_period_end` ou agendamento de ciclo) e trate eventual excesso de quota com politica explicita de somente-leitura sem perda silenciosa de dados.

### 1.3 Inadimplencia (Dunning), Estornos e Reconciliacao

- **Dunning progressivo e grace period:** em falha de renovacao (`invoice.payment_failed`), mova a assinatura para `past_due`, conceda periodo de carencia configuravel (`grace_period`) com retentativas automaticas e avisos acionaveis (link direto ao portal de cobranca para atualizar o metodo de pagamento) antes de degradar para plano gratuito ou suspender escrita; proiba corte abrupto imediato na primeira falha.
- **Estornos, cancelamentos e chargebacks:** processe `charge.refunded` (parcial ou total) e `charge.dispute.created`/`closed` revogando ou ajustando creditos/entitlements de forma proporcional e rastreavel, registrando cada movimento em ledger financeiro imutavel e sinalizando contas com chargeback fraudulento confirmado contra reutilizacao abusiva.
- **Reconciliacao financeira periodica:** mantenha rotina automatizada comparando assinaturas, faturas e saldos locais contra a API do gateway (recuperando webhooks perdidos ou atrasados), emitindo alerta operacional para divergencias e reconciliando o estado sem sobrescrever historico contabil.

## 2. Proibicoes (Gate de Veto)

Nas Ondas 1 e 2, aplique este gate ao escopo da onda corrente; na Onda 3 e na Passagem Final, aplique de forma integral para bloquear:

- Preco, moeda, desconto, cupom, plano ou status de pagamento confiados a partir do cliente (body, query, header customizado ou storage).
- Webhook financeiro sem verificacao criptografica de assinatura sobre `rawBody` em tempo constante, sem controle `UNIQUE` de idempotencia por `event.id` ou vulneravel a regressao por eventos fora de ordem.
- Liberacao de plano pago, creditos ou entitlements apenas pelo redirecionamento de `success_url`/callback de frontend antes da confirmacao server-side do pagamento.
- Calculo, armazenamento ou serializacao de valores monetarios, proration ou impostos usando ponto flutuante (`float`/`double`).
- Bloqueio abrupto de acesso pago na primeira falha de renovacao sem `grace_period`, politica de retentativas (dunning) e aviso com acao de regularizacao.
- Consumo de quota/credito sem transacao atomica (TOCTOU/saldo negativo), reinicio indevido de trial por cancelamento/recadastro ou log/persistencia de dados sensiveis de cartao (PAN/CVV) e segredos de webhook.

## 3. Matriz Obrigatoria de Validacao e Invariantes

Valide todos os fluxos financeiros nos cenarios abaixo:

| Cenario | Condicao / Perfil | Ferramenta | Alvo de Medicao |
|---|---|---|---|
| Checkout e precos server-side | Payload com preco/cupom adulterado no cliente + duplo clique no checkout | Testes de integracao / sandbox gateway | Valor sempre derivado do servidor em centavos/`Decimal`, `idempotencyKey` evita cobranca dupla, zero liberacao via `success_url` |
| Webhooks assinados e idempotentes | Assinatura invalida, replay `2x` do mesmo `event.id` e eventos fora de ordem | Testes webhook / CLI do gateway | `400`/`401` em assinatura invalida, zero credito/transicao duplicada no replay, estado mais recente preservado |
| Quotas, trials e proration | `N` chamadas concorrentes no limite de quota, tentativa de 2o trial, upgrade/downgrade | Testes concorrencia / integracao | Zero uso acima do limite, 2o trial bloqueado no servidor, proration exata em centavos/`Decimal` e downgrade preservando ciclo pago |
| Dunning, estornos e chargebacks | `invoice.payment_failed`, estorno total/parcial e abertura de disputa | Testes de integracao / estado | Acesso preservado durante `grace_period` com aviso de regularizacao; estorno/disputa ajustam entitlements e gravam ledger imutavel |
| Reconciliacao e precisao monetaria | Simular webhook perdido + rodar rotina de reconciliacao + varredura de tipos | Job reconciliacao + analise estatica | Divergencia detectada e corrigida contra o gateway sem perda contabil; zero dinheiro em `float` |

Execute as 5 invariantes mensuraveis abaixo:

1. **Autoridade server-side e aritmetica exata:** `100%` dos precos, descontos, impostos e prorations derivam do catalogo do servidor em centavos inteiros ou `Decimal` exato (`0` valores confiados do cliente e `0` usos de `float`).
2. **Zero liberacao prematura:** `0` contas recebem plano pago ou creditos via `success_url`/frontend; `100%` das ativacoes exigem evento assinado e confirmado no servidor.
3. **Idempotencia e monotonicidade de webhooks:** `2x`+ entregas do mesmo `event.id` ou entregas fora de ordem geram `0` duplicacoes de credito/assinatura e `0` regressoes de estado.
4. **Atomicidade de quotas e unicidade de trial:** `N` requisicoes simultaneas sobre saldo `Q` consomem no maximo `Q` (`0` saldos negativos) e `0` contas reutilizam trial apos expiracao ou cancelamento.
5. **Dunning seguro e reconciliacao convergente:** `100%` das falhas de renovacao respeitam `grace_period` com aviso antes da degradacao, `100%` dos estornos/disputas geram registro em ledger e o job de reconciliacao fecha com `0` divergencias nao tratadas.

## 4. Trabalhadores (Escala Base de 10 Subagentes)

Herdam integralmente os papeis, isolamento, escala adaptativa e contrapesos da Secao 2 de `SKILL.md`. Abaixo estao apenas os deltas do dominio (escrita isolada em `work_billing/`; em `Onda Unica` monolitica ou quando T6 e T7 precisarem editar `package.json`/manifestos compartilhados na mesma onda, T6 detem a posse e T7 atua sequencialmente apos T6):

1. **T1 - Mapeador de Billing e Fluxos Financeiros (somente leitura):** mapeia `snap_0/` e produz `inventario_billing.md` (catalogos/planos, rotas de checkout, webhooks, tabelas de assinaturas/entitlements/quotas/trials, ledger, rotinas de dunning/reconciliacao e SDKs de gateway), definindo `objetivo_refinado` e `blocos_ativos`.
2. **T2 - Questionador de Risco Financeiro (somente leitura):** le `inventario_billing.md` e `baseline_onda0.md` e produz `perguntas_billing.md` com perguntas binarias fechadas, inclusive obvias de senso comum (ex.: "Se o cliente alterar o preco no payload ou acessar `success_url` direto, o plano pago ativa?", "Se o mesmo webhook `invoice.paid` chegar 2 vezes ou fora de ordem, o saldo duplica ou o plano regride?", "Na primeira falha do cartao, o usuario perde acesso imediato sem aviso nem grace period?").
3. **T3 - Auditor de Checkout, Precos, Quotas e Trials (somente leitura):** audita `snap_{N-1}/` contra `perguntas_billing.md` e Secoes 1.1 e 1.2, registrando (`arquivo:linha`) preco/cupom no cliente, uso de `float`, liberacao por `success_url`, falta de `idempotencyKey`, corrida TOCTOU em quotas e abuso de trial.
4. **T4 - Auditor de Webhooks, Proration, Dunning, Estornos e Reconciliacao (somente leitura):** audita `snap_{N-1}/` contra `perguntas_billing.md` e Secoes 1.2 e 1.3, registrando (`arquivo:linha`) webhook sem HMAC em `rawBody`, falta de idempotencia/ordenacao, transicao invalida de assinatura, proration incorreta, ausencia de `grace_period`/dunning, estorno/disputa sem ledger e falta de reconciliacao.
5. **T5 - Advogado do Diabo Pre-Edicao (somente leitura):** confronta o plano consolidado de T2, T3 e T4 contra a Secao 2 e riscos de migracao em producao (quebra de assinantes ativos, incompatibilidade de schema de eventos/ledger), emitindo `APROVADO` ou `VETADO`.
6. **T6 - Aplicador de Fundacao Monetaria, Webhooks e Reconciliacao (escrita isolada em `work_billing/`):** implementa catalogo server-side em centavos/`Decimal`, tabela `UNIQUE` de idempotencia, verificacao HMAC em `rawBody`, maquina de estados de assinatura, ledger imutavel e roteador modular de eventos (Onda 1) e handlers isolados por arquivo (`webhooks/handlers/refund.*`, `dispute.*`), job de reconciliacao e limpeza de codigo legado (Onda 3). Dono unico das migrations de schema financeiro.
7. **T7 - Aplicador de Checkout, Quotas, Trials, Proration e Dunning (escrita isolada em `work_billing/`):** implementa checkout com `idempotencyKey`, entitlements autoritativos sem dependencia de `success_url`, debito atomico de quotas, trava anti-abuso de trial, handlers modulares (`webhooks/handlers/checkout.*`, `invoice.*`), upgrade/downgrade com proration e fluxo/UI de `past_due` com `grace_period` e portal de cobranca (Onda 2), alem dos testes negativos e de concorrencia ponta a ponta (Onda 3), em arquivos disjuntos de T6.
8. **T8 - Verificador de Matriz Real de Billing (deterministico):** gera `baseline_onda0.md` em `snap_0/` e `validacao_onda.md` em `work_billing/` e `<snap_final | snap_final_vK>`, executando os 5 cenarios da Matriz e as 5 invariantes via gerador local de assinatura HMAC + mock deterministico do gateway quando nao houver chave/rede de sandbox. Criterio binario: `5/5` invariantes e `0` falhas.
9. **T9 - Advogado do Diabo Pos-Edicao (auditoria imparcial, somente leitura):** recebe exclusivamente o diff fatiado, `baseline_onda0.md`, `validacao_onda.md` e pendencias humanas (sem ler explicacoes de T6/T7), iniciando em `VETADO` e validando a Secao 2 e a Secao 4 de `SKILL.md` com 3 ataques concretos (borda, erro e contrato).
10. **T10 - Consolidador de Evidencias (somente leitura):** decide promocao de snapshot, rollback ou onda corretiva e redige o relatorio final no formato da Secao 6.

## 5. Fluxo em Ondas (Deltas do Dominio)

Herda integralmente a sequencia padrao, promocao de snapshots, rollback, onda unica, pulo de onda vazia, passagem final imparcial e estados de encerramento das Secoes 3 e 5 de `SKILL.md`. Deltas executados sobre `work_billing/`:

0. **Onda 0 - Baseline e Diagnostico:** execute T1 (`inventario_billing.md` com `objetivo_refinado`), T8 em `snap_0/` (`baseline_onda0.md`), T2 (`perguntas_billing.md`) e T3/T4 em paralelo sobre `snap_0/`, sem criar `work_billing/`.
1. **Onda 1 - Fundacao Monetaria, Webhooks e Ledger:** T6 implementa catalogo/aritmetica em centavos ou `Decimal`, tabela de idempotencia `UNIQUE`, verificacao HMAC em `rawBody`, maquina de estados de assinatura e ledger financeiro preservando compatibilidade com assinantes ativos.
2. **Onda 2 - Checkout, Entitlements, Quotas, Trials, Proration e Dunning:** T7 implementa checkout server-side com `idempotencyKey`, remove liberacao por `success_url`, aplica debito atomico de quotas, bloqueio de reuso de trial, fluxo de upgrade/downgrade com proration e logica/avisos de `grace_period` + portal de cobranca.
3. **Onda 3 - Estornos, Chargebacks, Reconciliacao e Fechamento:** T6 conclui handlers de estorno/disputa, job periodico de reconciliacao contra o gateway e remocao de calculos em `float`/rotas legadas; T7 conclui testes negativos e de concorrencia cobrindo 100% da Matriz da Secao 3.

### Delta de Pendencias Humanas

`PRONTO_COM_PENDENCIAS_HUMANAS` aplica-se exclusivamente quando todo o codigo e testes passam em passagem final limpa, restando configuracao externa no painel do gateway (chaves live, signing secret do webhook, cadastro de `priceId` de producao, regras fiscais ou ativacao de Smart Retries).

## 6. Formato Obrigatorio de Entrega

```markdown
# Resultado Pagamentos, Assinaturas e Billing: <APROVADO | PRONTO_COM_PENDENCIAS_HUMANAS | PARADA_SOLICITADA | TETO_ATINGIDO>

- Snapshot final: `<snap_final | snap_final_vK>`
- Objetivo refinado: `<objetivo_refinado>`
- Escala utilizada: <N> trabalhadores
- Ondas executadas: <Onda 0, Onda 1..3 | Onda Unica>, Passagem Final
- Rollbacks registrados: <quantidade>
- Passagem final imparcial (T8, T9 e T10): <LIMPA | PENDENTE | REPROVADA>

## Comparativo Contra `baseline_onda0.md`

- Checkout server-side, centavos/`Decimal` e `idempotencyKey`: <antes -> depois>
- Webhooks HMAC `rawBody`, idempotencia `UNIQUE` e ordenacao: <antes -> depois>
- Quotas atomicas, entitlements server-side, trials sem abuso e proration: <antes -> depois>
- Dunning com `grace_period`, estornos/chargebacks em ledger e reconciliacao: <antes -> depois>

## Matriz de Validacao Final

| Fluxo / Modulo | Checkout / Moeda | Webhook / Idempotencia | Quotas / Trials / Proration | Dunning / Estorno / Reconciliacao | Status |
|---|---|---|---|---|---|

## Verificacao de Proibicoes

- Secao 2 (preco no cliente, webhook sem HMAC/idempotencia, liberacao por `success_url`, dinheiro em `float`, corte abrupto sem `grace_period`, TOCTOU em quota/trial ou vazamento PCI): <0 ocorrencias>

## Pendencias Humanas

- <Nenhuma | `gateway/recurso` | motivo objetivo | acao requerida>
```
