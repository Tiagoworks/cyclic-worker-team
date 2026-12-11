# Referencia: Portfolio, Vitrine e Galeria de Projetos

Execute este fluxo sempre que a tarefa envolver estruturar ou otimizar galerias visuais, portfolios de trabalhos, casos de projetos ou comparadores visuais ("antes e depois") em landing pages de profissionais (arquitetos, designers, fotografos, dentistas, engenheiros, etc.), garantindo carregamento leve em redes moveis, fidelidade de proporcao e interacao acessivel.

Escopo exclusivo: otimizacao de imagens de vitrine (`srcset`/`sizes`, AVIF/WebP com fallback, `aspect-ratio` fixo e `object-position` calibrado contra distorcao, corte de rostos e CLS), carregamento progressivo/paginacao leve em 4G sem baixar dezenas de megabytes no load inicial, filtros por especialidade sincronizados via URL, lightbox/modal acessivel com zoom mobile e comparador "antes e depois" acessivel por teclado e ponteiro unico (apenas quando permitido pelo conselho profissional). Regras de permissao/vedacao de "antes e depois" por conselho ficam em `references/workers-etica-profissional-e-conselhos.md`; acessibilidade geral fica em `references/workers-acessibilidade.md`; responsividade pura fica em `references/workers-responsividade-total.md`; animacoes ficam em `references/workers-animacoes-e-microinteracoes.md`; SEO de imagens fica em `references/workers-seo.md`.

## 1. Regras Tecnicas de Portfolio e Vitrine

Aplique todas as regras abaixo em conjunto:

### 1.1 Fidelidade Visual, Proporcoes e Otimizacao de Midia

- **Zero distorcao e foco preservado:** preserve sempre a proporcao natural das fotografias ou aplique `aspect-ratio` explicito com `object-fit: cover` e ponto focal calibrado por imagem (`object-position`, ex.: `center top` em retratos) para nao amputar rostos ou detalhes criticos do caso. Defina `width` e `height` no HTML para evitar CLS.
- **Entrega responsiva e formatos modernos:** utilize `<picture>` ou `srcset`/`sizes` servindo miniaturas dimensionadas para a largura real do card na grade (ex.: `400w`/`800w` nos cards, reservando resolucao maior `1200w+` apenas ao abrir o lightbox), em formato `avif`/`webp` com fallback `jpeg`/`png`.
- **Carregamento leve em 4G sem prejudicar LCP:** aplique `loading="lazy"` e `decoding="async"` exclusivamente em imagens da vitrine abaixo da dobra; para qualquer imagem de vitrine visivel acima da dobra/LCP, proiba `loading="lazy"` e utilize `loading="eager"` com `fetchpriority="high"` quando aplicavel. Limite a exibicao inicial a 6 a 9 itens visiveis com botao "Ver mais projetos" ou paginacao leve.

### 1.2 Filtros por Especialidade, Lightbox e Comparador Antes/Depois

- **Filtros por especialidade com deep-link e contagem:** use botoes reais (`<button aria-pressed="true|false">`) sincronizando a categoria ativa na URL (`URLSearchParams`/historico) para preservar estado em reload ou compartilhamento. Execute a filtragem sobre o conjunto completo de projetos antes do recorte de paginacao (nunca apenas sobre cards ja montados no DOM), mantenha o layout estavel ao filtrar, anuncie o total resultante via `aria-live="polite"` e exiba estado vazio util quando necessario.
- **Lightbox / visualizacao detalhada acessivel:** ao abrir um projeto em detalhe, carregue a imagem HD sob demanda preservando pinch-to-zoom nativo no mobile (ou controle de zoom dedicado sem bloquear gestos via `touch-action: none` na imagem). Use `role="dialog"` e `aria-modal="true"` com focus trap ativo, legenda objetiva, navegacao proximo/anterior por botoes e setas do teclado, fechamento por `Esc` e restauracao de foco no card acionador.
- **Comparador "antes e depois" (somente onde permitido):** antes de manter ou criar comparador antes/depois, consulte o recorte do conselho ativo em `inventario_portfolio.md` (de `references/workers-etica-profissional-e-conselhos.md`). Quando permitido, implemente via `PointerEvents` com `touch-action: pan-y` na alca/trilha para nao travar o scroll touch, suporte a **clique direto** em qualquer ponto da barra, setas + `Home`/`End` no teclado (`role="slider"`, `aria-label`, `aria-valuemin`/`aria-valuemax`/`aria-valuenow` e `aria-valuetext` dinamico) e `alt` distintos para as imagens "antes" e "depois".

## 2. Proibicoes (Gate de Veto)

Nas Ondas 1 e 2, aplique este gate estritamente ao escopo da onda corrente; na Onda 3 e na Passagem Final, aplique de forma integral para bloquear:

- Fotos distorcidas (esticadas/achatadas), rostos ou detalhes criticos cortados por `object-position` inadequado, ou imagens sem `width`/`height` causando CLS.
- Miniaturas da grade carregando arquivos originais gigantes (`> 1 MB` / `> 2000px`), mais de 12 imagens pesadas carregadas no load inicial, ou uso de `loading="lazy"` em imagem da vitrine visivel acima da dobra (LCP).
- Lightbox sem `role="dialog"`/`aria-modal="true"`, sem focus trap, sem `Esc`/restauracao de foco, ou bloqueando pinch-to-zoom no mobile.
- Comparador antes/depois sem `PointerEvents`/`touch-action: pan-y`, sem alternativa de clique/teclado (`Home`/`End` + setas, `2.5.7`), sem `alt` distintos ou exibido em profissao onde o conselho proibe a comparacao.
- Filtros construidos com `<div>` clicavel sem `aria-pressed`, sem sincronizacao na URL, filtrando apenas itens ja paginados ou sem anuncio `aria-live`. (Excecao em Passagem Final: ausencia de foto HD final ou TCLE formalizada em `Pendencias Humanas` com fallback neutro sem CLS, distorcao ou falha de acessibilidade.)

## 3. Matriz Obrigatoria de Validacao e Invariantes

Valide a vitrine e os fluxos visuais nos cenarios abaixo:

| Cenario | Condicao / Perfil | Ferramenta | Alvo de Medicao |
|---|---|---|---|
| Peso e otimizacao em 4G | Carga inicial com throttling Slow 4G | Playwright / DevTools Network | Thumbnails `webp`/`avif`, `loading="eager"` acima da dobra / `lazy` abaixo, peso controlado |
| Fidelidade, foco e CLS | Desktop (`1440px`) e Mobile (`375px`) | Playwright DOM check + trace | Zero distorcao, `object-position` preservando rostos/detalhes, `CLS <= 0.1` |
| Filtros e deep-link | Troca de categoria, reload via URL e teclado | Playwright | `<button aria-pressed>`, filtro no dataset completo, URL sincronizada, `aria-live="polite"` |
| Lightbox e Antes/Depois | Abertura, pinch/zoom mobile, `Esc`, slider touch e teclado | Playwright + teclado | Imagem HD sob demanda, `role="dialog"` + focus trap, slider `PointerEvents` + `2.5.7` |

Execute as 5 invariantes deterministicas na vitrine:

1. **Fotos sem distorcao, sem corte critico e sem CLS:** 100% das imagens preservam proporcao natural ou `object-fit: cover` com `object-position` calibrado e dimensoes explicitas.
2. **Carga enxuta em rede movel:** grade inicial limitada com lazy loading apenas abaixo da dobra, LCP protegido e imagens HD carregadas sob demanda no lightbox.
3. **Filtros semanticos, sincronizados e estaveis:** troca de especialidade via botoes acessiveis filtrando todo o catalogo, sincronizada na URL e anunciada sem saltos.
4. **Lightbox completo por teclado, toque e ponteiro:** `role="dialog"` com focus trap, pinch-to-zoom preservado, navegacao proximo/anterior, `Esc` e restauracao de foco.
5. **Conformidade de comparador (quando aplicavel):** antes/depois permitido pelo conselho e operavel por `PointerEvents`, clique direto e teclado (`2.5.7`).

## 4. Trabalhadores (Escala Base de 10 Subagentes)

Herdam integralmente o Envelope Autocontido, os Contratos de Saida e a Escala Adaptativa da Secao 2 de `SKILL.md` (definindo `objetivo_refinado` e `blocos_ativos` no Trabalhador 1).

1. **Trabalhador 1 - Mapeador de Vitrine e Midia (somente leitura):**
   - Entrada: `snap_0/` (e reatualizado apos promocao de `snap_1/`, `snap_2/`, `snap_final/` e `snap_final_vK/`).
   - Saida: `inventario_portfolio.md` listando galerias, posicao em relacao a dobra, quantidade/peso de imagens, filtros, lightbox, comparadores antes/depois e profissao/conselho vinculado.
2. **Trabalhador 2 - Auditor de Imagens, Proporcoes e Peso 4G (somente leitura):**
   - Entrada: `inventario_portfolio.md`, `baseline_onda0.md` e codigo/assets.
   - Saida: lista priorizada (`arquivo:linha`) de violacoes da Secao 1.1 (fotos esticadas, `object-position` cortando rostos/detalhes, falta de `width`/`height`, arquivos gigantes na grade, `loading="lazy"` na dobra).
