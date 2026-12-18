# Referência: Identidade Visual, Design System e Branding

Execute este fluxo sempre que a tarefa envolver criar, unificar ou auditar a identidade visual de um app ou site, definindo tokens de cor (light/dark mode), escala tipografica e carregamento de fontes, logo em SVG, kit completo de favicons/icones e componentes base do design system.

**Redirecionamentos criticos:** contraste/WCAG -> `sub/workers-acessibilidade.md`; animacoes -> `sub/workers-animacoes-e-microinteracoes.md`; `og:image`/metadados -> `sub/workers-seo.md`.

## 1. Regras Tecnicas de Identidade Visual, Design System e Branding

Aplique todas as regras abaixo em conjunto:

### 1.1 Tokens de Cor, Contraste e Temas (Light/Dark Mode)

- **Tokens semanticos centralizados:** proiba qualquer literal de cor fora dos tokens semanticos (`hex`, `rgb()`, `hsl()`, `oklch()`, `oklab()`, `lab()`, `lch()`, `color-mix()`, cores nomeadas) e classes utilitarias de paleta bruta (ex.: `bg-slate-900`, `bg-[#...]`) ou objetos CSS-in-JS avulsos; mapeie exclusivamente variaveis CSS semanticas no tema (`--bg-canvas`, `--bg-surface`, `--text-primary`, `--text-muted`, `--accent-primary`, `--border-subtle`, `--status-error`, `--focus-ring`).
- **Hierarquia cromatica 60-30-10 sem excesso:** mantenha superficie neutra dominante (~60%), superficie de apoio/cards (~30%) e cor de destaque restrita a ações primarias e estados ativos (~10%). Proiba gradientes neon genericos, excesso de brilho ou multiplas cores primarias competindo na mesma dobra.
- **Paridade Light/Dark sem flash de tema (FOT):** garanta contraste mínimo WCAG AA (`>= 4.5:1` em texto normal e `>= 3:1` em texto grande, icones, bordas e anel de foco) em todos os estados (`default`, `hover`, `active`, `disabled`, `focus-visible`) nos dois temas. Resolva o tema antes da primeira pintura com precedencia `preferencia salva (storage/cookie) -> matchMedia('(prefers-color-scheme: dark)') -> tema padrao`, sincronizando `color-scheme: light` / `dark` no `<html>` (com `suppressHydrationWarning` em SSR) e usando script com `nonce` de CSP (ou hash SHA-256 / script externo bloqueante sem `'unsafe-inline'`).

### 1.2 Tipografia, Escala Modular e Carregamento de Fontes

- **Combinacao intencional e legibilidade:** limite a identidade a no máximo 2 familias tipograficas (ex.: display/titulos + corpo/UI, ou 1 familia variavel + monospace quando houver codigo/dados). Defina escala modular consistente (`clamp()` ou tokens de tamanho/peso), `line-height` confortavel (`1.45` a `1.6` no corpo; `1.1` a `1.25` em títulos) e largura maxima de leitura (`55ch` a `75ch` em blocos corridos).
- **Carregamento rápido sem FOIT nem CLS:** sirva fontes em `woff2` (preferencialmente self-hosted ou via pipeline de build com subsetting, nunca importando 8+ pesos não utilizados de CDN externa), usando `<link rel="preload" as="font" type="font/woff2" crossorigin>` apenas para os 1 ou 2 pesos criticos acima da dobra. Declare `size-adjust`, `ascent-override` e `descent-override` exclusivamente em `@font-face` separado de fallback local (`src: local(...)`, nunca no `@font-face` da webfont); em fontes variaveis, calibre o fallback para o peso dominante do corpo (`400`) ou divida por faixa de peso se houver salto mensuravel, priorizando `font-display: optional` (com `preload`) caso `swap` exceda `CLS <= 0.1` em 4G.

### 1.3 Logo, Kit de Favicons, Iconografia e Primitives de UI

