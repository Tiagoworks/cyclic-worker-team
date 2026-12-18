# Referência: SEO Técnico, Metadados, SEO Local e Compartilhamento

Execute este fluxo sempre que a tarefa envolver garantir indexacao e rastreamento limpo por buscadores, corrigir SSR/prerender para conteúdo visível no HTML inicial, padronizar `<title>`, `meta description`, canonicals, `robots.txt`, sitemap XML, redirecionamentos sem cadeias, dados estruturados (JSON-LD), `hreflang`, SEO local (NAP, Google Meu Negocio, `LocalBusiness`) ou previews de compartilhamento social (Open Graph e Twitter Cards).

**Redirecionamentos criticos:** i18n/traducao -> `sub/workers-ux-writing-e-i18n.md`; acessibilidade -> `sub/workers-acessibilidade.md`; galerias/vitrine -> `sub/workers-portfolio-e-vitrine.md`.

## 1. Regras Tecnicas de SEO, SEO Local e Compartilhamento

Aplique todas as regras abaixo em conjunto:

### 1.1 Rastreabilidade, Indexacao, Canonicals e Redirecionamentos

- **HTML inicial indexavel (SSR/SSG/Prerender):** toda página pública que deve ranquear precisa entregar título, heading `<h1>`, conteúdo principal, links internos e metadados diretamente no HTML inicial da resposta HTTP `200`, sem depender de fetch client-side após hidratacao para existir. Rotas privadas/autenticadas (dashboard, checkout, configuracoes, preview/staging) devem emitir obrigatoriamente o header HTTP `X-Robots-Tag: noindex, nofollow` (inclusive em respostas `401`/`403` e redirects `3xx` para login), reservando `<meta name="robots" content="noindex, nofollow">` como reforco apenas em rotas que entregam HTML `200` direto ao crawler, e nunca aparecer no sitemap.
- **Unificacao de dominio e redirects em 1 salto:** force HTTPS e um único host canonico (`www` ou apex). Aplique politica única de trailing slash e remoção de `.html`/`/index` estritamente em rotas de páginas HTML (excluindo `/robots.txt`, `/sitemap*.xml`, arquivos estaticos com extensao e endpoints `/api/*` ou webhooks). Qualquer variacao de página HTML (HTTP, host secundario, URL legada) deve retornar `301` ou `308` direto para a URL canonica final em **no máximo 1 salto** (zero cadeias `301 -> 301` ou loops).
- **Canonical absoluto e consistente:** toda página indexavel deve declarar exatamente 1 `<link rel="canonical" href="https://...">` absoluto apontando para si mesma (incluindo páginas de paginacao indexaveis como `?page=2` ou `/page/2`, que devem ser auto-referentes e nunca apontar para a página `1`; consolide apenas filtros/UTM para a URL dona canonica). O owner declarado no canonical deve coincidir 100% com o destino do redirect, links internos, sitemap e o `@id`/`url` da entidade principal da rota no JSON-LD (`WebPage`, `Article`, `Product`, `LocalBusiness`), permitindo URLs canonicas proprias para entidades referenciadas (`Organization`, `WebSite`, `Person` e itens de `BreadcrumbList`). Proiba combinar `noindex` com `<link rel="canonical">` apontando para outra URL.
- **`robots.txt` e bloqueios seguros:** nunca bloqueie CSS, JS ou imagens necessarios para renderização no `robots.txt`. Se uma URL precisa ser desindexada, mantenha-a rastreavel no `robots.txt` para que o bot leia o `noindex` (ou use `X-Robots-Tag: noindex` em headers HTTP para PDFs/midias). Referencie a URL absoluta do sitemap no `robots.txt`.
- **Sitemap XML limpo:** inclua no `sitemap.xml` apenas URLs canonicas, indexaveis e com resposta HTTP `200`. Proiba URLs com `noindex`, redirecionamentos `3xx`, erros `4xx/5xx`, parametros de rastreamento ou páginas bloqueadas no `robots.txt`. Atualize `<lastmod>` apenas quando houver mudança real de conteudo.

