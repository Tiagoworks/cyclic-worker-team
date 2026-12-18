# Referência: Responsividade Total (Intrinseca e Fluida)

Execute este fluxo sempre que a tarefa envolver tornar um app ou site responsivo em qualquer proporcao de janela, eliminar quebras de layout mobile/desktop/ultrawide/4K/8K ou validar reflow, safe áreas, teclado virtual e zoom 200%.

**Redirecionamentos criticos:** WCAG/teclado -> `sub/workers-acessibilidade.md`; empacotamento PWA/mobile/desktop -> `sub/workers-ports-e-plataformas.md`; bugs fora de layout -> `workers-debug.md`.

## 1. Regras Tecnicas de Responsividade Intrinseca

Aplique todas as regras abaixo em conjunto:

- **Escala fluida acessível (`clamp()`):** combine sempre `rem` + `vw` ou `rem` + `cqi` no valor preferencial de `clamp(min, preferido, max)` e respeite `max <= 2.5 * min` para garantir escala `>= 200%` no zoom do navegador (WCAG 1.4.4). Mantenha a proporcao visual de componentes entre resolucoes 16:9 (SD, FHD, 4K e 8K) usando tetos em `rem` no `clamp()` e `max-inline-size` nos wrappers de pagina.
- **Pisos de legibilidade e toque:**
  - Corpo de texto `>= 1rem` (`16px` computados padrão); texto auxiliar/metadados em `0.875rem` padrão (piso absoluto `0.75rem` / `12px` computados); `<input>` e `<textarea>` com `font-size: max(1rem, ...)` para impedir zoom automático no iOS Safari.
  - Alvo de toque mobile `>= 2.75rem` (`44x44px` computados, iOS HIG) ou `>= 3rem` (`48x48dp` equivalentes, Material) com `gap >= 0.5rem` (`8px` computados) entre controles adjacentes; em desktop denso, mínimo `1.5rem` (`24x24px` computados, WCAG 2.2 AA).
  - Largura de linha em blocos de leitura entre `45ch` e `75ch` (`max-inline-size: 65ch` como padrão).
- **Preenchimento de espaco extra sem esticar:** use `grid-template-columns: repeat(auto-fill, minmax(min(100%, 18rem), 1fr))` (ajustando o piso em `rem` ao componente) para adicionar colunas em telas largas/ultrawide/4K/8K sem esticar 1 ou 2 cards e sem gerar overflow em `320px`. Use `minmax(0, 1fr)` no Grid e `min-width: 0` em filhos Flex para impedir blowout de strings ou URLs longas. Use `@container` (`container-type: inline-size`) e unidades `cqi`/`cqmin` para adaptar componentes ao container pai.
- **Altura de viewport, safe áreas e teclado virtual:**
  - Use `100svh` para seções de conteúdo que não podem sofrer reflow durante o scroll da barra do navegador; use `100dvh` apenas para app shells full-screen, chats e modais.
  - Declare `viewport-fit=cover` na meta tag `viewport` e aplique `env(safe-area-inset-top/right/bottom/left)` em barras fixas, headers e drawers.
  - Configure `interactive-widget=resizes-content` na meta tag `viewport` (Chrome Android) e adicione fallback via `window.visualViewport` (`resize`/`scroll`) atualizando a variavel CSS `--vvh` (iOS Safari) para manter campos ativos e botoes de envio visiveis com teclado aberto.

## 2. Proibicoes (Bloqueio de Atalhos de LLM)

Vete qualquer plano ou diff que contenha um dos itens abaixo:

- Fixar `html { font-size: 16px }` em `px` ou bloquear a heranca de `1rem` do SO/navegador.
- Usar `overflow-x: hidden` em `html`, `body` ou containers de layout (quebra `position: sticky` e mascara corte). Use `overflow-x: clip` apenas para recorte decorativo intencional e desative-o temporariamente durante a auditoria de overflow.
- Usar `px` fixo em largura, altura ou espacamento de layout (permitido apenas em bordas `1px`/`2px`; pisos e limites devem ser expressos em `rem`).
- Usar `100vh` sem substituicao por `100svh` ou `100dvh`.
- Usar `!important` (exceto em utilitarios de acessibilidade documentados).
- Aplicar `text-overflow: ellipsis` combinado com `white-space: nowrap` em botoes, abas ou ações primarias (exija quebra controlada ou reorganizacao via `@container`).
- Ocultar conteúdo ou acao no mobile (`display: none`) sem alternativa funcional acessível (menu, drawer ou acordeao).
- Esticar blocos unicos, cards, formularios ou texto para preencher largura sobrante em telas largas/ultrawide/4K/8K.
- Escrever media queries acopladas a modelos especificos de aparelho em vez de breakpoints de conteúdo e `@container`.

