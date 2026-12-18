# Referência: Testes Automatizados, Contratos e QA

Execute este fluxo sempre que a tarefa envolver estruturar, expandir, corrigir ou auditar suites de testes automatizados e QA (unitario, integração, contrato, E2E, regressao visual, carga e mutacao) para garantir confiança real de entrega sem flakiness nem testes cosmeticos.

**Redirecionamentos criticos:** bugs pontuais abertos -> `workers-debug.md`; auditoria de vulnerabilidades -> `workers-seguranca.md`.

## 1. Regras Tecnicas de Testes e QA

Aplique todas as regras abaixo de acordo com a stack e os blocos ativos do repositorio:

### 1.1 Piramide Real, Isolamento e Dados Deterministicos

- **Piramide proporcional ao risco:** concentre lógica de negocio, transformacoes puras e casos de borda em testes unitarios rapidos; cubra persistencia, filas, transacoes e fronteiras reais em testes de integração contra banco local, Testcontainers ou emuladores; reserve E2E apenas para jornadas criticas de negocio (ex.: autenticação, checkout, CRUD central, permissoes criticas).
- **Isolamento estrito entre casos de teste:** cada teste cria e limpa seu proprio estado (rollback transacional, truncate por caso, namespace/tenant único ou diretorio temporario isolado), sem depender de ordem de execução (`--shuffle`/`--random` deve passar sem falhas) e sem vazar variaveis globais, timers, listeners ou arquivos.
- **Determinismo total de tempo, rede e dados:** congele relogio/timezone (`vi.useFakeTimers`, `freezegun`, `Clock` injetavel), fixe seeds de geradores pseudoaleatorios, use factories/builders tipados com dados minimos relevantes ao caso e isole chamadas externas via servidor de borda controlado (MSW, WireMock, VCR/fixtures versionadas) sem nunca bater em producao.
- **Assercoes orientadas a comportamento:** verifique saídas observaveis, mudanças reais de estado, contratos de erro e efeitos colaterais esperados, evitando acoplamento a detalhes internos de implementacao (ordem de chamadas privadas, estrutura interna de classes ou snapshots gigantes ilegiveis).

### 1.2 Contratos de API, E2E Criticos e Regressao Visual

- **Contratos verificaveis entre produtor e consumidor:** valide payloads, status HTTP, headers, schemas de erro e compatibilidade retroativa contra especificacao formal (OpenAPI, JSON Schema, GraphQL SDL, Protobuf, Zod/Pydantic ou pactos consumer-driven), cobrindo casos validos, invalidos, limites e campos inesperados.
- **E2E resiliente orientado ao usuário:** utilize seletores semanticos e acessiveis (`getByRole`, `getByLabel`, `getByText` ou `data-testid` estavel apenas quando semantica não bastar), espera baseada em estado/evento (`toBeVisible`, resposta HTTP, estado de rede) e autenticação reaproveitada via fixture/storageState quando não estiver testando o proprio login.
- **Regressao visual controlada:** capture screenshots em viewports fixos, fontes carregadas (`document.fonts.ready`), animacoes desabilitadas (`animations: 'disabled'`) e mascaramento explicito apenas para regioes dinamicas inevitaveis (timestamps, avatares aleatorios), com limiar de diff justificado e baselines versionados no mesmo SO/container do CI.

### 1.3 Carga, Mutacao e Cobertura Util

- **Testes de carga com SLO mensuravel:** defina perfil realista de usuarios/RPS, rampa e duracao (k6, Artillery, Locust ou equivalente) em ambiente isolado, validando explicitamente latencia (`p95`/`p99`), taxa de erro (`< limiar`), vazamento de memoria/conexoes e degradacao controlada sob saturacao.
- **Teste de mutacao nos módulos criticos:** rode análise de mutacao (Stryker, mutmut, PITest, cargo-mutants ou equivalente) sobre regras de negocio, calculos financeiros, authZ e parsers criticos para eliminar mutantes sobreviventes causados por assercoes frouxas.
- **Cobertura util por risco, não por vaidade:** exija cobertura de branches/condicoes e caminhos de erro nos módulos criticos, tratando linha executada sem assercao como não coberta; configure a execução de suites rapidas (unit/integracao/contrato) e pesadas (E2E/visual/carga) com budgets claros no CI.

