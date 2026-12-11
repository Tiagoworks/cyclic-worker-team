# Referencia: Animacoes, Microinteracoes e Carregamento

Execute este fluxo sempre que a tarefa envolver otimizar fluidez de animacoes (`>= 58fps`), implementar transicoes nativas de tela/modal/menu, padronizar feedback tatil, estruturar estados de carregamento (thresholds, skeletons, spinners e paginacao automatica), consolidar codigo de movimento (DRY) ou garantir acessibilidade sob `prefers-reduced-motion`.

Escopo exclusivo: movimento compositor-only, camadas GPU sob demanda, `@starting-style`, View Transitions API, resposta imediata de controles, thresholds de carregamento, paginacao progressiva, unificacao de tokens/keyframes e `prefers-reduced-motion`. Bugs funcionais nao ligados a movimento/transicao ficam em `references/workers-debug.md`; layout e reflow responsivo ficam em `references/workers-responsividade-total.md`; vulnerabilidades ficam em `references/workers-seguranca.md`; conformidade juridica fica em `references/workers-termos-e-privacidade.md`; atualizacao de pacotes fica em `references/workers-atualizacao-versoes.md`.

## 1. Regras Tecnicas de Movimento, Transicoes e Carregamento

Aplique todas as regras abaixo em conjunto:

### 1.1 Principios de Movimento 60fps+ e Custo Zero de Layout (Compositor-Only)

- **Propriedades exclusivamente compositoras:** anime apenas `transform` e `opacity`. Permita `clip-path` ou `filter` somente quando comprovado em perfilamento sem repaint critico em dispositivos alvo. Proiba animar `top`, `left`, `right`, `bottom`, `width`, `height`, `margin`, `padding`, `border-width` ou `background-position` em transicoes ou loops.
- **Gestao estrita de `will-change`:** aplique `will-change` sob demanda apenas antes da interacao ou transicao (`pointerenter` restrito a `event.pointerType === 'mouse'`, `focusin` ou inicio programatico) e remova em `transitionend`, `animationend`, `transitioncancel`, `animationcancel`, `pointerleave`, `pointercancel`, `focusout` e por micro-timeout caso nenhuma animacao inicie. Nunca declare `will-change` em `*`, em classes utilitarias permanentes ou em todos os itens de uma lista.
- **Isolamento de renderizacao fora da viewport:** aplique `content-visibility: auto` com `contain-intrinsic-size: auto <dimensao>` (ou `contain-intrinsic-block-size: auto <dimensao>`) em secoes extensas e itens de listas longas fora da tela para evitar saltos de barra de rolagem. Proiba `content-visibility: auto` em ancestrais de elementos `position: sticky`, `position: fixed` fora da Top Layer ou flutuantes que extrapolem o container.

### 1.2 Transicoes Nativas de Tela, Modal e Menu

- **Top-layer e entrada/saida de `display: none`:** em modais (`<dialog>`), popovers (`[popover]`), drawers e menus suspensos, use `@starting-style` e `transition-behavior: allow-discrete` em `display` e `overlay` (incluindo `::backdrop`) para animar abertura e fechamento. Ao aguardar saida antes de desmontar do DOM, filtre `event.target === el` em `transitionend`, verifique `CSS.supports('transition-behavior', 'allow-discrete')` e aplique bypass sincrono ou timeout de seguranca quando a duracao computada for `0s` ou `el.getAnimations()` estiver vazio (como sob `reduced-motion`), garantindo fechamento instantaneo funcional como fallback.
- **Transicoes de tela e estado (View Transitions API):**
  - Em SPAs, proteja `document.startViewTransition` e `element.startViewTransition` com feature-detection especifica e fallback sincrono instantaneo.
  - Em MPAs, habilite `@view-transition { navigation: auto; }` no CSS global apenas entre documentos da mesma origem.
  - Use `view-transition-name` unico por ID (tratando `view-transition-scope` como melhoria progressiva), controle um identificador monotonico da transicao ativa (`activeTransitionId`) para que o `.finally()` so limpe `view-transition-name` se o ID ainda corresponder a transicao corrente, e trate rejeicoes de `.updateCallbackDone`, `.ready` e `.finished`.