## 3. Matriz Obrigatória de Validação e Invariantes DOM

Valide todas as rotas criticas nos perfis abaixo:

| Perfil | Viewport (CSS px) | DPR | Foco |
|---|---|---|---|
| Mobile pequeno (Reflow WCAG) | `320x568`, `360x800` | `2` | Zero overflow horizontal, reflow linear |
| Mobile padrão | `390x844`, `430x932` | `3` | Alvos de toque, `svh`/`dvh`, safe áreas, teclado virtual |
| Tablet retrato / paisagem | `768x1024`, `1024x768` | `2` | Transicao de colunas e `@container` |
| Desktop 16:9 | `1280x720`, `1920x1080` | `1` / `2` | Densidade base e altura util |
| Ultrawide | `2560x1080`, `3440x1440` | `1` | Limite `45-75ch`, adicao de colunas sem esticar |
| 4K / 8K | `3840x2160`, `7680x4320` | `1` / `2` | Tetos de `clamp()`, preservacao de proporcao 16:9 |
| Orientacao mobile paisagem | `844x390` | `3` | Altura reduzida, barras fixas e formularios |
| Zoom 200% (WCAG 1.4.4) | `1280x720` com zoom `200%` | `2` | Escala de texto `>= 2x` sem corte ou sobreposicao |

Execute as 5 invariantes deterministicas no Playwright/DOM em cada rota e viewport aplicavel:

1. **Zero overflow horizontal:** `document.documentElement.scrollWidth <= document.documentElement.clientWidth` (com `overflow-x: clip` global temporariamente desativado na auditoria).
2. **Piso de toque mobile (`hasTouch: true`):** `rect.width >= 44 && rect.height >= 44` (ou `>= 48` em alvos Material) em controles interativos não inline, sem colisao de bounding boxes entre irmaos.
3. **Zero truncamento em ações:** `el.scrollWidth <= el.clientWidth + 1` e `el.scrollHeight <= el.clientHeight + 1` em botoes, abas e headers.
4. **Escala real no zoom 200%:** `sizeAt200 / sizeAt100 >= 1.95` no `fontSize` computado de corpo e titulos.
5. **Regressao visual estavel:** `toHaveScreenshot()` com animacoes e fontes congeladas.

## 4. Trabalhadores (Escala Base de 10 Subagentes)

Herdam integralmente o Envelope Autocontido, os Contratos de Saída e a Escala Adaptativa da Seção 3 de `SKILL.md` (definindo `objetivo_refinado` e `blocos_ativos` no Trabalhador 1).

1. **Trabalhador 1 - Mapeador de Superficie (somente leitura):**
   - Entrada: `snap_0/`.
   - Saída: `inventario_superficies.md` listando rotas, componentes de layout, folhas de estilo, tokens e pontos de quebra existentes.
2. **Trabalhador 2 - Questionador de Quebra Visual e Viewport (somente leitura):**
   - Entrada: `inventario_superficies.md` e `baseline_onda0.md`.
   - Saída: `perguntas_resp.md` formulando perguntas diagnosticas fechadas, inclusive obvias e fundamentais de senso comum, cuja resposta nos viewports (`320px` a `4K`), zoom `200%` ou teclado virtual define objetivamente se existe quebra ou overflow (ex.: "Em `320px` com zoom `200%` ou teclado virtual aberto, o menu ou CTA some, sobrepoe texto ou gera scroll horizontal?").
3. **Trabalhador 3 - Auditor de Proporcao, Escala, Grid e Container (somente leitura):**
   - Entrada: `inventario_superficies.md`, `perguntas_resp.md`, `baseline_onda0.md` e código CSS/layout.
   - Saída: lista priorizada (`arquivo:linha`) respondendo as perguntas diagnosticas e apontando violacoes de `clamp()`, `html { font-size }`, pisos de legibilidade/toque, `px` fixo, zoom `200%`, elementos esticados, falta de `auto-fill`/`minmax(min(100%, ...))`, falta de `minmax(0, 1fr)`/`min-width: 0`, falta de `@container` e linhas acima de `75ch`.
