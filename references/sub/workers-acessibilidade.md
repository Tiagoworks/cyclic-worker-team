# Referência: Acessibilidade Completa (WCAG 2.2 Nível AA)

Execute este fluxo sempre que a tarefa envolver adequar um app ou site a acessibilidade WCAG 2.2 Nível AA, corrigir navegação por teclado e foco, validar leitores de tela e ARIA, ajustar contraste e zoom, eliminar armadilhas de arraste/autenticacao cognitiva ou auditar componentes interativos customizados.

**Redirecionamentos criticos:** layout/breakpoints -> `sub/workers-responsividade-total.md`; animacoes/`prefers-reduced-motion` -> `sub/workers-animacoes-e-microinteracoes.md`; `lang`/RTL -> `sub/workers-ux-writing-e-i18n.md`.

## 1. Regras Tecnicas de Acessibilidade (WCAG 2.2 AA)

Aplique todas as regras abaixo em conjunto:

### 1.1 Semantica HTML, Midia e Estrutura Navegavel

- **HTML nativo antes de ARIA:** use `<button>`, `<a href>`, `<input>`, `<select>`, `<label>` e `<table>` nativos em vez de `<div>`/`<span>` com `onClick` e `role` manual. Aplique `role`, `aria-*` e `tabindex` apenas quando não existir elemento nativo equivalente (ex.: combobox, tabs, dialog customizado).
- **Título de página, landmarks e hierarquia de headings (2.4.2):** garanta `<title>` único e descritivo por rota, atualizando `document.title` programaticamente em transicoes de SPA (com anuncio de mudança de rota quando aplicavel). Exija exatamente 1 `<main>`, landmarks semanticas (`<header>`, `<nav>`, `<aside>`, `<footer>`) rotuladas com `aria-label`/`aria-labelledby` quando houver mais de uma do mesmo tipo, e 1 `<h1>` principal por tela seguindo ordem sequencial (`h1 -> h2 -> h3`) sem pular níveis por estilo visual.
- **Skip link funcional:** forneca link de pular para o conteúdo principal (`<a href="#main-content">`) como primeiro foco da página, visível ao receber foco e movendo o foco real para o alvo (`tabindex="-1"` no `<main>` se necessario).
- **Alternativas de texto e midia (1.1.1, 1.2.2, 1.2.5):** toda imagem informativa exige `alt` descritivo; imagens decorativas, icones puramente visuais e separadores exigem `alt=""` ou `aria-hidden="true"`. Video pre-gravado exige legendas sincronizadas (`<track kind="captions">`) e, quando houver informacao visual relevante não coberta pelo audio, audiodescricao sincronizada (`<track kind="descriptions">` ou faixa alternativa, registrando em Pendencias Humanas se depender de produção de midia externa); audio exige transcricao ou alternativa textual.
- **Rotulo acessível consistente (2.5.3):** todo botao com icone exige nome acessível (`aria-label` ou texto `.sr-only`), e em controles com texto visível o nome acessível deve conter o texto visível exato para compatibilidade com controle por voz.

### 1.2 Teclado, Foco, Alvos e Interacao (WCAG 2.2 AA)

