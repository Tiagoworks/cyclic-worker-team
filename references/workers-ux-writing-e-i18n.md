# Referencia: UX Writing, Localizacao e Internacionalizacao (i18n)

Execute este fluxo sempre que a tarefa envolver extrair textos hardcoded para catalogos i18n, padronizar UX Writing sem vicios nem vazamentos de IA, traduzir o produto para idiomas escolhidos pelo usuario, corrigir pluralizacao ICU/CLDR, formatar datas/numeros/moedas via `Intl`, suportar RTL/bidi ou testar expansao de texto traduzido.

Escopo exclusivo: arquitetura de catalogos e chaves i18n, extracao de strings hardcoded, UX Writing funcional, bloqueio de vicios e vazamentos de IA, traducao multi-idioma fiel ao contexto, pluralizacao ICU/CLDR, formatacao via `Intl`, suporte direcional RTL/bidi, pseudo-localizacao, expansao de texto e acessibilidade textual (`lang`, `aria-label`, atributos traduziveis). Bugs funcionais nao ligados a texto/locale ficam em `references/workers-debug.md`; layout e reflow responsivo ficam em `references/workers-responsividade-total.md`; fluidez de animacoes e loaders fica em `references/workers-animacoes-e-microinteracoes.md`; vulnerabilidades gerais ficam em `references/workers-seguranca.md`; conformidade juridica e textos legais ficam em `references/workers-termos-e-privacidade.md`; atualizacao de pacotes fica em `references/workers-atualizacao-versoes.md`.

## 1. Regras Tecnicas de UX Writing e Internacionalizacao

Aplique todas as regras abaixo em conjunto:

### 1.1 Arquitetura i18n, Extracao de Strings e Traducao Multi-Idioma

- **Extracao integral e zero concatenacao:** extraia todo texto voltado ao usuario desde strings visiveis, mensagens de erro/validacao e e-mails transacionais ate atributos acessiveis e metadados (`aria-label`, `alt`, `placeholder`, `title`, `<title>`, `meta description`, notificacoes). Proiba concatenacao de fragmentos (`"Ola " + nome`); use sempre sentenca completa em uma unica chave com interpolacao nomeada.
- **Chaves semanticas estaticas e fonte unica:** agrupe chaves por dominio (`auth.*`, `checkout.*`, `common.*`) com sufixos funcionais (`.label`, `.placeholder`, `.error`, `.cta`), curtas (`<= 60` caracteres), sem usar o texto-fonte literal como nome da chave. Proiba montagem dinamica por template literal (``t(`status.${code}`)``); exija mapas estaticos exaustivos (`const STATUS_KEY = { ... } as const`) e mapeamento explicito de enums/erros de backend sem traduzir valores de contrato da API.
- **Traducao para os idiomas escolhidos pelo usuario e seguranca ICU:**
  - Defina o locale base e a lista exata de idiomas-alvo escolhidos pelo usuario antes de traduzir; use codigo BCP 47 completo com regiao quando houver variacao regional (`pt-BR`, `en-US`, `es-ES`, `ar-SA`).
  - Preserve 100% dos placeholders (`{nome}`), tags ICU (`{count, plural, ...}`) e termos protegidos do glossario (nome da marca, planos, identificadores tecnicos) sem traduzir nem alterar nomes de variaveis.
  - Proiba `dangerouslySetInnerHTML`, `v-html`, `{@html}`, `innerHTML` e `outerHTML` em strings i18n; renderize formatacao rica via interpolacao segura de componentes (`<Trans>` ou mapeamento de tags) com escape automatico de variaveis e validacao por allowlist de protocolo (`https:`, `http:`, `mailto:` ou caminho relativo `/`) em qualquer `href`/`src` interpolado.
  - Traduza pelo sentido e contexto de UI (nunca literal palavra por palavra), respeitando registro gramatical e limites fisicos de micro-labels, sem inventar promessas, prazos ou regras ausentes no locale base.
  - Valide em build/CI a **AST ICU MessageFormat**, o balanceamento de tags, a paridade de variaveis e a ausencia de chaves orfas. Em runtime, aplique truncamento progressivo BCP 47 (`idioma-script-regiao` -> `idioma-script` -> `idioma-regiao` -> `idioma` -> `locale base`) e proiba exibir o nome bruto da chave ao usuario (usando fallback para o locale base com log de telemetria).

