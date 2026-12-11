# Referencia: Arquitetura, Limpeza e Refatoracao

Execute este fluxo sempre que a tarefa envolver eliminar codigo morto, remover duplicacao de logica, reduzir acoplamento entre modulos, pagar divida tecnica, reorganizar pastas para manutencao por humanos e IA, quebrar god-files ou impor guardas arquiteturais em CI.

Escopo exclusivo: modularizacao (Vertical Slices e co-locacao), direcao de dependencias, eliminacao de codigo morto, consolidacao DRY/AHA sem abstracao prematura, contratos unicos entre camadas/plataformas, remocao de barrel files internos `export *` e verificacao automatizada de limites arquiteturais. Bugs funcionais pontuais ficam em `references/workers-debug.md`; layout e CSS responsivo ficam em `references/workers-responsividade-total.md`; animacoes e loaders ficam em `references/workers-animacoes-e-microinteracoes.md`; UX Writing e i18n ficam em `references/workers-ux-writing-e-i18n.md`; vulnerabilidades ficam em `references/workers-seguranca.md`; conformidade juridica fica em `references/workers-termos-e-privacidade.md`; atualizacao de pacotes fica em `references/workers-atualizacao-versoes.md`.

## 1. Regras Tecnicas de Arquitetura, Limpeza e Manutenibilidade (Humano + IA)

Aplique todas as regras abaixo em conjunto:

### 1.1 Organizacao por Vertical Slices e Contexto Enxuto

- **Co-locacao por dominio (`features/<dominio>/`):** agrupe UI, estado, regras de negocio, clientes de API, tipos e testes da mesma funcionalidade dentro do respectivo slice vertical para que humanos e agentes de IA entendam e editem a funcionalidade inteira sem navegar por multiplas camadas dispersas.
- **Migracao segura de caminhos:** antes de mover arquivos para slices, varra referencias em string nao rastreadas por AST (`vi.mock`/`jest.mock`, `import()` dinamico, `new Worker(new URL(...))`, Service Workers e configs de bundler/TS). Separe a movimentacao pura (`git mv` + atualizacao de paths/aliases) da refatoracao interna do arquivo em commits distintos para preservar `git blame`, mantendo aliases/entrypoints externos se houver consumidores fora do repositorio.
- **Nucleo compartilhado minimo (`core/` ou `lib/`):** mantenha na camada compartilhada apenas infraestrutura transversal real (cliente HTTP, banco/storage, observabilidade, validacao base, autenticacao base). Proiba pastas genericas tipo `utils/` ou `helpers/` acumulando funcoes sem dono.
- **Limites objetivos de coesao (anti god-file):** decomponha qualquer arquivo que ultrapasse `350` LOC efetivas (excluindo tipos declarativos, testes e arquivos gerados por *codegen* deterministico registrados na *allowlist*), qualquer funcao com complexidade ciclomatica `> 15` ou qualquer modulo que misture multiplas responsabilidades/camadas, preferindo retorno antecipado (*early return*) em vez de aninhamento profundo.

### 1.2 Fronteiras de Modulo, Dependencias e Contratos Publicos

- **Dependencia unidirecional e zero ciclos:** garanta que dependencias apontem do dominio/feature para contratos e infraestrutura compartilhada, nunca o inverso. Proiba imports cruzados diretos entre internals de features distintas (comunique via contrato publico do slice ou eventos) e elimine qualquer dependencia circular.
- **Contratos publicos vs barrels nocivos (`export *`):**
  - Proiba barrel files internos com `export *` ou reexportacao indiscriminada de pastas em aplicacoes.
  - Permita apenas entrypoints explicitos de pacote declarados em `package.json` (`exports`/`main`/`bin`) e arquivos de contrato publico explicito de slice (ex.: `public-api.ts` ou `index.ts` contendo exclusivamente `export { ... }` nomeado e sem `export *`).
- **Preservacao de *side-effects* e ordem de avaliacao:** antes de eliminar barrels, mover arquivos ou quebrar ciclos com import dinamico, audite `"sideEffects"` no `package.json`, ordem de importacao CSS/SCSS, *polyfills* e registros top-level (plugins, rotas, singletons). Exija importacao explicita de *side-effect* (`import './setup'`) no entrypoint quando aplicavel e validacao em build de producao/E2E.
- **Guardas arquiteturais em build/CI:** codifique as regras de fronteira em verificacao automatizada (`dependency-cruiser`, `import-linter`, `arch-guard` ou equivalente) executada em CI para bloquear regressoes apos a refatoracao.

