# Referencia: DevOps, CI/CD, Observabilidade e Disaster Recovery

Execute este fluxo sempre que a tarefa envolver estruturar, corrigir ou auditar pipelines CI/CD, separacao de ambientes (`dev`/`staging`/`prod`), containers Docker multi-stage, feature flags, logs estruturados JSON sem PII, tracing distribuido com OpenTelemetry, metricas, health checks (`liveness`/`readiness`), backups testados, Disaster Recovery (DR) e rollback automatizado. Esta referencia herda integralmente as Secoes 2, 3, 4 e 5 de `SKILL.md` (escala adaptativa, pipeline de snapshots, contrapesos anti-vicio de IA, regra de parada global e encerramento) sem repetir boilerplate. Escopo distinto: upgrades de versoes de dependencias/runtimes/actions ficam em `references/workers-atualizacao-versoes.md`; hardening web, controle de acesso e auditoria de vulnerabilidades/CVEs ficam em `references/workers-seguranca.md`; regras de APIs e BaaS ficam em `references/workers-backend.md`.

## 1. Regras Tecnicas de DevOps e Observabilidade

### 1.1 CI/CD, Ambientes, Containers e Feature Flags

- **Pipeline CI/CD com gates obrigatorios:** todo deploy passa por estagios deterministicos e bloqueantes (`lint -> typecheck -> testes unitarios/integracao -> build imutavel -> scan basico de imagem/manifesto -> deploy`). Nenhum job usa `|| true`, `continue-on-error: true` em gate critico ou bypass de branch protegida.
- **Separacao estrita de ambientes (`dev`, `staging`, `prod`):** cada ambiente possui credenciais, bancos, buckets, filas e dominios isolados, promovendo o mesmo artefato imutavel (mesma imagem/digest) de `staging` para `prod` com configuracao injetada apenas em runtime via variaveis de ambiente ou Secret Manager.
- **Docker multi-stage enxuto e nao-root:** separe estagio `builder` (compilacao e dependencias de dev) do estagio `runtime` (imagem minima como `distroless`, `alpine` ou `slim` com tag + digest), execute com usuario nao-root explicito (`USER nonroot` ou UID > 1000), inclua `.dockerignore` bloqueando `.env`, `.git` e segredos, e nunca embuta secrets em `ARG`, `ENV` ou camadas de build (use BuildKit `--mount=type=secret` quando necessario no build).
- **Feature flags seguras e reversiveis:** novas funcionalidades de risco sao protegidas por flags avaliadas em runtime com valor padrao conservador (`false` em falha de leitura), suporte a kill switch instantaneo sem redeploy, escopo de rollout progressivo (canary/percentual) e plano de remocao de flags obsoletas.

### 1.2 Logs Estruturados, Tracing, Metricas e Health Checks

- **Logs estruturados JSON sem PII:** emita 1 objeto JSON por linha em `stdout`/`stderr` contendo `timestamp` ISO-8601 UTC, `level`, `service`, `env`, `version`, `requestId`/`traceId`, `spanId` e `message`. Aplique redacao centralizada (allowlist/masking) para bloquear tokens, `Authorization`, cookies, senhas, CPF/RG, cartoes, e-mails sensiveis e chaves privadas.
- **OpenTelemetry tracing e correlacao ponta a ponta:** propague contexto W3C (`traceparent`/`tracestate`) entre HTTP, filas, workers e chamadas de banco; instrumente spans criticos com atributos de baixa cardinalidade (proibido colocar IDs unicos de usuario ou payloads inteiros em nomes de spans/labels) e configure sampling coerente por ambiente.
- **Metricas RED/USE e alertas acionaveis:** exponha metricas padronizadas (taxa de requisicoes, taxa de erros, latencia p50/p95/p99, saturacao de CPU/memoria/pool de conexoes e tamanho de fila) vinculadas a SLOs e alertas que apontem sintoma de impacto real com link de runbook, evitando fadiga de alertas.
- **Health checks `liveness` vs `readiness`:** separe `/health/live` (verifica apenas que o processo nao esta em deadlock, sem consultar rede externa para evitar cascata de restarts) de `/health/ready` (testa conectividade real com timeout curto nas dependencias criticas: banco, cache/fila e storage, retornando `503` se qualquer dependencia critica degradar). Configure `HEALTHCHECK` ou probes com `initialDelaySeconds`, `periodSeconds` e `failureThreshold` coerentes com o tempo de boot e graceful shutdown (`SIGTERM`).

### 1.3 Backups Testados, Disaster Recovery e Rollback

