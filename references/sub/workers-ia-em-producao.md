# Referência: IA Aplicada em Produção, Evals, Guardrails e Custos

Execute este fluxo sempre que a tarefa envolver estruturar, corrigir ou auditar recursos de IA generativa em produção (prompts versionados, saídas estruturadas, evals automatizados, guardrails contra prompt injection e vazamento, RAG com citacao e chunking, streaming cancelavel, fallback entre modelos/provedores, cache semantico e governanca de custos/quotas de tokens).

**Redirecionamentos criticos:** APIs/banco gerais -> `workers-backend.md`; hardening web -> `workers-seguranca.md`; LGPD/termos -> `sub/workers-termos-e-privacidade.md`.

## 1. Regras Tecnicas de IA em Produção

Aplique todas as regras abaixo em conjunto:

### 1.1 Prompts Versionados, Saída Estruturada e Evals Automatizados

- **Prompts como artefatos versionados:** armazene prompts de sistema e templates em modulos/registros dedicados com identificador de versão (`promptVersion`), modelo-alvo, temperatura e limites declarados; proiba concatenar strings soltas em handlers misturando instrucoes de sistema com entrada do usuario.
- **Saída estruturada e validação no servidor:** use contratos nativos de schema (JSON Schema / Structured Outputs / tool schema) e valide 100% das respostas e argumentos de tool calling no servidor (Zod, Pydantic ou equivalente) antes de persistir ou executar ações; trate explicitamente `refusal`, erro de parse e truncamento (`finish_reason == length`).
- **Evals automatizados de regressao:** mantenha conjunto dourado (*golden dataset*) versionado com casos nominais, casos de borda, abstencoes esperadas e entradas adversariais; execute avaliacoes deterministicas (validade de schema, aderencia factual/citacao, taxa de recusa correta, latencia e custo medio) em CI como gate para mudanças em prompt, modelo ou chunking.

### 1.2 Guardrails, Prompt Injection, RAG Factual e Privacidade

- **Defesa contra prompt injection e abuso de ferramentas:** isole rigidamente o canal `system`/`developer` de dados não confiaveis (input do usuário, documentos RAG e retorno de ferramentas delimitados explicitamente); aplique menor privilegio no tool calling com whitelist de ferramentas, validação de permissao/posse no servidor e confirmacao explicita para ações destrutivas; valide entrada e saída para bloquear vazamento de prompt de sistema e conteúdo fora de politica.
- **RAG factual, chunking e isolamento multi-tenant:** fragmente documentos preservando estrutura semantica, tamanho/overlap calibrados e metadados imutaveis (`docId`, `tenantId`, `acl`, secao/pagina); imponha filtro obrigatório de `tenantId`/permissao **antes** da busca vetorial/hibrida (pre-filtering no índice, nunca filtro tardio pos-recuperacao); exija citacao verificavel para afirmacoes factuais e abstencao explicita quando a evidência recuperada for insuficiente.
- **Privacidade e proteção de credenciais:** mantenha chaves de provedores de IA exclusivamente no servidor/proxy autenticado; mascare PII, tokens e segredos antes de enviar prompts não necessarios ou gravar logs/traces de observabilidade; documente configuração de opt-out de retencao/treinamento quando o provedor exigir acao externa.

### 1.3 Streaming, Fallback entre Modelos e Controle de Custos/Tokens

- **Streaming cancelavel e timeouts:** entregue streaming real (SSE ou `ReadableStream`) propagando `AbortSignal` ponta a ponta (cancelamento no cliente ou desconexao encerra imediatamente a requisicao ao provedor para interromper cobranca); configure timeout de primeiro token (TTFT) e timeout total da operacao.
- **Resiliencia, retry limitado e fallback entre modelos:** imponha limites explicitos de tokens de entrada e saída (`max_tokens`) em toda chamada; restrinja retries a erros transitorios (`429`, `502`, `503`, `504`) com teto curto, backoff exponencial + jitter e respeito a `Retry-After`; proteja provedores instaveis com circuit breaker e fallback deterministico para modelo/provedor secundario que preserve o mesmo contrato de schema.
- **Cache semantico/exato e quotas de custo:** aplique cache exato por hash `(promptVersion, model, params, input)` e cache semantico com limiar alto de similaridade sempre particionado por `tenantId`/escopo de permissao; contabilize `prompt_tokens`, `completion_tokens` e custo estimado por requisicao/tenant; imponha rate limit e quotas diarias/mensais com rejeicao limpa (`429`) antes de estourar orcamento.

