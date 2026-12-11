# Referencia: Performance, Banco de Dados, Filas e Custos

Execute este fluxo sempre que a tarefa envolver diagnostico e otimizacao de queries lentas, eliminacao de N+1, modelagem e criacao segura de indices, connection pooling, paginacao por cursor, cache e CDN, filas assincronas, DLQ, webhooks idempotentes e corte mensuravel de custos de banco e cloud (leituras, gravacoes, compute e egress). Esta referencia herda integralmente as Secoes 2, 3, 4 e 5 de `SKILL.md` (Objetivo Refinado, contratos de papel, escala adaptativa, pipeline de snapshots, atalhos, rollbacks, contrapesos anti-vicio de IA e criterios globais de conclusao). Escopo exclusivo: desempenho de dados, assincronia e eficiencia de custos; contratos de API, AuthN/AuthZ e Security Rules/RLS ficam em `references/workers-backend.md`; pipelines CI/CD, feature flags, tracing distribuido, backups e rollback de deploy ficam em `references/workers-devops-e-observabilidade.md`.

## 1. Regras Tecnicas de Performance, Dados e Filas

Aplique todas as regras abaixo de acordo com os `blocos_ativos` mapeados na Onda 0:

### 1.1 Queries, Indices, N+1 e Paginacao

- **Eliminacao de N+1 e projecao minima:** substitua consultas dentro de loops por `JOIN`, `IN` em lotes controlados, DataLoader/batching ou agregacoes no banco. Proiba `SELECT *` ou leitura de documentos inteiros sem limite; selecione apenas as colunas/campos necessarios e imponha `LIMIT` maximo explicito em toda listagem.
- **Indices compostos e migracao sem bloqueio:** valide toda query critica com `EXPLAIN (ANALYZE, BUFFERS)` (SQL) ou plano de indice equivalente (`firestore.indexes.json`, MongoDB `explain`), alinhando ordem de colunas a seletividade (`igualdade -> intervalo -> ordenacao`) e usando indices parciais/covering (`INCLUDE`) quando reduzirem heap fetches. Em producao SQL, crie e remova indices com `CONCURRENTLY` (PostgreSQL) ou DDL online (`ALGORITHM=INPLACE, LOCK=NONE` no MySQL) fora de transacoes bloqueantes.
- **Paginacao por cursor (keyset) e pooling:** substitua `OFFSET` profundo em tabelas/colecoes grandes por paginacao por cursor estavel (`(created_at, id)` ou `startAfter`), evitando varredura linear descartada. Configure connection pooling adequado a topologia (PgBouncer em transaction mode, RDS Proxy ou pool limitado por instancia em serverless) com timeouts explicitos (`connect_timeout`, `statement_timeout`, `idle_in_transaction_session_timeout`).

### 1.2 Cache, CDN, Compressao e Otimizacao de Custos

- **Cache em camadas com TTL e invalidacao deterministica:** aplique cache (Redis/Valkey, memoria local limitada ou HTTP cache) apenas com chave versionada/escopada por tenant, `TTL` explicito com jitter para evitar thundering herd, protecao contra cache stampede (singleflight/lock curto) e estrategia clara de invalidacao na escrita (event-driven ou tag/prefixo). Nunca armazene dados privados de usuario em cache compartilhado sem `Vary` adequado ou `Cache-Control: private, no-store`.
- **CDN, cabecalhos HTTP e compressao:** sirva assets estaticos com hash imutavel (`Cache-Control: public, max-age=31536000, immutable`), respostas publicas cacheaveis com `s-maxage` + `stale-while-revalidate` + `ETag`, e ative compressao `Brotli` (preferencial) ou `Gzip` em respostas JSON/texto acima de `1 KB`.
- **Corte de custos de banco, storage e egress:** reduza leituras redundantes (batching, agregacoes pre-computadas/materialized views, deduplicacao de listeners realtime e desligamento de polling agressivo), elimine payloads inflados (campos base64 em banco, logs/blobs fora de object storage), aplique politicas de ciclo de vida/retencao (TTL de documentos/particoes frias) e minimize trafego cross-region/egress mantendo compute e banco na mesma regiao e servindo midia via CDN.