### 1.3 Feedback Tatil Imediato em Botoes e Controles

- **Resposta em `< 100ms`:** todo botao, link de acao ou controle interativo deve responder visualmente ao toque ou clique em menos de `100ms` via `:active` com `transform: scale(...)` discreto (ex.: `0.97`) ou alteracao imediata de estado.
- **Eliminacao do atraso de toque:** aplique `touch-action: manipulation` em botoes e controles interativos para remover o atraso de 300ms de duplo toque em navegadores mobile. Use UI otimista controlada apenas em acoes idempotentes ou de baixo risco com rollback visual explicito em caso de erro.
- **Tokens unificados de curva e duracao:** padronize curvas de easing no design system (ex.: `cubic-bezier(0.22, 1, 0.36, 1)` ou `linear()` para mola leve sem overshoot excessivo). Mantenha microinteracoes entre `100ms` e `180ms`, e modais/drawers/menus entre `200ms` e `300ms`, nunca excedendo `400ms` em transicoes de interface utilitaria.

### 1.4 Tecnicas Visuais de Carregamento, Thresholds e Paginacao Automatica

- **Thresholds de resposta (limiar unico de `400ms`):**
  - `< 100ms`: resposta instantanea sem exibir loader, spinner ou skeleton.
  - `100ms` a `399ms`: mantenha a interface estavel sem spinner ou skeleton para evitar flash de carregamento.
  - `400ms` a `10s`: exiba skeleton (quando a estrutura final do conteudo e conhecida) ou spinner unico atrasado com `delay >= 400ms` para acoes pontuais sem preview estrutural.
  - `> 10s`: exiba barra de progresso determinada (`<progress>` ou `role="progressbar"` com `aria-valuenow`) ou status explicito indicando etapa atual e progresso estimado.
- **Skeletons:**
  - Alinhe dimensoes, proporcoes e espacamentos do skeleton ao conteudo real para manter CLS `<= 0.05` na substituicao.
  - Marque todas as formas visuais do skeleton com `aria-hidden="true"` e concentre o anuncio em uma unica regiao `role="status"` com `aria-live="polite"` para leitores de tela.
  - Implemente o shimmer exclusivamente na GPU via pseudo-elemento `::after` animado com `transform: translateX(...)` e `overflow: hidden` no container, nunca animando `background-position`.
- **Spinner unico sob demanda:** mantenha apenas um componente/primitivo de spinner no design system (SVG ou CSS puro animado via `transform: rotate`), acionado somente com `delay >= 400ms` em acoes sem estrutura conhecida.
- **Paginacao automatica e carregamento progressivo:**
  - Use `IntersectionObserver` com `root` explicito quando a lista estiver dentro de container com `overflow-y: auto`/`scroll`, `rootMargin` positiva (ex.: `200px` a `400px` antes do fim), `observer.disconnect()` na desmontagem e rechecagem pos-fetch caso a sentinela permaneca visivel. Nunca use `scroll` event listener sincrono.
  - Bloqueie requisicoes duplicadas em voo com guarda de estado (`isFetchingNextPage` / `AbortController`).
  - Exiba skeleton inline no rodape da lista durante a busca do proximo lote, estado explicito de fim de lista e estado de erro com botao de retry.
  - Garanta alternativa acessivel: pause a carga automatica apos `N` lotes exibindo botao "Carregar mais" (preservando acesso alcancavel ao rodape via teclado) e sincronize parametro de pagina/cursor na URL quando aplicavel.

### 1.5 Unificacao de Codigos de Animacao (DRY Estrito)

- **Fonte unica de verdade:** consolide tokens de duracao, curvas de easing, `@keyframes`, mixins/utilitarios CSS e primitivos de spinner, skeleton e `<progress>` em um modulo central do projeto.
- **Eliminacao de duplicatas:** proiba multiplos `@keyframes` fazendo a mesma movimentacao (ex.: `fadeIn`, `fade-in`, `modalFade` duplicados) e proiba componentes separados de spinner, skeleton, fade ou slide espalhados por modulos de feature.