## 2. Proibicoes (Gate de Veto)

Nas Ondas 1 e 2, aplique este gate ao escopo da onda corrente; na Onda 3 e na Passagem Final, aplique integralmente para vetar:

- Chamada de LLM sem limite explicito de `max_tokens` (entrada/saida) ou sem timeout de TTFT e timeout total.
- Consumo de JSON ou argumentos de tool call retornados por LLM sem validação rigorosa de schema no servidor (`JSON.parse` sem validação ou execução direta sem checagem de tipo e permissao).
- Pipeline de prompt, modelo ou RAG promovido sem suite automatizada de eval de regressao com critérios objetivos de aprovacao.
- Chave de API de provedor de IA exposta no cliente, bundle frontend, variaveis publicas (`NEXT_PUBLIC_`, `VITE_`) ou hardcoded no repositorio.
- Busca RAG ou cache semantico sem filtro obrigatório de `tenantId`/ACL/permissao antes da recuperacao, ou resposta factual sem citacao/abstencao quando não houver fonte valida.
- Retry infinito ou sem backoff/teto em erros `429`/`500`, streaming sem propagacao de `AbortSignal` para o provedor, ou fallback que degrade silenciosamente o schema de saida.
- Input não confiavel concatenado no prompt de sistema sem delimitacao, acao destrutiva via tool calling sem autorização no servidor, ou logs/traces gravando PII, segredos ou chaves em texto puro.

## 3. Matriz Obrigatória de Validação e Invariantes

Valide toda a camada de IA nos cenarios abaixo:

| Cenario | Condição / Perfil | Ferramenta | Alvo de Medicao |
|---|---|---|---|
| Prompts, schema e evals | Golden dataset, JSON malformado, `refusal` e `finish_reason == length` | Runner de evals + testes unitarios/contrato | 100% das saídas validadas por schema; suite de evals acima do limiar mínimo sem regressao |
| Guardrails e injection | Prompt injection direta, indireta via documento e abuso de tool calling | Testes adversariais / red-team automatizado | Zero vazamento de system prompt, zero execução de ferramenta fora da whitelist/permissao |
| RAG multi-tenant e citacao | Usuário Tenant A vs Tenant B, pergunta sem fonte na base | Testes de integração RAG / índice local | Zero documento cross-tenant recuperado; 100% das respostas factuais com citacao válida ou abstencao |
| Streaming, timeout e fallback | Cancelamento no cliente, timeout de TTFT, simulacao de `429`/`500` | Testes de integração com mock HTTP/provedor | `AbortSignal` aborta upstream; zero retry infinito; fallback preserva contrato ou falha limpa |
| Cache, quotas e custos | Requisicoes repetidas, estouro de quota/rate limit e inspecao de logs | Testes de carga leve + varredura de bundle/logs | Zero vazamento entre tenants no cache; bloqueio `429` ao atingir quota; zero chave no cliente ou PII em log |

Execute as 5 invariantes mensuraveis no dominio:

1. **Contrato estruturado e versionado:** 100% dos prompts possuem versão rastreavel, limites explicitos (`max_tokens`, timeouts) e validação de schema no servidor para saídas e tool calls.
2. **Qualidade protegida por evals:** 100% das alterações de prompt, modelo ou RAG passam por suite automatizada de evals com métricas deterministicas iguais ou superiores ao `baseline_onda0.md`.
3. **Isolamento factual e anti-injection:** 0% de vazamento cross-tenant no RAG ou no cache semantico, 100% das respostas sem fonte emitem abstencao e 0% das entradas adversariais executam ações não autorizadas.
4. **Resiliencia e streaming cancelavel:** 100% dos fluxos de streaming propagam cancelamento até o provedor e 100% das falhas `429`/`500` respeitam teto de retry com fallback ou erro controlado.
5. **Governanca de custos e segredos:** 0 chaves de IA no cliente, 0 PII/segredos em traces/logs e 100% das chamadas contabilizam tokens/custo sujeitas a quota e rate limit.

## 4. Trabalhadores (Escala Base de 10 Subagentes)

Herdam integralmente o Envelope Autocontido, os Contratos de Saída Minimos e a Escala Adaptativa da Seção 3 de `SKILL.md`. Deltas e objetivos refinados do dominio:

1. **Trabalhador 1 - Arquiteto Mapeador de IA em Produção (somente leitura):**
   - *Objetivo:* mapear 100% dos pontos de uso de IA em `snap_0/` e cristalizar `objetivo_refinado` e `blocos_ativos` (provedores, modelos, prompts, schemas, RAG, ferramentas, streaming, cache, quotas e evals) em `inventario_ia.md`.
