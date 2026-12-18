# Referência: Arquitetura, Limpeza e Refatoracao

Execute este fluxo sempre que a tarefa envolver eliminar código morto, remover duplicacao de lógica, reduzir acoplamento entre módulos, pagar divida técnica, reorganizar pastas para manutencao por humanos e IA, quebrar god-files ou impor guardas arquiteturais em CI.

**Redirecionamentos criticos:** bugs pontuais -> `workers-debug.md`; contratos de API/BaaS -> `workers-backend.md`; upgrades de dependências -> `sub/workers-atualizacao-versoes.md`.

## 1. Regras Tecnicas de Arquitetura, Limpeza e Manutenibilidade (Humano + IA)

Aplique todas as regras abaixo em conjunto:

### 1.1 Organizacao por Vertical Slices e Contexto Enxuto

- **Co-locacao por dominio (`features/<dominio>/`):** agrupe UI, estado, regras de negocio, clientes de API, tipos e testes da mesma funcionalidade dentro do respectivo slice vertical para que humanos e agentes de IA entendam e editem a funcionalidade inteira sem navegar por multiplas camadas dispersas.
- **Migração segura de caminhos:** antes de mover arquivos para slices, varra referências em string não rastreadas por AST (`vi.mock`/`jest.mock`, `import()` dinamico, `new Worker(new URL(...))`, Service Workers e configs de bundler/TS). Separe a movimentacao pura (`git mv` + atualização de paths/aliases) da refatoracao interna do arquivo em commits distintos para preservar `git blame`, mantendo aliases/entrypoints externos se houver consumidores fora do repositorio.
- **Nucleo compartilhado mínimo (`core/` ou `lib/`):** mantenha na camada compartilhada apenas infraestrutura transversal real (cliente HTTP, banco/storage, observabilidade, validação base, autenticação base). Proiba pastas genericas tipo `utils/` ou `helpers/` acumulando funções sem dono.
- **Limites objetivos de coesao (anti god-file):** decomponha qualquer arquivo que ultrapasse `350` LOC efetivas (excluindo tipos declarativos, testes e arquivos gerados por *codegen* deterministico registrados na *allowlist*), qualquer função com complexidade ciclomatica `> 15` ou qualquer módulo que misture multiplas responsabilidades/camadas, preferindo retorno antecipado (*early return*) em vez de aninhamento profundo.

### 1.2 Fronteiras de Módulo, Dependências e Contratos Publicos

- **Dependência unidirecional e zero ciclos:** garanta que dependências apontem do dominio/feature para contratos e infraestrutura compartilhada, nunca o inverso. Proiba imports cruzados diretos entre internals de features distintas (comunique via contrato público do slice ou eventos) e elimine qualquer dependência circular.
- **Contratos publicos vs barrels nocivos (`export *`):**
  - Proiba barrel files internos com `export *` ou reexportacao indiscriminada de pastas em aplicacoes.
  - Permita apenas entrypoints explicitos de pacote declarados em `package.json` (`exports`/`main`/`bin`) e arquivos de contrato público explicito de slice (ex.: `public-api.ts` ou `index.ts` contendo exclusivamente `export { ... }` nomeado e sem `export *`).
- **Preservacao de *side-effects* e ordem de avaliacao:** antes de eliminar barrels, mover arquivos ou quebrar ciclos com import dinamico, audite `"sideEffects"` no `package.json`, ordem de importacao CSS/SCSS, *polyfills* e registros top-level (plugins, rotas, singletons). Exija importacao explicita de *side-effect* (`import './setup'`) no entrypoint quando aplicavel e validação em build de producao/E2E.
- **Guardas arquiteturais em build/CI:** codifique as regras de fronteira em verificação automatizada (`dependency-cruiser`, `import-linter`, `arch-guard` ou equivalente) executada em CI para bloquear regressoes após a refatoracao.

### 1.3 Unificacao de Código Igual (DRY / Regra dos Tres / AHA)

- **Código único para comportamento identico:** unifique funções, hooks, validadores, clientes de API, adapters de provedores (usando interface comum por provedor) e pipelines duplicados em uma única implementacao canonica.
- **Contratos unicos entre camadas e plataformas:** centralize schemas de dados, enums e DTOs (ex.: Zod, OpenAPI ou gerador de tipos/codegen) em fonte única para frontend, backend e clientes mobile, validando sincronia em CI.
- **Bloqueio de abstracao errada (Regra dos Tres / AHA):** nunca funda dois trechos que apenas parecem iguais por coincidencia ou que pertencam a dominios com evolucao independente. Se a unificacao exigir multiplos flags booleanos ou condicionais especificos por chamador, desfaca o acoplamento e prefira duplicacao controlada até emergir um terceiro caso estavel.

