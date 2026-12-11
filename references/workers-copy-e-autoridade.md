# Referencia: Copy de Posicionamento, Autoridade e Prova Social

Execute este fluxo sempre que a tarefa envolver estruturar a proposta de valor e narrativa de uma landing page profissional, otimizar a primeira dobra, traduzir jargao tecnico para linguagem do cliente, construir bloco de FAQ contra objecoes, destacar credenciais/registros de classe ou validar autenticidade de depoimentos e logos de autoridade.

Escopo exclusivo: clareza da primeira dobra (quem e, para quem e, qual problema resolve e proximo passo em 5 segundos), traducao de jargao tecnico sem perda de precisao, estrutura de oferta e FAQ de objecoes, distribuicao coerente de CTAs, exibicao legivel de credenciais/registros profissionais (CRM, OAB, CRP, CREA, CAU, etc.), autenticidade de depoimentos e casos/resultados (estritamente quando permitidos pelo conselho da profissao), e nitidez de selos/logos de formacao ou midia. Vicios gerais de texto de IA e i18n ficam em `references/workers-ux-writing-e-i18n.md`; restricoes legais de conselhos de classe ficam em `references/workers-etica-profissional-e-conselhos.md`; fluxos de WhatsApp/formulario ficam em `references/workers-conversao-e-leads.md`; galeria de projetos fica em `references/workers-portfolio-e-vitrine.md`; SEO/schemas ficam em `references/workers-seo.md`.

## 1. Regras Tecnicas de Posicionamento, Autoridade e Prova Social

Aplique todas as regras abaixo em conjunto:

### 1.1 Primeira Dobra, Proposta de Valor e Clareza de Oferta

- **Regra dos 5 segundos na primeira dobra:** o hero inicial em mobile (`320x568` e `375x667`) e desktop (`1440x900`) deve exibir imediatamente acima da dobra (`getBoundingClientRect().bottom <= window.innerHeight` e `scrollWidth <= clientWidth`): (1) quem e o profissional ou escritorio, (2) qual problema especifico resolve e para qual publico, (3) local/modalidade de atendimento (online/presencial e regiao) e (4) 1 CTA primario claro.
- **Traducao de jargao para linguagem do cliente:** substitua termos hermeticos ou jargao excessivo ("mediques", "juridiques", "psicologes") pela dor ou resultado pratico compreendido por um leigo, mantendo o termo tecnico apenas entre parenteses ou em detalhe secundario quando relevante para busca.
- **Distribuicao de CTAs sem spam:** mantenha CTA principal consistente em rotulo e acao no hero, apos a secao de servicos/especialidades, apos prova social/FAQ e no fechamento da pagina. Proiba CTAs contraditorios competindo no mesmo bloco.

### 1.2 Credenciais, Registros Profissionais e Logos de Autoridade

- **Credenciais verificaveis e legiveis (subordinadas ao conselho):** exiba nome completo profissional, especialidade principal, titulos ou formacoes e numero de registro de classe com UF (ex.: `CRM/SP 000000`, `OAB/PE 00000`, `CRP 00/00000`, `CREA`, `CAU`, RQE quando aplicavel) em local visivel na apresentacao do profissional e no rodape, obedecendo integralmente as restricoes de `references/workers-etica-profissional-e-conselhos.md` (ex.: vedacao de divulgar especialidade sem RQE ou pos-graduacao sem `NAO ESPECIALISTA`). Nunca invente numeros de registro, titulos ou formacoes: se ausentes nos dados reais fornecidos pelo usuario, bloqueie e registre em `pendencias_humanas.md`.
- **Formacao, atuacao e logos em SVG/alta nitidez (light e dark mode):** liste formacao academica, instituicoes, midia ou clientes reais preferencialmente em SVG adaptavel (`currentColor`/variantes por tema) ou em container de superficie com contraste garantido (`>= 3:1` em elementos graficos e `>= 4.5:1` em texto) tanto em `light mode` quanto em `dark mode` e sobre fundos distintos (Sobre vs Rodape). Proiba distorcao de `aspect-ratio` e logos genericos inventados.

### 1.3 Depoimentos Reais, Casos e FAQ de Objecoes