### 1.2 UX Writing Funcional e Zero Vicios/Vazamentos de IA

- **Vazamentos deterministicos de IA (bloqueio imediato):**
  - Proiba placeholders nao preenchidos (`[Insert ...]`, `[Seu Nome]` fora de mascara de campo, `YYYY-XX-XX`), comentarios residuais de instrucao (`TODO: fill in`), artefatos de chatbot (`"Aqui esta..."`, `"Certamente!"`, `"Espero que isso ajude!"`, `"As an AI..."`) e tokens/parametros internos vazados (`citeturn`, `oai_citation`, `utm_source=chatgpt.com` ou similares) em copy de UI, comentarios de codigo, `alt`, `<title>`, `meta` e e-mails transacionais.
- **Vicios estilisticos e *AI slop* (bloqueio em auditoria):**
  - Proiba bajulacao e falsa intimidade (`"Excelente escolha!"`, `"Plot twist:"`, `"Sinceramente?"`), promessas sem mecanismo (`"sem comprometer a seguranca"`, `"without sacrificing quality"`), elogios corporativos vazios (`"Elevate your brand"`, `"Unlock your potential"`) e inflacao participial no fim da frase (`"...marcando um momento crucial"`).
  - Elimine *kill list* de palavras-muleta em ingles (`delve`, `tapestry`, `realm`, `beacon`, `testament to`, `leverage`, `robust`, `comprehensive`, `cutting-edge`, `pivotal`, `seamless(ly)`, `foster`, `empower`, `myriad`, `plethora`, `game-changer`) e em portugues (`alavancar`, `fomentar`, `potencializar`, `mergulhar em`, `tapecaria`, `mosaico`, `sinergia`, `vale ressaltar`, `e importante notar`, `sem emenda`, `robusto`, `abrangente`, `multifacetado`, `revolucionario`), bem como clusters de travessoes (`"--"` ou travessao Unicode) e paralelismo repetitivo (`"Nao e X, e Y"`). Restrinja a *kill list* estritamente a copy editorial/UI voltado ao usuario, excluindo identificadores de codigo e termos tecnicos, juridicos ou financeiros comprovadamente literais do dominio.
- **Microcopy funcional e glossario:**
  - Botoes e CTAs: use verbo de acao + objeto especifico (`"Salvar alteracoes"`, `"Excluir conta"`), em *sentence case*, sem reticencias (`...`) e compreensiveis isolados sem o texto do modal. Proiba rotulos opacos (`"OK"`, `"Enviar"`, `"Clique aqui"`).
  - Erros sem culpa (*blameless*): nunca culpe o usuario (`"entrada invalida"`, `"voce digitou errado"`). Informe o problema em linguagem humana (ocultando codigos internos) e a proxima acao corretiva junto ao campo, preservando o que foi digitado.
  - Estados vazios: nunca deixe tela em branco; informe o status atual, explique o que aparece ali e forneca 1 CTA direto sem excesso de exclamacoes.
  - Consistencia (1 conceito = 1 termo): mantenha glossario unico para entidades e acoes em todas as telas e tratamento gramatical uniforme (`"voce"` ou equivalente no idioma-alvo) do inicio ao fim do fluxo.

### 1.3 Pluralizacao ICU/CLDR, Formatacao `Intl`, RTL/Bidi e Expansao