### 1.2 Metadados On-Page, Compartilhamento Social e `hreflang`

- **Título e description unicos por rota:** gere `<title>` único por página (ideal `50-60` caracteres, palavra principal no inicio + marca no fim) e `<meta name="description">` única (`120-155` caracteres) orientada a clique, sem keyword stuffing nem duplicacao entre rotas dinamicas.
- **Hierarquia semantica e links internos rastreaveis:** exija exatamente 1 `<h1>` descritivo por página coerente com o `<title>`, sem pular níveis (`h1 -> h2 -> h3`). Links de navegação e paginacao devem usar `<a href="...">` real (proibido navegar por `<div onClick>` ou `<button>` sem link real), com texto ancora descritivo (proibido `"clique aqui"` ou `"leia mais"` genérico) e zero links internos quebrados (`404`) ou apontando para redirects.
- **Open Graph e Twitter Cards completos:** toda rota pública compartilhavel deve emitir `og:type`, `og:title`, `og:description`, `og:url` (identico ao canonical), `og:site_name`, `og:image` em formato `JPEG` ou `PNG` com URL HTTPS absoluta (`1200x630` px, < 5 MB, com `og:image:width`, `og:image:height` e `og:image:alt` sem bloquear o crawler de imagem no `robots.txt`) e `twitter:card` (`summary_large_image` ou `summary`). Enquanto a arte definitiva estiver pendente de produção humana, sirva um asset fallback/placeholder `JPEG`/`PNG` válido (`200`, `1200x630`).
- **Multi-idioma e `hreflang` (quando aplicavel):** quando o site tiver versões em multiplos idiomas/regioes, emita `<link rel="alternate" hreflang="<bcp47>" href="https://...">` reciprocos entre todas as variantes, incluindo auto-referencia e `x-default`. Proiba `hreflang` apontando para URLs `noindex`, `404` ou redirecionadas, e proiba `en-XA`/pseudo-locales em tags `hreflang` ou sitemap.

### 1.3 Dados Estruturados (JSON-LD), SEO Local por Regime, Imagens e CWV

- **JSON-LD válido e fiel ao visível:** emita `<script type="application/ld+json">` usando vocabulario `https://schema.org` adequado ao tipo da página (`Organization`/`WebSite`, `Person`, `BreadcrumbList`, `Article`/`BlogPosting`, `Product`/`Offer`, `SoftwareApplication`, `FAQPage` apenas onde houver FAQ visível, `LocalBusiness`/`Physician`/`LegalService`/`ProfessionalService`). Todo campo declarado no JSON-LD (título, autor, data, preco, avaliacao, disponibilidade, perguntas, endereco, telefone, horarios) deve existir visivelmente na página; proiba markup enganoso ou campos obrigatorios vazios.
- **SEO local por regime e multi-unidade (sem *doorway pages*):** aplique estritamente o regime real do negocio:
  - **100% online sem sede fisica:** use `Organization`/`Person` (vedado emitir `LocalBusiness`, fabricar endereco, mapa fisico ou link "como chegar").
  - **Atendimento regional sem balcao público (SAB):** use `LocalBusiness`/subtipo com `areaServed`, telefone/horarios e `sameAs` (apenas se houver URL pública verificada), sem expor `streetAddress`, `geo` completo ou link "como chegar".
  - **Atendimento presencial (unidade única):** exija NAP completo identico entre rodape/pagina de contato, embed/link do mapa e `LocalBusiness` (`address`, `geo`, `openingHoursSpecification`), mais link funcional para rotas ("como chegar") e avaliacoes sem inventar notas. Emita `sameAs` para o Google Meu Negocio somente quando houver URL pública verificada (se pendente, omita sem string vazia e registre em Pendencias Humanas).
  - **Multiplas unidades fisicas (multi-location):** cada unidade deve ter URL canonica propria (`/unidades/<unidade>`) com conteúdo específico real (distinguindo-a de *doorway page*), `LocalBusiness` exclusivo com `@id`/`url` identicos ao canonical dessa rota (vinculado a matriz via `parentOrganization`) e NAP/mapa/horarios/`sameAs` proprios; na home/contato agregadora, use `Organization` como entidade principal sem fundir atributos de unidades distintas em um único `LocalBusiness`.
  - **Veto a *doorway pages*:** proiba páginas locais duplicadas que apenas trocam nome de cidade/bairro mantendo o mesmo texto.