### 1.3 Filas, Workers, Retries, DLQ e Webhooks Idempotentes

- **Desacoplamento assincrono e controle de concorrencia:** mova operacoes lentas ou sujeitas a falha externa (envio de e-mail, geracao de PDF/relatorio, processamento de midia, sincronizacao com terceiros) para filas assincronas (SQS, Cloud Tasks, Pub/Sub, BullMQ/Redis, RabbitMQ) com `prefetch`/concorrencia limitada, `visibility timeout` superior ao tempo maximo de execucao e heartbeat quando necessario.
- **Retries com backoff exponencial, jitter e DLQ:** diferencie erros transitorios (rede, `429`, `5xx`, deadlock) de erros permanentes (`4xx` de validacao/dominio). Reprocesse apenas transitorios com backoff exponencial + jitter e limite finito de tentativas (`maxReceiveCount`/`attempts`); esgotadas as tentativas ou diante de erro permanente, roteie obrigatoriamente para Dead-Letter Queue (DLQ) com metadados do erro, alerta e procedimento de reprocessamento seguro (redrive).
- **Webhooks e consumidores estritamente idempotentes:** exija chave de idempotencia unica (`event_id`, `idempotency_key` ou hash deterministico) persistida com restricao `UNIQUE`/transacao atomica antes ou junto ao efeito colateral, respondendo rapido (`2xx`) apos enfileirar o trabalho pesado. Garanta que replays fora de ordem ou duplicados produzam o mesmo estado final sem duplicar cobrancas, registros ou disparos.

## 2. Proibicoes (Gate de Veto)

Nas Ondas 1 e 2, aplique este gate estritamente ao escopo da onda corrente; na Onda 3 e na Passagem Final, aplique de forma integral para bloquear:

- Qualquer query N+1 executada dentro de loop (`for`/`map`/`forEach`) em rota, resolver, job ou listener critico.
- `SELECT *`, `.get()` de colecao inteira ou consulta de listagem sem `LIMIT` explicito ou usando `OFFSET` profundo sem paginacao por cursor em conjuntos crescentes.
- Criacao ou remocao de indice bloqueante em migracao de producao sem `CONCURRENTLY` (PostgreSQL) ou DDL online equivalente, ou ausencia de indice composto para queries de filtro/ordenacao em hot paths.
- Job assincrono, consumidor de fila ou webhook sem chave de idempotencia verificada, sem limite finito de retries (loop infinito), sem backoff/jitter ou sem DLQ configurada e testada.
- Cache sem `TTL`, sem estrategia de invalidacao na escrita, sem protecao de isolamento de tenant/usuario (`Cache-Control: public` em dado privado) ou vulneravel a stampede sem guarda.
- Runtimes serverless/workers abrindo conexoes SQL sem connection pooling nem `statement_timeout`, ou payloads/midias gerando egress desnecessario sem compressao/CDN.

## 3. Matriz Obrigatoria de Validacao e Invariantes

Valide performance, banco, filas e custos nos cenarios abaixo:

| Cenario | Condicao / Carga | Ferramenta | Alvo de Medicao |
|---|---|---|---|
| Latencia e plano de execucao | Hot paths com seed minimo representativo (nunca tabela vazia) e paginacao por cursor | `EXPLAIN (ANALYZE, BUFFERS)`, benchmark HTTP (`k6`/`autocannon`) ou suite em emulador | `p95` dentro da meta sem regressao vs `baseline_onda0.md`; zero Seq Scan inesperado e zero N+1 |
| Pooling e concorrencia | Rajada concorrente em API/serverless sob limite de conexoes | Teste de carga local + metricas de pool/DB | Zero erro de esgotamento de conexoes (`too many clients`) e `statement_timeout` ativo |
| Cache, CDN e compressao | Leituras repetidas, escrita seguida de leitura e dado privado vs publico | Testes de integracao HTTP + inspecao de headers e metricas de cache | Hit rate medido, invalidacao correta apos escrita, `Brotli`/`Gzip` ativo e zero vazamento entre usuarios |
| Filas, retries, DLQ e webhooks | Falha transitoria, erro permanente, replay duplicado e entrega fora de ordem | Testes de integracao com fila/worker local ou emulador | Backoff com jitter validado, mensagem roteada para DLQ apos limite, zero efeito duplicado em replay |
| Eficiencia de leituras e custos | Comparativo antes/depois de leituras por requisicao e bytes transferidos | Contadores de query/leituras + tamanho de payload/egress vs `baseline_onda0.md` | Reducao comprovada de queries/leituras e bytes trafegados por fluxo critico |

Execute as 5 invariantes mensuraveis do dominio:

1. **Latencia `p95` sob controle:** `p95` dos endpoints e fluxos criticos reduzido ou dentro do orcamento definido no `objetivo_refinado`, sem regressao contra `baseline_onda0.md`.
2. **Zero N+1 e consultas indexadas:** `0` padroes N+1 em hot paths, `0` listagens sem `LIMIT`/cursor e 100% das queries criticas apoiadas por indices criados sem bloqueio (`CONCURRENTLY`/online).
3. **Cache e CDN consistentes:** cache hit rate mensuravel nos alvos escolhidos, `TTL` + invalidacao deterministica verificados, compressao ativa e isolamento estrito de dados privados.
4. **DLQ e idempotencia funcionais:** 100% dos jobs e webhooks criticos toleram replay duplicado sem efeito colateral, aplicam retry finito com backoff/jitter e encaminham falhas terminais para DLQ auditavel.
5. **Reducao de leituras e egress:** queda mensuravel na contagem de leituras/queries por operacao, conexoes abertas e proxy deterministico de egress/custo local (soma de bytes de resposta HTTP + operacoes de leitura por fluxo) em comparacao direta com `baseline_onda0.md`.

## 4. Trabalhadores (Escala Base de 10 Subagentes)

Herdam integralmente a Secao 2 de `SKILL.md` (Objetivo Refinado, contratos minimos de saida, escala adaptativa e envelope inline). Deltas e objetivos especificos do dominio:

1. **T1 - Mapeador de Dados, Queries, Filas e Custos (somente leitura):**
   - *Objetivo refinado:* mapear hot paths de leitura/escrita, schemas/indices, configuracao de pool, camadas de cache/CDN, filas/webhooks e principais vetores de custo (leituras, egress, polling) em `snap_0/`, cristalizando `objetivo_refinado` e `blocos_ativos` em `inventario_perf.md`.
2. **T2 - Questionador de Gargalos, Concorrencia e Custos (somente leitura):**
   - *Objetivo refinado:* produzir `perguntas_perf.md` a partir de `inventario_perf.md` e `baseline_onda0.md` com perguntas binarias (`SIM`/`NAO`) de senso comum e borda (ex.: "Se o mesmo webhook chegar 3 vezes em paralelo, o sistema cria 3 registros?", "Se a tabela crescer 10x, a listagem usa `OFFSET` ou cursor?", "Criar esse indice na migracao trava escritas em producao?", "Quando o registro e atualizado, o cache correspondente e invalidado?", "Se o servico terceiro cair por 10 minutos, o job vai para DLQ ou trava a fila?").
3. **T3 - Auditor de Queries, Indices, N+1, Paginacao e Pooling (somente leitura):**
   - *Objetivo refinado:* auditar `snap_{N-1}/` (respondendo `perguntas_perf.md` no seu escopo) para provar cada N+1, `SELECT *` sem limite, `OFFSET` profundo, indice ausente ou bloqueante e gargalo de pooling/timeout com `arquivo:linha` e plano `EXPLAIN`/contagem real.