4. **Trabalhador 4 - Auditor de Mobile e Ambiente (somente leitura):**
   - Entrada: `inventario_superficies.md`, `perguntas_resp.md`, `baseline_onda0.md` e código de layout/formularios.
   - Saída: lista priorizada (`arquivo:linha`) de `100vh`, falhas de safe área, teclado virtual, mobile paisagem, truncamento em ações e conteúdo ocultado sem alternativa.
5. **Trabalhador 5 - Tribunal Pre-Edicao: Advogados RED e BLUE Isolados (filtro arquitetural, somente leitura):**
   - **Título Especialista:** Especialista em Layout Fluido / QA Visual (RED ataca atalhos proibidos, overflow, quebra em zoom 200% e regressao em componentes compartilhados; BLUE defende fluidez intrinseca, grid e pisos de toque a preservar, em isolamento estrito entre si -> Juiz Imparcial decide o filtro).
   - Entrada: plano da onda consolidado a partir dos Trabalhadores 2, 3 e 4 + `inventario_superficies.md`.
   - Saída: `APROVADO` ou `VETADO` com prova técnica para qualquer atalho proibido ou risco de regressao em componentes compartilhados.
6. **Trabalhador 6 - Aplicador de Sistema Fluido (escrita isolada em `work_resp/`):**
   - Entrada: onda aprovada de tokens, tipografia fluida, pisos de toque, `svh`/`dvh` e safe areas.
   - Saída: tokens e estilos globais atualizados.
7. **Trabalhador 7 - Aplicador de Layout e Componentes (escrita isolada em `work_resp/`):**
   - Entrada: onda aprovada de Grid intrinseco, Container Queries, reflow em zoom 200% e teclado virtual (arquivos disjuntos do Trabalhador 6).
   - Saída: componentes e layouts atualizados.
8. **Trabalhador 8 - Verificador de Matriz Real (execução deterministica):**
   - Entrada: `work_resp/` (ou `snap_0/` na Onda 0; `snap_final/` ou `snap_final_vK/` na passagem final) e `baseline_onda0.md` (nas Ondas 1 a 3, ondas corretivas e passagem final).
   - Saída: `baseline_onda0.md` (na Onda 0) ou `validacao_onda.md` (nas Ondas 1 a 3, ondas corretivas e passagem final) com resultados das 5 invariantes DOM, screenshots e medicoes por perfil da matriz.
9. **Trabalhador 9 - Tribunal dos Trabalhadores: Advogados RED e BLUE Isolados -> Juiz Imparcial (auditoria pos-edicao, somente leitura):**
   - **Título Especialista:** QA Visual / Especialista em Responsividade (BLUE defende estabilidade visual e reflow fluido; RED ataca overflow, atalhos proibidos, toque/truncamento ou quebra em viewports; Juiz Imparcial inicia em `VETADO` e decide apenas com base nas provas brutas).
   - Entrada exclusiva: diff real (`snap_{N-1}` vs `work_resp` por onda, ou `snap_0` vs `snap_final` (ou `snap_final_vK` mais recente) na passagem final), `baseline_onda0.md`, `validacao_onda.md` e, na passagem final, o registro factual de pendencias humanas. Proibido ler explicacoes, justificativas ou resumos dos Trabalhadores 6 e 7.
   - Saída: `APROVADO` ou `VETADO` com prova de linha/log/viewport para qualquer atalho proibido, regressao ou violacao das metas/invariantes exigidas na onda corrente (todas as 5 invariantes na Onda 3 e Passagem Final).
10. **Trabalhador 10 - Consolidador de Evidências (somente leitura):**
    - Entrada: `baseline_onda0.md`, `validacao_onda.md`, veredito do Trabalhador 9 e registro de pendencias humanas.
    - Saída: decisão de ciclo (promover snapshot, rollback ou passagem final) e relatorio final no formato obrigatorio.

## 5. Fluxo em Ondas, Rollback e Passagem Final