### 1.4 Remoção Segura de Código Morto e Divida Técnica

- **Varredura em nível de projeto:** use analisadores de grafo completo (ex.: `knip` em JS/TS, `deadcode`/`vulture` + `ruff` em Python, ou flags estritas do compilador) para identificar arquivos orfaos, exports não consumidos, dependências não usadas no manifesto, código comentado morto e supressoes (`any` injustificado, `@ts-ignore`, `# type: ignore`).
- **Proteção contra falso positivo externo ao AST:** antes de remover qualquer arquivo, export ou dependência, valide contra fontes externas ao grafo estatico: configs de Serverless/Edge (`wrangler.toml`, `serverless.yml`), scripts em `Makefile`/`Dockerfile`/workflows CI/`package.json` `bin`, plugins referenciados por string em configs de bundler/lint (`postcss`, `eslint`, `babel`) e `peerDependencies`, anotacoes nativas (`@Keep`, ProGuard/R8, `@objc`, Storyboards), arquivos de *codegen*, workers e `export type`/`declare module`. Registre exceções legitimas ou pendencias humanas em um arquivo canonico de *allowlist* versionada (config do `knip`/`vulture` com justificativa obrigatória por entrada).
- **Equivalencia funcional:** preserve comportamento observavel identico (zero mudança funcional silenciosa durante refatoracao). Remova testes unitarios apenas de código morto comprovadamente deletado e atualize caminhos de import/mock de módulos movidos sem alterar assercoes de comportamento dos fluxos ativos.

## 2. Proibicoes (Gate de Veto)

Nas Ondas 1, 2 e 3A, aplique este gate estritamente ao escopo da onda corrente; na Onda 3B, nas Ondas Corretivas e na Passagem Final, aplique de forma integral para bloquear:

- Dependências circulares, imports cruzados entre internals de features ou camadas de dominio importando UI/detalhes de transporte diretamente.
- Barrels internos com `export *`, depositos genericos (`utils/`/`helpers/` sem coesao) ou reordenacao de imports que quebre *side-effects* top-level ou cascata CSS.
- Código duplicado exercendo a mesma regra de negocio, contrato divergente entre frontend, backend e mobile sem fonte única, ou abstracao prematura cheia de flags booleanos.
- Delecao sem verificação de código sem checagem de entrypoints externos ao AST, ou permanencia de arquivos orfaos, dependências mortas, código comentado e `@ts-ignore`/`any` fora da *allowlist* versionada.
- God-files (`> 350` LOC efetivas ou função com complexidade `> 15`, exceto *codegen* deterministico na *allowlist*) ou quebra de mocks/workers/paths por movimentacao sem varredura previa.
- Mudança de comportamento funcional ou alteração de assercoes de testes ativos mascarada como refatoracao.

## 3. Matriz Obrigatória de Validação e Invariantes

Valide o repositorio e os fluxos criticos nos cenarios abaixo:

| Cenario | Condição / Perfil | Ferramenta | Alvo de Medicao |
|---|---|---|---|
| Grafo de dependências e ciclos | Arvore completa de módulos | `dependency-cruiser` / `madge` / `import-linter` / `arch-guard` | Zero ciclos circulares, zero violacoes de fronteira entre slices e camadas |
| Código morto e manifesto | Arquivos, exports, dependências e configs externas | `knip` / `vulture` / `deadcode` + checagem de entrypoints | Zero arquivos orfaos e zero exports/dependencias mortas fora da *allowlist* versionada |
| Contratos e tipagem estrita | Frontend, backend e mobile/codegen | `tsc --noEmit` / `mypy` / `pyright` / `codegen:check` | Zero erros de tipo, zero dessincronia de contratos, zero supressao injustificada |
| Duplicacao e limites de coesao | Código de negocio, adapters, god-files e slices | Detector de clones (`jscpd` >= 10 linhas ou >= 50 tokens, sem tipos/imports/fixtures) + lint de complexidade | Zero duplicacao identica (`>= 3` ocorrencias ou lógica crítica: auth, financeiro, schema, persistencia), zero arquivo `> 350` LOC efetivas / complexidade `> 15` (exceto *codegen* na *allowlist*) |
| Equivalencia funcional e runtime | Suite de testes, build de produção e E2E | Test runner + bundler build | 100% dos fluxos ativos passando sem alteração de assercoes, zero quebra de *side-effects* ou CSS order |

Execute as 5 invariantes deterministicas no estado final:

1. **Zero código morto e dependências orfas:** zero arquivos não alcancaveis, zero exports/dependencias mortas e zero código comentado/supressoes injustificadas fora da *allowlist* versionada.
2. **Grafo aciclico, fronteiras e *side-effects*:** zero dependências circulares, zero imports ilegais entre features, zero barrels internos `export *` e integridade validada de *side-effects* e ordem CSS em build de producao.
3. **Unificacao DRY/AHA e fonte única de contratos:** comportamento identico consolidado em implementacao única (sem god-abstractions cheias de flags), schemas/contratos sincronizados entre camadas e zero god-files acima dos limites objetivos (exceto *codegen* na *allowlist*).
4. **Equivalencia funcional garantida:** 100% da suite de testes ativos, checagem de tipos e build de produção aprovados sem alteração de contrato externo.
5. **Guarda automatizado em CI:** regras de fronteira, ciclos, código morto e limites de coesao registradas em scripts executaveis no repositorio.

## 4. Trabalhadores (Escala Base de 10 Subagentes)

Herdam integralmente o Envelope Autocontido, os Contratos de Saída e a Escala Adaptativa da Seção 3 de `SKILL.md` (definindo `objetivo_refinado` e `blocos_ativos` no Trabalhador 1).

1. **Trabalhador 1 - Mapeador de Topologia e Grafo (somente leitura):**
   - Entrada: `snap_0/` (Onda 0) e `snap_{N-1}/` (reexecutado antes do planejamento das Ondas 2, 3A, 3B e corretivas).
   - Saída: `inventario_arquitetura.md` listando estrutura de pastas, slices/camadas, entrypoints dinamicos/externos ao AST, *side-effects* e ordem CSS, barrels existentes, grafo de imports, contratos compartilhados e ferramentas de lint/build/test.
2. **Trabalhador 2 - Questionador de Acoplamento, Side-Effects e Contratos (somente leitura):**
   - Entrada: `inventario_arquitetura.md`, `snap_{N-1}/` e `baseline_onda0.md`.
   - Saída: `perguntas_arquitetura.md` formulando perguntas diagnosticas fechadas (com resposta objetiva `SIM`/`NAO` e evidência `arquivo:linha`), inclusive obvias de senso comum (ex.: "Se removermos este barrel ou movermos este módulo, algum import dinamico ou side-effect quebra?"), cuja resposta define objetivamente se ha risco arquitetural, ciclo oculto, quebra de *side-effect*/ordem CSS, falso positivo de entrypoint externo ao AST ou quebra de contrato ao refatorar.
3. **Trabalhador 3 - Auditor de Código Morto, Barrels, Duplicacao e Contratos (somente leitura):**
   - Entrada: `inventario_arquitetura.md`, `baseline_onda0.md`, `perguntas_arquitetura.md` e saída de `knip`/`vulture`/compilador e detector de clones.
   - Saída: lista priorizada (`arquivo:linha`) de arquivos orfaos, exports/dependencias não usadas, código comentado, supressoes `@ts-ignore`/`any`, barrels `export *`, falsos positivos ligados a entrypoints externos ao AST, lógica duplicada (Regra dos Tres / `>= 10` linhas ou lógica crítica), adapters divergentes, contratos dessincronizados e abstracoes erradas com excesso de flags.
4. **Trabalhador 4 - Auditor de Acoplamento, Ciclos e God-Files (somente leitura):**
   - Entrada: `inventario_arquitetura.md`, `baseline_onda0.md`, `perguntas_arquitetura.md` e grafo de dependencias.
   - Saída: lista priorizada (`arquivo:linha`) de dependências circulares, imports cruzados entre features, god-files (`> 350` LOC efetivas ou complexidade `> 15`, exceto *codegen* na *allowlist*), riscos de *side-effect*/CSS order e pastas `utils/` sem coesao.
5. **Trabalhador 5 - Tribunal dos Trabalhadores Pre-Edicao (filtro RED/BLUE isolado com Título Especialista em Arquitetura/Reviewer, somente leitura):**
   - Entrada: plano da onda (ou Onda Corretiva) consolidado a partir dos Trabalhadores 2, 3 e 4 + `inventario_arquitetura.md` e `perguntas_arquitetura.md`.
   - Saída: filtro RED/BLUE isolado com veredito `APROVADO` ou `VETADO` e prova técnica para qualquer risco de delecao de entrypoint externo, quebra de *side-effect*/mock/worker, abstracao prematura, quebra de contrato público ou mudança funcional disfarcada.
