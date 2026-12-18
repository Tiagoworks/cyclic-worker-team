# Referência: Debug em Ciclos e Tribunal Adversarial (Zero Bugs)

Aplique estas regras em conjunto com `SKILL.md` para cacar, reproduzir, auditar e zerar bugs em código, app, API ou infraestrutura (para caca exaustiva por tela renderizada, use `references/workers-bugs-visuais.md`).

## 1. Pre-Condicao Obrigatória (Lei de Ferro)

Proibido editar código de produção antes de cumprir na ordem:

1. Reproduzir a falha com Briefing MRE (entrada exata, esperado vs. atual, comando deterministico único) e `arquivo:linha`.
2. Executar Backward Tracing na call stack até a origem do dado ou estado invalido.
3. Formular 2 a 4 hipoteses concorrentes em modo somente leitura, testar pelo menor custo e registrar hipoteses descartadas.
4. Criar e travar o teste que falha (Red) via `SDET` (`Frozen-Test TDD`).

Proibido remendo de sintoma (`if (!x) return;`, `try/catch` vazio ou catch genérico devolvendo fallback silencioso).

## 2. Modos de Descoberta

- **Modo A (1 arquivo / bug isolado):** usar Repo Map (AST) e recorte cirurgico de `± 10` linhas + votacao AST antes do patch mínimo, mantendo Lei de Ferro, `SDET` e Filtro Imparcial.
- **Modo B (Tribunal Adversarial Cego, auditoria media/grande antes de editar):**
  1. **Trilha RED (10 ciclos sequenciais acumulativos):** Advogados do Diabo RED (*QA*, *Reviewer*, *Pentester*, *Bug Hunter*, *Red Teamer*) acumulam apenas bugs, race conditions, falhas de segurança e quebras em `tribunal_red_dossie.md`.
  2. **Trilha BLUE (10 ciclos sequenciais acumulativos, isolada da RED):** Advogados do Diabo BLUE (*Programador Senior*, *Arquiteto*, *Blue Teamer*) registram o que esta solido e riscos pela lente construtiva em `tribunal_blue_dossie.md` (proibido ler `tribunal_red_dossie.md`).
  3. **Banca de 10 Juizes Simultaneos:** 1 Juiz deduplicador global + 9 Juizes especialistas cruzam os dossies, ranqueiam convergencias independentes, descartam falsos positivos/parciais e entregam a Matriz em Ondas (`Onda 1 P0`, `Onda 2 P1`, `Onda 3 P2/P3`) antes da edicao.

## 3. Equipe, Higiene de Contexto e Parada

- **Baseline (Ciclo 1):** congelar `objetivo_refinado` (`meta_resultado_esperado`, `escopo_in`, `escopo_out`, `invariantes`, `metricas_alvo`, `criterio_binario_pronto`) em `ledger.md` e gerar `baseline_onda0.md` em `snap_0/`.
- **Equipe:** Cacadores/Auditores (*QA*, *Reviewer*, *Pentester*, *Bug Hunter*, *Red Teamer*) + Questionador de Hipoteses (perguntas binarias pre-MRE) + Corretores (arquivos disjuntos) + Oraculo `SDET` + Tribunal dos Trabalhadores (RED/BLUE isolados + Juizes Imparciais).
- **Meta de parada (`M`):** `40` ciclos limpos consecutivos (`40/40`) em projetos medios/grandes, ou `3` a `5` em módulo pequeno. Qualquer bug novo ou edição zera `clean_streak = 0`. Proibido encerrar como `APROVADO` com bug aberto.
- **Higiene (`1 bug critico = 1 sessao limpa`):** ao atingir **60% da janela**, **`> 15` chamadas de ferramenta**, **`> 400` linhas de log** ou **2 falhas seguidas**, gravar `handoff_<ID>.md` e reiniciar em instancia limpa.

### Contrato de Saída dos Cacadores

```markdown
- ID: BUG-XXX
- Titulo: <QA | Reviewer | Pentester | Bug Hunter | Red Teamer>
- Localizacao: caminho/arquivo:linha (ou origem -> destino)
- Disparo (MRE): entrada exata, estado e comando deterministico
- Causa raiz: origem via Backward Tracing
- Impacto observavel: crash, corrupcao, bypass, leak ou regressao
- Severidade: Critica | Alta | Media | Baixa
```

### Mutacao Dinamica (Busca Sem Resultados ou `< 10` Bugs)

Se um ciclo retornar **zero bugs (sem provar a meta)** ou **`< 10` bugs novos**, não repetir a mesma busca nem contar como ciclo limpo sem mutar a estrategia:

1. Trocar leitura manual por detectores deterministicos (AST, tree-sitter, regex estruturado, cruzamento de schemas, rotas, contratos, enums e tipos).
2. Auditar fronteiras entre camadas (`frontend <-> backend <-> banco/rules <-> workers <-> clientes nativos <-> CI/build`).
3. Rotacionar títulos (*QA -> Reviewer -> Pentester -> Bug Hunter -> Red Teamer*) e lentes: concorrencia/TOCTOU, cancelamento/timeouts/memoria, seguranca/auth/replay, offline/retries/idempotencia, contratos/`null` vs `undefined`, datas/fuso/precisao, UI (*altera -> ve a tela com foco no local*) e auditoria reversa/*over-mocking*.

## 4. Esteira Operacional em 6 Camadas

1. **SAST, Fuzzing e Z3:** rodar CodeQL/Semgrep com reachability (triagem LLM apenas com prova no código), scripts AST/regex, fuzz targets com ASan/UBSan + variant analysis, e solver Z3/SMT para invariantes criticas.
2. **RCA e Runtime:** Questionador binario pre-MRE, Repo Maps (AST) + recorte `± 10` linhas, Debug Mode (logs NDJSON temporarios removidos antes da promocao), Chrome DevTools MCP e Playwright MCP. Acionar PDB/DAP/DebugMCP somente no gatilho **`debug(5)`** (após 5 falhas iniciais). Em toda edição com impacto visual: **altera -> renderiza -> inspeciona screenshot/DOM com foco no local alterado** antes da proxima edicao.
3. **Oraculo `SDET`:** `Frozen-Test TDD` (`chmod 444`, `:ro` ou SHA-256/`git diff` com `exit 2`) antes do patch; combinar **PBT + EBT** (Hypothesis/fast-check/QuickCheck + exemplos); gerar `Catching JiTTests` no diff.
4. **Patch e Checkpoints:** 1 arquivo -> `± 10` linhas + votacao AST + patch mínimo; multi-arquivo/complexo -> 2 a 3 candidatos (`Best-of-N` ou busca em arvore) com selecao deterministica; checkpoint antes de cada lote em `work_fix/`; `git bisect` semantico em regressoes; reset com `handoff_<ID>.md` no limite de contexto/falhas.
5. **Portoes (`exit 2`), Mutacao e Filtro:**
   - **Diff Gate (`exit 2`):** vetar alteração em teste travado, remocao/enfraquecimento de `assert`/`expect`, `.skip`/`xit`, `jest -u`, `@ts-ignore`/`eslint-disable`/`any`, `try/catch` vazio ou genérico com fallback silencioso (*swallowed error*), *over-mocking* excessivo e log residual.
   - **Suite e Mutacao:** build, typecheck, lint, suite completa 100% verdes + Mutation Testing (Stryker/Mutmut/Gremlins) nas linhas alteradas.
   - **Filtro Imparcial:** RED e BLUE isolados + Juiz Imparcial avaliam diff fatiado (`<= 300` linhas), logs e screenshots brutos; inicia em `VETADO` e exige 3 ataques concretos antes de `APROVADO`.
   - **Cross-Model (`add, don't overrule`):** segundo modelo opcional soma recall sem poder de veto sobre bugs provados.
6. **Produção e Flakes:** correlacionar deploys, traces OpenTelemetry (incluindo MCP) e feature flags; usar live debuggers read-only com redacao de PII e TTL; reexecutar testes novos/suspeitos até 10x contra flakes.

## 5. Promocao e Entrega

Promover `work_fix/` para `snap_N/` e `snap_final/` somente com 100% dos portoes aprovados e zero bugs abertos:

```markdown
# Resultado Debug em Ciclos: <APROVADO | PRONTO_COM_PENDENCIAS_HUMANAS | PARADA_SOLICITADA | TETO_ATINGIDO>

- Snapshot final: `<snap_final | snap_final_vK>`
- Meta alcancada: <resumo>
- Ciclos executados: <total> (sequencia limpa final: <clean_streak>/<M>)
- Validacao deterministica: <build, typecheck, lint, testes, mutacao e inspecao visual se UI>

## Bugs Corrigidos e Evidencias

- `<ID>` | `<Severidade>` | `<arquivo:linha>` | Causa raiz: <resumo> | Teste SDET travado: <status> | Filtro Juiz: <aprovado>

## Pendencias Humanas ou Bloqueios (se houver)

- `<ID | Nenhuma>` | `<motivo objetivo e acao requerida>`
```