## 2. Proibicoes (Gate de Veto)

Nas Ondas 1 e 2, aplique este gate ao escopo da onda corrente; na Onda 3 e na Passagem Final, aplique de forma integral para vetar imediatamente:

- **Test slop e assercoes vazias:** testes que apenas executam código sem assercao real (`expect(true).toBe(true)`, `toBeDefined()` genérico, `assert result is not None` sem validar valor/efeito) ou que espelham a propria formula do código de produção para sempre passar.
- **Desativacao ou mascaramento de falhas:** `.skip`, `.only`, `xit`, `xdescribe`, `@pytest.mark.skip`, `@Ignore`, `t.Skip()` sem issue/bloqueio factual comprovado, `|| true` em scripts de teste ou `try/catch` engolindo exceções de assercao.
- **Sleep arbitrario e espera fixa:** `sleep()`, `setTimeout`, `waitForTimeout`, `Thread.sleep` usados para sincronizar estado assincrono ou UI em vez de polling deterministico/espera por condição real.
- **Mock do proprio SUT ou excesso de mocks:** mockar a unidade, regra de negocio ou query sob teste (testando apenas que o mock retornou o que foi configurado) ou substituir banco/integracao real por stubs que mascaram erros de schema, SQL ou serializacao.
- **Flake ignorado ou mascarado:** mascarar teste instavel apenas elevando `retries` no CI sem corrigir condição de corrida, vazamento de estado, clock solto ou dependência de ordem.
- **Cobertura cosmetica e snapshots sem revisão:** inflar percentual de cobertura testando getters triviais/constantes ou aprovar snapshots gigantes/visuais sem revisão do diff, sem mascarar dados volateis ou contra ambiente de producao.

## 3. Matriz Obrigatória de Validação e Invariantes

Valide o projeto nos cenarios aplicaveis da matriz abaixo (registrando `NA` com prova objetiva quando um bloco não existir no repositorio):

| Cenario | Condição / Escopo | Ferramenta | Alvo de Medicao |
|---|---|---|---|
| Unitario e determinismo | Módulos criticos, bordas, erros e ordem aleatoria (`shuffle`) | Runner unitario (Vitest/Jest/Pytest/Go/JUnit) | 100% verde, zero erro de ordem, zero `sleep` ou rede real |
| Integração e contratos | Persistencia local/emulador/Testcontainers + schemas API/eventos | Suite integração + validador OpenAPI/Pact/schema | 100% verde em ambiente isolado, zero quebra silenciosa de contrato |
| E2E e regressao visual | Fluxos criticos de usuário + telas-chave em viewports fixos | Playwright / Cypress + diff visual | 100% verde em execução repetida (`>= 3x`), zero seletor fragil, diff visual controlado |
| Mutacao e cobertura util | Módulos de regra de negocio/authZ/calculo crítico | Stryker / mutmut / PITest + relatorio de branches | Queda comprovada de mutantes sobreviventes e cobertura de erro/branch sem test slop |
| Carga e resiliencia (quando aplicavel) | Endpoints/fluxos criticos sob rampa e pico controlado | k6 / Artillery / Locust em ambiente isolado | SLOs de `p95`/`p99` e taxa de erro dentro do alvo, zero erro 5xx inesperado |

Invariantes mensuraveis obrigatorias:

1. **Zero falsos verdes:** toda assercao válida comportamento/estado/contrato real e falha de forma comprovada quando o comportamento esperado e quebrado (mutacao ou verificação negativa).
2. **Isolamento e repetibilidade (`3/3`):** a suite passa em execução limpa, em ordem aleatoria (quando suportado) e em `>= 3` rodadas consecutivas nos testes assincronos/E2E sem flake nem dependência de estado residual.
3. **Zero proibicoes da Seção 2:** `0` ocorrencias de `.skip`/`.only` não justificados, `waitForTimeout`/`sleep` sincronizando estado, mock do SUT, assercoes vazias ou chamadas a producao.
4. **Contratos e bordas protegidos:** 100% dos endpoints/eventos/modulos criticos mapeados possuem testes positivos, negativos e de limite validando schema e códigos de erro.
5. **Pipeline reproduzivel e dentro do budget:** comandos exatos de execução rápida e completa documentados e validados no CI/ambiente local com exit code `0`.

