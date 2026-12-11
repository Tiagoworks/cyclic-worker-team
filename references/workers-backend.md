# Referencia: Backend, APIs e BaaS (Firebase, Supabase e Servidores)

Execute este fluxo sempre que a tarefa envolver criar, estruturar, corrigir ou auditar camadas de backend, APIs REST/GraphQL/RPC, serverless/Cloud Functions, ou plataformas BaaS (Firebase Auth, Firestore, Realtime Database, Cloud Storage, Supabase/PostgreSQL), garantindo arquitetura limpa, seguranca de acesso, integridade transacional e operacao resiliente.

Escopo exclusivo: separacao de camadas (transporte, validacao, dominio, persistencia), contratos tipados, seguranca de endpoints e BaaS (verificacao de tokens/claims, HMAC de webhooks, CORS `onRequest` vs `onCall`, Firestore/Storage Security Rules, RLS/PostgreSQL, prevencao de IDOR/BOLA e escalacao de privilegio), transacoes atomicas, idempotencia, guardas anti-loop em triggers, indices, pooling serverless, tratamento estruturado de erros e validacao em emuladores locais. Regras gerais de seguranca web/headers/XSS ficam em `references/workers-seguranca.md`; refatoracao estrutural ampla fica em `references/workers-arquitetura-e-refatoracao.md`; LGPD e termos ficam em `references/workers-termos-e-privacidade.md`; debug pontual fica em `references/workers-debug.md`; atualizacao de dependencias fica em `references/workers-atualizacao-versoes.md`.

## 1. Regras Tecnicas de Backend Seguro e Estruturado

Aplique todas as regras abaixo em conjunto:

### 1.1 Arquitetura em Camadas, Validacao e Contratos

- **Separacao clara de responsabilidades:** isole entrada/transporte (rotas HTTP, handlers de Cloud Functions `onRequest`/`onCall`), validacao de schema (Zod, Pydantic, Valibot ou equivalente), regras de negocio/dominio e acesso a dados/repositorios. Proiba logica de negocio ou acesso direto ao banco misturados em handlers sem validacao previa.
- **Zero confianca em payload do cliente:** nunca confie em `uid`, `role`, `plan`, `price`, `total`, `status` ou `tenantId` enviados no body/query pelo cliente; derive identidade do token verificado no servidor e recalcule precos, permissoes e totais a partir de fontes confiaveis no backend.
- **Contratos estaveis, webhooks e respostas seguras:** valide 100% dos inputs na borda rejeitando campos extras nao previstos (mass assignment), verifique assinatura HMAC de webhooks sobre `req.rawBody` com `timingSafeEqual` antes do parse JSON, imponha paginacao e `limit` obrigatorios em listas (proibido `.get()`/`SELECT *` sem limite), e retorne erros padronizados sem vazar stack trace, queries SQL, chaves ou caminhos internos.

### 1.2 Seguranca em APIs, Auth e BaaS (Firebase Rules / RLS)

- **Autenticacao, Custom Claims e autorizacao estrita (AuthN/AuthZ):** valide JWT/ID Token no servidor (`verifyIdToken(token, true)`) antes de executar qualquer operacao protegida e valide posse do recurso (`resource.ownerId === auth.uid` ou `tenantId`) em **cada** endpoint/function para bloquear IDOR/BOLA. Em mudancas criticas de `role`/`tenantId`/`plan`, nunca dependa apenas de Custom Claims em cache no JWT: consulte fonte autoritativa no banco para revogacao imediata ou execute `revokeRefreshTokens(uid)` com refresh forcado (`getIdToken(true)`) no cliente. Em `onRequest`, configure whitelist explicita de CORS e checagem de metodo HTTP.
- **Firestore, Storage Rules e RLS/SQL fechadas por padrao:** parta de negacao total (`allow read, write: if false;` / RLS ativo em toda tabela exposta). No Firestore, separe `allow get` e `allow list` quando aplicavel, replique os filtros da rule nas queries do cliente (Rules nao sao filtros), imponha `request.query.limit <= N` em `list`, respeite o teto de 10 chamadas `get()`/`exists()` por requisicao (20 em batch/transacao), use `request.resource.data.keys().hasOnly(...)` em `create` e `request.resource.data.diff(resource.data).affectedKeys().hasOnly(...)` em `update` preservando campos imutaveis (`ownerId`, `createdAt`, `role`). No Storage, valide `contentType` e `request.resource.size` maximo. No PostgreSQL/Supabase, defina `SET search_path = ''` (com nomes qualificados) em toda funcao `SECURITY DEFINER` e `WITH (security_invoker = true)` em views expostas.
- **Isolamento de credenciais e abuso:** nunca inclua chaves de Service Account / Admin SDK (`FIREBASE_PRIVATE_KEY`, `SUPABASE_SERVICE_ROLE_KEY`) em codigo client-side ou repositorio; proteja endpoints publicos/custosos com App Check ou rate limiting e configure timeouts curtos em chamadas externas.