- **Logo vetorial e adaptavel:** entregue o logo da marca em `<svg>` com `viewBox` válido, proporcao preservada e adaptacao clara para `light` e `dark mode` (via `currentColor`, variaveis CSS ou variantes explicitas). Nunca invente marcas registradas de terceiros nem use imagem raster pixelada ou com `aspect-ratio` distorcido; se o cliente ainda não forneceu o logotipo oficial, entregue SVG vetorial provisorio válido vinculado a `Pendencias Humanas`.
- **Suite completa de favicons e manifesto:** inclua `<link rel="icon" type="image/svg+xml">` (com suporte a `prefers-color-scheme` quando aplicavel), fallback `<link rel="icon" href="/favicon.ico" sizes="any">` após o SVG, `apple-touch-icon.png` (`180x180`), entradas separadas no `manifest.webmanifest` para `"purpose": "any"` e `"purpose": "maskable"` (`192x192` e `512x512`, mantendo o simbolo nos 80% centrais com `>= 10%` de margem por lado), e duas tags `<meta name="theme-color">` com `media="(prefers-color-scheme: light)"` e `media="(prefers-color-scheme: dark)"` (sincronizadas via JS em toggle manual).
- **Iconografia única e primitives consistentes:** adote uma única familia de icones SVG com espessura de traco e grid uniformes (`currentColor`, `aria-hidden="true"` em icones decorativos), escala fixa de espacamento (base `4px`/`8px`), raios de borda e sombras consistentes, e componentes base (`Button`, `Input`, `Card`, `Badge`) consumindo exclusivamente os tokens do design system.

## 2. Proibicoes (Gate de Veto)

Nas Ondas 1 e 2, aplique este gate estritamente ao escopo da onda corrente; na Onda 3 e na Passagem Final, aplique de forma integral para bloquear:

- Literais de cor (`hex`, `rgb`, `hsl`, `oklch`/`oklab`/`lab`/`lch`, `color-mix()`, cores nomeadas) ou classes de paleta bruta fora dos tokens semanticos, ou contraste `< 4.5:1` (texto) / `< 3:1` (icones/bordas/foco) em `light` ou `dark mode`.
- Flash de tema errado no carregamento inicial (FOT), script anti-FOT bloqueado por CSP, ausência de `color-scheme` no `<html>` ou paleta com multiplas cores primarias/gradientes conflitantes.
- Carregamento de fontes bloqueante com FOIT, excesso de pesos não usados (`> 4` arquivos de fonte sem justificativa), `size-adjust` aplicado na webfont em vez do fallback `local(...)`, ou troca de fonte causando `CLS > 0.1`.
- Logo sem `viewBox`, pixelado, com `aspect-ratio` distorcido, ilegivel em `dark mode`, ou kit de favicon/manifest incompleto (`svg` + `ico` com `sizes="any"` + `apple-touch-icon` + `manifest` com `"any"` e `"maskable"` separados + 2 `theme-color`). (Exceção válida na Onda 1, Onda 3 e Passagem Final: uso de logo vetorial provisorio válido ou fonte open-source calibrada mantendo HTTP `200`, contraste e `CLS <= 0.1` quando o asset proprietario estiver formalizado em `Pendencias Humanas`.)
- Mistura de bibliotecas/estilos de icones conflitantes (ex.: traco fino misturado com preenchido sem padrão) ou componentes base (`Button`, `Input`, `Card`) ignorando tokens de espacamento/raio.

## 3. Matriz Obrigatória de Validação e Invariantes

Valide o app/site nos cenarios abaixo:

| Cenario | Condição / Perfil | Ferramenta | Alvo de Medicao |
|---|---|---|---|
| Tokens, temas e CSP | `light` e `dark mode` + reload frio | Playwright + DOM computed style | Zero literal/paleta bruta fora de tokens, contraste WCAG AA, `color-scheme` ativo, zero FOT sob CSP |
| Fontes e tipografia | Throttling 4G + inspecao de rede e layout | Playwright Network + CLS | Fontes `woff2` enxutas, `@font-face` fallback `local(...)` calibrado, `CLS <= 0.1`, legibilidade (`55ch-75ch`) |
| Logo e favicons | `<head>`, `manifest.webmanifest` e cabecalho/rodape | Playwright + validação de assets | Logo SVG nitido em `light`/`dark`, `favicon.svg`/`.ico` (`sizes="any"`)/`180x180`/`192x192`/`512x512` (`any` e `maskable` 80% safe-zone) HTTP `200`, 2 `theme-color` |
| Iconografia e primitives | Páginas principais + estados de foco/hover/disabled | Inspecao visual / DOM | 1 familia de icones consistente, espacamento/raios uniformes e tokens aplicados em todos os primitives |