- **Plurais ICU/CLDR:** proiba ternarios manuais (`count === 1 ? ... : ...`). Use ICU MessageFormat respeitando as categorias CLDR do idioma (`zero`, `one`, `two`, `few`, `many`, `other`), sempre incluindo `other` como fallback e usando `=0`/`=1` ou `selectordinal` quando necessario. Teste casos de borda (`0, 1, 2, 3, 4, 5, 11, 21, 100, 1.5`).
- **APIs nativas `Intl` e seguranca de SSR/Hydration:** proiba formatacao manual de datas (`MM/DD/YYYY`), moedas ou ordenacao. Use `Intl.DateTimeFormat`, `Intl.NumberFormat`, `Intl.RelativeTimeFormat` e `Intl.Collator` passando o locale BCP 47 completo. Em aplicacoes SSR, resolva `locale`, `lang`, `dir` e `timeZone` de forma deterministica entre servidor e cliente (via URL/cookie/header no HTML inicial e props), ou adie/isole no cliente (`mounted` / `<time>`) datas dependentes do fuso local e tempos relativos (`Intl.RelativeTimeFormat`) para impedir Hydration Mismatch.
- **Direcionalidade RTL/Bidi e propriedades logicas:** sincronize `<html lang="<bcp47>" dir="<ltr|rtl>">` desde o SSR. Substitua propriedades fisicas (`margin-left`, `padding-right`, `left`, `right`, `text-align: left`) por propriedades logicas CSS (`margin-inline-start`, `padding-inline-end`, `inset-inline-start`, `text-align: start`). Espelhe apenas icones direcionais de navegacao/fluxo (setas, chevrons, voltar/avancar; nunca midia ou checkmarks) e `transform: translateX`. Proiba `letter-spacing > 0` em scripts cursivos RTL (arabe), proiba caracteres de controle Bidi (`\u061C`, `\u200F`, `\u200E`, `\u202A-\u202E`, `\u2066-\u2069`) em `<input>`, URLs, payloads, `<title>` e metadados SEO, exija `dir="ltr"` explicito em `<input>` dos tipos `email`, `url`, `tel` e codigos numericos/OTP em interfaces RTL, e isole trechos LTR em nos DOM visiveis com `<bdi>` ou `dir="auto"`.
- **Pseudo-localizacao e expansao de texto:** valide toda a UI com pseudo-locale (`en-XA` ou equivalente) simulando caracteres estendidos, delimitadores `[...]` (para flagrar concatenacoes) e expansao de `+40%` em textos medios e `+100%` em micro-labels (`<= 10` caracteres, botoes, abas, badges). Proiba containers de largura fixa que cortem ou sobreponham texto expandido, e isole o pseudo-locale exclusivamente em dev/test (`NODE_ENV !== 'production'` / tree-shaking), bloqueando-o no seletor de idiomas, roteamento e tags SEO (`hreflang`/sitemap) de producao.

## 2. Proibicoes (Gate de Veto)

Nas Ondas 1 e 2, aplique este gate estritamente ao escopo da onda corrente; na Onda 3 e na Passagem Final, aplique de forma integral para bloquear:

- Strings visiveis, e-mails, mensagens de erro ou atributos a11y/SEO hardcoded fora de catalogos, concatenacao de frases ou chaves dinamicas por template literal.
- Interpolacao HTML insegura (`dangerouslySetInnerHTML`/`v-html`/`{@html}`/`innerHTML`/`outerHTML`), `href`/`src` fora da allowlist de protocolo, quebra de AST ICU/tags ou exibicao de nome bruto de chave em runtime.
- Vazamentos de IA em UI, comentarios, `alt`, `<title>`, `meta` ou e-mails, vicios da *kill list* em copy editorial/UI, promessas sem mecanismo ou erros culpando o usuario.
- Pluralizacao manual, formatacao manual fora de `Intl`, SSR Hydration Mismatch por `locale`/`timeZone`/`RelativeTimeFormat` nao deterministicos, CSS fisico bloqueando RTL, `letter-spacing > 0` em arabe, caracteres de controle Bidi em inputs/URLs/SEO ou ausencia de `dir="ltr"` em inputs `email`/`url`/`tel`/OTP em RTL.
- Quebra de layout sob pseudo-localizacao (`+40%` geral / `+100%` micro-labels), vazamento de `en-XA` para build/UI de producao, chaves orfas ou divergencia de variaveis entre idiomas.