- **Imagens e midia otimizadas para busca:** use nomes de arquivo descritivos (hifenizados), `alt` contextual (sem keyword stuffing), dimensoes explicitas (`width`/`height` ou `aspect-ratio`) para zerar CLS, formatos modernos (`webp`/`avif` com fallback) no corpo da página e `fetchpriority="high"` apenas na imagem LCP acima da dobra (nunca `loading="lazy"` no elemento LCP).
- **Páginas de erro, paginacao e parametros:** rotas inexistentes devem retornar HTTP `404` ou `410` real (proibido soft 404 retornando `200` com mensagem de "não encontrado"). Parametros de ordenacao/busca interna/UTM não devem gerar milhoes de URLs indexaveis duplicadas (controle via canonical para a URL limpa em filtros/UTM ou `noindex` sem canonical cruzado em páginas de busca interna).
- **Core Web Vitals e estabilidade de carregamento:** garanta HTML limpo, CSS crítico sem bloqueio excessivo, fontes com `font-display: swap` e scripts de terceiros adiados (`defer`/async) para manter em lab `LCP <= 2.5s`, `TBT <= 200ms` (proxy deterministico de `INP <= 200ms` em campo) e `CLS <= 0.1` nos templates publicos.

## 2. Proibicoes (Gate de Veto)

Nas Ondas 1 e 2, aplique este gate estritamente ao escopo da onda corrente; na Onda 3 e na Passagem Final, aplique de forma integral para bloquear:

- Conteúdo principal ou metadados (`<title>`, `canonical`, `og:*`) ausentes no HTML SSR/prerender inicial de páginas publicas indexaveis, ou rotas privadas/staging sem header HTTP `X-Robots-Tag: noindex, nofollow`.
- `robots.txt` bloqueando CSS/JS/imagens de renderização ou bloqueando URLs marcadas com `noindex` antes da desindexacao; `sitemap.xml` contendo URLs `3xx`, `4xx`, `5xx` ou `noindex`.
- Cadeias de redirect (`> 1` salto), loops, redirect de `/robots.txt`/`/sitemap*.xml`/`/api/*`, soft 404 (página não encontrada retornando HTTP `200`), canonical relativo/ausente, canonical de paginacao apontando para página `1`, combinacao `noindex` + `canonical` para outra URL ou conflito entre canonical da rota e entidade principal do JSON-LD.
- `<title>`/`meta description` duplicados em rotas dinamicas, multiplos `<h1>`, navegação por `<div onClick>` sem `<a href>` real, links internos quebrados ou `og:image` relativa/quebrada (`!= 200`) ou fora de `JPEG`/`PNG` (excetuando apenas substituicao de placeholder `200` por arte definitiva registrada em Pendencias Humanas).
- JSON-LD com sintaxe quebrada, schema inventado para conteúdo não visível, `LocalBusiness` em negocio 100% online, mistura de unidades distintas em um único `LocalBusiness`, NAP/horarios divergentes no regime presencial/multi-unidade, `sameAs` vazio/ficticio, *doorway pages* locais duplicadas, `loading="lazy"` na imagem LCP ou vazamento de `en-XA`/staging para `hreflang`/sitemap.

## 3. Matriz Obrigatória de Validação e Invariantes

Valide todas as rotas publicas, templates dinamicos e rotas privadas nos cenarios abaixo:

| Cenario | Condição / Perfil | Ferramenta | Alvo de Medicao |
|---|---|---|---|
| SSR, status HTTP e redirects | Requisicao direta sem JS (`curl` / fetch) + combinacoes HTTP/HTTPS/www/slash | Script HTTP / Playwright (JS off) | HTML inicial com `<h1>` e conteúdo, HTTP `200` ou `404` real, redirects HTML em `<= 1` salto, `/robots.txt` e `/api/*` sem redirect de slash |
| Robots, Sitemap e Canonicals | `robots.txt`, `sitemap.xml`, `<link rel="canonical">`, `X-Robots-Tag` | Validador XML / crawler script | 100% URLs do sitemap = HTTP `200` + canonical auto-referente + indexaveis; rotas privadas = `X-Robots-Tag: noindex` |
| Metadados, OG e `hreflang` | Todas as rotas publicas e variantes de idioma | Parser DOM / OG checker | `<title>` e `description` unicos, `og:image` `JPEG`/`PNG` `200` absoluta `1200x630`, `hreflang` reciproco válido |
| JSON-LD, SEO Local e Links | Schemas conforme regime (online/SAB/presencial/multi-unidade) e rodape/mapa | Schema validator / diff NAP | JSON-LD válido e fiel ao DOM, NAP/horarios identicos por unidade quando presencial, 1 `<h1>`, zero `<div onClick>`, zero *doorway* |
| Performance SEO (CWV) | Mobile e Desktop nos templates publicos | Lighthouse / Playwright trace | `LCP <= 2.5s`, `TBT <= 200ms` (INP lab), `CLS <= 0.1`, zero `loading="lazy"` no LCP, zero recursos criticos bloqueados |

Execute as 5 invariantes deterministicas em cada template/rota:

1. **HTML inicial e politica de indexacao intactas:** rotas publicas entregam conteúdo + `<h1>` + metadados no HTML inicial `200`; rotas privadas emitem `X-Robots-Tag: noindex, nofollow` e rotas inexistentes retornam `404`/`410` reais (zero soft 404).
2. **Alinhamento completo de owner canonico:** redirect (`<= 1` salto), `<link rel="canonical">` absoluto, `sitemap.xml`, links internos, `og:url` e a entidade principal do JSON-LD apontam para a mesma URL canonica, sem conflito `noindex` + `canonical` cruzado.
3. **Metadados e compartilhamento social validos:** 100% das rotas publicas possuem `<title>`, `meta description`, `og:*` e `twitter:*` unicos com `og:image` `JPEG`/`PNG` acessível (`200`, aceito fallback válido quando arte final estiver em Pendencias Humanas).
4. **Dados estruturados, SEO local por regime e links rastreaveis:** 100% do JSON-LD e semanticamente válido e fiel ao conteúdo visível; regime local (online, SAB, presencial ou multi-unidade) coerente sem *doorway pages* nem links internos quebrados.
5. **Sinal técnico limpo e rápido:** `robots.txt` libera assets de renderização, `hreflang` (se houver) e reciproco sem `en-XA`, e templates respeitam `LCP <= 2.5s`, `TBT <= 200ms` e `CLS <= 0.1`.

## 4. Trabalhadores (Escala Base de 10 Subagentes)

Herdam integralmente o Envelope Autocontido, os Contratos de Saída e a Escala Adaptativa da Seção 3 de `SKILL.md` (definindo `objetivo_refinado` e `blocos_ativos` no Trabalhador 1).

1. **Trabalhador 1 - Mapeador de Rotas e Superficie SEO (somente leitura):**
   - Entrada: `snap_0/` (rotas estaticas e dinamicas, middlewares, `robots.txt`, geradores de sitemap, layouts/head, dados NAP locais).
   - Saída: `inventario_seo.md` separando rotas publicas indexaveis, rotas privadas/autenticadas, templates dinamicos, politicas de redirect/trailing slash, schemas JSON-LD existentes e regime local (online, SAB, presencial único ou multi-unidade com NAP/horarios).