Execute as 5 invariantes deterministicas no projeto:

1. **Fonte única de verdade em tokens:** 100% das cores, fontes, espacamentos, raios e elevacoes dos componentes passam pelos tokens semanticos do design system.
2. **Paridade visual em Light e Dark Mode:** ambos os temas possuem contraste válido em todos os estados, `color-scheme` sincronizado e zero FOT mesmo sob CSP estrita.
3. **Tipografia estavel e rápida:** fontes carregadas em `woff2` sem pesos ociosos, com `@font-face` de fallback `local(...)` calibrado e `CLS <= 0.1`.
4. **Identidade de marca completa e nitida:** logo vetorial adaptavel (ou SVG provisorio válido vinculado a `Pendencias Humanas`) e suite completa de favicons/manifest/theme-color validos sem erro 404.
5. **Sistema de icones e primitives coesos:** familia única de icones e componentes base padronizados sem estilos ad-hoc conflitantes.

## 4. Trabalhadores (Escala Base de 10 Subagentes)

Herdam integralmente o Envelope Autocontido, os Contratos de Saída e a Escala Adaptativa da Seção 3 de `SKILL.md` (definindo `objetivo_refinado` e `blocos_ativos` no Trabalhador 1).

1. **Trabalhador 1 - Mapeador de Identidade, Tokens e Assets (somente leitura):**
   - Entrada: `snap_0/` e briefing/referencias da marca (se fornecidos).
   - Saída: `inventario_brand.md` listando arquivos de CSS/Tailwind/tema, literais/classes de paleta bruta, fontes importadas, logos, favicons/manifest, bibliotecas de icones e primitives existentes.
2. **Trabalhador 2 - Auditor de Cores, Tokens e Temas (somente leitura):**
   - Entrada: `inventario_brand.md`, `baseline_onda0.md` e folhas de estilo/componentes.
   - Saída: lista priorizada (`arquivo:linha`) de violacoes da Seção 1.1 (literais ou classes de paleta fora de tokens, falhas de contraste em light/dark, FOT, falta de `nonce`/CSP ou `color-scheme`, quebra de hierarquia 60-30-10).
3. **Trabalhador 3 - Auditor de Tipografia e Carregamento de Fontes (somente leitura):**
   - Entrada: `inventario_brand.md`, `baseline_onda0.md` e configuração de fontes/HTML/CSS.
   - Saída: lista priorizada (`arquivo:linha`) de violacoes da Seção 1.2 (excesso de familias/pesos, falta de `woff2`/`preload` seletivo, `size-adjust` mal aplicado fora do fallback `local(...)`, CLS em 4G, `line-height`/`ch` inadequados).
4. **Trabalhador 4 - Auditor de Logo, Favicons, Icones e Primitives (somente leitura):**
   - Entrada: `inventario_brand.md`, `baseline_onda0.md` e assets/componentes UI.
   - Saída: lista priorizada (`arquivo:linha`) de violacoes da Seção 1.3 (logo raster borrado ou SVG sem `viewBox`/adaptacao dark, favicons/`sizes="any"`/`manifest` `"any"`+`"maskable"`/2 `theme-color` faltando ou 404, mistura de icones, primitives com estilos ad-hoc).
5. **Trabalhador 5 - Tribunal Pre-Edicao: Advogados RED e BLUE Isolados (filtro arquitetural, somente leitura):**
   - **Título Especialista:** Designer UI/UX Senior / Arquiteto de Design System (RED ataca quebra de contraste, FOT/CSP, CLS de fontes e tokens inconsistentes; BLUE defende hierarquia cromatica, tipografia e coesao visual a preservar, em isolamento estrito entre si -> Juiz Imparcial decide o filtro).
   - Entrada: plano da onda consolidado a partir dos Trabalhadores 2, 3 e 4 + `inventario_brand.md`.
   - Saída: `APROVADO` ou `VETADO` com prova técnica para qualquer violacao aplicavel da Seção 2, risco de quebrar contraste ao mudar tokens, conflito de CSP no anti-FOT ou quebra de `manifest`/build de assets.