## 3. Matriz Obrigatoria de Validacao e Invariantes

Valide todas as rotas, fluxos criticos e idiomas configurados nos cenarios abaixo:

| Cenario | Condicao / Perfil | Ferramenta | Alvo de Medicao |
|---|---|---|---|
| Cobertura, AST ICU e seguranca | Arvore completa + todos os locales escolhidos + build prod | Script check-i18n / ESLint / Typecheck | Zero hardcoded, zero chave dinamica/orfa, AST ICU valida, zero HTML inseguro/`href` invalido, zero `en-XA` em prod |
| Auditoria anti-IA e UX copy | Catalogos, UI, comentarios, `alt`, `<title>`, `meta` e e-mails | Lint textual / regex contextual + revisao | Zero vazamentos/placeholders, zero vicios em copy editorial/UI, 100% erros acionaveis e glossario unico |
| Pseudo-localizacao e expansao | Pseudo-locale (`+40%` geral / `+100%` micro-labels) em mobile e desktop | Playwright | Zero overflow horizontal, zero sobreposicao, zero truncamento critico |
| Formatacao `Intl`, SSR e plurais ICU | Bordas `0, 1, 2, 3, 4, 5, 11, 21, 100, 1.5`, datas, fusos, moedas | Testes unitarios / Playwright (`locale`, `timezoneId`) | Zero ternario manual, zero Hydration Mismatch em SSR, saida correta em todos os locales alvo |
| Direcionalidade RTL/Bidi e A11y | `dir="rtl"` (quando aplicavel), `<bdi>`, `<html lang>`, `aria-label` | Playwright + axe / DOM check | `<html lang>` e `dir` sincronizados no SSR/CSR, icones direcionais espelhados, `dir="ltr"` em inputs tecnicos, zero Bidi control em input/URL, a11y traduzida |

Execute as 5 invariantes deterministicas em cada fluxo critico:

1. **Cobertura, AST ICU e isolamento de producao:** 100% das strings de UI, e-mails e atributos a11y/SEO resolvidos via chaves estaticas e catalogo no estado final, AST ICU valida sem HTML inseguro nem `href`/`src` fora da allowlist, cadeia BCP 47 segura e zero vazamento de `en-XA` em producao.
2. **UX Writing limpo de vicios e vazamentos de IA:** zero ocorrencias de vazamentos deterministicos (inclusive em comentarios/metadados/e-mails) ou termos ornamentais da *kill list* em copy editorial/UI, glossario 100% consistente e erros/estados vazios acionaveis.
3. **Conformidade ICU, `Intl` e SSR:** zero pluralizacoes manuais, zero formatacoes manuais fora de `Intl` e zero Hydration Mismatch entre servidor e cliente.
4. **Resiliencia a expansao e RTL/Bidi:** zero overflow, sobreposicao ou corte funcional sob pseudo-localizacao (`+40%` geral / `+100%` micro-labels) e integridade visual/bidi em `dir="rtl"`.
5. **Coerencia de acessibilidade e `lang`:** `<html lang>` e `dir` sincronizados com o locale ativo desde o SSR e 100% dos textos alternativos/ARIA traduzidos.

## 4. Trabalhadores (Escala Base de 10 Subagentes)

Herdam integralmente o Envelope Autocontido, os Contratos de Saida e a Escala Adaptativa da Secao 2 de `SKILL.md` (definindo `objetivo_refinado` e `blocos_ativos` no Trabalhador 1).