- **Backups automatizados com restauracao verificada:** defina politica explicita de RPO e RTO por armazenamento critico, habilite criptografia em repouso/transito, retencao com imutabilidade ou copia cross-region/cross-account e rotina periodica de teste de restore em ambiente efemero validando integridade de schema e contagem/checksum dos registros.
- **Disaster Recovery documentado e executavel:** mantenha runbooks versionados no repositorio para perda de banco, falha de regiao/provedor e corrupcao de dados, com comandos exatos, ordem de restauracao, responsaveis e criterios objetivos de acionamento.
- **Rollback automatizado e migracoes compativeis:** todo deploy automatizado monitora smoke test e `/health/ready` pos-publicacao, revertendo automaticamente para a revisao/digest anterior em falha ou degradacao de erro/latencia; alteracoes de banco seguem o padrao `expand -> migrate -> contract` para garantir que a versao anterior do codigo continue operando durante o rollback.

## 2. Proibicoes (Gate de Veto)

Nas Ondas 1 e 2, aplique este gate ao escopo da onda corrente; na Onda 3 e na Passagem Final, aplique integralmente para vetar:

- Deploy para `staging` ou `prod` sem gate bloqueante de testes/build, com `continue-on-error: true`, `|| true` ou compilando artefato diferente por ambiente.
- Container rodando como `root` (ausencia de `USER` nao-root), imagem sem multi-stage vazando ferramentas de build, uso de tag `:latest` mutavel ou secrets embutidos em `Dockerfile`, camadas da imagem, `docker-compose` ou workflow.
- Log em texto solto sem correlacao `traceId`/`requestId` em servicos produtivos ou qualquer log/span/metrica expondo PII, senha, JWT, API key ou header `Authorization`.
- Backup inexistente, manual sem agendamento ou nunca restaurado em teste automatizado/documentado com prova de integridade.
- Health check ausente, unificado incorretamente (liveness falhando por dependencia externa) ou `/health/ready` que retorna `200 OK` estatico sem testar dependencias criticas com timeout.
- Deploy sem mecanismo real de rollback automatizado, sem tratamento de `SIGTERM` (graceful shutdown), com migracao destrutiva incompativel com a versao anterior ou feature flag sem default seguro/kill switch.

## 3. Matriz Obrigatoria de Validacao e Invariantes

Valide toda a camada de DevOps e observabilidade nos cenarios abaixo:

| Cenario | Condicao / Alvo | Ferramenta / Metodo | Criterio de Aprovacao |
|---|---|---|---|
| Pipeline CI/CD e ambientes | PR, merge e promocao `dev -> staging -> prod` | Validacao de workflow (`actionlint`/linter CI), dry-run e inspecao de matriz env | Gates bloqueantes ativos, zero bypass, artefato imutavel promovido e zero secret hardcoded |
| Container multi-stage | Build da imagem final e inspecao de runtime | `docker build`, `docker inspect` / `hadolint` / varredura de camadas | Multi-stage limpo, `USER` nao-root (`uid != 0`), `.dockerignore` ativo, zero secret em layers |
| Observabilidade e health checks | Requisicao normal, erro simulado e queda de dependencia | Teste de integracao + inspecao de `stdout` JSON + traces OTel + `/health/live` e `/health/ready` | JSON valido com `traceId`/`requestId`, zero PII/token, `/health/live` `200`, `/health/ready` `503` com dependencia fora |
| Feature flags e rollback | Flag desligada/falha de leitura, deploy com falha simulada e `SIGTERM` | Teste automatizado de flag, simulacao de falha pos-deploy e teste de shutdown | Fallback seguro (`false`), rollback automatico acionado em falha, drenagem limpa em `SIGTERM` |
| Backup e Disaster Recovery | Execucao de backup e restore em banco/storage efemero | Script/job de restore + checksum/query de verificacao + revisao de runbook | Restore concluido dentro do RTO alvo, integridade validada e runbook versionado sem passos ambiguos |

Execute as 5 invariantes mensuraveis abaixo antes de promover `snap_final/`:

1. **Zero deploy sem gate e zero divergencia de artefato:** 100% dos workflows de deploy exigem testes e build verdes sem `|| true` e promovem o mesmo digest/artefato entre `staging` e `prod`.
2. **100% dos containers em runtime nao-root e livres de segredos:** `uid != 0` verificado em `Dockerfile`/imagem, multi-stage aplicado e `0` secrets em camadas, `ENV`, `ARG` ou manifestos.
3. **100% dos logs estruturados em JSON e `0` vazamentos de PII/tokens:** parser JSON aprova 100% das linhas emitidas nos testes e varredura de redacao retorna `0` ocorrencias de segredos ou campos sensiveis em logs e atributos OTel.
4. **Probes funcionais com isolamento de falhas:** `/health/live` responde `200` com processo saudavel mesmo sem dependencia externa; `/health/ready` testa 100% das dependencias criticas com timeout configurado e retorna `503` quando qualquer uma falha.
5. **Recuperacao comprovada (restore + rollback):** existe ao menos 1 execucao verificavel de restore em ambiente efemero validando integridade dos dados e 1 mecanismo automatizado de rollback + migracao retrocompativel (`expand -> migrate -> contract`).