Execute a Onda 0 em `snap_0/` e depois as Ondas 1 a 3 nesta ordem, promovendo `work_resp/` para `snap_N/` em cada onda de edição apenas após aprovacao simultanea dos Trabalhadores 8 e 9:

0. **Onda 0 - Baseline Obrigatório:** execute Trabalhador 1 (`inventario_superficies.md`), Trabalhador 8 diretamente em `snap_0/` (`baseline_onda0.md`) e Trabalhadores 2, 3 e 4 sobre o baseline, sem criar `work_resp/` nem promover snapshot.
1. **Onda 1 - Sistema Fluido e Pisos:** aplique tokens, `clamp()` acessível, pisos de legibilidade/toque, `svh`/`dvh` e safe áreas (Trabalhador 6).
2. **Onda 2 - Grid Intrinseco, Container Queries e Espaco Extra:** aplique `auto-fill`/`minmax`, `minmax(0, 1fr)`/`min-width: 0`, `@container`, `max-inline-size: 65ch` e preenchimento de colunas em telas largas (Trabalhador 7).
3. **Onda 3 - Fluxos Mobile, Teclado Virtual e Zoom 200%:** aplique `interactive-widget`/`visualViewport`, ajustes de orientacao paisagem, alternativas de conteúdo mobile e correcoes de reflow em zoom 200% (Trabalhadores 6 e 7 em arquivos disjuntos).

### Sequência por Onda, Rollback e Passagem Final

Siga a Sequência Padrão, Onda Única (`<= 3` arquivos), Pulo de Onda Vazia, Teto de 2 Rollbacks por onda e Teto de 2 Ondas Corretivas (`snap_final_vK/`) da Seção 4 de `SKILL.md`. Na Onda 3 e em eventual Onda Corretiva, valide 100% da matriz e das invariantes do dominio.

## 6. Critérios de Conclusao do Dominio

Encerre com um dos dois estados de dominio abaixo (interrupcao manual e teto global seguem `SKILL.md`):

- **APROVADO:** 100% da matriz de viewports e das 5 invariantes DOM aprovadas sem regressoes, zero atalhos proibidos no diff acumulado e 1 passagem final limpa sobre `<snap_final | snap_final_vK>` sem edicoes pendentes (reaproveitando `validacao_onda.md` + T9/T10 quando `snap_final/` for promocao bit-a-bit da ultima onda, conforme `SKILL.md` Seção 4).
- **PRONTO_COM_PENDENCIAS_HUMANAS:** todas as correcoes tecnicas executaveis validadas em passagem final limpa com zero atalhos proibidos, restando exclusivamente decisões de design/produto (ex.: conteúdo de painel auxiliar em 32:9/8K), validação em hardware fisico indisponivel ou restrição de componente externo fora do repositorio.

## 7. Formato Obrigatório de Entrega

```markdown
# Resultado Responsividade Total: <APROVADO | PRONTO_COM_PENDENCIAS_HUMANAS>

- Snapshot final: `<snap_final | snap_final_vK>`
- Escala utilizada: <N> trabalhadores
- Ondas executadas: Onda 0, Onda 1, Onda 2, Onda 3, Passagem Final
- Rollbacks registrados: <quantidade>
- Passagem final imparcial (Trabalhadores 8, 9 e 10): <LIMPA>

## Comparativo Contra `baseline_onda0.md`

- Overflow horizontal (`scrollWidth > clientWidth`): <antes -> depois>
- Violacoes de piso de toque/legibilidade: <antes -> depois>
- Falhas de truncamento em acoes: <antes -> depois>
- Falhas de escala em zoom 200%: <antes -> depois>
- Falhas de safe area / teclado virtual / paisagem: <antes -> depois>

## Matriz de Validacao Final

| Perfil | Viewport | Invariantes DOM (1-4) | Screenshot (5) | Status |
|---|---|---|---|---|

## Verificacao de Proibicoes

- `overflow-x: hidden`, `px` fixo em layout, `100vh`, `!important`, `html { font-size: px }`, truncamento em acoes, ocultacao sem alternativa, esticamento em telas largas, media queries por modelo de aparelho: <0 ocorrencias>

## Pendencias Humanas

- <Nenhuma | `tela/componente` | motivo objetivo | acao requerida>
```