1. **Trabalhador 1 - Mapeador de Strings e Textos (somente leitura):**
   - Entrada: `snap_0/` e lista de idiomas escolhidos pelo usuario.
   - Saida: `inventario_ux_i18n.md` listando rotas, componentes com texto visivel, e-mails transacionais, catalogos/chaves estaticas e dinamicas, formatadores manuais, SSR `lang`/`dir`/`timeZone` e atributos a11y/SEO traduziveis.
2. **Trabalhador 2 - Questionador de Clareza, Expansao e Localizacao (somente leitura):**
   - Entrada: `inventario_ux_i18n.md` e `baseline_onda0.md`.
   - Saida: `perguntas_ux_i18n.md` formulando perguntas diagnosticas fechadas, inclusive obvias e fundamentais de senso comum, cuja resposta no texto/locale/UI define objetivamente se ha problema (ex.: "Se o rotulo expandir 50% ou o contador for `0`/`few`, o layout quebra ou a concordancia falha? Se a mensagem de erro ocorrer, o usuario sabe exatamente como corrigir?").
3. **Trabalhador 3 - Auditor de UX Writing e Zero-Vicios-IA (somente leitura):**
   - Entrada: `inventario_ux_i18n.md`, `perguntas_ux_i18n.md`, `baseline_onda0.md`, catalogos, UI, comentarios, metadados e e-mails.
   - Saida: lista priorizada (`arquivo:linha` ou `chave`) respondendo as perguntas diagnosticas e apontando violacoes da Secao 1.2 (vazamentos de IA, *kill list* em copy editorial/UI, tom bajulador/culpabilizante, erros sem acao, inconsistencia de glossario).
4. **Trabalhador 4 - Auditor de Extracao, ICU, Plurais, `Intl`, SSR e RTL (somente leitura):**
   - Entrada: `inventario_ux_i18n.md`, `perguntas_ux_i18n.md`, `baseline_onda0.md`, codigo-fonte, formatadores e CSS/componentes.
   - Saida: lista priorizada (`arquivo:linha`) de violacoes das Secoes 1.1 e 1.3 (strings hardcoded, concatenacoes, chaves dinamicas, HTML inseguro/`href` invalido, falta de fallback BCP 47, chaves orfas, plurais manuais, falta de `Intl`, risco de Hydration Mismatch, CSS fisico, `letter-spacing` em arabe, caracteres Bidi proibidos, falta de `<bdi>`/`dir="ltr"` em inputs tecnicos e containers rigidos).
5. **Trabalhador 5 - Advogado do Diabo Pre-Edicao (filtro arquitetural, somente leitura):**
   - Entrada: plano da onda consolidado a partir dos Trabalhadores 2, 3 e 4 + `inventario_ux_i18n.md`.
   - Saida: `APROVADO` ou `VETADO` com prova tecnica para qualquer violacao aplicavel da Secao 2, risco de quebra de imports, delecao indevida de chave dinamica, risco de XSS/SSR ou regressao de layout/a11y.
6. **Trabalhador 6 - Aplicador de Infraestrutura i18n e Limpeza Sequencial (escrita isolada em `work_i18n/`):**
   - Entrada: onda aprovada da Onda 1 (modulo central i18n, tipagem de chaves estaticas, validacao AST ICU, fallback BCP 47, formatadores `Intl`, sincronizacao SSR `lang`/`dir`/`timeZone`, provider `en-XA` isolado de prod e aliases temporarios ate a Onda 3) e limpeza final sequencial na Onda 3 apos o Trabalhador 7 (remocao de aliases legados e chaves comprovadamente orfas).
   - Saida: infraestrutura i18n funcional na Onda 1 e arvore limpa de residuos legados ao fim da Onda 3.