### 1.3 Unificacao de Codigo Igual (DRY / Regra dos Tres / AHA)

- **Codigo unico para comportamento identico:** unifique funcoes, hooks, validadores, clientes de API, adapters de provedores (usando interface comum por provedor) e pipelines duplicados em uma unica implementacao canonica.
- **Contratos unicos entre camadas e plataformas:** centralize schemas de dados, enums e DTOs (ex.: Zod, OpenAPI ou gerador de tipos/codegen) em fonte unica para frontend, backend e clientes mobile, validando sincronia em CI.
- **Bloqueio de abstracao errada (Regra dos Tres / AHA):** nunca funda dois trechos que apenas parecem iguais por coincidencia ou que pertencam a dominios com evolucao independente. Se a unificacao exigir multiplos flags booleanos ou condicionais especificos por chamador, desfaca o acoplamento e prefira duplicacao controlada ate emergir um terceiro caso estavel.

### 1.4 Remocao Segura de Codigo Morto e Divida Tecnica

- **Varredura em nivel de projeto:** use analisadores de grafo completo (ex.: `knip` em JS/TS, `deadcode`/`vulture` + `ruff` em Python, ou flags estritas do compilador) para identificar arquivos orfaos, exports nao consumidos, dependencias nao usadas no manifesto, codigo comentado morto e supressoes (`any` injustificado, `@ts-ignore`, `# type: ignore`).
- **Protecao contra falso positivo externo ao AST:** antes de remover qualquer arquivo, export ou dependencia, valide contra fontes externas ao grafo estatico: configs de Serverless/Edge (`wrangler.toml`, `serverless.yml`), scripts em `Makefile`/`Dockerfile`/workflows CI/`package.json` `bin`, plugins referenciados por string em configs de bundler/lint (`postcss`, `eslint`, `babel`) e `peerDependencies`, anotacoes nativas (`@Keep`, ProGuard/R8, `@objc`, Storyboards), arquivos de *codegen*, workers e `export type`/`declare module`. Registre excecoes legitimas ou pendencias humanas em um arquivo canonico de *allowlist* versionada (config do `knip`/`vulture` com justificativa obrigatoria por entrada).
- **Equivalencia funcional:** preserve comportamento observavel identico (zero mudanca funcional silenciosa durante refatoracao). Remova testes unitarios apenas de codigo morto comprovadamente deletado e atualize caminhos de import/mock de modulos movidos sem alterar assercoes de comportamento dos fluxos ativos.

## 2. Proibicoes (Gate de Veto)

Nas Ondas 1, 2 e 3A, aplique este gate estritamente ao escopo da onda corrente; na Onda 3B, nas Ondas Corretivas e na Passagem Final, aplique de forma integral para bloquear:

- Dependencias circulares, imports cruzados entre internals de features ou camadas de dominio importando UI/detalhes de transporte diretamente.
- Barrels internos com `export *`, depositos genericos (`utils/`/`helpers/` sem coesao) ou reordenacao de imports que quebre *side-effects* top-level ou cascata CSS.
- Codigo duplicado exercendo a mesma regra de negocio, contrato divergente entre frontend, backend e mobile sem fonte unica, ou abstracao prematura cheia de flags booleanos.
- Delecao sem verificacao de codigo sem checagem de entrypoints externos ao AST, ou permanencia de arquivos orfaos, dependencias mortas, codigo comentado e `@ts-ignore`/`any` fora da *allowlist* versionada.
- God-files (`> 350` LOC efetivas ou funcao com complexidade `> 15`, exceto *codegen* deterministico na *allowlist*) ou quebra de mocks/workers/paths por movimentacao sem varredura previa.
- Mudanca de comportamento funcional ou alteracao de assercoes de testes ativos mascarada como refatoracao.

## 3. Matriz Obrigatoria de Validacao e Invariantes

Valide o repositorio e os fluxos criticos nos cenarios abaixo:

| Cenario | Condicao / Perfil | Ferramenta | Alvo de Medicao |
|---|---|---|---|
| Grafo de dependencias e ciclos | Arvore completa de modulos | `dependency-cruiser` / `madge` / `import-linter` / `arch-guard` | Zero ciclos circulares, zero violacoes de fronteira entre slices e camadas |
| Codigo morto e manifesto | Arquivos, exports, dependencias e configs externas | `knip` / `vulture` / `deadcode` + checagem de entrypoints | Zero arquivos orfaos e zero exports/dependencias mortas fora da *allowlist* versionada |
| Contratos e tipagem estrita | Frontend, backend e mobile/codegen | `tsc --noEmit` / `mypy` / `pyright` / `codegen:check` | Zero erros de tipo, zero dessincronia de contratos, zero supressao injustificada |
| Duplicacao e limites de coesao | Codigo de negocio, adapters, god-files e slices | Detector de clones (`jscpd` >= 10 linhas ou >= 50 tokens, sem tipos/imports/fixtures) + lint de complexidade | Zero duplicacao identica (`>= 3` ocorrencias ou logica critica: auth, financeiro, schema, persistencia), zero arquivo `> 350` LOC efetivas / complexidade `> 15` (exceto *codegen* na *allowlist*) |
| Equivalencia funcional e runtime | Suite de testes, build de producao e E2E | Test runner + bundler build | 100% dos fluxos ativos passando sem alteracao de assercoes, zero quebra de *side-effects* ou CSS order |

Execute as 5 invariantes deterministicas no estado final:

1. **Zero codigo morto e dependencias orfas:** zero arquivos nao alcancaveis, zero exports/dependencias mortas e zero codigo comentado/supressoes injustificadas fora da *allowlist* versionada.
2. **Grafo aciclico, fronteiras e *side-effects*:** zero dependencias circulares, zero imports ilegais entre features, zero barrels internos `export *` e integridade validada de *side-effects* e ordem CSS em build de producao.
3. **Unificacao DRY/AHA e fonte unica de contratos:** comportamento identico consolidado em implementacao unica (sem god-abstractions cheias de flags), schemas/contratos sincronizados entre camadas e zero god-files acima dos limites objetivos (exceto *codegen* na *allowlist*).
4. **Equivalencia funcional garantida:** 100% da suite de testes ativos, checagem de tipos e build de producao aprovados sem alteracao de contrato externo.
5. **Guarda automatizado em CI:** regras de fronteira, ciclos, codigo morto e limites de coesao registradas em scripts executaveis no repositorio.

## 4. Trabalhadores (Escala Base de 10 Subagentes)

Herdam integralmente o Envelope Autocontido, os Contratos de Saida e a Escala Adaptativa da Secao 2 de `SKILL.md` (definindo `objetivo_refinado` e `blocos_ativos` no Trabalhador 1).

1. **Trabalhador 1 - Mapeador de Topologia e Grafo (somente leitura):**
   - Entrada: `snap_0/` (Onda 0) e `snap_{N-1}/` (reexecutado antes do planejamento das Ondas 2, 3A, 3B e corretivas).
   - Saida: `inventario_arquitetura.md` listando estrutura de pastas, slices/camadas, entrypoints dinamicos/externos ao AST, *side-effects* e ordem CSS, barrels existentes, grafo de imports, contratos compartilhados e ferramentas de lint/build/test.
2. **Trabalhador 2 - Questionador de Acoplamento, Side-Effects e Contratos (somente leitura):**
   - Entrada: `inventario_arquitetura.md`, `snap_{N-1}/` e `baseline_onda0.md`.
   - Saida: `perguntas_arquitetura.md` formulando perguntas diagnosticas fechadas (com resposta objetiva `SIM`/`NAO` e evidencia `arquivo:linha`), inclusive obvias de senso comum (ex.: "Se removermos este barrel ou movermos este modulo, algum import dinamico ou side-effect quebra?"), cuja resposta define objetivamente se ha risco arquitetural, ciclo oculto, quebra de *side-effect*/ordem CSS, falso positivo de entrypoint externo ao AST ou quebra de contrato ao refatorar.
3. **Trabalhador 3 - Auditor de Codigo Morto, Barrels, Duplicacao e Contratos (somente leitura):**
   - Entrada: `inventario_arquitetura.md`, `baseline_onda0.md`, `perguntas_arquitetura.md` e saida de `knip`/`vulture`/compilador e detector de clones.
   - Saida: lista priorizada (`arquivo:linha`) de arquivos orfaos, exports/dependencias nao usadas, codigo comentado, supressoes `@ts-ignore`/`any`, barrels `export *`, falsos positivos ligados a entrypoints externos ao AST, logica duplicada (Regra dos Tres / `>= 10` linhas ou logica critica), adapters divergentes, contratos dessincronizados e abstracoes erradas com excesso de flags.