### 1.6 Acessibilidade e `prefers-reduced-motion`

- **Separacao obrigatoria no CSS:** envolva animacoes baseadas em deslocamento, escala, rotacao continua, parallax ou shimmer continuo em `@media (prefers-reduced-motion: no-preference)`, ou sobrescreva em `@media (prefers-reduced-motion: reduce)` com cross-fade de `opacity` (`<= 150ms`) ou transicao instantanea, forcando `scroll-behavior: auto` e anulando animacoes de `::view-transition-*` e `@view-transition { navigation: none; }`.
- **Protecao imperativa em JS:** verifique `window.matchMedia('(prefers-reduced-motion: reduce)').matches` antes de executar `startViewTransition`, `element.animate` ou `scrollIntoView({ behavior: 'smooth' })`, aplicando atualizacao instantanea ou `behavior: 'auto'` quando verdadeiro.
- **Preservacao integral de feedback funcional:** sob `prefers-reduced-motion: reduce`, mantenha 100% dos indicadores de foco (`:focus-visible`), estados ativos, barras de progresso, textos de etapa e anuncios `aria-live`.
- **Proibicao de loop infinito nao pausavel:** proiba animacoes infinitas continuas (shimmer, pulse decorativo, bounce, marquee) sem suspensao automatica sob `reduce` ou controle de pausa. Para spinner ativo sob `reduce`, proiba rotacao e exiba indicador estatico ou pulsacao discreta de `opacity` (`<= 150ms`).

## 2. Proibicoes (Gate de Veto)

Vete qualquer plano ou diff que viole qualquer regra da Secao 1, com bloqueio automatico para:

- Uso de propriedades de layout/paint em animacoes, `will-change` permanente/residual (inclusive em touch) ou `content-visibility: auto` sem `auto <dimensao>` (ou sobre `position: sticky`, `position: fixed` fora da Top Layer ou flutuantes).
- Saida de `<dialog>`/`[popover]` sem `overlay` + `display` em `allow-discrete` ou sem protecao contra deadlock de `transitionend`, `startViewTransition` sem feature-detection/controle de abort/limpeza segura, ou `view-transition-name` colidente.
- Loader exibido com `< 400ms`, `scroll` listener sincrono, `IntersectionObserver` sem `root` em container rolavel, shimmer via `background-position` ou skeleton sem `aria-hidden="true"`.
- `@keyframes`, spinners, skeletons ou utilitarios de transicao duplicados fora do modulo central (no estado final apos a Onda 3), duracoes `> 400ms` em UI utilitaria, ou ausencia de bloqueio CSS/JS para `prefers-reduced-motion: reduce`.

## 3. Matriz Obrigatoria de Validacao e Invariantes

Valide todas as rotas e fluxos interativos criticos nos cenarios abaixo:

| Cenario | Condicao / Perfil | Ferramenta | Alvo de Medicao |
|---|---|---|---|
| Microinteracoes e abertura de UI | Hover, `:active`, `<dialog>`, `[popover]`, menus, touch | Playwright + CDP / DevTools Performance | Mediana `>= 58fps`, duracao `<= 300ms` (`<= 400ms` teto), zero deadlock de desmontagem |
| Listas longas e paginacao | Scroll rapido, navegacao por `Tab`, `content-visibility: auto`, container `overflow-y: auto` | Playwright + DevTools Performance | Zero scroll listener sincrono, zero salto de scrollbar, zero requisicao duplicada |
| Troca skeleton -> conteudo real | Latencias simuladas: `50ms`, `250ms`, `390ms`, `1500ms`, `12s` | Playwright + PerformanceObserver | Zero flash `< 400ms`, CLS `<= 0.05` na troca, barra/status em `> 10s` |
| Pintura e camadas GPU | Paint Flashing + Layers panel / CDP `LayerTree` | DevTools / CDP | Zero repaint em animacoes compositoras, zero `will-change` residual pos-transicao/cancelamento/touch |
| View Transitions | Navegacao SPA/MPA, cliques rapidos e fallback sem API | Playwright | Zero `AbortError`/`InvalidStateError`, limpeza segura por `activeTransitionId`, fallback funcional |
| Movimento reduzido | `emulateMedia({ reducedMotion: 'reduce' })` | Playwright + axe / DOM check | Zero deslocamento/escala/rotacao/shimmer/View Transition/smooth-scroll JS; foco e `aria-live` intactos |