7. **Trabalhador 7 - Aplicador de UX Copy, Extracao e Traducao (escrita isolada em `work_i18n/`):**
   - Entrada: onda aprovada das Ondas 2 e 3 (Secoes 1.1, 1.2 e 1.3: reescrita de UX copy sem vicios/vazamentos de IA, extracao para mapas/chaves estaticas, substituicao de HTML inseguro por interpolacao segura, migracao de formatadores/ordens manuais nos componentes para os helpers `Intl` e isolamento client-side via `mounted`/`<time>` para fuso local/`RelativeTimeFormat`, regras ICU, propriedades logicas CSS/RTL/`<bdi>`/`dir="ltr"` em inputs tecnicos e traducao fiel para todos os idiomas escolhidos).
   - Saida: componentes migrados, catalogos completos/traduzidos e estilos resilientes a expansao e RTL.
8. **Trabalhador 8 - Verificador de Matriz Real (execucao deterministica):**
   - Entrada: `work_i18n/` (ou `snap_0/` na Onda 0; `snap_final/` ou `snap_final_vK/` na passagem final) e `baseline_onda0.md` (nas Ondas 1 a 3, ondas corretivas e passagem final).
   - Saida: `baseline_onda0.md` (na Onda 0) ou `validacao_onda.md` (nas Ondas 1 a 3, ondas corretivas e passagem final) com medicoes por cenario da matriz (nao-regressao e escopo da onda nas Ondas 1 e 2; todas as 5 invariantes na Onda 3, ondas corretivas e passagem final).
9. **Trabalhador 9 - Advogado do Diabo Pos-Edicao (auditoria imparcial, somente leitura):**
   - Entrada exclusiva: diff real (`snap_{N-1}` vs `work_i18n` por onda, ou `snap_0` vs `snap_final` (ou `snap_final_vK` mais recente) na passagem final), `baseline_onda0.md`, `validacao_onda.md` e, na passagem final, o registro factual de pendencias humanas. Proibido ler explicacoes, justificativas ou resumos dos Trabalhadores 6 e 7.
   - Saida: `APROVADO` ou `VETADO` com prova de linha/log/trace para qualquer violacao aplicavel ao escopo da onda (ou integral na Onda 3 e passagem final), quebra de pseudo-loc/RTL/SSR, vicio de IA residual ou falha nas invariantes exigidas.
10. **Trabalhador 10 - Consolidador de Evidencias (somente leitura):**
    - Entrada: `baseline_onda0.md`, `validacao_onda.md`, veredito do Trabalhador 9 e registro de pendencias humanas.
    - Saida: decisao de ciclo (promover snapshot, rollback ou passagem final) e relatorio final no formato obrigatorio.

## 5. Fluxo em Ondas, Rollback e Passagem Final

Execute a Onda 0 em `snap_0/` e depois as Ondas 1 a 3 nesta ordem, promovendo `work_i18n/` para `snap_N/` em cada onda de edicao apenas apos aprovacao simultanea dos Trabalhadores 8 e 9:

0. **Onda 0 - Baseline Obrigatorio:** execute Trabalhador 1 (`inventario_ux_i18n.md`), Trabalhador 8 diretamente em `snap_0/` (`baseline_onda0.md`) e Trabalhadores 2, 3 e 4 sobre o baseline, sem criar `work_i18n/` nem promover snapshot.
1. **Onda 1 - Infraestrutura i18n, `Intl`, SSR e Aliases Seguros:** configure o modulo central i18n, mapas/chaves estaticas, validador de AST ICU, cadeia BCP 47, formatadores `Intl`, sincronizacao SSR `lang`/`dir`/`timeZone` e provider `en-XA` isolado de producao mantendo aliases temporarios para nao quebrar imports existentes (Trabalhador 6).
2. **Onda 2 - UX Copy Limpo, Extracao e Traducao Multi-Idioma:** reescreva textos eliminando vicios e vazamentos de IA, padronize o glossario, extraia strings hardcoded, e-mails e atributos a11y, remova HTML inseguro, migre formatadores/ordens manuais nos componentes para os helpers `Intl` com isolamento client-side (`mounted`/`<time>`) para fuso local/`RelativeTimeFormat`, aplique plurais ICU e traduza os catalogos para todos os idiomas escolhidos pelo usuario (Trabalhador 7).
3. **Onda 3 - Resiliencia a Expansao, RTL/Bidi e Limpeza Sequencial Final:** corrija quebras sob pseudo-localizacao (`+40%`/`+100%`), aplique propriedades logicas CSS/`<bdi>`/`dir="ltr"` em inputs tecnicos e conclua migracao de imports/catalogos (Trabalhador 7); em seguida, na mesma onda, execute a remocao definitiva de aliases temporarios e chaves comprovadamente orfas (Trabalhador 6).