- **Depoimentos e casos subordinados ao conselho da profissao:** antes de manter, solicitar ou exibir depoimentos de clientes ou "casos/resultados", consulte `references/workers-etica-profissional-e-conselhos.md`. Quando vedado pelo conselho (ex.: casos concretos na OAB ou depoimentos com promessa de exito), **proiba a secao e proiba o registro em `pendencias_humanas.md`**. Quando permitido, proiba depoimentos fabricados, nomes genericos obvios ou texto com vicios de IA, exibindo apenas depoimentos reais fornecidos pelo profissional (ou registrando em `pendencias_humanas.md` se ausentes).
- **FAQ orientado a objecoes reais, acessivel e subordinado ao conselho:** estruture perguntas e respostas curtas que respondam diretamente as duvidas que travam o contato (como funciona a primeira consulta/reuniao, atendimento online vs presencial, prazo de retorno, documentos necessarios, politica de convenios/reembolso/formas de pagamento), subordinando integralmente perguntas e respostas a `references/workers-etica-profissional-e-conselhos.md` (proibido citar honorarios/formas de pagamento/"consulta gratuita" na OAB, promessas de resultado/prazo ou precos nao informados). Use `<details>`/`<summary>` nativo ou accordion com alternancia real de `aria-expanded` e `aria-controls`, operavel por teclado (`Enter`/`Space`) e com `:focus-visible` visivel.

## 2. Proibicoes (Gate de Veto)

Nas Ondas 1 e 2, aplique este gate estritamente ao escopo da onda corrente; na Onda 3 e na Passagem Final, aplique de forma integral para bloquear:

- Primeira dobra que nao exibe quem e o profissional/escritorio, servico, publico, modalidade ou CTA dentro da viewport inicial (`320x568`, `375x667`, `1440x900`) ou gera overflow horizontal.
- Invencao de numero de registro profissional (CRM/OAB/CRP/etc.), RQE, titulos academicos, logos de midia ou depoimentos ficticios nao fornecidos pelo profissional, bem como exibicao de especialidade/titulo/RQE em desacordo com `references/workers-etica-profissional-e-conselhos.md`.
- Exibicao (ou solicitacao em `pendencias_humanas.md`) de depoimentos ou "casos/resultados" quando vedados pelo conselho da profissao em `workers-etica-profissional-e-conselhos.md`.
- Depoimentos com texto artificial/padrao de IA, placeholders `[Inserir depoimento]`, qualquer numero/metrica/prazo sem lastro no briefing real (inclusive em hero ou bio), ou headline/subtitulo generico que sobreviva ao teste de troca de marca sem diferenciacao real.
- Jargao tecnico inacessivel ao cliente leigo em titulos principais, subtitulos de oferta, cards de servico ou respostas do FAQ.
- Logos de formacao/parceiros esticados (`aspect-ratio` divergente), pixelados ou com contraste `< 3:1` em light/dark mode.
- FAQ inacessivel via teclado/foco, sem respostas objetivas sobre modalidade, funcionamento e proximo passo, ou violando regras do conselho em `workers-etica-profissional-e-conselhos.md`.

## 3. Matriz Obrigatoria de Validacao e Invariantes

Valide todas as secoes da landing page nos cenarios abaixo:

| Cenario | Condicao / Perfil | Ferramenta | Alvo de Medicao |
|---|---|---|---|
| Primeira dobra (5 segundos) | Mobile (`320x568`, `375x667`) e Desktop (`1440x900`) | Playwright bounding box / DOM check | Quem e + servico + publico + modalidade + CTA com `bottom <= innerHeight` e `scrollWidth <= clientWidth` |
| Auditoria de veracidade e conselho | Briefing real + recorte do conselho ativo extraido em `inventario_autoridade.md` (ou `Conselho: N/A`) | Diff de briefing vs codigo | Zero dados inventados, zero placeholder, especialidades/RQE e FAQ conforme conselho e zero depoimento/caso vedado |
| Clareza e anti-jargao | Titulos `<h1>`/`<h2>`, cards de servico e FAQ | Revisao textual + Subsecao 1.2 de `references/workers-ux-writing-e-i18n.md` | Linguagem compreensivel por leigo, zero vicio de IA e FAQ cobrindo objecoes reais |
| Nitidez e contraste de logos | Secao Sobre, Credenciais e Rodape em light e dark mode | Inspecao DOM / imagem / contraste | Registros visiveis no sobre + rodape; `<img>` com `naturalWidth >= clientWidth` e `aspect-ratio` (`<= 0.02`); `<svg>` com `viewBox` proporcional; contraste `>= 3:1` em ambos os temas |
| Coerencia de CTAs e FAQ | Navegacao completa do topo ao rodape por mouse e teclado | Playwright keyboard sweep | CTAs consistentes; FAQ abre/fecha com `Enter`/`Space`, `:focus-visible` nitido e `aria-expanded`/`aria-controls` validos |