- **100% operavel por teclado sem armadilhas:** todo controle interativo deve ser alcancavel e acionavel via `Tab`, `Shift+Tab`, `Enter`, `Space` e setas (em menus/tabs/listas), garantindo ordem lógica de foco e ausência de keyboard traps. Proiba `tabindex > 0`.
- **Foco visível e nao-obstruido (2.4.7 e 2.4.11):** proiba `outline: none` ou `outline: 0` sem substituto `:focus-visible` com contraste mínimo `3:1` contra o fundo adjacente e espessura visível (`>= 2px`). Garanta que headers/footers sticky, banners de cookies ou paineis flutuantes nunca escondam o elemento focado, aplicando `scroll-padding-top` e `scroll-padding-bottom` (além de `scroll-margin-top`/`scroll-margin-bottom` e ajuste de z-index/posicionamento).
- **Modais, drawers, menus e conteúdo hover/foco (1.4.13):** ao abrir dialog/drawer, mova o foco para dentro do container, prenda o foco ciclico dentro dele (`inert` no restante da arvore ou focus trap deterministico), feche via `Esc` e restaure o foco exatamente para o elemento acionador ao fechar. Todo tooltip, popover ou submenu exibido por hover ou foco deve ser dispensavel via `Esc` sem mover o ponteiro/foco, hoveravel (mover o ponteiro sobre o conteúdo exibido não pode fecha-lo) e persistente até dispensa ou saída do contexto.
- **Alvos minimos e alternativas a arraste (2.5.7 e 2.5.8):** garanta alvo interativo mínimo de `24x24` CSS px (recomendado `44x44` em mobile), ou que um circulo de `24 CSS px` de diametro centrado na bounding box do alvo não intersecte nenhum outro alvo nem seu respectivo circulo de `24px`. Excetuam-se apenas: alvos com espacamento de `24px` válido, controle equivalente na mesma página, alvo inline em texto/frase, controle nativo do navegador e apresentacao essencial. Toda interacao de arraste (sliders, drag-and-drop, mapas, carrosseis) exige alternativa por **ponteiro único sem arraste** (botoes clicaveis de subir/descer, passo ou clique direto) além do suporte por teclado, ressalvando apenas casos onde o arraste seja essencial (ex.: desenho livre).
- **Gestos simples e cancelamento de ponteiro (2.5.1 e 2.5.2):** não exija gestos multiponto ou baseados em caminho; execute ações no `mouseup`/`click` (nunca apenas em `mousedown`/`touchstart`), permitindo abortar ao arrastar o ponteiro para fora antes de soltar.

### 1.3 Contraste, Zoom, Formularios e Cognicao (WCAG 2.2 AA)

- **Contraste mínimo e independencia de cor (1.4.1, 1.4.3 e 1.4.11):** texto normal exige razao minima `4.5:1`; texto grande (`>= 18pt` / `24px` ou `>= 14pt` / `18.66px` negrito) exige `3:1`; componentes de UI (bordas de input, estados focus/checked, icones funcionais e graficos) exigem `3:1`. Excetuam-se componentes/textos desabilitados (`disabled`, `aria-disabled="true"`), controles nativos sem estilizacao do autor e logotipos/decoracao pura. Nunca comunique erro, status ou obrigatoriedade apenas por cor: combine icone, texto ou padrão visual.
- **Zoom 200%/400% e espacamento de texto (1.4.4, 1.4.10 e 1.4.12):** proiba `user-scalable=no` ou `maximum-scale=1` na viewport. Garanta leitura e operacao até 400% de zoom (`320 CSS px`) sem perda de conteúdo nem scroll horizontal na página inteira, e suporte sobrescrita de espacamento (`line-height: 1.5`, `letter-spacing: 0.12em`, `word-spacing: 0.16em`, margem de paragrafo `2em`) sem cortar texto. Excetuam-se conteudos intrinsecamente bidimensionais (tabelas de dados, mapas, diagramas, graficos), cujo scroll horizontal deve ficar contido no proprio container.
- **Formularios, erros e live regions (3.3.1, 3.3.2, 3.3.3 e 4.1.3):** associe todo campo a `<label for>` ou `aria-labelledby`, conecte dicas e erros via `aria-describedby` e `aria-invalid="true"`, e anuncie toasts/alertas/mudancas de status dinamicas via `role="status"` (`aria-live="polite"`) ou `role="alert"` (`aria-live="assertive"`) sem roubar o foco.
- **Proposito de entrada, nao-redundancia, auth e ajuda (1.3.5, 3.2.6, 3.3.7 e 3.3.8):** adicione `autocomplete` semantico padrão (`name`, `email`, `tel`, `street-address`, `postal-code`, `username`, `current-password`, etc.) em todos os campos que coletam dados pessoais do usuário, não apenas no login. Reutilize dados ja informados na mesma sessao/fluxo (preenchimento automático ou checkbox "mesmo endereco") sem exigir redigitacao (salvo seguranca/validade). Em login/2FA, proiba testes cognitivos sem alternativa ou mecanismo de assistencia: exija `paste` liberado (`onPaste` nunca bloqueado) e compatibilidade com gerenciadores de senha, passkeys ou link magico (admitindo apenas reconhecimento de objetos ou conteúdo pessoal no nível AA). Mantenha mecanismos de ajuda/contato na mesma posição relativa em todas as telas onde aparecerem.
- **Sem limites de tempo ou flashes perigosos (2.2.1 e 2.3.1):** se houver sessao expiravel, avise com antecedencia e permita estender o tempo por teclado; proiba conteúdo piscando mais de 3 vezes por segundo.

