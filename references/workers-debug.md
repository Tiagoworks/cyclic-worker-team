# Referencia: Debug em Ciclos (Zero Bugs)

Aplique estas regras em conjunto com `SKILL.md` sempre que a tarefa for cacar, reproduzir, corrigir ou zerar bugs em software.

## 1. Pre-Condicao Obrigatoria (Lei de Ferro)

Nenhum agente edita codigo de producao antes de cumprir tres requisitos na ordem:

1. Reproduzir a falha com um MRE (Minimal Reproducible Example) ou provar o disparo concreto em `arquivo:linha`.
2. Identificar a causa raiz via Backward Tracing na call stack (subir do ponto da excecao ate a origem do dado ou estado invalido).
3. Travar um oraculo de verificacao que falhe com o bug presente (Red).

Corrigir o sintoma onde a excecao estoura (ex.: `if (!x) return;` ou `try/catch` vazio) e proibido porque mascara corrupcao silenciosa de estado.

## 2. Dimensionamento da Equipe e Regra de Parada

- **Objetivo Refinado e Baseline (Ciclo 1):** antes de despachar os Cacadores, instrua o Explorador/Mapeador a propor e congele o `objetivo_refinado` (`escopo_in`, `escopo_out`, `invariantes`, `metricas_alvo`, `criterio_binario_pronto`) no topo do `ledger.md`; em seguida, execute o Oraculo/Verificador em `snap_0/` gerando `baseline_onda0.md`.
- **Padrao para projetos medios/grandes:** 8 Cacadores (somente leitura) + Questionador de Hipoteses (somente leitura) + 2 Corretores (escrita em arquivos disjuntos) + Oraculo/Gatekeeper + Advogado do Diabo Pos-Edicao (auditoria imparcial).
- **Padrao para modulo critico isolado:** reduza proporcionalmente (minimo 1 Explorador + 1 Questionador de Hipoteses + 1 Oraculo + 1 Corretor + 1 Advogado do Diabo Pos-Edicao), mantendo a separacao estrita entre quem investiga, quem formula a pergunta diagnostica, quem trava o teste, quem edita o codigo e quem audita o diff.
- **Questionador de Hipoteses (somente leitura):** atue antes do MRE e de qualquer patch, formulando perguntas diagnosticas binarias de causa-efeito, inclusive obvias e fundamentais de senso comum (ex.: "Ao apagar a conta, o historico e excluido?"), cuja resposta no codigo ou no runtime defina objetivamente se o bug existe ou nao.
- **Meta de parada (`M`):** `40` ciclos limpos consecutivos (`40/40`) em projetos medios/grandes, ou `3` a `5` ciclos limpos em modulo critico isolado (ou ordem explicita do usuario). Qualquer bug novo verificado zera o contador.
- **Limiar da regra adaptativa:** `< 10` bugs novos verificados no ciclo.

### Contrato de Saida dos Cacadores

Cada achado enviado ao Orquestrador deve conter todos os campos abaixo; achados incompletos ou especulativos sao descartados antes de alterar `clean_streak`:

```markdown
- ID: BUG-XXX
- Localizacao: caminho/arquivo:linha (ou par origem -> destino em bugs de fronteira)
- Disparo (MRE): entrada exata, estado e comando deterministico que reproduz
- Causa raiz: origem real do defeito via Backward Tracing
- Impacto observavel: crash, corrupcao de dados, bypass, leak ou regressao
- Severidade: Critica | Alta | Media | Baixa
```

### Escalonamento Adaptativo (`< 10` Bugs no Ciclo)

Sempre que um ciclo retornar menos de 10 bugs novos verificados, execute obrigatoriamente os tres ajustes antes do proximo ciclo:

1. **Detectores deterministicos:** substitua leitura manual por scripts AST, tree-sitter, regex estruturado e cruzamento automatico de schemas, rotas, contratos, queries, enums e tipos.
2. **Auditoria de fronteiras:** audite interfaces entre camadas (`frontend <-> backend <-> banco/regras <-> workers <-> clientes nativos <-> CI/build`) em vez de arquivos isolados.
3. **Rotacao adversarial:** distribua entre os cacadores lentes nao repetidas (ao esgotar as 8 lentes unicas antes de `40/40`, reinicie combinando pares de lentes x novas fronteiras/modulos) dentre:
   - Concorrencia, race conditions e TOCTOU.
   - Cancelamento em voo, timeouts, vazamento de memoria, listeners e timers.
   - Seguranca, auth, bypass, replay e sanitizacao de entradas.
   - Fluxos de erro, modo offline, restart abrupto, retries e idempotencia.
   - Divergencia de contratos, schemas, enums, serializacao e `null` vs `undefined`.
   - Datas, fusos horarios, locale, precisao numerica e arredondamento.
   - UI, acessibilidade, estados presos de carregamento e responsividade (toda correcao que altere tela/UI exige renderizacao no Sandbox via Playwright + captura de screenshot apos editar).
   - Auditoria reversa das correcoes promovidas no snapshot anterior e deteccao de assercoes fracas (test slop).