Execute as 5 invariantes deterministicas na pagina:

1. **Clareza imediata na primeira dobra:** acima da dobra em `320x568`, `375x667` e `1440x900` exibe quem e, o que resolve, modalidade e 1 CTA claro sem scroll horizontal.
2. **Veracidade absoluta e conformidade com conselho:** 100% dos registros, metricas/numeros de autoridade (hero, bio e cards), especialidades/RQE, formacoes, logos, FAQ e depoimentos permitidos correspondem a dados reais fornecidos e respeitam o conselho; secoes vedadas estao ausentes.
3. **Linguagem voltada ao cliente:** zero jargao opaco em headlines, cards de servico ou FAQ e zero texto artificial de IA em depoimentos ou apresentacao.
4. **FAQ acessivel matando objecoes praticas:** funcionamento, modalidade online/presencial, prazos e proximo passo respondidos objetivamente dentro das regras do conselho, com teclado e `:focus-visible` funcionais.
5. **Acabamento visual de autoridade:** logos e selos nitidos, proporcionais e com contraste `>= 3:1` em light e dark mode.

## 4. Trabalhadores (Escala Base de 10 Subagentes)

Herdam integralmente o Envelope Autocontido, os Contratos de Saida e a Escala Adaptativa da Secao 2 de `SKILL.md` (definindo `objetivo_refinado` e `blocos_ativos` no Trabalhador 1).

1. **Trabalhador 1 - Mapeador de Narrativa e Prova Social (somente leitura):**
   - Entrada: `snap_0/` e dados reais/briefing do profissional.
   - Saida: `inventario_autoridade.md` listando secoes da pagina, texto da primeira dobra, credenciais/registros exibidos, depoimentos, logos, perguntas do FAQ e `pendencias_humanas.md` inicial cruzando `snap_0/` vs briefing.
2. **Trabalhador 2 - Questionador de Clareza, Objecao e Confianca (somente leitura):**
   - Entrada: `inventario_autoridade.md` e `baseline_onda0.md`.
   - Saida: `perguntas_autoridade.md` formulando perguntas diagnosticas fechadas, inclusive obvias e fundamentais de senso comum, cuja resposta na pagina define objetivamente se falta clareza, prova ou resposta a objecao real (ex.: "Em 5 segundos na primeira dobra, um visitante leigo entende o que e, para quem e, a modalidade e como contratar?").
3. **Trabalhador 3 - Auditor de Primeira Dobra e Jargao (somente leitura):**
   - Entrada: `inventario_autoridade.md`, `perguntas_autoridade.md`, `baseline_onda0.md` e componentes da pagina.
   - Saida: lista priorizada (`arquivo:linha`) respondendo as perguntas diagnosticas e apontando violacoes da Secao 1.1 (hero vago ou fora da dobra em `320px`/`375px`/`1440px`, falta de quem e/modalidade/CTA, jargao tecnico opaco em headlines/cards/FAQ, CTAs conflitantes).
4. **Trabalhador 4 - Auditor de Veracidade, Credenciais, Depoimentos e FAQ (somente leitura):**
   - Entrada: `inventario_autoridade.md`, `perguntas_autoridade.md`, `baseline_onda0.md`, dados reais/briefing do profissional, recorte do conselho ativo em `inventario_autoridade.md` (de `workers-etica-profissional-e-conselhos.md`), Subsecao 1.2 (somente leitura) de `references/workers-ux-writing-e-i18n.md` e secoes de prova social/FAQ.
   - Saida: lista priorizada (`arquivo:linha`) de violacoes das Secoes 1.2 e 1.3 (registros ausentes ou inventados, especialidades/titulos/RQE em desacordo com o conselho, formacoes sem lastro, logos pixelados/distorcidos/baixo contraste, depoimentos falsos/IA ou vedados, placeholders e FAQ generico ou inacessivel).
5. **Trabalhador 5 - Advogado do Diabo Pre-Edicao (filtro arquitetural, somente leitura):**
   - Entrada: plano da onda consolidado a partir dos Trabalhadores 2, 3 e 4 + `inventario_autoridade.md` + recorte do conselho ativo em `inventario_autoridade.md` (ou `Conselho: N/A`).
   - Saida: `APROVADO` ou `VETADO` com prova tecnica para qualquer violacao aplicavel da Secao 2, risco de inventar credencial/depoimento ou conflito com regras do conselho de classe.