## 2. Proibicoes (Gate de Veto)

Nas Ondas 1 e 2, aplique este gate estritamente ao escopo da onda corrente; na Onda 3 e na Passagem Final, aplique de forma integral para bloquear:

- Elementos interativos construidos com `<div>`/`<span>` clicavel sem `role`, suporte a teclado (`Enter`/`Space`) e foco; `tabindex > 0` ou ausência de `<title>` descritivo/atualizado em rotas SPA.
- Remoção de `outline` sem `:focus-visible` contrastante (`>= 3:1`), foco escondido sob header/footer/banner sticky (2.4.11), tooltip/popover hover/foco não dispensavel por `Esc`/nao hoveravel (1.4.13) ou modal/drawer sem focus trap, `Esc` e restauracao de foco.
- Alvos menores que `24x24` CSS px fora das exceções normativas da WCAG 2.2 (espacamento de `24px`, equivalente, inline, nativo ou essencial) ou ações de drag-and-drop não essenciais sem alternativa de ponteiro único e teclado (2.5.7).
- Contraste abaixo de `4.5:1` (texto) ou `3:1` (UI/foco/texto grande) em elementos ativos estilizados, status indicado so por cor, `user-scalable=no`/`maximum-scale=1` ou quebra/scroll de página sob zoom 400% (exceto container 2D isolado) e text spacing.
- Campos sem `<label>` associado, campos de dados pessoais sem `autocomplete` (1.3.5), erros sem `aria-invalid`/`aria-describedby`, live regions ausentes em alertas dinamicos, testes cognitivos no login sem paste/gerenciador de senhas/passkey (3.3.8) ou redigitacao forcada na mesma sessao (3.3.7).
- Overlays/widgets de terceiros adicionados como "solução magica" no lugar de corrigir o DOM e o CSS reais.

## 3. Matriz Obrigatória de Validação e Invariantes

Valide todas as rotas, modais e fluxos criticos nos cenarios abaixo:

| Cenario | Condição / Perfil | Ferramenta | Alvo de Medicao |
|---|---|---|---|
| Auditoria automática DOM/ARIA | Todas as rotas e estados abertos (modal, drawer, erro, toast) | axe-core / Playwright `@axe-core/playwright` | Zero violacoes criticas ou serias WCAG 2.2 AA |
| Simulacao de pessoa cega | Fluxos criticos 100% sem visao (teclado + Accessibility Tree + `aria-live`) | Playwright `ariaSnapshot` / leitor de tela | Jornadas completaveis sem mouse nem pistas visuais; `<title>`, nomes, erros e anuncios claros |
| Navegação por teclado e alvos | Tab/Shift+Tab/Enter/Space/Esc + hover tooltips + bounding boxes `24x24` e 2.5.7 | Playwright keyboard sweep + DOM rect check | Zero armadilhas, foco visível nunca oculto por sticky UI, hover/foco 1.4.13, alvos e drags conformes |
| Contraste e zoom 400% | Tema claro/escuro, zoom 200%/400% (`320px`) e text spacing | Contrast check + Playwright `320px` | Contraste `>= 4.5:1`/`3:1` (ativos), zero corte e zero scroll horizontal de página |
| Formularios, auth e midia | Submit inválido, `autocomplete`, login/2FA, fluxo multi-etapa e video/audio | Playwright + inspecao ARIA | `aria-invalid`/`aria-describedby`, `aria-live`, `autocomplete` 1.3.5, paste habilitado, legendas/audiodescricao |

Execute as 5 invariantes deterministicas em cada fluxo crítico:

1. **Zero violacoes automatizadas criticas/serias:** axe-core limpo em todas as rotas e estados interativos abertos.
2. **Jornada imparcial aprovada (leitor de tela + teclado):** simulador de pessoa cega completa todos os fluxos criticos apenas via teclado e arvore de acessibilidade, com `<title>` atualizado por rota e sem depender de cor, posição visual ou mouse.
3. **Alvos, foco desobstruido e alternativas motoras:** `:focus-visible` nitido nunca coberto por barras fixas superiores/inferiores, foco restaurado ao fechar overlays, tooltips/popovers conformes a 1.4.13, alvos dentro da regra `24x24` px e alternativa de ponteiro único para drags.
4. **Legibilidade e resiliencia visual:** contraste conforme em elementos ativos e zero perda funcional em zoom 400% ou override de espacamento de texto.
5. **Formularios, auth e anuncios semanticos:** labels/erros/`autocomplete` (1.3.5) vinculados, anuncios `aria-live` funcionais, autenticação compatível com colar/gerenciador de senhas e ausência de entrada redundante.