### 1.3 Integridade de Dados, Concorrencia, Indices e Observabilidade

- **Transacoes atomicas, idempotencia e anti-loop em triggers:** utilize `runTransaction`, `WriteBatch` ou transacoes SQL (`BEGIN/COMMIT`) sempre que houver leitura seguida de escrita critica (saldo, estoque, cotas, contadores) ou alteracao coordenada de multiplos registros. Exija `idempotencyKey` em webhooks e mutacoes criticas; em triggers que escrevem no proprio documento disparador (`onDocumentWritten`/`onDocumentUpdated`), exija guarda de no-op comparando `before` vs `after`, limite de idade do evento (`maxAge`) e tratamento de erros terminais sem relancar excecao quando `retry: true` estiver ativo.
- **Indices, pooling serverless e limites do motor:** mantenha sincronizados indices compostos (`firestore.indexes.json` / migrations SQL) para todas as queries; respeite limites fisicos (ex.: `1 MiB` por documento e `<= 30` itens em `in` no Firestore), evite N+1 queries e hotspotting, e use connection pooling gerenciado (PgBouncer em transaction mode / cliente HTTP) em runtimes serverless para evitar esgotamento de conexoes.
- **Logs estruturados e testes em emulador:** emita logs JSON estruturados com `requestId`/severidade mascarando PII, senhas e tokens; execute toda a suite de testes de integracao e Security Rules contra o **Firebase Emulator Suite** ou banco local isolado (nunca apontando testes para producao).

## 2. Proibicoes (Gate de Veto)

Nas Ondas 1 e 2, aplique este gate estritamente ao escopo da onda corrente; na Onda 3 e na Passagem Final, aplique de forma integral para bloquear:

- Endpoints/Cloud Functions sem validacao de schema, vulneraveis a mass assignment, confiando em `uid`/`role`/`price` do cliente, webhooks sem verificacao HMAC em `rawBody` ou `onRequest` sem CORS restritivo.
- Consultas sem `limit`/paginacao, IDOR/BOLA, ausencia de `verifyIdToken`/auth middleware em rotas privadas, ou mudanca critica de `role`/`tenantId` confiando apenas em Custom Claim nao revogado.
- Firestore/Storage Rules ou tabelas/views SQL permissivas (`allow read, write: if true`, falta de RLS, `update` sem `affectedKeys()` ou alterando `role`/`ownerId`/`createdAt`, query incompativel com `list` rule, `> 10` `get()`/`exists()`, Storage sem limite de tamanho/MIME, `SECURITY DEFINER` sem `SET search_path = ''`, view sem `security_invoker = true`).
- Credenciais Admin SDK / `service_role` expostas no frontend, secrets hardcoded ou erros HTTP vazando stack traces/SQL.
- Leituras seguidas de escrita critica sem transacao atomica, webhooks sem idempotencia, background triggers sem guarda `before`/`after` (loop infinito) ou com retry infinito em erro terminal, falta de pooling em serverless SQL, indices ausentes ou logs imprimindo PII/tokens.
- Scripts de teste rodando contra banco de producao em vez de emuladores locais isolados.

## 3. Matriz Obrigatoria de Validacao e Invariantes

Valide todo o backend/BaaS nos cenarios abaixo:

| Cenario | Condicao / Perfil | Ferramenta | Alvo de Medicao |
|---|---|---|---|
| Contratos, HMAC e validacao | Payloads validos/invalidos, campos extras, assinatura HMAC e limites | Testes de integracao / unitarios | `400`/`401`/`422` em input ou assinatura invalida, `limit` imposto, zero `uid`/`price` confiados do cliente |
| AuthZ, Claims e Rules / RLS | Anonimo, dono, outro usuario, escalacao de `role`, `update` parcial e `list` | Firebase Emulator Suite (`@firebase/rules-unit-testing`) / testes API | `401`/`403`/`PERMISSION_DENIED` em acessos cruzados ou campos imutaveis; `update` parcial e `list` validos funcionando |
| Transacoes, triggers e pooling | Concorrencia, replay de `idempotencyKey`, loop `before`/`after` e carga serverless | Testes em emulador/DB local | Zero saldo negativo, zero duplicidade, zero loop de trigger e zero esgotamento de conexoes |
| Indices, erros e observabilidade | Queries compostas, falhas simuladas de provedor e inspecao de logs | Emulador/explain + assertions de log e resposta | Zero erro de indice ausente, logs JSON sem PII/tokens, erro HTTP limpo sem stack trace |