6. **Trabalhador 6 - Aplicador de Estrutura, Credenciais e Logos (escrita isolada em `work_copy/`):**
   - Entrada: onda aprovada da Onda 1 (ajuste de layout do hero para garantir regra dos 5s em `320x568`, `375x667` e `1440x900`, blocos estruturados de credenciais/registros na apresentacao e rodape, substituicao de logos por SVG adaptavel ou container com contraste `>= 3:1` em light/dark mode e estrutura `<details>`/accordion acessivel do FAQ) e limpeza final na Onda 3 (ou reajuste de dobra apos Onda 2 se necessario).
   - Saida: estrutura visual e semantica pronta na Onda 1 e arvore limpa de secoes/placeholders orfaos na Onda 3.
7. **Trabalhador 7 - Aplicador de Copy de Posicionamento, FAQ e Prova Social (escrita isolada em `work_copy/`):**
   - Entrada: onda aprovada das Ondas 2 e 3 (Secoes 1.1, 1.2 e 1.3: reescrita de headline/subtitulo/cards sem jargao, CTAs coerentes, insercao exclusiva de registros/formacoes/depoimentos reais permitidos pelo conselho, remocao de depoimentos/casos vedados e redacao do FAQ objetivo de objecoes dentro das normas do conselho).
   - Saida: copy persuasivo, humano e veridico alinhado a estrutura da pagina.
8. **Trabalhador 8 - Verificador de Matriz Real (execucao deterministica):**
   - Entrada: `work_copy/` (ou `snap_0/` na Onda 0; `snap_final_vK/` em eventual onda corretiva), `baseline_onda0.md`, dados reais/briefing do profissional, recorte do conselho ativo em `inventario_autoridade.md` (ou `Conselho: N/A`) e `pendencias_humanas.md`.
   - Saida: `baseline_onda0.md` (Onda 0) ou `validacao_onda.md` (Ondas 1 a 3 e eventuais corretivas) + atualizacao factual de `pendencias_humanas.md`, validando regra dos 5s em `320x568`/`375x667`/`1440x900`, proporcao (`<img>` e `<svg>`) e contraste de logos em light/dark mode, teclado/`aria-expanded` do FAQ, ausencia de placeholders e conformidade etica/briefing.
9. **Trabalhador 9 - Advogado do Diabo Pos-Edicao (auditoria imparcial, somente leitura):**
   - Entrada exclusiva: diff real (`snap_{N-1}` vs `work_copy` por onda, ou `snap_0` vs `snap_final` (ou `snap_final_vK` mais recente) na passagem final), dados reais/briefing do profissional, recorte do conselho ativo em `inventario_autoridade.md` (ou `Conselho: N/A`), `baseline_onda0.md`, `validacao_onda.md` e `pendencias_humanas.md`. Proibido ler explicacoes dos Trabalhadores 6 e 7.
   - Saida: `APROVADO` ou `VETADO` com prova de linha/log/trace para qualquer violacao da Secao 2 no escopo da onda (ou integral na Onda 3 e passagem final) ou dado inventado.
10. **Trabalhador 10 - Consolidador de Evidencias (somente leitura):**
    - Entrada: `baseline_onda0.md`, `validacao_onda.md`, veredito do Trabalhador 9 e `pendencias_humanas.md`.
    - Saida: decisao de ciclo (promover snapshot, rollback ou passagem final) e relatorio final no formato obrigatorio.

## 5. Fluxo em Ondas, Rollback e Passagem Final

Execute a Onda 0 em `snap_0/` e depois as Ondas 1 a 3 nesta ordem, promovendo `work_copy/` para `snap_N/` em cada onda de edicao apenas apos aprovacao simultanea dos Trabalhadores 8 e 9:

0. **Onda 0 - Baseline Obrigatorio:** execute Trabalhador 1 (`inventario_autoridade.md` com `objetivo_refinado` e `blocos_ativos`, alem de `pendencias_humanas.md`), Trabalhador 8 diretamente em `snap_0/` (`baseline_onda0.md`), Trabalhador 2 (`perguntas_autoridade.md`) e **em seguida** Trabalhadores 3 e 4 sobre `snap_0/` usando `perguntas_autoridade.md`, sem criar `work_copy/` nem promover snapshot.
1. **Onda 1 - Arquitetura da Primeira Dobra, Credenciais e Logos:** ajuste hierarquia espacial do hero (regra dos 5s em `320x568`, `375x667` e `1440x900`), blocos de registro profissional/rodape, logos em SVG adaptavel/contraste em light e dark mode e estrutura acessivel do FAQ (Trabalhador 6).
2. **Onda 2 - Copy de Posicionamento, Jargao e Prova Social Real:** reescreva headline, subtitulo, servicos e CTAs em linguagem do cliente, insira credenciais reais e filtre/remova depoimentos ou casos segundo `workers-etica-profissional-e-conselhos.md` (Trabalhador 7). Ao fim da Onda 2, o Trabalhador 8 revalida obrigatoriamente a regra dos 5s sobre a nova copy; se o texto empurrar o CTA abaixo da dobra, execute rollback padrao (passo 6) e replaneje o reajuste espacial do Trabalhador 6 via Trabalhador 5 antes de nova validacao por 8 e 9 para promover `snap_2/`.
3. **Onda 3 - FAQ de Objecoes e Limpeza Final:** escreva FAQ completo matando objecoes praticas do cliente dentro das normas do conselho e remova qualquer depoimento fake, logo generico ou placeholder (Trabalhador 7 seguido sequencialmente de Trabalhador 6 para limpeza estrutural de secoes vazias).

### Sequencia por Onda, Rollback e Passagem Final

Siga a Sequencia Padrao, Onda Unica (`<= 3` arquivos), Pulo de Onda Vazia, Teto de 2 Rollbacks por onda e Teto de 2 Ondas Corretivas (`snap_final_vK/`) da Secao 3 de `SKILL.md`. Na Onda 3 e em eventual Onda Corretiva, valide 100% da matriz e das invariantes do dominio.

## 6. Criterios de Conclusao do Dominio

Encerre com um dos dois estados de dominio abaixo (interrupcao manual e teto global seguem `SKILL.md`):

- **APROVADO:** 100% da matriz de cenarios e das 5 invariantes aprovadas sem regressoes, zero violacoes da Secao 2 no diff acumulado e 1 passagem final limpa sobre `<snap_final | snap_final_vK>` sem edicoes pendentes (reaproveitando `validacao_onda.md` + T9/T10 quando `snap_final/` for promocao bit-a-bit da ultima onda, conforme `SKILL.md` Secao 3).
- **PRONTO_COM_PENDENCIAS_HUMANAS:** toda a estrutura de primeira dobra, copy sem jargao, FAQ e blocos de credenciais aprovada em passagem final limpa, restando apenas envio pelo profissional de dados reais faltantes (numero exato do registro de classe, depoimentos reais autorizados quando permitidos pelo conselho ou arquivos finais de logos de instituicoes/midia).

## 7. Formato Obrigatorio de Entrega

```markdown
# Resultado Copy, Autoridade e Prova Social: <APROVADO | PRONTO_COM_PENDENCIAS_HUMANAS>

- Snapshot final: `<snap_final | snap_final_vK>`
- Escala utilizada: <N> trabalhadores
- Ondas executadas: Onda 0, Onda 1, Onda 2, Onda 3, Passagem Final
- Rollbacks registrados: <quantidade>
- Passagem final imparcial (Trabalhadores 8, 9 e 10): <LIMPA | PENDENTE | REPROVADA>

## Comparativo Contra `baseline_onda0.md`

- Clareza da primeira dobra (320x568 / 375x667 / 1440x900): <antes -> depois>
- Traducao de jargao tecnico e consistencia de CTAs: <antes -> depois>
- Credenciais/registros verificados e logos nitidos (light/dark): <antes -> depois>
- Depoimentos reais sem texto fake/IA (e aderencia ao conselho): <antes -> depois>
- FAQ acessivel cobrindo objecoes praticas do cliente: <antes -> depois>

## Matriz de Validacao Final

| Secao | Primeira Dobra 5s | Veracidade / Conselho | Linguagem / Anti-Jargao | Logos (Light/Dark) / FAQ | Status |
|---|---|---|---|---|---|

## Verificacao de Proibicoes

- Secao 2 (hero fora da dobra, registro/logo/depoimento inventado, secao vedada por conselho, placeholder, texto IA, jargao opaco, logo distorcido/baixo contraste, FAQ inacessivel/anti-etico): <0 ocorrencias>

## Pendencias Humanas

- <Nenhuma | `secao/dado` | motivo objetivo | acao requerida>
```