4. **T4 - Auditor de Cache, CDN, Filas, DLQ, Webhooks e Custos (somente leitura):**
   - *Objetivo refinado:* auditar `snap_{N-1}/` (respondendo `perguntas_perf.md` no seu escopo) para provar falhas de cache (`TTL`/invalidacao/stampede/privacidade), headers de CDN/compressao, filas sem backoff/DLQ, webhooks sem idempotencia e desperdicio de leituras/egress.
5. **T5 - Advogado Pre-Edicao de Performance e Dados (somente leitura):**
   - *Objetivo refinado:* aprovar ou vetar o plano da onda verificando cobertura dos achados criticos, disjuncao de arquivos entre T6 e T7, seguranca de migracoes (`CONCURRENTLY`/online sem downtime) e preservacao de contratos de API/paginacao.
6. **T6 - Aplicador de Banco, Indices, Pooling e Queries (escrita isolada em `work_perf/`):**
   - *Objetivo refinado:* aplicar migracoes de indices nao-bloqueantes, configurar pooling/timeouts, eliminar N+1, restringir projecoes/`LIMIT` e implementar paginacao por cursor em arquivos disjuntos conforme plano aprovado.
7. **T7 - Aplicador de Cache, CDN, Filas, DLQ e Webhooks (escrita isolada em `work_perf/`):**
   - *Objetivo refinado:* implementar camada de cache com TTL/invalidacao/singleflight, cabecalhos CDN e compressao, workers com backoff/jitter + DLQ, idempotencia atomica em webhooks e cortes de leituras/egress em arquivos disjuntos.
8. **T8 - Verificador Deterministico de Performance e Resiliencia (execucao real):**
   - *Objetivo refinado:* gerar `baseline_onda0.md` em `snap_0/` e `validacao_onda.md` nas ondas de edicao executando `EXPLAIN ANALYZE`, contagem de queries (zero N+1), benchmarks de `p95`, testes de hit/invalidacao de cache, replay de webhooks, roteamento para DLQ e delta de leituras/egress (quando o sandbox nao possuir daemon PostgreSQL, Redis ou Docker ativo, execute inspecao estatica de queries/indices + testes unitarios em memoria com mocks deterministicos e registre `[ACAO_HUMANA]` para benchmark em infra real).
9. **T9 - Revisor Imparcial Pos-Edicao (somente leitura):**
   - *Objetivo refinado:* auditar o diff bruto e `validacao_onda.md` com 3 ataques concretos (migracao bloqueante ou regressao de plano de query, dado obsoleto/vazado em cache e replay duplicado ou perda de mensagem em fila/DLQ), vetando qualquer violacao da Secao 2 ou metrica fabricada.
10. **T10 - Consolidador de Evidencias de Performance e Custos (somente leitura):**
    - *Objetivo refinado:* decidir promocao de snapshot, rollback ou onda corretiva e emitir o relatorio final em `alvo -> evidencia/metrica -> decisao`, comparando antes/depois contra `baseline_onda0.md`.

## 5. Fluxo em Ondas (Deltas do Dominio)

Herda integralmente o pipeline de snapshots (`snap_0/`, `work_perf/`, `snap_N/`, `<snap_final | snap_final_vK>`), Onda Unica, Pulo de Onda Vazia, Teto de 2 Rollbacks por onda, Passagem Final sem redundancia e criterios globais das Secoes 3 e 5 de `SKILL.md` (em `Onda Unica` monolitica ou quando T6 e T7 precisarem editar `package.json`/manifestos compartilhados na mesma onda, T6 detem a posse e T7 atua sequencialmente apos T6). Deltas de escopo por onda:

0. **Onda 0 - Baseline de Latencia, Queries e Custos:** T1 gera `inventario_perf.md` (com `objetivo_refinado` e `blocos_ativos`); T8 mede `baseline_onda0.md` diretamente em `snap_0/` (`p95`, contagem de queries por rota, planos `EXPLAIN`, payload/egress e comportamento atual de filas/cache); T2 gera `perguntas_perf.md`; T3 e T4 auditam `snap_0/`.
1. **Onda 1 - Banco, Indices Nao-Bloqueantes, Pooling e N+1:** T6 cria migracoes de indices seguros (`CONCURRENTLY`/online), configura pooling/timeouts, elimina N+1 e aplica projecao minima + paginacao por cursor nos hot paths.
2. **Onda 2 - Cache, CDN, Compressao, Filas, DLQ e Webhooks Idempotentes:** T7 implementa cache com `TTL`/invalidacao/isolamento, headers de CDN/compressao, filas com retry/backoff/jitter + DLQ, webhooks idempotentes e cortes de leituras/egress.
3. **Onda 3 - Validacao de Carga, Resiliencia e Limpeza Final:** T6 e T7 ajustam eventuais gargalos remanescentes e removem polling/consultas mortas em escopos disjuntos; T8 executa 100% da matriz da Secao 3 e das 5 invariantes contra `baseline_onda0.md`; T9 aplica a Secao 2 integralmente.

- **Delta de conclusao (`PRONTO_COM_PENDENCIAS_HUMANAS`):** valido quando codigo, migracoes nao-bloqueantes, cache, filas/DLQ e testes locais passam 100% na passagem final limpa, restando apenas acoes externas de infraestrutura (ex.: aplicar migracao `CONCURRENTLY` em janela de producao, provisionar fila/DLQ ou CDN no provedor cloud, ou ajustar plano/tier de banco).

## 6. Formato Obrigatorio de Entrega

```markdown
# Resultado Performance, Dados e Custos: <APROVADO | PRONTO_COM_PENDENCIAS_HUMANAS | PARADA_SOLICITADA | TETO_ATINGIDO>

- Snapshot final: `<snap_final | snap_final_vK>`
- Objetivo refinado: <objetivo_refinado alcancado e criterios mensuraveis>
- Stack / infraestrutura validada: <ex.: PostgreSQL + PgBouncer + Redis + SQS/BullMQ + CDN>
- Escala e ondas executadas: <N> trabalhadores | <Onda 0, Onda 1..3 | Onda Unica>, Passagem Final (rollbacks: <quantidade>)
- Passagem final imparcial (T8, T9 e T10): <LIMPA | PENDENTE | REPROVADA>

## Comparativo Contra `baseline_onda0.md`

- Latencia `p95` nos hot paths -> <antes -> depois> -> <PASS/FAIL>
- Queries por requisicao e N+1 -> <antes -> depois> -> <PASS/FAIL>
- Cache hit rate, CDN e compressao -> <antes -> depois> -> <PASS/FAIL>
- Filas, retries, DLQ e idempotencia de webhooks -> <evidencia objetiva> -> <PASS/FAIL>
- Leituras de banco, conexoes e egress/custo estimado -> <antes -> depois> -> <PASS/FAIL>

## Matriz de Validacao Final

| Fluxo / Recurso | p95 / EXPLAIN | Zero N+1 / Cursor | Cache / CDN | Filas / DLQ / Idempotencia | Leituras / Egress | Status |
|---|---|---|---|---|---|---|

## Verificacao de Proibicoes (Secao 2)

- N+1 em loop, `SELECT *` sem limite, `OFFSET` profundo, indice bloqueante sem `CONCURRENTLY`/online, job/webhook sem idempotencia ou DLQ, cache sem `TTL`/invalidacao ou vazando dado privado, falta de pooling/timeout: <0 ocorrencias>

## Pendencias Humanas

- <Nenhuma | `recurso/infra` -> evidencia objetiva -> acao externa requerida>
```