2. **Trabalhador 2 - Auditor de Crawl, SSR, Redirects e Sitemap (somente leitura):**
   - Entrada: `inventario_seo.md`, `baseline_onda0.md` e codigo/middlewares.
   - Saída: lista priorizada (`arquivo:linha`) de violacoes da Seção 1.1 e soft 404 / parametros duplicados da Seção 1.3 (falta de SSR, `X-Robots-Tag: noindex` ausente em rotas privadas, cadeias de redirect, canonical relativo/conflitante, paginacao apontando para página 1, sitemap sujo, `robots.txt` bloqueando assets).
3. **Trabalhador 3 - Auditor de Metadados, OG, `hreflang` e Links Internos (somente leitura):**
   - Entrada: `inventario_seo.md`, `baseline_onda0.md`, componentes de `<head>` e templates.
   - Saída: lista priorizada (`arquivo:linha`) de violacoes da Seção 1.2 (`<title>`/`description` duplicados ou ausentes, multiplos `<h1>`, `<div onClick>` no lugar de `<a href>`, links quebrados, OG/Twitter incompletos ou `og:image` relativa/nao-JPEG-PNG, `hreflang` quebrado).
4. **Trabalhador 4 - Auditor de JSON-LD, SEO Local, Midia SEO e CWV (somente leitura):**
   - Entrada: `inventario_seo.md`, `baseline_onda0.md`, schemas, rodape/contato/mapa e assets.
   - Saída: lista priorizada (`arquivo:linha`) de violacoes da Seção 1.3 (JSON-LD inválido ou divergente do DOM, `LocalBusiness` indevido em online/SAB ou unidades misturadas, NAP/horarios inconsistentes, *doorway pages* locais, `loading="lazy"` em LCP, falta de `width`/`height`, fontes/scripts bloqueando `LCP`/`TBT`/`CLS`).
5. **Trabalhador 5 - Tribunal dos Trabalhadores Pre-Edicao: Advogados RED e BLUE Isolados -> Juiz Imparcial (Especialista em SEO Técnico / Arquiteto Web, somente leitura):**
   - Entrada: plano da onda consolidado a partir dos Trabalhadores 2, 3 e 4 + `inventario_seo.md`.
   - Dinamica: RED e BLUE operam em isolamento estrito (RED ataca riscos de desindexar páginas publicas por `noindex`/redirect errado, quebra de `/api/*`/webhooks, SSR hydration mismatch e violacoes da Seção 2; BLUE defende o que esta solido e deve ser preservado na arquitetura atual), entregando suas provas ao Juiz Imparcial.
   - Saída: veredito do Juiz Imparcial (`APROVADO` ou `VETADO`) com prova técnica para qualquer violacao aplicavel da Seção 2 ou risco arquitetural.
6. **Trabalhador 6 - Aplicador de Infraestrutura SEO, Rotas e Sitemap (escrita isolada em `work_seo/`):**
   - Entrada: onda aprovada da Onda 1 (middlewares de redirect 1-salto HTTPS/host/slash apenas em páginas HTML, `robots.txt`, gerador dinamico de `sitemap.xml` so com 200 canonicas, header `X-Robots-Tag: noindex, nofollow` em rotas privadas/staging, respostas `404`/`410` reais e helper central de canonical/metadados) e remoção coordenada de *doorway pages*/redirects legados/tags conflitantes na Onda 3.
   - Saída: infraestrutura de rastreamento/indexacao na Onda 1 e arvore limpa de *doorway pages* e residuos na Onda 3.
7. **Trabalhador 7 - Aplicador de Metadados, SSR, OG, SEO Local e JSON-LD (escrita isolada em `work_seo/`):**
   - Entrada: onda aprovada das Ondas 2 e 3 (Seções 1.1, 1.2 e 1.3: garantia de conteudo/metadados no HTML SSR, `<title>`/`description`/OG/Twitter dinamicos por rota com `og:image` `JPEG`/`PNG` ou fallback `200`, `hreflang` reciproco, 1 `<h1>` e `<a href>` semanticos, atualizacao/correcao de links internos após remoção de rotas *doorway*, schemas JSON-LD validos conforme regime local e `fetchpriority`/dimensoes de imagens LCP).
   - Saída: templates e páginas otimizadas com metadados unicos, compartilhamento social válido, regime local coerente e schema alinhado ao DOM.