4. **Trabalhador 4 - Auditor de Acoplamento, Ciclos e God-Files (somente leitura):**
   - Entrada: `inventario_arquitetura.md`, `baseline_onda0.md`, `perguntas_arquitetura.md` e grafo de dependencias.
   - Saida: lista priorizada (`arquivo:linha`) de dependencias circulares, imports cruzados entre features, god-files (`> 350` LOC efetivas ou complexidade `> 15`, exceto *codegen* na *allowlist*), riscos de *side-effect*/CSS order e pastas `utils/` sem coesao.
5. **Trabalhador 5 - Advogado do Diabo Pre-Edicao (filtro arquitetural, somente leitura):**
   - Entrada: plano da onda (ou Onda Corretiva) consolidado a partir dos Trabalhadores 2, 3 e 4 + `inventario_arquitetura.md` e `perguntas_arquitetura.md`.
   - Saida: `APROVADO` ou `VETADO` com prova tecnica para qualquer risco de delecao de entrypoint externo, quebra de *side-effect*/mock/worker, abstracao prematura, quebra de contrato publico ou mudanca funcional disfarcada.
6. **Trabalhador 6 - Aplicador de Limpeza, Contratos e Guardas (escrita isolada em `work_arch/`):**
   - Entrada: onda aprovada da Onda 1 (remocao de codigo morto validado, codigo comentado e dependencias orfas, eliminacao/justificativa de `any`/`@ts-ignore`/`# type: ignore`, consolidacao de contratos/schemas unicos mantendo reexports temporarios ate a Onda 3B, e criacao da *allowlist* versionada) e Onda 3B (varredura final de `knip`/`vulture` para limpar codigo morto/dependencias gerados pela Onda 2, remocao de reexports temporarios da Onda 1 ja migrados na 3A, delecao de barrels `export *` vazios e ativacao de guardas permanentes em CI).
   - Saida: codigo morto/supressoes limpos com seguranca, contratos unificados e guardas arquiteturais ativos.
7. **Trabalhador 7 - Aplicador de Modularizacao, DRY e Desacoplamento (escrita isolada em `work_arch/`):**
   - Entrada: onda aprovada da Onda 2 (unificacao DRY de funcoes/adapters identicos, quebra de ciclos circulares preservando *side-effects*, movimentacao segura para vertical slices com `git mv` separado de edicao e atualizacao de mocks/workers/paths, e decomposicao de god-files) e Onda 3A (substituicao de barrels `export *` por imports diretos ou contratos publicos nomeados `public-api.ts`, migracao de todos os imports que consomem os reexports temporarios da Onda 1 para a fonte unica de contratos, e ajustes finais de fronteira).
   - Saida: modulos coesos, aciclicos e padronizados sem alterar comportamento observavel.
8. **Trabalhador 8 - Verificador de Matriz Real (execucao deterministica):**
   - Entrada: `work_arch/` (ou `snap_0/` na Onda 0; `snap_final/` ou `snap_final_vK/` na passagem final) e `baseline_onda0.md` (nas Ondas 1 a 3B, ondas corretivas e passagem final).
   - Saida: `baseline_onda0.md` (na Onda 0) ou `validacao_onda.md` (nas Ondas 1 a 3B, ondas corretivas e passagem final) com medicoes da matriz (escopo da onda e nao-regressao de testes/build nas Ondas 1, 2 e 3A; todas as 5 invariantes na Onda 3B, ondas corretivas e passagem final).
9. **Trabalhador 9 - Advogado do Diabo Pos-Edicao (auditoria imparcial, somente leitura):**
   - Entrada exclusiva: diff real (`snap_{N-1}` vs `work_arch` por onda, ou `snap_0` vs `snap_final`/`snap_final_vK` na passagem final), `baseline_onda0.md`, `validacao_onda.md` e, na passagem final, o registro factual de pendencias humanas. Proibido ler explicacoes, justificativas ou resumos dos Trabalhadores 6 e 7.
   - Saida: `APROVADO` ou `VETADO` com prova de linha/log/grafo para qualquer violacao aplicavel da Secao 2, alteracao indevida de assercao de teste, quebra de *side-effect*, nova abstracao inflada ou perda de entrypoint.