Execute as 5 invariantes deterministicas no backend:

1. **Fronteira estrita de camadas e validacao:** 100% das entradas externas (e webhooks via `rawBody`) passam por validacao de schema, assinatura e limites antes de atingir dominio ou persistencia.
2. **Autorizacao real no servidor e nas Rules/RLS:** zero Trust no cliente; rotas, functions, colecoes, buckets, views e `SECURITY DEFINER` bloqueiam acesso anonimo, IDOR, hijacking e escalacao de privilegio.
3. **Atomicidade, idempotencia e triggers seguros:** operacoes concorrentes, reenvios e triggers preservam consistencia exata sem condicao de corrida nem loops infinitos.
4. **Queries indexadas, limitadas e com pooling:** zero consultas ilimitadas, zero N+1 critico, 100% dos indices declarados e pooling configurado em serverless SQL.
5. **Observabilidade segura e isolamento de ambiente:** zero segredos/Admin SDK no cliente, zero PII/stack trace em logs/respostas e 100% dos testes executados em emuladores/sandbox local.

## 4. Trabalhadores (Escala Base de 10 Subagentes)

Herdam integralmente o Envelope Autocontido, os Contratos de Saida e a Escala Adaptativa da Secao 2 de `SKILL.md` (definindo `objetivo_refinado` e `blocos_ativos` no Trabalhador 1).

1. **Trabalhador 1 - Arquiteto Mapeador de Backend e BaaS (somente leitura):**
   - Entrada: `snap_0/` (rotas, Cloud Functions, `firestore.rules`, `storage.rules`, `firestore.indexes.json`, schemas SQL/Prisma, configs de env).
   - Saida: `inventario_backend.md` listando endpoints, functions/triggers, colecoes/tabelas/views, regras de acesso, indices, fluxos criticos de escrita e uso de emuladores.
2. **Trabalhador 2 - Questionador de Contratos, Concorrencia e Falhas (somente leitura):**
   - Entrada: `inventario_backend.md`, `baseline_onda0.md` e fluxos criticos de rotas, functions/triggers e regras de acesso.
   - Saida: `perguntas_backend.md` com perguntas diagnosticas fechadas (Sim/Nao ou criterio binario objetivo), inclusive obvias e fundamentais de senso comum (ex.: "Ao apagar a conta, os dados no banco e storage tambem sao removidos?"), cuja resposta no codigo/regras define objetivamente se ha falha (ex.: ha corrida em saldo/cota sem `runTransaction` ou `BEGIN/COMMIT`?; existe bypass de Rules/RLS via `allow read, write: if true`, `SECURITY DEFINER` sem `search_path` ou view sem `security_invoker`?; ha webhook ou mutacao critica com retry sem `idempotencyKey`?; existe endpoint confiando em `uid`/`role`/`price` do payload do cliente?; trigger que escreve no proprio documento possui guarda `before`/`after` e `maxAge`?).
3. **Trabalhador 3 - Engenheiro Auditor de Contratos, Concorrencia, Dados e Indices (somente leitura):**
   - Entrada: `inventario_backend.md`, `perguntas_backend.md`, `baseline_onda0.md`, codigo de handlers/services/repositorios, `firestore.indexes.json`/migrations, pooling, logs e configs de testes.
   - Saida: respostas objetivas as perguntas do Trabalhador 2 no seu escopo e lista priorizada (`arquivo:linha`) de violacoes das Secoes 1.1 e 1.3 (falta de schema validation/HMAC `rawBody`, `uid`/`price` do cliente, queries sem `limit`, falta de `runTransaction`/idempotencia, triggers sem guarda `before`/`after` ou `maxAge`, erro vazando stack trace, indices compostos ausentes, falta de pooling PgBouncer em serverless, N+1, risco de limite 1 MiB/`in > 30`, logs com PII/tokens, testes apontando para producao em vez de emulador).
4. **Trabalhador 4 - Especialista em Seguranca de APIs, Auth e Rules/RLS (somente leitura):**
   - Entrada: `inventario_backend.md`, `perguntas_backend.md`, `baseline_onda0.md`, middlewares de auth, `firestore.rules`, `storage.rules`, policies RLS/SQL e bundles/envs.
   - Saida: respostas objetivas as perguntas de seguranca do Trabalhador 2 e lista priorizada (`arquivo:linha`) de violacoes da Secao 1.2 (IDOR/BOLA, falta de `verifyIdToken`/CORS `onRequest`, Custom Claims stale sem fallback autoritativo, rules sem `affectedKeys()`/`list` limit/`get()` teto, Storage sem MIME/size, `SECURITY DEFINER` sem `search_path`, exposicao de Admin SDK/secrets).