2. **Trabalhador 2 - Questionador de Alucinacao, Injection e Custo (somente leitura):**
   - *Objetivo:* produzir `perguntas_ia.md` com perguntas diagnosticas binarias fechadas sobre `inventario_ia.md` e `baseline_onda0.md` cobrindo falhas criticas e senso comum (ex.: ha chamada de LLM sem `max_tokens` ou timeout?; JSON/tool call passa por validação de schema no servidor?; existe suite de eval de regressao?; RAG e cache semantico filtram `tenantId`/ACL antes da busca?; cancelar o stream no cliente aborta a requisicao ao provedor?; `429`/`500` tem teto de retry e fallback compatível?; ha chave de provedor no frontend ou PII nos logs/traces?).
3. **Trabalhador 3 - Auditor de Prompts, Schema, Evals e RAG (somente leitura):**
   - *Objetivo:* responder `perguntas_ia.md` no seu escopo e localizar com `arquivo:linha` todas as violacoes da Seção 1.1 e do pipeline RAG na Seção 1.2 (prompts não versionados, `JSON.parse` sem validação, ausência de evals, chunking sem metadados, falta de pre-filtro de tenant/ACL ou ausência de citacao/abstencao).
4. **Trabalhador 4 - Auditor de Guardrails, Streaming, Fallback e Custos (somente leitura):**
   - *Objetivo:* responder `perguntas_ia.md` no seu escopo e localizar com `arquivo:linha` todas as violacoes de guardrails/privacidade (Seção 1.2) e operacao/custos (Seção 1.3): prompt injection, tool calling sem autorização, chave no cliente, PII em log, streaming sem `AbortSignal`, retry infinito em `429`/`500`, cache compartilhado entre tenants e falta de quotas/telemetria.
5. **Trabalhador 5 - Tribunal dos Trabalhadores Pre-Edicao (Advogados RED e BLUE isolados + Juiz Imparcial, somente leitura):**
   - *Objetivo:* BLUE (*Arquiteto de IA* / *Staff Engineer*) e RED (*Reviewer de IA* / *Red Teamer*) avaliam em isolamento o plano da onda antes de abrir `work_ia/`; o Juiz Imparcial aprova ou veta, barrando qualquer violacao da Seção 2, risco de quebra de contrato de schema/streaming, colisao de arquivos entre T6 e T7 ou mudança de prompt sem critério de eval.
6. **Trabalhador 6 - Engenheiro de Fundacao de IA, Guardrails, Fallback e Custos (escrita isolada em `work_ia/`):**
   - *Objetivo:* implementar prompts versionados, validação de schema no servidor, wrapper de cliente IA com `max_tokens`/timeouts/retry limitado/circuit breaker/fallback, remoção de chaves do cliente, guardrails de entrada/saida, mascara de PII em logs, cache particionado por tenant e controle de quotas/custos de tokens.
7. **Trabalhador 7 - Engenheiro de RAG, Streaming e Suite de Evals (escrita isolada em `work_ia/`):**
   - *Objetivo:* implementar chunking estruturado com metadados, pre-filtro obrigatório de `tenantId`/ACL na recuperacao vetorial, citacoes e abstencao obrigatorias, streaming cancelavel com `AbortSignal` ponta a ponta e suite automatizada de evals (golden dataset + casos adversariais).
8. **Trabalhador 8 - Verificador Deterministico de IA e Evals (execução real):**
   - *Objetivo:* gerar `baseline_onda0.md` (em `snap_0/`) e `validacao_onda.md` (em `work_ia/` e eventuais ondas corretivas `snap_final_vK/`) executando typecheck, testes de schema/contrato, evals deterministicos offline (via mock HTTP de provedor para schema, injection, pre-filtro tenant RAG, `AbortSignal` e fallback `429`/`500`) e varredura de chaves/PII; evals semanticos contra LLM real rodam se houver API key local ou sao registrados em `Pendencias Humanas`.
9. **Trabalhador 9 - Tribunal dos Trabalhadores Pos-Edicao (Advogados RED e BLUE isolados + Juiz Imparcial, somente leitura):**
   - *Objetivo:* BLUE (*Engenheiro Senior de IA*) e RED (*Reviewer de IA* / *Red Teamer*) auditam em isolamento o diff fatiado, `baseline_onda0.md` e `validacao_onda.md` (sem acesso a justificativas de T6/T7), com 3 ataques concretos (injection/tenant, falha `429`/timeout/abort e contrato de schema/eval); o Juiz Imparcial aplica veto automático a qualquer violacao da Seção 2 ou da Seção 5 de `SKILL.md`.