10. **Trabalhador 10 - Consolidador de Evidencias (somente leitura):**
    - Entrada: `baseline_onda0.md`, `validacao_onda.md`, veredito do Trabalhador 9 e registro de pendencias humanas.
    - Saida: decisao de ciclo (promover snapshot, rollback, onda corretiva ou passagem final) e relatorio final no formato obrigatorio.

## 5. Fluxo em Ondas, Rollback e Passagem Final

Execute a Onda 0 em `snap_0/` e depois as Ondas 1, 2, 3A e 3B nesta ordem, promovendo `work_arch/` em cada etapa apenas apos aprovacao simultanea dos Trabalhadores 8 e 9:

0. **Onda 0 - Baseline Obrigatorio:** execute Trabalhador 1 (`inventario_arquitetura.md`), Trabalhador 8 diretamente em `snap_0/` (`baseline_onda0.md`), Trabalhador 2 (`perguntas_arquitetura.md`) logo apos o mapeamento e Trabalhadores 3 e 4 respondendo as perguntas de `perguntas_arquitetura.md` com `SIM`/`NAO` e evidencia `arquivo:linha`, sem criar `work_arch/` nem promover snapshot.
1. **Onda 1 - Limpeza de Codigo Morto, Supressoes e Contratos Unicos:** remova codigo morto/comentado e dependencias orfas validados contra entrypoints externos ao AST, elimine ou justifique `any`/`@ts-ignore`/`# type: ignore`, crie a *allowlist* versionada e consolide schemas/contratos unicos mantendo reexports temporarios para nao quebrar imports existentes (Trabalhador 6 -> promove para `snap_1/`).
2. **Onda 2 - Unificacao DRY, Desacoplamento e Slices:** unifique implementacoes identicas (Regra dos Tres/AHA), quebre dependencias circulares preservando *side-effects*, mova modulos para vertical slices coesos (`git mv` separado da edicao, atualizando mocks/workers/paths) e decomponha god-files (Trabalhador 7 -> promove para `snap_2/`).
3. **Onda 3A - Substituicao de Barrels, Migracao de Contratos e Fronteiras:** substitua imports via barrels `export *` por imports diretos ou contratos publicos nomeados (`public-api.ts`) preservando ordem CSS/*side-effects*, migre todos os imports que ainda consomem os reexports temporarios da Onda 1 para a fonte unica de contratos e conclua ajustes de fronteira entre slices (Trabalhador 7 -> promove para `snap_3a/`).
4. **Onda 3B - Varredura Residual, Remocao de Aliases e Guardas CI:** execute varredura final de `knip`/`vulture` para remover codigo morto/dependencias orfas gerados pela Onda 2, remova reexports temporarios da Onda 1, delete barrels vazios e ative os guardas permanentes em CI (Trabalhador 6 -> promove para `snap_final/`).

### Sequencia por Onda, Rollback e Passagem Final

Siga a Sequencia Padrao, Onda Unica (`<= 3` arquivos), Pulo de Onda Vazia, Teto de 2 Rollbacks por onda e Teto de 2 Ondas Corretivas (`snap_final_vK/`) da Secao 3 de `SKILL.md`. Na Onda 3 e em eventual Onda Corretiva, valide 100% da matriz e das invariantes do dominio.

## 6. Criterios de Conclusao do Dominio

Encerre com um dos dois estados de dominio abaixo (interrupcao manual e teto global seguem `SKILL.md`):

- **APROVADO:** 100% da matriz e das 5 invariantes aprovadas sem regressoes, zero violacoes da Secao 2 no diff acumulado e 1 passagem final limpa sobre `<snap_final | snap_final_vK>` sem edicoes pendentes (reaproveitando `validacao_onda.md` + T9/T10 na promocao bit-a-bit de `snap_final/`, conforme `SKILL.md` Secao 3).
- **PRONTO_COM_PENDENCIAS_HUMANAS:** toda limpeza, desacoplamento, unificacao DRY e guardas aprovados em passagem final limpa com zero violacoes da Secao 2, restando exclusivamente decisoes de produto/negocio sobre APIs publicas externas versionadas, remocao de feature flags antigas de negocio ou pacotes de terceiros com licenca/contrato pendente (todos devidamente registrados com justificativa na *allowlist* versionada da Matriz).

## 7. Formato Obrigatorio de Entrega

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