## 4. Trabalhadores (Escala Base de 10 Subagentes)

Herdam integralmente o Envelope Autocontido, os Contratos de Saída e a Escala Adaptativa da Seção 3 de `SKILL.md` (definindo `objetivo_refinado` e `blocos_ativos` no Trabalhador 1).

1. **Trabalhador 1 - Mapeador de Superficie Acessível (somente leitura):**
   - Entrada: `snap_0/` e rotas/componentes do projeto.
   - Saída: `inventario_a11y.md` listando rotas, `<title>`, landmarks, modais/drawers/tooltips, formularios, widgets customizados (tabs, combobox, drag-and-drop), midia e fluxos de autenticacao.
2. **Trabalhador 2 - Questionador de Barreiras e Fluxo Acessível (somente leitura):**
   - Entrada: `inventario_a11y.md` e `baseline_onda0.md`.
   - Saída: `perguntas_a11y.md` formulando perguntas diagnosticas fechadas, inclusive obvias e fundamentais de senso comum, cuja resposta no DOM/teclado/leitor de tela define objetivamente se existe barreira (ex.: "Se o usuário navegar apenas com `Tab` e fechar o modal com `Esc`, o foco retorna ao acionador? Se não, ha quebra de fluxo").
3. **Trabalhador 3 - Auditor de Semantica, Teclado, Contraste e Formularios (somente leitura):**
   - Entrada: `inventario_a11y.md`, `perguntas_a11y.md`, `baseline_onda0.md`, codigo-fonte/CSS, tokens de cor e fluxos de auth.
   - Saída: lista priorizada (`arquivo:linha`) respondendo as perguntas diagnosticas e apontando violacoes das Seções 1.1, 1.2 e 1.3 (`div` clicavel, `<title>` em SPA, skip link, headings, `alt`/legendas/audiodescricao, ARIA, `outline: none`, foco oculto por sticky UI, focus trap, 1.4.13 hover/foco, `tabindex > 0`, alvos `< 24x24`, drag sem ponteiro único, contraste `< 4.5:1`/`3:1`, erro so por cor, `user-scalable=no`, falta de `<label>`/`autocomplete`/`aria-describedby`/`aria-live`, bloqueio de paste/password manager e entrada redundante).
4. **Trabalhador 4 - Simulador de Pessoa Cega (Leitor de Tela e Teclado Sem Visao):**
   - Entrada: `snap_0/` (Onda 0), `work_a11y/` (Onda 3 e corretivas) ou `snap_final/` / `snap_final_vK/` (passagem final) e `inventario_a11y.md`.
   - Saída: relatorio de jornada imparcial (`simulacao_imparcial.md`) navegando exclusivamente por teclado (`Tab`/`Shift+Tab`/`Enter`/`Space`/`Esc`/setas) e lendo apenas a Accessibility Tree (`ariaSnapshot`), `<title>`, landmarks, ordem de leitura, nomes acessiveis e anuncios `aria-live`, sem usar mouse nem inspecao visual, apontando cada ponto onde um usuário cego trava, perde contexto ou não sabe o resultado da acao.
5. **Trabalhador 5 - Tribunal dos Trabalhadores Pre-Edicao (filtro RED/BLUE isolado com Título Especialista em Acessibilidade/UI/UX, somente leitura):**
   - Entrada: plano da onda consolidado a partir dos Trabalhadores 2, 3 e 4 + `inventario_a11y.md`.
   - Saída: filtro RED/BLUE isolado com veredito `APROVADO` ou `VETADO` e prova técnica para qualquer violacao aplicavel da Seção 2, risco de quebrar layout visual ao ajustar alvos/trocar tags ou introduzir `aria-*` conflitante com semantica nativa.
6. **Trabalhador 6 - Aplicador de Semantica, Foco Global e Tokens de Contraste (escrita isolada em `work_a11y/`):**
   - Entrada: onda aprovada da Onda 1 (landmarks, `<title>` por rota, skip link, tokens de contraste `>= 4.5:1`/`3:1`, `:focus-visible` global, `scroll-padding-top` e `scroll-padding-bottom` anti-obstrucao, viewport sem travar zoom, helpers de focus trap e live region global) e limpeza final na Onda 3.
   - Saída: base estrutural acessível na Onda 1 e remoção de residuos/overrides conflitantes na Onda 3.