## 4. Trabalhadores (Escala Base de 10 Subagentes)

Herdam integralmente a Seção 3 de `SKILL.md` (papeis separados, escala adaptativa e contrapesos). Deltas e objetivos refinados de cada trabalhador:

1. **Trabalhador 1 - Mapeador de QA e Superficie Testavel (somente leitura):**
   - Objetivo refinado: mapear stack de testes, comandos existentes, pipelines de CI, fluxos criticos, contratos de API/eventos, lacunas de piramide, fontes de nao-determinismo e blocos ativos (`objetivo_refinado` e `blocos_ativos`).
   - Saída: `inventario_qa.md` com `arquivo:linha`, suites atuais, tempo medio, dependências externas e mapa de risco por modulo.
2. **Trabalhador 2 - Questionador de Risco, Flakes e Falsos Verdes (somente leitura):**
   - Objetivo refinado: ler `inventario_qa.md` e `baseline_onda0.md` e formular perguntas diagnosticas fechadas (`SIM/NAO`), incluindo checagens obvias de senso comum (ex.: "Se o calculo principal retornar valor invertido, algum teste atual falha?", "Se rodarmos a suite em ordem aleatoria ou sem internet, ela continua verde?", "Se um campo obrigatório sumir da resposta da API, algum teste de contrato bloqueia o merge?").
   - Saída: `perguntas_qa.md` com critério binario objetivo e alvo `arquivo:linha` (ou `AUSENTE`).
3. **Trabalhador 3 - Auditor de Unit, Integração e Contrato (QA / SDET, somente leitura):**
   - Objetivo refinado: responder as perguntas de `perguntas_qa.md` no seu escopo e auditar `snap_{N-1}/` quanto as Seções 1.1, 1.2 (contratos) e 1.3 (mutacao/cobertura util), apontando test slop, mocks do SUT, falta de testes negativos/borda, acoplamento de estado, ausência de contratos e mutantes triviais não cobertos.
   - Saída: relatorio priorizado com `arquivo:linha` e evidência objetiva.
4. **Trabalhador 4 - Auditor de E2E, Visual e Carga (QA Visual / SDET, somente leitura):**
   - Objetivo refinado: responder as perguntas de `perguntas_qa.md` no seu escopo e auditar `snap_{N-1}/` quanto a seletores frageis, `sleep`/`waitForTimeout`, flakes por corrida, dependência de ambiente externo, configuração de regressao visual (fontes/animacoes/mascaras), cobertura de jornadas criticas, cenarios de carga/SLO e gargalos de CI.
   - Saída: relatorio priorizado com `arquivo:linha` e evidência objetiva.
5. **Trabalhador 5 - Tribunal dos Trabalhadores Pre-Edicao: Advogados RED e BLUE Isolados -> Juiz Imparcial (SDET / Reviewer, somente leitura):**
   - Objetivo refinado: operar RED e BLUE em isolamento estrito sobre o plano da onda consolidado a partir de T2, T3 e T4 contra `inventario_qa.md` e `perguntas_qa.md` (RED ataca planos que introduzam mocks excessivos, cobertura cosmetica, `sleep`, E2E redundante para regra unitaria ou alteração silenciosa de comportamento de produção sem justificativa; BLUE defende a estrategia solida de cobertura e testes preservaveis), entregando as provas ao Juiz Imparcial.
   - Saída: veredito do Juiz Imparcial (`APROVADO` ou `VETADO`) com prova técnica por item.