3. **Trabalhador 3 - Auditor de Filtros, Lightbox e Comparador (somente leitura):**
   - Entrada: `inventario_portfolio.md`, `baseline_onda0.md`, recorte do conselho ativo em `inventario_portfolio.md` (ou `Conselho: N/A`) e componentes de UI.
   - Saida: lista priorizada (`arquivo:linha`) de violacoes da Secao 1.2 (filtros sem `aria-pressed`/URL/`aria-live`, lightbox sem focus trap/pinch-zoom/`Esc`, comparador sem `PointerEvents`/clique/`Home`/`End` ou em profissao vedada).
4. **Trabalhador 4 - Auditor de Legendas e Contexto de Casos (somente leitura):**
   - Entrada: `inventario_portfolio.md`, `baseline_onda0.md` e dados dos projetos.
   - Saida: lista priorizada (`arquivo:linha`) de imagens sem `alt` contextual (inclusive `alt` distintos em antes/depois), projetos sem legenda objetiva ou midias ausentes sem registro em pendencias humanas.
5. **Trabalhador 5 - Advogado do Diabo Pre-Edicao (filtro arquitetural, somente leitura):**
   - Entrada: plano da onda consolidado a partir do snapshot vigente (`snap_{N-1}/`) + `inventario_portfolio.md` atualizado + recorte do conselho ativo em `inventario_portfolio.md` (ou `Conselho: N/A`).
   - Saida: `APROVADO` ou `VETADO` com prova tecnica para qualquer violacao aplicavel da Secao 2, risco de manter comparador vedado por conselho ou quebrar paginacao/filtros.
6. **Trabalhador 6 - Aplicador de Pipeline de Imagens e Paginacao (escrita isolada em `work_port/`):**
   - Entrada: onda aprovada da Onda 1 (geracao/configuracao de thumbnails `webp`/`avif`, `srcset`/`sizes`, `aspect-ratio`/`object-fit: cover` + `object-position`, `loading="eager"` na dobra / `lazy` abaixo e limite inicial + "Ver mais") e limpeza final na Onda 3.
   - Saida: pipeline leve de midia na Onda 1 e remocao na Onda 3 apenas de assets nao referenciados em HTML, CSS ou estruturas JS do lightbox.
7. **Trabalhador 7 - Aplicador de Filtros, Lightbox e Comparador (escrita isolada em `work_port/`):**
   - Entrada: onda aprovada das Ondas 2 e 3 (Secoes 1.1 e 1.2: botoes de filtro com `aria-pressed`/URL/dataset completo/`aria-live`, lightbox com `role="dialog"`, focus trap, pinch-zoom, `Esc` e restauracao de foco, legendas/`alt` contextuais e comparador antes/depois acessivel ou remocao se vedado pelo conselho).
   - Saida: vitrine interativa, acessivel e conforme as regras da profissao.
8. **Trabalhador 8 - Verificador de Matriz Real (execucao deterministica):**
   - Entrada: `work_port/` (ou `snap_0/` na Onda 0; `snap_final_vK/` em eventual onda corretiva) e `baseline_onda0.md`.
   - Saida: `baseline_onda0.md` (Onda 0) ou `validacao_onda.md` (Ondas 1 a 3 e eventuais corretivas) medindo peso em Slow 4G, CLS, proporcao/corte, filtros com deep-link, lightbox e comparador.
9. **Trabalhador 9 - Advogado do Diabo Pos-Edicao (auditoria imparcial, somente leitura):**
   - Entrada exclusiva: diff real (`snap_{N-1}` vs `work_port` por onda, ou `snap_0` vs `snap_final` (ou `snap_final_vK` mais recente) na passagem final), `baseline_onda0.md`, `validacao_onda.md`, `inventario_portfolio.md`, recorte do conselho ativo em `inventario_portfolio.md` (ou `Conselho: N/A`) e registro factual de pendencias humanas. Proibido ler explicacoes dos Trabalhadores 6 e 7.
   - Saida: `APROVADO` ou `VETADO` com prova de linha/log/trace para qualquer violacao da Secao 2 no escopo da onda (ou integral na Onda 3 e passagem final, aceitando fallbacks neutros documentados em `Pendencias Humanas`).
10. **Trabalhador 10 - Consolidador de Evidencias (somente leitura):**
    - Entrada: `baseline_onda0.md`, `validacao_onda.md`, veredito do Trabalhador 9 e registro de pendencias humanas.
    - Saida: decisao de ciclo (promover snapshot, rollback ou passagem final) e relatorio final no formato obrigatorio.

## 5. Fluxo em Ondas, Rollback e Passagem Final

Execute a Onda 0 em `snap_0/` e depois as Ondas 1 a 3 nesta ordem, promovendo `work_port/` para `snap_N/` em cada onda de edicao apenas apos aprovacao simultanea dos Trabalhadores 8 e 9 (atualizando `inventario_portfolio.md` sobre o snapshot promovido antes de planejar a onda seguinte):