7. **Trabalhador 7 - Aplicador de Componentes, Teclado e Formularios (escrita isolada em `work_a11y/`):**
   - Entrada: onda aprovada das Ondas 2 e 3 (Seções 1.1, 1.2 e 1.3: conversao de `div` clicavel para `<button>`/`<a>`, `alt`/legendas/tracks de audiodescricao, focus trap + `Esc` + restauracao em modais/drawers, conformidade 1.4.13 em tooltips/popovers, alvos conformes a 2.5.8, alternativas de ponteiro único e teclado para drag-and-drop, labels/`autocomplete`/erros `aria-describedby` + `aria-invalid`, correcoes de login sem bloqueio de paste e fluxo sem entrada redundante).
   - Saída: componentes e fluxos conformes ao nível AA e validados contra bloqueios de usuário cego.
8. **Trabalhador 8 - Verificador de Matriz Real (execução deterministica):**
   - Entrada: `work_a11y/` (ou `snap_0/` na Onda 0; `snap_final/` ou `snap_final_vK/` na passagem final) e `baseline_onda0.md`.
   - Saída: `baseline_onda0.md` (Onda 0) ou `validacao_onda.md` (Ondas 1 a 3, corretivas e passagem final) com execução de `@axe-core/playwright`, keyboard sweep, hover/foco 1.4.13, geometria de alvos `24x24`, contraste, zoom 400% e text spacing.
9. **Trabalhador 9 - Tribunal dos Trabalhadores Pos-Edicao (Advogados RED e BLUE isolados com Título Especialista em Acessibilidade/UI/UX -> Juiz Imparcial, auditoria somente leitura):**
   - Entrada exclusiva: diff real (`snap_{N-1}` vs `work_a11y` por onda, ou `snap_0` vs `snap_final` (ou `snap_final_vK` mais recente) na passagem final), `baseline_onda0.md`, `validacao_onda.md`, `simulacao_imparcial.md` (quando executada na onda) e registro factual de pendencias humanas. Proibido ler explicacoes dos Trabalhadores 6 e 7.
   - Saída: pareceres isolados de BLUE (acessibilidade e layout solidos) e RED (barreiras e regressoes) + veredito `APROVADO` ou `VETADO` do Juiz Imparcial com prova de linha/log/trace para qualquer violacao da Seção 2 no escopo da onda (ou integral na Onda 3 e passagem final) ou regressao visual/funcional.
10. **Trabalhador 10 - Consolidador de Evidências (somente leitura):**
    - Entrada: `baseline_onda0.md`, `validacao_onda.md`, `simulacao_imparcial.md`, veredito do Trabalhador 9 e registro de pendencias humanas.
    - Saída: decisão de ciclo (promover snapshot, rollback ou passagem final) e relatorio final no formato obrigatorio.

## 5. Fluxo em Ondas, Rollback e Passagem Final

Execute a Onda 0 em `snap_0/` e depois as Ondas 1 a 3 nesta ordem, promovendo `work_a11y/` para `snap_N/` em cada onda de edição apenas após aprovacao simultanea dos Trabalhadores 8 e 9 (e do Trabalhador 4 na Onda 3 e passagem final):

0. **Onda 0 - Baseline Obrigatório:** execute Trabalhador 1 (`inventario_a11y.md`), Trabalhador 8 diretamente em `snap_0/` (`baseline_onda0.md`), Trabalhador 4 (`simulacao_imparcial.md` inicial) e Trabalhadores 2 e 3 sobre o baseline, sem criar `work_a11y/` nem promover snapshot.
1. **Onda 1 - Base Global de Semantica, Foco e Contraste:** aplique landmarks principais, `<title>` dinamico por rota, skip link, `:focus-visible` global com contraste `>= 3:1`, `scroll-padding-top` e `scroll-padding-bottom` anti-obstrucao, tokens de cor com contraste `>= 4.5:1`/`3:1`, viewport livre para zoom e infraestrutura de focus trap / live region (Trabalhador 6).
2. **Onda 2 - Componentes Interativos, Teclado, Alvos e Drag:** substitua elementos clicaveis nao-semanticos, corrija hierarquia de headings e `alt`/legendas/audiodescricao, garanta focus trap + `Esc` + restauracao de foco em modais/drawers/menus e 1.4.13 em tooltips/popovers, ajuste alvos conforme 2.5.8 e adicione alternativas de ponteiro único + teclado para qualquer drag-and-drop não essencial (Trabalhador 7).
3. **Onda 3 - Formularios, Cognicao, Zoom 400%, Simulacao Imparcial e Limpeza Final:** vincule labels/`autocomplete`/erros/`aria-live`, libere paste/password managers no login, elimine entrada redundante na mesma sessao, valide ajuda consistente e corrija quebras em zoom 400% e text spacing (Trabalhador 7); em seguida, remova `tabindex` obsoletos, `outline: none` residuais e overrides CSS conflitantes (Trabalhador 6), e rode o Trabalhador 4 (Simulador de Pessoa Cega) sobre `work_a11y/`.