## 4. Trabalhadores (Escala Base de 10 Subagentes)

Herdam integralmente a Secao 2 de `SKILL.md` (escala adaptativa, isolamento leitura/escrita e separacao de papeis). Abaixo estao apenas os deltas de dominio:

1. **Trabalhador 1 - Mapeador de Operacao e Observabilidade (somente leitura):** le `snap_0/` (workflows CI/CD, `Dockerfile*`, `docker-compose*`, manifests K8s/Terraform/IaC, configuracoes de env, logger, OpenTelemetry, endpoints de health, scripts de backup/migrations e feature flags). Define `objetivo_refinado` e `blocos_ativos` e produz `inventario_ops.md` com `arquivo:linha` de cada ativo operacional.
2. **Trabalhador 2 - Questionador de Confiabilidade e Recuperacao (somente leitura):** le `inventario_ops.md` e `baseline_onda0.md` e produz `perguntas_ops.md` com perguntas diagnosticas fechadas (`SIM`/`NAO`), inclusive obvias de senso comum (ex.: "Se o banco cair agora, `/health/ready` retorna 503 sem derrubar `/health/live`?", "Se um deploy quebrar em producao, o pipeline reverte automaticamente sem perda de dados de migracao?", "O backup mais recente ja foi restaurado em teste real?", "Algum log imprime `Authorization`, senha ou CPF?").
3. **Trabalhador 3 - Auditor de CI/CD, Ambientes, Containers e Feature Flags (somente leitura):** audita `snap_{N-1}/` respondendo `perguntas_ops.md` no seu escopo e listando violacoes da Secao 1.1 (`arquivo:linha`: gates pulados, falta de separacao `dev`/`staging`/`prod`, container root ou sem multi-stage, segredos em build/layers, flags sem fallback/kill switch).
4. **Trabalhador 4 - Auditor de Observabilidade, Health Checks e DR/Rollback (somente leitura):** audita `snap_{N-1}/` respondendo `perguntas_ops.md` no seu escopo e listando violacoes das Secoes 1.2 e 1.3 (`arquivo:linha`: logs sem JSON/correlacao ou com PII, ausencia de propagacao W3C/OTel, health checks estaticos, falta de `SIGTERM`, backups sem teste de restore, migracao destrutiva ou deploy sem rollback automatizado).
5. **Trabalhador 5 - Advogado do Diabo Pre-Edicao (somente leitura):** revisa o plano consolidado da onda (a partir de `inventario_ops.md`, `perguntas_ops.md` e achados de T3/T4) e emite `APROVADO` ou `VETADO` contra qualquer risco de downtime, quebra de build/deploy ativo, perda de telemetria ou violacao da Secao 2.
6. **Trabalhador 6 - Aplicador de CI/CD, Ambientes, Containers e Rollback (escrita isolada em `work_ops/`):** implementa pipelines com gates bloqueantes, separacao `dev`/`staging`/`prod`, `Dockerfile` multi-stage nao-root, `.dockerignore`, feature flags seguras, rollback automatizado e scripts/runbooks de backup e restore testavel.
7. **Trabalhador 7 - Aplicador de Observabilidade, Tracing e Health Checks (escrita isolada em `work_ops/`):** implementa em arquivos disjuntos de T6 o logger JSON estruturado com redacao de PII/tokens, instrumentacao OpenTelemetry com propagacao `traceparent`, metricas RED/USE, endpoints `/health/live` e `/health/ready` com timeouts e tratamento de `SIGTERM`.
8. **Trabalhador 8 - Verificador Deterministico de Ops (execucao deterministica):** roda em `snap_0/` (Onda 0 -> `baseline_onda0.md`) e em `work_ops/` (Ondas 1 a 3 e passagem final -> `validacao_onda.md`) os linters de CI/Dockerfile (`actionlint`/`hadolint`), build multi-stage e checagem de UID nao-root, testes de logs JSON/redacao PII, simulacao de falha em `/health/ready`, testes de feature flag/`SIGTERM` e teste de backup/restore em ambiente efemero (quando o sandbox nao possuir Docker daemon ou DB efemero, executar validacao estatica/parser + testes unitarios de restore e registrar `[ACAO_HUMANA]` para drill com daemon). Criterio binario: `0` falhas nos gates aplicaveis.
9. **Trabalhador 9 - Advogado do Diabo Pos-Edicao (auditoria imparcial, somente leitura):** recebe exclusivamente diffs fatiados (`snap_{N-1}` vs `work_ops`, ou `snap_0` vs `<snap_final | snap_final_vK>`), `baseline_onda0.md`, `validacao_onda.md` e pendencias humanas, sem ler justificativas de T6/T7; aplica os 3 ataques obrigatorios (`SKILL.md` Secao 4) e veta qualquer violacao da Secao 2.
10. **Trabalhador 10 - Consolidador de Evidencias (somente leitura):** decide promocao de snapshot, rollback, onda corretiva ou encerramento (`SKILL.md` Secao 5) e redige a entrega final no formato da Secao 6.