Execute as 5 invariantes deterministicas no Playwright/CDP em cada fluxo critico:

1. **Fluidez 60fps+ e zero layout thrashing:** mediana `>= 58fps` e zero long tasks de layout/repaint causados por propriedades proibidas durante abertura de modal/menu, scroll ou shimmer.
2. **Zero `will-change` residual:** apos `transitionend`, `animationend`, cancelamento, toque ou saida de hover/foco, `getComputedStyle(el).willChange === 'auto'`, com zero ocorrencias em `*` ou listas estaticas.
3. **Estabilidade visual (CLS) e thresholds:** zero exibicao de skeleton/spinner em respostas `< 400ms` (`delay >= 400ms`) e `cumulativeLayoutShift <= 0.05` na substituicao de skeletons ou rolagem com `content-visibility: auto`.
4. **Conformidade `prefers-reduced-motion: reduce`:** com `reducedMotion: 'reduce'`, zero movimento CSS ou JS (incluindo rotacao de spinner, `startViewTransition`, `element.animate` e `scroll-behavior`), mantendo `focus-visible` e regiao `role="status"`/`aria-live="polite"`.
5. **DRY de movimento:** 100% dos `@keyframes`, duracoes, easings, spinner, skeleton e `<progress>` referenciando o modulo central unico, com zero duplicatas detectadas na arvore do projeto.

## 4. Trabalhadores (Escala Base de 10 Subagentes)

Herdam integralmente o Envelope Autocontido, os Contratos de Saida e a Escala Adaptativa da Secao 2 de `SKILL.md` (definindo `objetivo_refinado` e `blocos_ativos` no Trabalhador 1).

1. **Trabalhador 1 - Mapeador de Movimento e Carregamento (somente leitura):**
   - Entrada: `snap_0/`.
   - Saida: `inventario_movimento.md` listando todos os arquivos de estilo, `@keyframes`, transicoes CSS/JS, modais/popovers, loaders, paginacoes e tokens de tempo existentes.
2. **Trabalhador 2 - Auditor de Performance GPU e DRY (somente leitura):**
   - Entrada: `inventario_movimento.md`, `baseline_onda0.md` e codigo CSS/JS/componentes.
   - Saida: lista priorizada (`arquivo:linha`) de violacoes das Secoes 1.1 e 1.5.
3. **Trabalhador 3 - Auditor de Transicoes Nativas e Feedback Tatil (somente leitura):**
   - Entrada: `inventario_movimento.md`, `baseline_onda0.md` e modais/menus/botoes/roteamento.
   - Saida: lista priorizada (`arquivo:linha`) de violacoes das Secoes 1.2 e 1.3.
4. **Trabalhador 4 - Auditor de Carregamento, Paginacao e Reduced Motion (somente leitura):**
   - Entrada: `inventario_movimento.md`, `baseline_onda0.md` e fluxos assincronos/listas.
   - Saida: lista priorizada (`arquivo:linha`) de violacoes das Secoes 1.4 e 1.6.
5. **Trabalhador 5 - Advogado do Diabo Pre-Edicao (filtro arquitetural, somente leitura):**
   - Entrada: plano da onda consolidado a partir dos Trabalhadores 2, 3 e 4 + `inventario_movimento.md`.
   - Saida: `APROVADO` ou `VETADO` com prova tecnica para qualquer violacao da Secao 2, risco de CLS, colisao de `view-transition-name` ou regressao de acessibilidade.