### Sequência por Onda, Rollback e Passagem Final

Siga a Sequência Padrão, Onda Única (`<= 3` arquivos), Pulo de Onda Vazia, Teto de 2 Rollbacks por onda e Teto de 2 Ondas Corretivas (`snap_final_vK/`) da Seção 4 de `SKILL.md`. Na Onda 3 e em eventual Onda Corretiva, valide 100% da matriz e das invariantes do dominio.

## 6. Critérios de Conclusao do Dominio

Encerre com um dos dois estados de dominio abaixo (interrupcao manual e teto global seguem `SKILL.md`):

- **APROVADO:** 100% da matriz de cenarios, da simulacao de pessoa cega e das 5 invariantes aprovadas sem regressoes, zero violacoes da Seção 2 no diff acumulado e 1 passagem final limpa sobre `<snap_final | snap_final_vK>` sem edicoes pendentes (reaproveitando `validacao_onda.md` e `simulacao_imparcial.md` + T9/T10 quando `snap_final/` for promocao bit-a-bit da ultima onda, conforme `SKILL.md` Seção 4).
- **PRONTO_COM_PENDENCIAS_HUMANAS:** todas as correcoes tecnicas de DOM, teclado, foco, contraste, zoom, alvos, formularios e simulacao automatizada de pessoa cega aprovadas em passagem final limpa, restando apenas revisão subjetiva com leitor de tela fisico (NVDA/VoiceOver/TalkBack) ou gravacao de legendas/audiodescricao para midias externas.

## 7. Formato Obrigatório de Entrega

```markdown
# Resultado Acessibilidade (WCAG 2.2 AA): <APROVADO | PRONTO_COM_PENDENCIAS_HUMANAS>

- Snapshot final: `<snap_final | snap_final_vK>`
- Nivel validado: WCAG 2.2 AA
- Escala utilizada: <N> trabalhadores
- Ondas executadas: Onda 0, Onda 1, Onda 2, Onda 3, Passagem Final
- Rollbacks registrados: <quantidade>
- Passagem final imparcial (Trabalhadores 4, 8, 9 e 10): <LIMPA>

## Comparativo Contra `baseline_onda0.md`

- Violacoes criticas/serias no axe-core: <antes -> depois>
- Bloqueios na simulacao de pessoa cega (teclado + arvore a11y): <antes -> depois>
- Falhas de foco obstruido (2.4.11), hover/foco (1.4.13), alvos (2.5.8) e drags sem ponteiro unico (2.5.7): <antes -> depois>
- Falhas de contraste (4.5:1 / 3:1) e zoom 400%: <antes -> depois>
- Formularios/auth/live regions nao acessiveis (1.3.5 / 3.3.7 / 3.3.8 / 4.1.3): <antes -> depois>

## Matriz de Validacao Final

| Rota / Fluxo | axe-core AA | Simulacao Imparcial | Teclado / Foco / Alvos | Contraste / Zoom 400% | Forms / Auth / ARIA | Status |
|---|---|---|---|---|---|---|

## Verificacao de Proibicoes

- Secao 2 (div clicavel, tabindex > 0, foco oculto/sem outline, 1.4.13, alvo fora da 2.5.8, drag sem ponteiro unico, contraste baixo em ativo, zoom bloqueado, auth/autocomplete 1.3.5, overlay de terceiro): <0 ocorrencias>

## Pendencias Humanas

- <Nenhuma | `rota/componente/midia` | motivo objetivo | acao requerida>
```