### Sequencia por Onda, Rollback e Passagem Final

Siga a Sequencia Padrao, Onda Unica (`<= 3` arquivos), Pulo de Onda Vazia, Teto de 2 Rollbacks por onda e Teto de 2 Ondas Corretivas (`snap_final_vK/`) da Secao 3 de `SKILL.md`. Na Onda 3 e em eventual Onda Corretiva, valide 100% da matriz e das invariantes do dominio.

## 6. Criterios de Conclusao do Dominio

Encerre com um dos dois estados de dominio abaixo (interrupcao manual e teto global seguem `SKILL.md`):

- **APROVADO:** 100% da matriz de cenarios e das 5 invariantes aprovadas sem regressoes, zero violacoes da Secao 2 no diff acumulado e 1 passagem final limpa sobre `<snap_final | snap_final_vK>` sem edicoes pendentes (reaproveitando `validacao_onda.md` + T9/T10 quando `snap_final/` for promocao bit-a-bit da ultima onda, conforme `SKILL.md` Secao 3).
- **PRONTO_COM_PENDENCIAS_HUMANAS:** toda a infraestrutura i18n, extracao, UX copy limpo, traducoes base e validacoes de pseudo-loc/RTL/SSR/a11y aprovadas em passagem final limpa com zero violacoes da Secao 2, restando exclusivamente decisoes editoriais de marca/tom ou revisao nativa por tradutor humano para idiomas especificos fora do ambiente.

## 7. Formato Obrigatorio de Entrega

```markdown
# Resultado UX Writing e i18n: <APROVADO | PRONTO_COM_PENDENCIAS_HUMANAS>

- Snapshot final: `<snap_final | snap_final_vK>`
- Idiomas validados: <lista BCP 47>
- Escala utilizada: <N> trabalhadores
- Ondas executadas: Onda 0, Onda 1, Onda 2, Onda 3, Passagem Final
- Rollbacks registrados: <quantidade>
- Passagem final imparcial (Trabalhadores 8, 9 e 10): <LIMPA>

## Comparativo Contra `baseline_onda0.md`

- Strings, e-mails e atributos a11y/SEO hardcoded: <antes -> depois>
- Ocorrencias de vicios/vazamentos de IA e erros nao acionaveis: <antes -> depois>
- Pluralizacoes manuais, formatacoes fora de `Intl` e falhas SSR: <antes -> depois>
- Quebras de pseudo-localizacao (`+40%`/`+100%`) e RTL/bidi: <antes -> depois>
- Chaves orfas, chaves dinamicas ou falhas de AST ICU/variaveis: <antes -> depois>

## Matriz de Validacao Final

| Cenario | Cobertura / AST ICU | Anti-IA / UX Copy | Pseudo-Loc (`+40%`/`+100%`) | `Intl` / SSR / RTL | A11y (`lang`/ARIA) | Status |
|---|---|---|---|---|---|---|

## Verificacao de Proibicoes

- Secao 2 (hardcoded residual, concatenacao, chave dinamica, XSS/AST ICU, vazamento `en-XA`, vicios/vazamentos de IA, plural manual, falta de `Intl`/SSR, CSS fisico em RTL, quebra de pseudo-loc, chaves orfas): <0 ocorrencias>

## Pendencias Humanas

- <Nenhuma | `locale/tela/chave` | motivo objetivo | acao requerida>
```