## 5. Fluxo em Ondas (Deltas do Dominio)

Herdado integralmente das Secoes 3 e 5 de `SKILL.md` (pipeline `snap_0 -> work_ops -> snap_N -> snap_final`, pulo de onda vazia, rollback, passagem final imparcial e estados de encerramento; em `Onda Unica` monolitica ou quando T6 e T7 precisarem editar `package.json`/manifestos compartilhados na mesma onda, T6 detem a posse e T7 atua sequencialmente apos T6). Deltas especificos de DevOps e Observabilidade:

0. **Onda 0 - Baseline, Mapeamento e Perguntas:** T1 gera `inventario_ops.md` (definindo `objetivo_refinado` e `blocos_ativos`); T8 executa validacao baseline em `snap_0/` (`baseline_onda0.md`); T2 gera `perguntas_ops.md` (incluindo auditoria anti-bajulacao das premissas do pedido); T3 e T4 auditam `snap_0/` em paralelo sem criar `work_ops/`.
1. **Onda 1 - Fundacao de CI/CD, Ambientes e Containers:** T6 endurece pipelines (gates bloqueantes, promocao imutavel `dev -> staging -> prod`), converte `Dockerfile` para multi-stage nao-root com `.dockerignore` e estrutura base de feature flags com defaults seguros (sem acoplar `HEALTHCHECK` aos endpoints que entram na Onda 2).
2. **Onda 2 - Observabilidade, Tracing e Health Checks:** T7 implementa logs JSON com redacao de PII/tokens, instrumentacao OpenTelemetry (`traceparent`/`spanId`), metricas RED/USE, endpoints separados `/health/live` e `/health/ready` (com checagem real de dependencias) e graceful shutdown (`SIGTERM`).
3. **Onda 3 - Backup Testado, DR, Rollback Automatizado e Integracao Final:** T6 adiciona `HEALTHCHECK` apontando para `/health/ready`, configura rollback automatizado pos-deploy com smoke test, scripts/jobs de backup com teste de restore efemero e runbooks de DR; T7 conclui testes integrados de falha de dependencia, redacao de logs e correlacao de traces em arquivos disjuntos. Na Onda 3 (e em eventual Onda Corretiva `snap_final_vK/`), T8 e T9 validam 100% da Matriz e das 5 Invariantes da Secao 3; na Passagem Final bit-a-bit de `snap_final/`, reaproveite `validacao_onda.md` e dispare apenas `T9 + T10` (`SKILL.md` Secao 3).

**Pendencias humanas tipicas do dominio (`PRONTO_COM_PENDENCIAS_HUMANAS`):** provisionamento de secrets reais no Secret Manager/CI de producao, criacao de bucket/regiao secundaria de DR na nuvem, integracao de conta externa de coletor OTel/alertas (PagerDuty/Slack/Grafana) e execucao do primeiro drill de DR em conta produtiva.

## 6. Formato Obrigatorio de Entrega

```markdown
# Resultado DevOps e Observabilidade: <APROVADO | PRONTO_COM_PENDENCIAS_HUMANAS | PARADA_SOLICITADA | TETO_ATINGIDO>

- Objetivo refinado (`objetivo_refinado`): <escopo consolidado no T1>
- Snapshot final: `<snap_final | snap_final_vK>`
- Ondas executadas: <Onda 0, Onda 1..3 | Onda Unica>, Passagem Final
- Rollbacks registrados: <quantidade>
- Passagem final imparcial (T8, T9 e T10): <LIMPA | PENDENTE | REPROVADA>

## Comparativo Contra `baseline_onda0.md`

- CI/CD, ambientes (`dev`/`staging`/`prod`), Docker multi-stage e feature flags: <antes -> depois>
- Logs JSON sem PII, OpenTelemetry tracing, metricas e health checks (`live`/`ready`): <antes -> depois>
- Backups testados, DR runbooks e rollback automatizado: <antes -> depois>

## Matriz de Validacao e Invariantes (Secao 3)

| Cenario / Invariante | Evidencia / Comando | Resultado | Decisao |
|---|---|---|---|

## Verificacao de Proibicoes (Secao 2)

- Gate de veto (deploy sem teste, container root/secrets, PII em log, backup sem restore, health check estatico, falta de rollback): <0 ocorrencias>

## Pendencias Humanas

- <Nenhuma | `recurso/ambiente` | evidencia objetiva | acao requerida>
```