6. **Trabalhador 6 - Aplicador de Fundacao: Tokens, Fontes, Logo e Favicons (escrita isolada em `work_brand/`):**
   - Entrada: onda aprovada da Onda 1 (definicao/consolidacao de tokens semanticos de cor, espaco, raio e tipografia, script anti-FOT com `nonce`/CSP e `color-scheme`, `@font-face` de fallback `local(...)` + `woff2`, logo SVG adaptavel ou provisorio válido quando asset oficial faltar, e suite completa de favicons/`manifest.webmanifest`/2 `theme-color`) e limpeza final de assets/CSS obsoletos na Onda 3.
   - Saída: fundacao visual do design system e assets de marca estruturados.
7. **Trabalhador 7 - Aplicador de Primitives, Iconografia e Migração de Componentes (escrita isolada em `work_brand/`):**
   - Entrada: onda aprovada das Ondas 2 e 3 (Seções 1.1, 1.2 e 1.3: migração de literais/classes de paleta bruta para tokens semanticos, padronizacao de `Button`/`Input`/`Card`/`Badge`, unificacao da familia de icones SVG e ajuste fino de contraste/hierarquia em light e dark mode).
   - Saída: interface inteira consumindo o design system com consistência visual.
8. **Trabalhador 8 - Verificador de Matriz Real (execução deterministica):**
   - Entrada: `work_brand/` (ou `snap_0/` na Onda 0; `snap_final/` ou `snap_final_vK/` na passagem final), `baseline_onda0.md` e registro factual de pendencias humanas.
   - Saída: `baseline_onda0.md` (Onda 0) ou `validacao_onda.md` (Ondas 1 a 3, corretivas e passagem final) medindo contraste computado em light/dark, zero FOT sob CSP no reload frio, peso/CLS de fontes em 4G e HTTP `200` de todos os favicons/manifest/logos (sem reprovar logo provisorio válido ou fonte open-source calibrada vinculados a `Pendencias Humanas`).
9. **Trabalhador 9 - Tribunal dos Trabalhadores: Advogados RED e BLUE Isolados -> Juiz Imparcial (auditoria pos-edicao, somente leitura):**
   - **Título Especialista:** Designer UI/UX Senior / QA Visual (BLUE defende coesao de tokens, contraste e identidade; RED ataca literais fora de tokens, FOT/CSP, CLS ou assets irregulares; Juiz Imparcial inicia em `VETADO` e decide apenas com base nas provas brutas).
   - Entrada exclusiva: diff real (`snap_{N-1}` vs `work_brand` por onda, ou `snap_0` vs `snap_final` (ou `snap_final_vK` mais recente) na passagem final), `baseline_onda0.md`, `validacao_onda.md` e registro factual de pendencias humanas. Proibido ler explicacoes dos Trabalhadores 6 e 7.
   - Saída: `APROVADO` ou `VETADO` com prova de linha/log/trace para qualquer violacao da Seção 2 no escopo da onda (ou integral na Onda 3 e passagem final, aceitando substituicao provisoria válida documentada em `Pendencias Humanas`).
10. **Trabalhador 10 - Consolidador de Evidências (somente leitura):**
    - Entrada: `baseline_onda0.md`, `validacao_onda.md`, veredito do Trabalhador 9 e registro de pendencias humanas.
    - Saída: decisão de ciclo (promover snapshot, rollback ou passagem final) e relatorio final no formato obrigatorio.

## 5. Fluxo em Ondas, Rollback e Passagem Final

Execute a Onda 0 em `snap_0/` e depois as Ondas 1 a 3 nesta ordem, promovendo `work_brand/` para `snap_N/` em cada onda de edição apenas após aprovacao simultanea dos Trabalhadores 8 e 9:

0. **Onda 0 - Baseline Obrigatório:** execute Trabalhador 1 (`inventario_brand.md` com `objetivo_refinado` e `blocos_ativos`), Trabalhadores 1+5 gerando `perguntas_brand.md` com auditoria anti-bajulacao das premissas do pedido (`SKILL.md` Seção 4 e 5), Trabalhador 8 diretamente em `snap_0/` (`baseline_onda0.md`) e Trabalhadores 2, 3 e 4 sobre `snap_0/` (usando `perguntas_brand.md` como piso mínimo), sem criar `work_brand/` nem promover snapshot.
1. **Onda 1 - Fundacao Visual, Fontes, Logo e Favicons:** crie/unifique tokens semanticos, script anti-FOT com `nonce`/CSP e `color-scheme`, pipeline de fontes `woff2` + fallback `local(...)`, logo SVG adaptavel (ou provisorio válido) e kit completo de favicons/`manifest`/2 `theme-color` (Trabalhador 6).
2. **Onda 2 - Primitives, Iconografia e Migração de Tokens:** migre literais e classes de paleta bruta das páginas e componentes para os tokens do design system, unifique a familia de icones e padronize primitives base (Trabalhador 7).
3. **Onda 3 - Ajuste Fino Light/Dark e Limpeza Final:** valide contraste e hierarquia 60-30-10 em todas as telas e estados (Trabalhador 7); em seguida, remova fontes não usadas, icones duplicados, favicons obsoletos e CSS legado (Trabalhador 6).

### Sequência por Onda, Rollback e Passagem Final

Siga a Sequência Padrão, Onda Única (`<= 3` arquivos), Pulo de Onda Vazia, Teto de 2 Rollbacks por onda e Teto de 2 Ondas Corretivas (`snap_final_vK/`) da Seção 4 de `SKILL.md`. Na Onda 3 e em eventual Onda Corretiva, valide 100% da matriz e das invariantes do dominio.

## 6. Critérios de Conclusao do Dominio

Encerre com um dos dois estados de dominio abaixo (interrupcao manual e teto global seguem `SKILL.md`):

- **APROVADO:** 100% da matriz de cenarios e das 5 invariantes aprovadas sem regressoes, zero violacoes da Seção 2 no diff acumulado e 1 passagem final limpa sobre `<snap_final | snap_final_vK>` sem edicoes pendentes (reaproveitando `validacao_onda.md` + T9/T10 quando `snap_final/` for promocao bit-a-bit da ultima onda, conforme `SKILL.md` Seção 4).
- **PRONTO_COM_PENDENCIAS_HUMANAS:** todo o design system, tokens, fontes calibradas, favicons e primitives aprovados em passagem final limpa (com logo SVG provisorio válido e/ou fonte open-source calibrada mantendo HTTP `200`, contraste e `CLS <= 0.1`), restando apenas entrega pelo cliente de arquivo oficial final de logotipo proprietario ou fonte licenciada paga.

## 7. Formato Obrigatório de Entrega

```markdown
# Resultado Identidade Visual e Design System: <APROVADO | PRONTO_COM_PENDENCIAS_HUMANAS>

- Snapshot final: `<snap_final | snap_final_vK>`
- Escala utilizada: <N> trabalhadores
- Ondas executadas: Onda 0, Onda 1, Onda 2, Onda 3, Passagem Final
- Rollbacks registrados: <quantidade>
- Passagem final imparcial (Trabalhadores 8, 9 e 10): <LIMPA>

## Comparativo Contra `baseline_onda0.md`

- Literais/classes de cor migrados para tokens semanticos: <antes -> depois>
- Contraste WCAG AA em Light/Dark Mode e flash de tema (CSP/`color-scheme`): <antes -> depois>
- Tipografia (`woff2`, fallback `local(...)`, pesos carregados e CLS de fonte): <antes -> depois>
- Logo SVG, kit de favicons/manifest/theme-color e familia de icones: <antes -> depois>

## Matriz de Validacao Final

| Superficie / Componente | Tokens / Contraste | Light / Dark / CSP | Fontes / CLS | Logo / Favicons / Icones | Status |
|---|---|---|---|---|---|

## Verificacao de Proibicoes

- Secao 2 (literal/paleta fora de tokens, contraste baixo, FOT/CSP, excesso de fontes/CLS, logo/favicon irregular sem pendencia humana, icones misturados): <0 ocorrencias>

## Pendencias Humanas

- <Nenhuma | `asset/fonte` | motivo objetivo | acao requerida>
```