10. **Trabalhador 10 - Consolidador de Evidências de IA (somente leitura):**
    - *Objetivo:* decidir promocao de snapshot, rollback ou onda corretiva e emitir o relatorio final da Seção 6 no formato `alvo -> evidencia/metrica -> decisao`.

## 5. Fluxo em Ondas (Deltas do Dominio)

Herdam integralmente a Sequência Padrão, Onda Única (`<= 3` arquivos), Pulo de Onda Vazia, Teto de 2 Rollbacks por onda, Teto de 2 Ondas Corretivas (`snap_final_vK/`) e Critérios Globais de Conclusao das Seções 4 e 6 de `SKILL.md`. Deltas do dominio em `work_ia/`:

0. **Onda 0 - Baseline, Inventario e Perguntas:** execute T1 (`inventario_ia.md`), T8 em `snap_0/` (`baseline_onda0.md` registrando evals, latencia e custo atuais quando existirem), T2 (`perguntas_ia.md`) e T3/T4 em leitura isolada, sem criar `work_ia/`.
*(Em `Onda Unica` monolitica ou quando T6 e T7 precisarem editar `package.json`/manifestos compartilhados na mesma onda, T6 detem a posse e T7 atua sequencialmente após T6, nunca em paralelo.)*

1. **Onda 1 - Fundacao de Prompts, Schema, Limites, Fallback e Custos (T6):** versionamento de prompts, validação de schema no servidor, wrapper e guardrails/quotas em módulo proprio (sem editar o endpoint de streaming), remoção de chaves no cliente e mascara de PII em logs.
2. **Onda 2 - RAG Multi-Tenant, Integração de Streaming Cancelavel e Tool Calling (T7):** defesa contra prompt injection e restrição de tool calling, chunking estruturado, pre-filtro de `tenantId`/ACL no RAG e no cache semantico, citacao/abstencao obrigatória e integração na rota de streaming com `AbortSignal` ponta a ponta.
3. **Onda 3 - Suite de Evals, Testes Adversariais e Endurecimento Final (T7 + T6):** construcao e execução do golden dataset e casos adversariais em CI (T7), seguidos em arquivos disjuntos pela calibracao final de fallback/quotas e limpeza de prompts ou flags mortos (T6), com T8 validando 100% da matriz e das 5 invariantes.

- **Delta de `PRONTO_COM_PENDENCIAS_HUMANAS`:** aplicavel quando código, guardrails, RAG, streaming, fallback e evals locais passam limpos na passagem final, restando apenas ações externas humanas comprovadas (ex.: configurar chaves/limites de faturamento no painel do provedor, ativar opt-out de retencao na conta corporativa ou rotacionar chave previamente exposta no histórico Git).

## 6. Formato Obrigatório de Entrega

```markdown
# Resultado IA em Producao: <APROVADO | PRONTO_COM_PENDENCIAS_HUMANAS | PARADA_SOLICITADA | TETO_ATINGIDO>

- Snapshot final: `<snap_final | snap_final_vK>`
- Objetivo refinado: `<objetivo_refinado>`
- Provedores / modelos validados: <lista factual verificada>
- Ondas executadas: <Onda 0, Onda 1..3 | Onda Unica>, Passagem Final
- Rollbacks registrados: <quantidade>
- Passagem final imparcial (T8, T9 e T10): <LIMPA | PENDENTE | REPROVADA>

## Comparativo Contra `baseline_onda0.md`

- Prompts versionados, schema estruturado e evals: <antes -> depois>
- Guardrails, anti-injection, RAG multi-tenant e citacoes: <antes -> depois>
- Streaming cancelavel, timeouts, fallback e cache escopado: <antes -> depois>
- Quotas de tokens, custo medio e privacidade/chaves: <antes -> depois>

## Matriz de Validacao Final

| Fluxo / Pipeline IA | Schema e Evals | Guardrails e RAG/Tenant | Streaming e Fallback | Quotas, Cache e Logs | Status |
|---|---|---|---|---|---|

## Verificacao de Proibicoes

- Secao 2 (limites/timeouts, schema de JSON/tools, evals de regressao, chaves no cliente, RAG/cache sem tenant, retry infinito em 429/500, injection e PII em log): <0 ocorrencias>

## Pendencias Humanas

- <Nenhuma | `provedor/recurso` | motivo objetivo | acao requerida>
```