## 3. Esteira Operacional em 6 Camadas

Execute as camadas aplicaveis em cada ciclo, restringindo o espaco de erro com ferramentas deterministicas antes de gastar contexto de raciocinio:

### Camada 1 - SAST, Fuzzing e Verificacao Simbolica

- Rode SAST com analise de fluxo e reachability (CodeQL, Semgrep ou equivalente da stack) e use IA apenas para triagem de falsos positivos com prova no codigo.
- Rode scripts AST/regex customizados para invariantes proprias do projeto.
- Em parsers, uploads, C/C++ ou entradas nao confiaveis, crie fuzz targets com sanitizers (ASan/UBSan) e aplique variant analysis em modulos irmaos.
- Em invariantes criticas de aritmetica, limites, permissoes ou concorrencia, aplique "Neural-Perceives, Symbolic-Decides": traduza a logica para restricoes formais e delegue o veredito ao solver Z3/SMT.

### Camada 2 - RCA e Evidencia de Runtime

- **Questionador de Hipoteses (criterio binario pre-MRE):** antes de construir o MRE ou propor patch, formule para cada suspeita uma pergunta diagnostica binaria de causa-efeito cuja resposta verificavel no codigo ou no runtime defina se o bug existe ou nao (ex.: "Se o evento X chegar antes da inicializacao Y, o estado Z e gravado sem validacao?"). Suspeitas pre-MRE levantadas pelos Cacadores passam primeiro pelo Questionador antes de virar achado completo com MRE/Causa raiz (suspeitas sem pergunta binaria refutavel nao avancam para MRE nem para edicao).
- Em modo somente leitura (Plan Mode), liste 2 a 4 hipoteses concorrentes com o teste mais barato para distinguir cada uma e registre hipoteses descartadas para impedir retorno em circulos.
- Forneca recortes cirurgicos aos subagentes usando Repo Maps (assinaturas via tree-sitter/AST) e localizacao hibrida (cobertura/SBFL + navegacao dirigida por funcao), evitando despejar arquivos extensos inteiros no contexto.
- Para bugs de estado, assincronismo ou UI, colete prova viva de runtime:
  - **Debug Mode:** injete logs estruturados temporarios (ex.: NDJSON) com marcador unico, reproduza o fluxo, leia os valores reais, aplique o patch minimo e remova 100% da instrumentacao antes da promocao.
  - **Debuggers reais (PDB / DAP / DebugMCP):** acione breakpoints condicionais, logpoints sem pausa e inspecao de variaveis (com redacao de segredos) apos falhas iniciais de investigacao (apos 2 tentativas iniciais sem reproducao), evitando desperdicio de tokens em bugs triviais.
  - **Browser / E2E:** use Chrome DevTools (source maps, console, network, heap snapshots) e Playwright pela arvore de acessibilidade durante a investigacao (RCA), sem dispensar a captura de screenshot e inspecao visual obrigatorias apos edicao de tela/UI (`SKILL.md` Secao 4).

### Camada 3 - Oraculo Blindado (Frozen-Test TDD e PBT)

- **Frozen-Test TDD:** crie o teste de regressao, execute e confirme a falha exata (Red), depois trave mecanicamente o arquivo de teste (`chmod 444`, mount `:ro` ou verificacao SHA-256 / `git diff` no gate) antes de liberar o Corretor para o Green.
- **Property-Based Testing (PBT):** complemente testes de exemplo com geradores de propriedades e shrinking automatico (Hypothesis, fast-check ou QuickCheck) para expor casos de borda.
- **Catching JiTTests:** em diffs criticos, gere testes efemeros direcionados ao diff para comprovar ausencia de regressao frente ao snapshot anterior.

### Camada 4 - Patch, Refinamento e Checkpoints

- **Bugs em 1 arquivo:** execute localizacao hierarquica -> patch minimo no escopo exato -> validacao.
- **Bugs complexos ou multi-arquivo:** gere 2 a 3 candidatos independentes de patch (Best-of-N ou busca em arvore) e selecione o vencedor por execucao deterministica, sem insistir em trajetoria viciada.
- **Checkpoints e regressao historica:** salve checkpoint antes de cada lote em `work_fix/` para rollback limpo; em regressoes historicas, combine `git bisect` com analise semantica dos commits candidatos.
- **Reset por limite de falhas:** ao atingir 2 falhas seguidas no mesmo bug ou acumular `> 400` linhas de log no contexto, grave `handoff_<ID>.md` e substitua o Corretor por uma instancia limpa.

### Camada 5 - Portoes Deterministicos, Mutacao e Auditoria

Antes de promover `work_fix/` (derivado de `snap_{N-1}/`) para `snap_N/`, execute todos os portoes abaixo:

1. **Diff Gate anti-Reward-Hacking e anti-Symptom-Patching:** reprove o lote (`exit 2`) se o diff contiver qualquer item abaixo:
   - Modificacao em arquivo de teste travado.
   - Remocao ou enfraquecimento de `assert`/`expect`, adicao de `skip`/`xit`/`@pytest.mark.skip`, `jest -u`/`--update-snapshots`, `@ts-ignore`/`@ts-nocheck`/`eslint-disable` sem justificativa ou degradacao de tipos para `any`.
   - `try/except` ou `try/catch` generico silencioso, guarda defensiva generica mascarando dado corrompido ou special-casing restrito ao input do teste.
   - Mocks novos que substituam o proprio codigo sob teste.
   - Logs temporarios residuais de Debug Mode.

   ```bash
   # Exemplo de verificacao de Diff Gate entre diretorios de snapshot isolados (adaptar para diff -ruN se nao houver git)
   # Comparar estado pos-Camada 3 (apos Oraculo travar os testes) contra work_fix
   (git diff --no-index --name-only work_fix_oracle work_fix || true) | grep -E '((^|/)test_[^/]+\.py|_test\.go|(test|spec)\.)' && exit 2
   (git diff --no-index -U0 snap_{N-1} work_fix || true) | grep -E '^\+.*(@ts-ignore|@ts-nocheck|eslint-disable|\.skip\(|xit\(|pytest\.mark\.skip|except[[:space:]]*:[[:space:]]*$|except[[:space:]]+Exception.*pass|catch[[:space:]]*\([^)]*\)[[:space:]]*\{[[:space:]]*\}|DEBUG_TEMP|__DEBUG_PROBE__)' && exit 2
   ```

2. **Suite completa:** build, typecheck, lint e todos os testes 100% verdes.
3. **Mutation Testing no diff:** rode Stryker (JS/TS), Mutmut (Python) ou Gremlins (Go) nas linhas alteradas quando disponivel, garantindo que mutantes sejam mortos pelas assercoes.
4. **Auditoria Imparcial Pos-Edicao (`SKILL.md` Secao 4):** audite como Advogado do Diabo Pos-Edicao apenas o diff fatiado (`snap_{N-1}` vs `work_fix`) e logs brutos sem ler justificativas dos Corretores, partindo de `VETADO` e exigindo 3 ataques concretos antes de emitir `APROVADO`.
5. **Segunda opiniao Cross-Model opcional para cacadores ("add, don't overrule"):** ao usar um segundo modelo como cacador extra para ampliar recall na Camada 1/2, some novos bugs reais encontrados sem revogar achados verificados nem o poder de veto do Advogado do Diabo Pos-Edicao.

### Camada 6 - Producao, Observabilidade e AI SRE

Quando o sistema operar em producao ou staging ativo:

- Correlacione deploys, traces e metricas em multiplos hops para localizar o servico que realmente originou a falha.
- Use live debuggers nao-bloqueantes (logpoints e snapshots condicionais com redacao automatica de PII e TTL) quando o bug ocorrer apenas sob concorrencia real.
- Padronize traces com OpenTelemetry (incluindo chamadas de ferramentas/MCP) e registre variantes de feature flags.
- Reexecute testes novos ou suspeitos ate 10 vezes para separar regressao real de teste flaky antes de contabilizar ciclo limpo.

## 4. Criterio Binario de Promocao (`work_fix/` -> `snap_N/` e `snap_final/`)

Promova `work_fix/` para `snap_N/` somente se todas as condicoes forem verdadeiras (e, ao atingir `40/40` ou ordem explicita de encerramento, promova o ultimo `snap_N/` valido para `snap_final/` e execute a Passagem Final em revisao imparcial sobre o diff `snap_0` vs snapshot final vigente (`snap_final/` ou `snap_final_vK/`) antes de concluir):

- [ ] Todos os bugs do lote possuem evidencia verificada no `ledger.md`.
- [ ] Arquivos de teste travados permaneceram com hash identico e passam (Green).
- [ ] Diff Gate retornou `0` violacoes.
- [ ] Build, typecheck, lint e suite de testes passaram sem regressoes.
- [ ] Mutation Testing nas linhas alteradas (quando disponivel) passou.
- [ ] Advogado do Diabo Pos-Edicao aprovou o diff fatiado em revisao imparcial (`SKILL.md` Secao 4).
- [ ] `ledger.md` e `clean_streak` atualizados.

## 5. Formato Obrigatorio de Entrega

```markdown
# Resultado Debug em Ciclos: <APROVADO | PRONTO_COM_PENDENCIAS_HUMANAS | PARADA_SOLICITADA | TETO_ATINGIDO>

- Snapshot final: `<snap_final | snap_final_vK>`
- Objetivo refinado: <resumo do objetivo alcancado>
- Ciclos executados: <total> (sequencia limpa final: <clean_streak>/<M>)
- Validacao deterministica: <build, typecheck, lint, testes e mutacao>

## Bugs Corrigidos e Evidencias

- `<ID>` | `<Severidade>` | `<arquivo:linha>` | Causa raiz: <resumo> | Teste travado: <status> | Revisao imparcial: <aprovado>

## Pendencias Humanas ou Bloqueios (se houver)

- `<ID | Nenhuma>` | `<motivo objetivo e acao requerida>`
```