8. **Trabalhador 8 - Verificador de Matriz Real (execução deterministica):**
   - Entrada: `work_seo/` (ou `snap_0/` na Onda 0; `snap_final_vK/` em eventual onda corretiva) e `baseline_onda0.md`.
   - Saída: `baseline_onda0.md` (Onda 0) ou `validacao_onda.md` (Ondas 1 a 3 e eventuais corretivas) testando HTML sem JS, redirects, sitemap, `X-Robots-Tag`, metadados/OG, JSON-LD, consistência NAP local por regime e Lighthouse/Playwright (`LCP`, `TBT`, `CLS`).
9. **Trabalhador 9 - Tribunal dos Trabalhadores Pos-Edicao: Advogados RED e BLUE Isolados -> Juiz Imparcial (Especialista em SEO Técnico / Reviewer, auditoria imparcial, somente leitura):**
   - Entrada exclusiva: diff real (`snap_{N-1}` vs `work_seo` por onda, ou `snap_0` vs `snap_final` (ou `snap_final_vK` mais recente) na passagem final), `inventario_seo.md`, `baseline_onda0.md`, `validacao_onda.md` e registro factual de pendencias humanas. Proibido ler explicacoes dos Trabalhadores 6 e 7, e proibido RED e BLUE lerem o dossie um do outro antes do julgamento.
   - Saída: veredito do Juiz Imparcial (`APROVADO` ou `VETADO`, iniciando em `VETADO` até resolver 100% dos ataques procedentes do RED) com prova de linha/log/trace para qualquer violacao da Seção 2 no escopo da onda (ou integral na Onda 3 e passagem final) ou risco de desindexacao acidental.
10. **Trabalhador 10 - Consolidador de Evidências (somente leitura):**
    - Entrada: `baseline_onda0.md`, `validacao_onda.md`, veredito do Trabalhador 9 e registro de pendencias humanas.
    - Saída: decisão de ciclo (promover snapshot, rollback ou passagem final) e relatorio final no formato obrigatorio.

## 5. Fluxo em Ondas, Rollback e Passagem Final

Execute a Onda 0 em `snap_0/` e depois as Ondas 1 a 3 nesta ordem, promovendo `work_seo/` para `snap_N/` em cada onda de edição apenas após aprovacao simultanea dos Trabalhadores 8 e 9:

0. **Onda 0 - Baseline Obrigatório:** execute Trabalhador 1 (`inventario_seo.md` com `objetivo_refinado` e `blocos_ativos`), Trabalhador 1 + Tribunal Pre-Edicao (T5) em questionamento diagnóstico e auditoria anti-bajulacao das premissas (`perguntas_seo.md`), Trabalhador 8 diretamente em `snap_0/` (`baseline_onda0.md`) e Trabalhadores 2, 3 e 4 sobre o baseline, sem criar `work_seo/` nem promover snapshot.
1. **Onda 1 - Infraestrutura de Crawl, Redirects, Sitemap e `noindex`:** configure redirects 301/308 em 1 salto (HTTPS/host/slash em HTML), `robots.txt` liberando assets, `sitemap.xml` apenas com URLs 200 canonicas, `X-Robots-Tag: noindex, nofollow` em rotas privadas/staging, `404`/`410` reais e helper central de canonical/SEO (Trabalhador 6).
2. **Onda 2 - SSR, Metadados por Rota, OG/Twitter e Links:** garanta conteudo/`<h1>` no HTML inicial SSR, aplique `<title>` e `meta description` dinamicos unicos, `og:*`/`twitter:*` com `og:image` `JPEG`/`PNG` `200` (ou fallback válido), `hreflang` reciproco (se multi-idioma), `<a href>` reais e correcao de links internos quebrados (Trabalhador 7).
3. **Onda 3 - JSON-LD, SEO Local por Regime, CWV e Limpeza Final:** desative/redirecione (`301`/`410`) *doorway pages* e remova redirects legados/tags conflitantes atualizando `sitemap.xml` (Trabalhador 6); em seguida, na mesma onda, implemente schemas JSON-LD fieis ao conteúdo visível e ao regime local, remova quaisquer links internos que apontavam para as rotas eliminadas, e ajuste dimensoes/`fetchpriority` na imagem LCP e scripts sem bloqueio para `LCP`/`TBT`/`CLS` (Trabalhador 7).