6. **Trabalhador 6 - Aplicador de Testes Unit, Integração e Contrato (SDET, escrita isolada em `work_qa/`):**
   - Objetivo refinado: implementar/refatorar helpers deterministicos (factories, clocks, isolamento de DB/emulador), testes unitarios, testes de integração, testes de contrato (schema/API/eventos) e matar mutantes sobreviventes nos módulos criticos, em arquivos disjuntos de T7.
   - Saída: suites unit/integracao/contrato limpas, isoladas e verificaveis em `work_qa/`.
7. **Trabalhador 7 - Aplicador de E2E, Visual e CI (SDET / QA Visual, escrita isolada em `work_qa/`):**
   - Objetivo refinado: implementar/refatorar testes E2E criticos com seletores semanticos e esperas deterministicas, baselines de regressao visual com animacoes desabilitadas/mascaras, scripts de carga com SLOs (quando aplicavel) e organizacao de jobs/scripts de QA no CI, em arquivos disjuntos de T6.
   - Saída: suites E2E/visual/carga e configuração de execução em `work_qa/`.
8. **Trabalhador 8 - Verificador Deterministico (SDET / QA, execução):**
   - Objetivo refinado: executar em `snap_0/` (Onda 0 -> `baseline_onda0.md`) e em `work_qa/` / `snap_final*` (`validacao_onda.md`) toda a matriz aplicavel: unit (com ordem aleatoria quando suportado), integração em emulador/DB local, contrato, E2E/visual repetido (`>= 3x` para prova anti-flake), mutacao nos módulos criticos, carga (quando aplicavel) e varredura estatica por proibicoes da Seção 2 (`.skip`, `.only`, `waitForTimeout`, `sleep`, assercoes vazias). Se o repositorio não possuir ferramenta de mutacao (`Stryker`/`mutmut`), carga (`k6`/`Locust`), ou o sandbox bloquear browser/Playwright/Testcontainers/Docker, execute os gates locais disponiveis, valide configs estaticamente e registre `NA` ou `Pendencias Humanas` para execução externa. Em `package.json`, T6 edita na Onda 1 (ou em `Onda Unica`, T7 atua sequencialmente após T6).
   - Saída: comandos exatos, exit codes, tempos, métricas (cobertura de branches, score de mutacao, taxa de flake, `p95`/`p99`) e logs brutos.
9. **Trabalhador 9 - Tribunal dos Trabalhadores Pos-Edicao: Advogados RED e BLUE Isolados -> Juiz Imparcial (Reviewer / SDET / QA, leitura isolada, somente leitura):**
   - Objetivo refinado: auditar com RED e BLUE isolados (proibido ler justificativas de T6/T7 ou o dossie um do outro) exclusivamente diffs fatiados (`snap_{N-1}` vs `work_qa`, ou `snap_0` vs `<snap_final | snap_final_vK>` na passagem final), `baseline_onda0.md`, `validacao_onda.md` e pendencias humanas; RED aplica os 3 ataques obrigatorios (borda, erro e contrato), BLUE defende cobertura/testes validos e o Juiz Imparcial (iniciando em `VETADO`) veta qualquer violacao da Seção 2 ou alteração indevida em código de producao.
   - Saída: veredito do Juiz Imparcial (`APROVADO` ou `VETADO`) com prova de `arquivo:linha` ou trecho de log.
10. **Trabalhador 10 - Consolidador (somente leitura):**
    - Objetivo refinado: confrontar `baseline_onda0.md`, `validacao_onda.md`, veredito de T9 e pendencias humanas para decidir promocao de snapshot, rollback, onda corretiva ou encerramento final no formato `alvo -> evidencia/metrica -> decisao`.
    - Saída: decisão da onda e relatorio final conforme a Seção 6.

## 5. Fluxo em Ondas (Deltas do Dominio)

Herda integralmente o pipeline de snapshots (`snap_0/`, `work_qa/`, `snap_N/`, `snap_final/`, `snap_final_vK/`), rollback, passagem final imparcial e estados de parada das Seções 4 e 6 de `SKILL.md`. Deltas especificos de QA por onda:

0. **Onda 0 - Baseline e Diagnóstico (somente leitura em `snap_0/`):** T1 produz `inventario_qa.md` (definindo `objetivo_refinado` e `blocos_ativos`); T8 gera `baseline_onda0.md` medindo status atual, tempo, cobertura de branches, flakes em repeticao e ocorrencias da Seção 2; T2 produz `perguntas_qa.md` (incluindo checagem anti-bajulacao sobre metas irreais do pedido); T3 e T4 auditam `snap_0/` respondendo as perguntas e listando lacunas priorizadas.
1. **Onda 1 - Fundacao Deterministica, Unitario e Contratos:** T6 corrige infraestrutura de teste (factories, clock, isolamento de DB/emulador, remoção de test slop/mocks do SUT) e fecha lacunas de testes unitarios, integração e contratos de API/eventos; T7 prepara configuração deterministica de runner E2E/visual e scripts de CI sem mascarar flakes.
2. **Onda 2 - E2E Criticos, Regressao Visual e Carga:** T7 implementa/estabiliza jornadas E2E criticas, regressao visual controlada e cenarios de carga com SLOs (quando aplicavel); T6 fecha integracoes restantes e bordas descobertas durante os fluxos ponta a ponta.
3. **Onda 3 - Mutacao, Anti-Flake (`3/3`) e Endurecimento Final:** T6 elimina mutantes sobreviventes e reforca caminhos de erro/branch nos módulos criticos; T7 válida repeticao `>= 3x` de E2E/visual sem `retries` mascaradores e trava os gates obrigatorios no CI; T8 executa 100% da matriz e das 5 invariantes antes da revisão imparcial de T9; na Passagem Final sem edicoes novas em `snap_final/`, reaproveite `validacao_onda.md` e dispare apenas `T9 + T10` (`SKILL.md` Seção 4), reexecutando T8 apenas em Ondas Corretivas (`snap_final_vK/`).

**Delta de dominio sobre código de produção:** se um teste revelar bug real no código de produção que impeca a validação, apenas **T6** pode aplicar ajustes triviais de testabilidade (ex.: injecao de clock/dependencia) se autorizado no plano de T5 (nunca T7 em paralelo); defeitos funcionais amplos devem ser registrados como achado/pendencia para `references/workers-debug.md` sem mascarar a assercao.

## 6. Formato Obrigatório de Entrega

```markdown
# Resultado Testes e QA: <APROVADO | PRONTO_COM_PENDENCIAS_HUMANAS | PARADA_SOLICITADA | TETO_ATINGIDO>

- Snapshot final: `<snap_final | snap_final_vK>`
- Objetivo refinado (`objetivo_refinado`): <escopo exato e blocos ativos validados>
- Escala utilizada: <N> trabalhadores
- Ondas executadas: <Onda 0, Onda 1..3 | Onda Unica>, Passagem Final
- Rollbacks registrados: <quantidade>
- Passagem final imparcial (T8, T9 e T10): <LIMPA | PENDENTE | REPROVADA>

## Comparativo Contra `baseline_onda0.md`

- Unitario e integracao: <antes -> depois (total, falhas, ordem aleatoria, tempo)>
- Contratos de API/eventos: <antes -> depois>
- E2E e regressao visual: <antes -> depois (estabilidade 3/3, seletores, diffs)>
- Mutacao e cobertura util (branches/erros): <antes -> depois>
- Carga e SLOs (quando aplicavel): <antes -> depois (p95, p99, taxa de erro) | NA>

## Matriz de Validacao e Invariantes

| Cenario | Comando Executado | Exit Code | Metrica / Evidencia | Status |
|---|---|---|---|---|

- Invariantes (1 a 5): <5/5 aprovadas ou detalhamento objetivo>

## Verificacao de Proibicoes (Secao 2)

- `.skip`/`.only` injustificados, `sleep`/`waitForTimeout`, assercoes vazias, mock do SUT, flake mascarado e chamadas a producao: <0 ocorrencias>

## Alteracoes Aplicadas

- `<arquivo>` -> `<evidencia/metrica>` -> `<decisao/resultado>`

## Pendencias Humanas (se houver)

- <Nenhuma | `alvo` | evidencia objetiva | acao requerida>
```