6. **Trabalhador 6 - Aplicador de Nucleo DRY, Tokens e GPU (escrita isolada em `work_anim/`):**
   - Entrada: onda aprovada da Onda 1 (Secoes 1.1, 1.5 e 1.6 no modulo central, mais primitivos unicos de spinner, skeleton e `<progress>`, mantendo aliases temporarios de compatibilidade ate a Onda 3) e remocao final das duplicatas legadas na Onda 3 (em arquivos disjuntos do Trabalhador 7).
   - Saida: modulo central unico e estilos globais atualizados na Onda 1, e arvore limpa de duplicatas legadas ao fim da Onda 3.
7. **Trabalhador 7 - Aplicador de Transicoes, Controles e Carregamento (escrita isolada em `work_anim/`):**
   - Entrada: onda aprovada das Ondas 2 e 3 (Secoes 1.2, 1.3, 1.4, migracao de consumidores para o modulo central e protecoes JS da 1.6 em arquivos disjuntos do Trabalhador 6).
   - Saida: modais, menus, botoes, listas e fluxos assincronos atualizados.
8. **Trabalhador 8 - Verificador de Matriz Real (execucao deterministica):**
   - Entrada: `work_anim/` (ou `snap_0/` na Onda 0; `snap_final/` ou `snap_final_vK/` na passagem final) e `baseline_onda0.md` (nas Ondas 1 a 3, ondas corretivas e passagem final).
   - Saida: `baseline_onda0.md` (na Onda 0) ou `validacao_onda.md` (nas Ondas 1 a 3, ondas corretivas e passagem final) com medicoes por cenario da matriz (nao-regressao e escopo da onda nas Ondas 1 e 2; todas as 5 invariantes na Onda 3, ondas corretivas e passagem final).
9. **Trabalhador 9 - Advogado do Diabo Pos-Edicao (auditoria imparcial, somente leitura):**
   - Entrada exclusiva: diff real (`snap_{N-1}` vs `work_anim` por onda, ou `snap_0` vs `snap_final` (ou `snap_final_vK` mais recente) na passagem final), `baseline_onda0.md`, `validacao_onda.md` e, na passagem final, o registro factual de pendencias humanas. Proibido ler explicacoes, justificativas ou resumos dos Trabalhadores 6 e 7.
   - Saida: `APROVADO` ou `VETADO` com prova de linha/log/trace para qualquer violacao aplicavel ao escopo da onda (ou integral na Onda 3 e passagem final), regressao de FPS/CLS ou falha nas invariantes exigidas.
10. **Trabalhador 10 - Consolidador de Evidencias (somente leitura):**
    - Entrada: `baseline_onda0.md`, `validacao_onda.md`, veredito do Trabalhador 9 e registro de pendencias humanas.
    - Saida: decisao de ciclo (promover snapshot, rollback ou passagem final) e relatorio final no formato obrigatorio.

## 5. Fluxo em Ondas, Rollback e Passagem Final

Execute a Onda 0 em `snap_0/` e depois as Ondas 1 a 3 nesta ordem, promovendo `work_anim/` para `snap_N/` em cada onda de edicao apenas apos aprovacao simultanea dos Trabalhadores 8 e 9:

0. **Onda 0 - Baseline Obrigatorio:** execute Trabalhador 1 (`inventario_movimento.md` com `objetivo_refinado` e `blocos_ativos`), Trabalhadores 1+5 gerando `perguntas_movimento.md` com auditoria anti-bajulacao das premissas do pedido (`SKILL.md` Secao 2 e 4), Trabalhador 8 diretamente em `snap_0/` (`baseline_onda0.md`) e Trabalhadores 2, 3 e 4 sobre `snap_0/` (usando `perguntas_movimento.md` como piso minimo), sem criar `work_anim/` nem promover snapshot.
1. **Onda 1 - Nucleo DRY, Tokens GPU e Primitivos Base:** consolide o modulo central unico, primitivos de spinner/skeleton/`<progress>`, `will-change` sob demanda, `content-visibility: auto` e base CSS de `prefers-reduced-motion` mantendo aliases temporarios para nao quebrar imports existentes (Trabalhador 6).
2. **Onda 2 - Transicoes Nativas e Feedback Tatil:** aplique `@starting-style`/`allow-discrete` com protecao de saida, View Transitions API segura, `:active` `< 100ms`, `touch-action: manipulation` e protecoes JS de `reduced-motion` (Trabalhador 7).
3. **Onda 3 - Carregamento, Paginacao e Limpeza DRY Final:** aplique `delay >= 400ms`, barra/status `> 10s`, skeletons alinhados com `aria-hidden` + `role="status"` e paginacao via `IntersectionObserver` com `root` explicito, retry e alternativa acessivel (Trabalhador 7) e, **somente apos T7 concluir os imports**, remova aliases temporarios e duplicatas legadas (Trabalhador 6 em arquivos disjuntos, sequencial apos T7).

### Sequencia por Onda, Rollback e Passagem Final

Siga a Sequencia Padrao, Onda Unica (`<= 3` arquivos), Pulo de Onda Vazia, Teto de 2 Rollbacks por onda e Teto de 2 Ondas Corretivas (`snap_final_vK/`) da Secao 3 de `SKILL.md`. Na Onda 3 e em eventual Onda Corretiva, valide 100% da matriz e das invariantes do dominio.

## 6. Criterios de Conclusao do Dominio

Encerre com um dos dois estados de dominio abaixo (interrupcao manual e teto global seguem `SKILL.md`):

- **APROVADO:** 100% da matriz de cenarios e das 5 invariantes aprovadas sem regressoes, zero violacoes da Secao 2 no diff acumulado e 1 passagem final limpa sobre `<snap_final | snap_final_vK>` sem edicoes pendentes (reaproveitando `validacao_onda.md` + T9/T10 quando `snap_final/` for promocao bit-a-bit da ultima onda, conforme `SKILL.md` Secao 3).
- **PRONTO_COM_PENDENCIAS_HUMANAS:** todas as correcoes tecnicas executaveis validadas em passagem final limpa com zero violacoes da Secao 2, restando exclusivamente decisoes de direcao de arte/produto (ex.: curva de marca ou limite `N` de lotes antes de "Carregar mais") ou validacao em hardware fisico de baixa potencia indisponivel no ambiente.

## 7. Formato Obrigatorio de Entrega

```markdown
# Resultado Animacoes e Microinteracoes: <APROVADO | PRONTO_COM_PENDENCIAS_HUMANAS>

- Snapshot final: `<snap_final | snap_final_vK>`
- Escala utilizada: <N> trabalhadores
- Ondas executadas: Onda 0, Onda 1, Onda 2, Onda 3, Passagem Final
- Rollbacks registrados: <quantidade>
- Passagem final imparcial (Trabalhadores 8, 9 e 10): <LIMPA>

## Comparativo Contra `baseline_onda0.md`

- Animacoes nao compositoras (layout/paint): <antes -> depois>
- Ocorrencias de `will-change` permanente ou residual: <antes -> depois>
- `@keyframes` e componentes de loading duplicados (DRY): <antes -> depois>
- Falhas de threshold (`< 400ms`) / CLS em skeletons / paginacao sincrona: <antes -> depois>
- Violacoes de `prefers-reduced-motion` (CSS e JS): <antes -> depois>

## Matriz de Validacao Final

| Cenario | FPS / Duracao | CLS / Threshold | Paint / GPU | Reduced Motion | Status |
|---|---|---|---|---|---|

## Verificacao de Proibicoes

- Secao 2 (layout/paint, `will-change` residual, `content-visibility` inseguro, Top Layer sem `overlay`, View Transition sem fallback/abort, loader `< 400ms`, `scroll` sincrono, shimmer `background-position`, duplicatas DRY, duracao `> 400ms`, falha `reduced-motion` CSS/JS): <0 ocorrencias>

## Pendencias Humanas

- <Nenhuma | `tela/componente` | motivo objetivo | acao requerida>
```