### Sequência por Onda, Rollback e Passagem Final

Siga a Sequência Padrão, Onda Única (`<= 3` arquivos), Pulo de Onda Vazia, Teto de 2 Rollbacks por onda e Teto de 2 Ondas Corretivas (`snap_final_vK/`) da Seção 4 de `SKILL.md`. Na Onda 3 e em eventual Onda Corretiva, valide 100% da matriz e das invariantes do dominio.

## 6. Critérios de Conclusao do Dominio

Encerre com um dos dois estados de dominio abaixo (interrupcao manual e teto global seguem `SKILL.md`):

- **APROVADO:** 100% da matriz de cenarios e das 5 invariantes aprovadas sem regressoes, zero violacoes da Seção 2 no diff acumulado e 1 passagem final limpa sobre `<snap_final | snap_final_vK>` sem edicoes pendentes (reaproveitando `validacao_onda.md` + T9/T10 quando `snap_final/` for promocao bit-a-bit da ultima onda, conforme `SKILL.md` Seção 4).
- **PRONTO_COM_PENDENCIAS_HUMANAS:** toda a arquitetura técnica de SEO, SSR, redirects, sitemap, metadados, OG (com fallback `200` válido), SEO local e JSON-LD aprovada em passagem final limpa, restando apenas ações externas ao código (submissao no Google Search Console/Bing Webmaster Tools, reivindicacao/verificacao do Google Meu Negocio para `sameAs`, configuração DNS ou produção da imagem OG `1200x630` definitiva).

## 7. Formato Obrigatório de Entrega

```markdown
# Resultado SEO Tecnico, Local e Metadados: <APROVADO | PRONTO_COM_PENDENCIAS_HUMANAS>

- Snapshot final: `<snap_final | snap_final_vK>`
- Regime local aplicado: <100% online | SAB | Presencial unico | Multi-unidade>
- Escala utilizada: <N> trabalhadores
- Ondas executadas: Onda 0, Onda 1, Onda 2, Onda 3, Passagem Final
- Rollbacks registrados: <quantidade>
- Passagem final imparcial (Trabalhadores 8, 9 e 10): <LIMPA | PENDENTE | REPROVADA>

## Comparativo Contra `baseline_onda0.md`

- Paginas publicas sem conteudo SSR ou rotas privadas sem `X-Robots-Tag: noindex`: <antes -> depois>
- Cadeias de redirect (> 1 salto), soft 404 ou conflitos canonical/sitemap: <antes -> depois>
- `<title>`/`description` duplicados ou OG/Twitter incompletos: <antes -> depois>
- Links internos quebrados ou navegacao sem `<a href>`: <antes -> depois>
- Falhas de JSON-LD, inconsistencias NAP/regime local ou LCP/TBT/CLS de SEO: <antes -> depois>

## Matriz de Validacao Final

| Rota / Template | SSR / Status | Canonical / Sitemap | Title / Desc / OG | JSON-LD / NAP Local / Links | LCP / TBT / CLS | Status |
|---|---|---|---|---|---|---|

## Verificacao de Proibicoes

- Secao 2 (SSR vazio, privada sem X-Robots-Tag, robots bloqueando asset, sitemap sujo, redirect > 1 salto, soft 404, metadado duplicado, OG quebrado, JSON-LD falso, NAP/regime invalido, doorway, lazy no LCP): <0 ocorrencias>

## Pendencias Humanas

- <Nenhuma | `dominio/rota/asset` | motivo objetivo | acao requerida>
```