0. **Onda 0 - Baseline Obrigatorio:** execute Trabalhador 1 (`inventario_portfolio.md`), auditoria anti-bajulacao/questionamento de premissas do pedido (`SKILL.md` Secao 4) via Trabalhadores 1 e 5 sobre `snap_0/` (bloqueando comparador antes/depois vedado por conselho ou asset ausente em `Pendencias Humanas`), Trabalhador 8 diretamente em `snap_0/` (`baseline_onda0.md`) e Trabalhadores 2, 3 e 4 sobre o baseline, sem criar `work_port/` nem promover snapshot.
1. **Onda 1 - Otimizacao de Midia, Proporcoes e Carga Progressiva:** configure `webp`/`avif`, `srcset`/`sizes`, `width`/`height` + `object-fit: cover` + `object-position`, `loading="eager"` acima da dobra / `lazy` abaixo e limite inicial de itens visiveis (Trabalhador 6).
2. **Onda 2 - Filtros, Lightbox e Legendas:** implemente filtros com `aria-pressed`/URL/`aria-live` sobre todo o dataset, lightbox com carga HD sob demanda, pinch-zoom, focus trap, `Esc` + restauracao de foco e `alt`/legendas contextuais (Trabalhador 7).
3. **Onda 3 - Comparador Antes/Depois (ou Remocao) e Limpeza Final:** ajuste comparador para `PointerEvents`/clique/`Home`/`End` se permitido ou remova se vedado pelo conselho (Trabalhador 7); em seguida, remova imagens obsoletas nao referenciadas em HTML, CSS ou JS do lightbox e CSS legado de grade (Trabalhador 6).

### Sequencia por Onda, Rollback e Passagem Final

Siga a Sequencia Padrao, Onda Unica (`<= 3` arquivos), Pulo de Onda Vazia, Teto de 2 Rollbacks por onda e Teto de 2 Ondas Corretivas (`snap_final_vK/`) da Secao 3 de `SKILL.md`. Na Onda 3 e em eventual Onda Corretiva, valide 100% da matriz e das invariantes do dominio.

## 6. Criterios de Conclusao do Dominio

Encerre com um dos dois estados de dominio abaixo (interrupcao manual e teto global seguem `SKILL.md`):

- **APROVADO:** 100% da matriz de cenarios e das 5 invariantes aprovadas sem regressoes, zero violacoes da Secao 2 no diff acumulado e 1 passagem final limpa sobre `<snap_final | snap_final_vK>` sem edicoes pendentes (reaproveitando `validacao_onda.md` + T9/T10 quando `snap_final/` for promocao bit-a-bit da ultima onda, conforme `SKILL.md` Secao 3).
- **PRONTO_COM_PENDENCIAS_HUMANAS:** toda a vitrine, otimizacao de midia, filtros, lightbox e comparador aprovados em passagem final limpa (fallbacks neutros sem CLS, distorcao ou falha de acessibilidade), restando apenas envio pelo profissional de fotografias finais em alta resolucao ou autorizacao de uso de imagem de clientes.

## 7. Formato Obrigatorio de Entrega

```markdown
# Resultado Portfolio e Vitrine: <APROVADO | PRONTO_COM_PENDENCIAS_HUMANAS>

- Snapshot final: `<snap_final | snap_final_vK>`
- Escala utilizada: <N> trabalhadores
- Ondas executadas: Onda 0, Onda 1, Onda 2, Onda 3, Passagem Final
- Rollbacks registrados: <quantidade>
- Passagem final imparcial (Trabalhadores 8, 9 e 10): <LIMPA | PENDENTE | REPROVADA>

## Comparativo Contra `baseline_onda0.md`

- Peso inicial das imagens da vitrine em 4G: <antes -> depois>
- Imagens sem distorcao (`aspect-ratio`/`object-fit`/`object-position`) e CLS: <antes -> depois>
- Filtros com URL/dataset completo e lightbox acessivel: <antes -> depois>
- Comparador antes/depois (permitido/acessivel ou removido): <antes -> depois>

## Matriz de Validacao Final

| Componente | Otimizacao / Peso 4G | Proporcao / Foco / CLS | Filtros / Lightbox | Comparador / Conselho | Status |
|---|---|---|---|---|---|

## Verificacao de Proibicoes

- Secao 2 (foto distorcida/cortada, imagem pesada ou lazy na dobra, lightbox sem focus trap/zoom/Esc, comparador sem 2.5.7 ou vedado, filtro sem URL/aria-pressed): <0 ocorrencias>

## Pendencias Humanas

- <Nenhuma | `projeto/imagem` | motivo objetivo | acao requerida>
```