6. **Trabalhador 6 - Aplicador de Limpeza, Contratos e Guardas (escrita isolada em `work_arch/`):**
   - Entrada: onda aprovada da Onda 1 (remoção de código morto validado, código comentado e dependências orfas, eliminacao/justificativa de `any`/`@ts-ignore`/`# type: ignore`, consolidacao de contratos/schemas unicos mantendo reexports temporarios até a Onda 3B, e criação da *allowlist* versionada) e Onda 3B (varredura final de `knip`/`vulture` para limpar código morto/dependencias gerados pela Onda 2, remoção de reexports temporarios da Onda 1 ja migrados na 3A, delecao de barrels `export *` vazios e ativacao de guardas permanentes em CI).
   - Saída: código morto/supressoes limpos com segurança, contratos unificados e guardas arquiteturais ativos.
7. **Trabalhador 7 - Aplicador de Modularizacao, DRY e Desacoplamento (escrita isolada em `work_arch/`):**
   - Entrada: onda aprovada da Onda 2 (unificacao DRY de funcoes/adapters identicos, quebra de ciclos circulares preservando *side-effects*, movimentacao segura para vertical slices com `git mv` separado de edição e atualização de mocks/workers/paths, e decomposicao de god-files) e Onda 3A (substituicao de barrels `export *` por imports diretos ou contratos publicos nomeados `public-api.ts`, migração de todos os imports que consomem os reexports temporarios da Onda 1 para a fonte única de contratos, e ajustes finais de fronteira).
   - Saída: módulos coesos, aciclicos e padronizados sem alterar comportamento observavel.
8. **Trabalhador 8 - Verificador de Matriz Real (execução deterministica):**
   - Entrada: `work_arch/` (ou `snap_0/` na Onda 0; `snap_final/` ou `snap_final_vK/` na passagem final) e `baseline_onda0.md` (nas Ondas 1 a 3B, ondas corretivas e passagem final).
   - Saída: `baseline_onda0.md` (na Onda 0) ou `validacao_onda.md` (nas Ondas 1 a 3B, ondas corretivas e passagem final) com medicoes da matriz (escopo da onda e nao-regressao de testes/build nas Ondas 1, 2 e 3A; todas as 5 invariantes na Onda 3B, ondas corretivas e passagem final).
9. **Trabalhador 9 - Tribunal dos Trabalhadores Pos-Edicao (Advogados RED e BLUE isolados com Título Especialista em Arquitetura/Reviewer -> Juiz Imparcial, auditoria somente leitura):**
   - Entrada exclusiva: diff real (`snap_{N-1}` vs `work_arch` por onda, ou `snap_0` vs `snap_final`/`snap_final_vK` na passagem final), `baseline_onda0.md`, `validacao_onda.md` e, na passagem final, o registro factual de pendencias humanas. Proibido ler explicacoes, justificativas ou resumos dos Trabalhadores 6 e 7.
   - Saída: pareceres isolados de BLUE (estrutura e contratos solidos) e RED (acoplamentos, riscos e quebras) + veredito `APROVADO` ou `VETADO` do Juiz Imparcial com prova de linha/log/grafo para qualquer violacao aplicavel da Seção 2, alteração indevida de assercao de teste, quebra de *side-effect*, nova abstracao inflada ou perda de entrypoint.
10. **Trabalhador 10 - Consolidador de Evidências (somente leitura):**
    - Entrada: `baseline_onda0.md`, `validacao_onda.md`, veredito do Trabalhador 9 e registro de pendencias humanas.
    - Saída: decisão de ciclo (promover snapshot, rollback, onda corretiva ou passagem final) e relatorio final no formato obrigatorio.

## 5. Fluxo em Ondas, Rollback e Passagem Final

Execute a Onda 0 em `snap_0/` e depois as Ondas 1, 2, 3A e 3B nesta ordem, promovendo `work_arch/` em cada etapa apenas após aprovacao simultanea dos Trabalhadores 8 e 9:

0. **Onda 0 - Baseline Obrigatório:** execute Trabalhador 1 (`inventario_arquitetura.md`), Trabalhador 8 diretamente em `snap_0/` (`baseline_onda0.md`), Trabalhador 2 (`perguntas_arquitetura.md`) logo após o mapeamento e Trabalhadores 3 e 4 respondendo as perguntas de `perguntas_arquitetura.md` com `SIM`/`NAO` e evidência `arquivo:linha`, sem criar `work_arch/` nem promover snapshot.
1. **Onda 1 - Limpeza de Código Morto, Supressoes e Contratos Unicos:** remova código morto/comentado e dependências orfas validados contra entrypoints externos ao AST, elimine ou justifique `any`/`@ts-ignore`/`# type: ignore`, crie a *allowlist* versionada e consolide schemas/contratos unicos mantendo reexports temporarios para não quebrar imports existentes (Trabalhador 6 -> promove para `snap_1/`).
2. **Onda 2 - Unificacao DRY, Desacoplamento e Slices:** unifique implementacoes identicas (Regra dos Tres/AHA), quebre dependências circulares preservando *side-effects*, mova módulos para vertical slices coesos (`git mv` separado da edição, atualizando mocks/workers/paths) e decomponha god-files (Trabalhador 7 -> promove para `snap_2/`).
3. **Onda 3A - Substituicao de Barrels, Migração de Contratos e Fronteiras:** substitua imports via barrels `export *` por imports diretos ou contratos publicos nomeados (`public-api.ts`) preservando ordem CSS/*side-effects*, migre todos os imports que ainda consomem os reexports temporarios da Onda 1 para a fonte única de contratos e conclua ajustes de fronteira entre slices (Trabalhador 7 -> promove para `snap_3a/`).
4. **Onda 3B - Varredura Residual, Remoção de Aliases e Guardas CI:** execute varredura final de `knip`/`vulture` para remover código morto/dependencias orfas gerados pela Onda 2, remova reexports temporarios da Onda 1, delete barrels vazios e ative os guardas permanentes em CI (Trabalhador 6 -> promove para `snap_final/`).

### Sequência por Onda, Rollback e Passagem Final

Siga a Sequência Padrão, Onda Única (`<= 3` arquivos), Pulo de Onda Vazia, Teto de 2 Rollbacks por onda e Teto de 2 Ondas Corretivas (`snap_final_vK/`) da Seção 4 de `SKILL.md`. Na Onda 3B e em eventual Onda Corretiva, valide 100% da matriz e das invariantes do dominio.

## 6. Critérios de Conclusao do Dominio

Encerre com um dos dois estados de dominio abaixo (interrupcao manual e teto global seguem `SKILL.md`):

- **APROVADO:** 100% da matriz e das 5 invariantes aprovadas sem regressoes, zero violacoes da Seção 2 no diff acumulado e 1 passagem final limpa sobre `<snap_final | snap_final_vK>` sem edicoes pendentes (reaproveitando `validacao_onda.md` + T9/T10 na promocao bit-a-bit de `snap_final/`, conforme `SKILL.md` Seção 4).
- **PRONTO_COM_PENDENCIAS_HUMANAS:** toda limpeza, desacoplamento, unificacao DRY e guardas aprovados em passagem final limpa com zero violacoes da Seção 2, restando exclusivamente decisões de produto/negocio sobre APIs publicas externas versionadas, remoção de feature flags antigas de negocio ou pacotes de terceiros com licenca/contrato pendente (todos devidamente registrados com justificativa na *allowlist* versionada da Matriz).

## 7. Formato Obrigatório de Entrega

```markdown
# Resultado Arquitetura, Limpeza e Refatoracao: <APROVADO | PRONTO_COM_PENDENCIAS_HUMANAS>

- Snapshot final: <snap_final | snap_final_vK>
- Escala utilizada: <N> trabalhadores
- Ondas executadas: Onda 0, Onda 1, Onda 2, Onda 3A, Onda 3B, Passagem Final
- Rollbacks registrados: <quantidade>
- Passagem final imparcial (Trabalhadores 8, 9 e 10): <LIMPA>

## Comparativo Contra `baseline_onda0.md`

- Arquivos orfaos, exports e dependencias mortas: <antes -> depois>
- Dependencias circulares e violacoes de fronteira: <antes -> depois>
- Barrels internos nocivos (`export *`): <antes -> depois>
- Blocos duplicados consolidados e contratos dessincronizados: <antes -> depois>
- God-files (`> 350` LOC efetivas ou complexidade `> 15`) e supressoes `@ts-ignore`/`any`: <antes -> depois>

## Matriz de Validacao Final

| Cenario | Grafo / Ciclos | Codigo Morto | Contratos / Tipos | Duplicacao / Coesao | Testes / Build | Status |
|---|---|---|---|---|---|---|

## Verificacao de Proibicoes

- Secao 2 (ciclos, imports ilegais entre features, barrels `export *`, quebra de *side-effects*/CSS, duplicacao nao justificada, abstracao prematura com flags, codigo morto/orfao, god-files, quebra funcional): <0 ocorrencias>

## Pendencias Humanas

- <Nenhuma | `modulo/contrato` | motivo objetivo | acao requerida>
```