5. **Trabalhador 5 - Staff Engineer Advogado do Diabo Pre-Edicao (filtro arquitetural, somente leitura):**
   - Entrada: plano da onda consolidado a partir dos Trabalhadores 2, 3 e 4 + `inventario_backend.md` e `perguntas_backend.md`.
   - Saida: `APROVADO` ou `VETADO` com prova tecnica para qualquer violacao aplicavel da Secao 2, risco de quebrar chamadores ativos antes da Onda 2, deadlock de transacao ou rule bloqueando query/update legitimo.
6. **Trabalhador 6 - Engenheiro de Fundacao, Rules, Indices e Infraestrutura Backend (escrita isolada em `work_backend/`):**
   - Entrada: onda aprovada da Onda 1 (utilitarios de auth/CORS/HMAC `rawBody`/rate-limit, validadores de schema, wrapper de transacao/idempotencia, `firestore.indexes.json`/pooling, logger sem PII, error handler e base aditiva nao-bloqueante de Rules/RLS + suite unitaria de Rules) e ativacao bloqueante estrita de Rules/RLS + limpeza final na Onda 3.
   - Saida: fundacao segura, indices, utilitarios e regras de acesso finalizadas sem quebrar fluxos intermediarios.
7. **Trabalhador 7 - Engenheiro de Dominio, Endpoints e Cloud Functions (escrita isolada em `work_backend/`):**
   - Entrada: onda aprovada das Ondas 2 e 3 (Secoes 1.1, 1.2 e 1.3: refatoracao/criacao de rotas, controllers, Cloud Functions/triggers com guarda anti-loop, services e repositorios usando validacao na borda, authZ por posse, transacoes atomicas, idempotencia e paginacao compativel com `list` rules) + suite de testes em emulador.
   - Saida: endpoints, functions e regras de negocio seguros, testados e desacoplados.
8. **Trabalhador 8 - Engenheiro de QA e Verificador em Emulador/Sandbox (execucao deterministica):**
   - Entrada: `work_backend/` (ou `snap_0/` na Onda 0; `snap_final/` ou `snap_final_vK/` na passagem final) e `baseline_onda0.md`.
   - Saida: `baseline_onda0.md` (Onda 0) ou `validacao_onda.md` (Ondas 1 a 3, corretivas e passagem final) executando typecheck, testes unitarios de Rules/infra na Onda 1, integracao de endpoints/emuladores na Onda 2, matriz completa negativa de AuthZ/Rules, concorrencia/triggers e varredura de logs/secrets na Onda 3 e passagem final.
9. **Trabalhador 9 - Principal Security e Backend Reviewer Pos-Edicao (auditoria imparcial, somente leitura):**
   - Entrada exclusiva: diff real (`snap_{N-1}` vs `work_backend` por onda, ou `snap_0` vs `snap_final` (ou `snap_final_vK` mais recente) na passagem final), `baseline_onda0.md`, `validacao_onda.md` e registro factual de pendencias humanas. Proibido ler explicacoes dos Trabalhadores 6 e 7.
   - Saida: `APROVADO` ou `VETADO` com prova de linha/log/trace para qualquer violacao da Secao 2 no escopo da onda (ou integral na Onda 3 e passagem final).
10. **Trabalhador 10 - Tech Lead Consolidador de Evidencias (somente leitura):**
    - Entrada: `baseline_onda0.md`, `validacao_onda.md`, veredito do Trabalhador 9 e registro de pendencias humanas.
    - Saida: decisao de ciclo (promover snapshot, rollback ou passagem final) e relatorio final no formato obrigatorio.

## 5. Fluxo em Ondas, Rollback e Passagem Final

Execute a Onda 0 em `snap_0/` e depois as Ondas 1 a 3 nesta ordem, promovendo `work_backend/` para `snap_N/` em cada onda de edicao apenas apos aprovacao simultanea dos Trabalhadores 8 e 9:

0. **Onda 0 - Baseline Obrigatorio:** execute Trabalhador 1 (`inventario_backend.md`), Trabalhador 8 diretamente em `snap_0/` (`baseline_onda0.md`), Trabalhador 2 (`perguntas_backend.md`) e Trabalhadores 3 e 4 sobre o baseline e as perguntas diagnosticas fechadas, sem criar `work_backend/` nem promover snapshot.
1. **Onda 1 - Fundacao, Indices, Middlewares e Base de Rules/RLS:** implemente middlewares de auth/CORS/HMAC `rawBody`, validadores, wrapper de transacao/idempotencia, pooling, indices faltantes, logger sem PII, error handler e testes unitarios isolados de Rules/RLS sem bloquear chamadores legados antes da Onda 2 (Trabalhador 6).
2. **Onda 2 - Endpoints, Cloud Functions, Triggers e AuthZ:** refatore/implemente rotas, functions/triggers (com guarda `before`/`after` e `maxAge`) e servicos aplicando validacao na borda, verificacao de posse (anti-IDOR), transacoes atomicas, idempotencia e paginacao compativel com `list` rules (Trabalhador 7).
3. **Onda 3 - Ativacao Estrita de Rules/RLS, Testes Negativos e Limpeza:** ative o endurecimento bloqueante completo das Security Rules (`affectedKeys()`, `list` limit, Storage MIME/size) e RLS/SQL (`search_path`, `security_invoker`) com testes negativos/concorrencia no Firebase Emulator Suite ou DB local (Trabalhador 6 para ativacao estrita/bloqueante de Rules/RLS e limpeza de endpoints/functions mortos, logs com PII e variaveis nao utilizadas, seguido sequencialmente de Trabalhador 7 para testes negativos e de concorrencia contra as Rules/RLS ja endurecidas).

### Sequencia por Onda, Rollback e Passagem Final

Siga a Sequencia Padrao, Onda Unica (`<= 3` arquivos), Pulo de Onda Vazia, Teto de 2 Rollbacks por onda e Teto de 2 Ondas Corretivas (`snap_final_vK/`) da Secao 3 de `SKILL.md`. Na Onda 3 e em eventual Onda Corretiva, valide 100% da matriz e das invariantes do dominio.

## 6. Criterios de Conclusao do Dominio

Encerre com um dos dois estados de dominio abaixo (interrupcao manual e teto global seguem `SKILL.md`):

- **APROVADO:** 100% da matriz de cenarios e das 5 invariantes aprovadas sem regressoes, zero violacoes da Secao 2 no diff acumulado e 1 passagem final limpa sobre `<snap_final | snap_final_vK>` sem edicoes pendentes (reaproveitando `validacao_onda.md` + T9/T10 na promocao bit-a-bit de `snap_final/`, conforme `SKILL.md` Secao 3).
- **PRONTO_COM_PENDENCIAS_HUMANAS:** toda a arquitetura, Security Rules/RLS, endpoints, transacoes e testes em emulador aprovados em passagem final limpa, restando apenas acao operacional humana externa (ex.: deploy de `firestore.rules`/`indexes`, configuracao de secrets/variaveis no painel de producao ou rotacao de chave previamente exposta no historico Git).

## 7. Formato Obrigatorio de Entrega

```markdown
# Resultado Backend e BaaS: <APROVADO | PRONTO_COM_PENDENCIAS_HUMANAS>

- Snapshot final: `<snap_final | snap_final_vK>`
- Stack / BaaS validado: <ex.: Firebase Auth + Firestore + Cloud Functions / Node API>
- Escala utilizada: <N> trabalhadores
- Ondas executadas: Onda 0, Onda 1, Onda 2, Onda 3, Passagem Final
- Rollbacks registrados: <quantidade>
- Passagem final imparcial (Trabalhadores 8, 9 e 10): <LIMPA>

## Comparativo Contra `baseline_onda0.md`

- Validacao de schema, HMAC/CORS, limites de consulta e camadas: <antes -> depois>
- AuthN/AuthZ, Claims, anti-IDOR e Security Rules/RLS: <antes -> depois>
- Transacoes atomicas, idempotencia, guardas de trigger, indices e pooling: <antes -> depois>
- Logs sem PII/stack trace e testes em emulador: <antes -> depois>

## Matriz de Validacao Final

| Modulo / Colecao | Schema / HMAC / Limites | AuthZ / Rules / RLS | Transacoes / Triggers / Indices | Emulador / Logs | Status |
|---|---|---|---|---|---|

## Verificacao de Proibicoes

- Secao 2 (payload/HMAC sem validacao, IDOR, rules/RLS/SQL permissivas, Admin SDK exposto, race/loop de trigger, falta de indice/pooling/idempotencia, PII em log): <0 ocorrencias>

## Pendencias Humanas

- <Nenhuma | `servico/recurso` | motivo objetivo | acao requerida>
```
