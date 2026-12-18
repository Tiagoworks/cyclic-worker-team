# Referência: Etica Profissional e Regras de Conselhos de Classe

Execute este fluxo sempre que a tarefa envolver criar, revisar ou auditar landing pages e sites de profissionais liberais ou clinicas/escritorios sujeitos a conselhos de classe (CFM/CRM, OAB, CFP/CRP, CRO, CREA, CAU, CRN, CREF ou equivalentes), garantindo conformidade publicitaria nas dobras, copy, depoimentos, imagens e rodape.

**Redirecionamentos criticos:** copy persuasiva -> `sub/workers-copy-e-autoridade.md`; galeria/comparador -> `sub/workers-portfolio-e-vitrine.md`; privacidade/LGPD -> `sub/workers-termos-e-privacidade.md`.

## 1. Regras Tecnicas de Conformidade Publicitaria por Conselho

Aplique todas as regras abaixo em conjunto, identificando primeiro a profissao e verificando na Onda 0 a norma publicitaria vigente do conselho regulador ativo na jurisdicao do profissional (inclusive para CREA, CAU, CRN, CREF e demais conselhos sem regra específica fixa abaixo):

### 1.1 Identificacao Obrigatória e Qualificacao Veridica

- **Identificacao minima visível (bio e rodape):** exiba nome completo, profissao e número de registro no conselho com UF de atuacao. Se houver pessoa juridica (clinica, escritorio, consultorio), exiba também o registro da PJ e o nome/registro do **Diretor ou Responsavel Técnico** quando exigido pela norma. Se o dado real ainda não tiver sido fornecido pelo profissional, prepare o bloco estrutural sem inventar número e registre em `Pendencias Humanas`.
- **Regras especificas de especialidade e RQE (Medicina - CFM 2.336/2023):** exija a palavra `MEDICO` junto ao número do CRM e o número de **RQE** para toda especialidade/area de atuacao divulgada. Se o profissional possuir apenas pos-graduacao sem RQE, permita citar apenas se o curso tiver cadastro previo no CRM, indicando área e instituicao acompanhadas obrigatoriamente de `NAO ESPECIALISTA` em caixa alta com mesmo destaque tipografico, e bloqueie o anuncio de atuacao em orgaos, sistemas organicos ou doencas especificas sem RQE.
- **Especialidade em outras profissoes (OAB, CRO, CFP, etc.):** proiba anunciar título de especialista sem certificacao registrada ou notoria especializacao reconhecida pelo respectivo conselho.

### 1.2 Linguagem, Promessa de Resultado, Precos e Prova Social

- **Bloqueio de garantia de resultado e sensacionalismo (todos os conselhos):** proiba qualquer frase que garanta exito, cura, resultado definitivo ou ganho de causa (`"resultado garantido"`, `"100% de eficacia"`, `"causa ganha"`, `"cura definitiva"`, `"o melhor especialista"`, `"numero 1"`, `"metodo revolucionario/milagroso"`), bem como expressoes de autoengrandecimento, comparacao com concorrentes ou criação de panico/alarme.
- **Advocacia (OAB - Provimento 205/2021):** proiba divulgacao de valores de honorarios, formas de pagamento, descontos ou `"consulta gratuita"` como forma de captacao (inclusive no FAQ de objecoes de `sub/workers-copy-e-autoridade.md` e em mensagens/CTAs de `sub/workers-conversao-e-leads.md`); proiba mencionar vitorias/decisoes de processos ou casos concretos de clientes para oferecer servicos; proiba exibir selos de rankings/premiacoes comprados ou ostentacao de bens.
- **Medicina (CFM 2.336/2023) e Saúde (CRO/CFP):** na Medicina, e permitido divulgar valor de consulta, formas de pagamento e descontos sem vinculacao a venda casada ou premiacoes; porem repostagens/depoimentos de pacientes exigem consentimento expresso por escrito na saude/CFP e não podem conter adjetivos que prometam resultado ou sugiram superioridade. Na Psicologia (CFP - Nota Técnica 01/2022), proiba também o uso de preco como propaganda (`"preco social"`, `"atendimento social"`, `"valor acessivel"`, `"pacote promocional"`, `"desconto"`, `"cupom"`).
- **Botao de contato e chatbot sob etica profissional:** proiba chamadas de captacao agressiva (`"Feche sua causa hoje"`, `"Garanta sua vaga com desconto exclusivo agora"`); mantenha CTAs sobrios e informativos (`"Agendar avaliacao"`, `"Entrar em contato"`, `"Tirar duvidas"`), garantindo que o FAQ (`sub/workers-copy-e-autoridade.md`) e mensagens pre-preenchidas de `wa.me` ou formularios (`sub/workers-conversao-e-leads.md`) evitem apelo mercantilista ou coleta de dados clinicos/processuais sigilosos no primeiro contato.

### 1.3 Uso de Imagens, Antes e Depois e Sigilo

- **Antes e depois na Medicina (CFM 2.336/2023) e Odontologia (CFO 196/2019):** na Medicina, permita apenas em **conjunto de imagens** (nunca caso único isolado) com carater educativo ligado a especialidade registrada, acompanhado de texto educativo cobrindo indicacoes, **evolucoes satisfatorias, evolucoes insatisfatorias e complicacoes** (e diferentes biotipos/tempos evolutivos quando aplicavel), foto sem manipulacao, paciente não identificado e **TCLE assinado**. Na Odontologia (CRO), exija autoria propria do cirurgiao-dentista executor, **nome e número do CRO visiveis em todas as imagens/videos** e TCLE assinado. Caso falte qualquer requisito obrigatório ou TCLE, remova/desative a galeria no `snap_final/`.
- **Proibicao de casos concretos e exposicao de clientes (OAB/CFP e sigilo):** na Advocacia, proiba exibicao de casos concretos de clientes ou decisões para ofertar servicos; em Psicologia e saúde, proiba identificacao de pacientes sem autorização expressa válida e nunca exponha dados clinicos/processuais sigilosos em vitrines ou depoimentos.
- **Equipamentos e tecnologia:** na Medicina, mencione apenas equipamentos/recursos aprovados pela Anvisa/CFM sem atribuir capacidade privilegiada ou superioridade absoluta ao aparelho.

## 2. Proibicoes (Gate de Veto)

Nas Ondas 1 e 2, aplique este gate estritamente ao escopo da onda corrente; na Onda 3 e na Passagem Final, aplique de forma integral para bloquear:

- Ausência de registro profissional (CRM/OAB/CRP/CRO/etc.), falta de `MEDICO` + `RQE` em especialista medico, uso de pos-graduacao sem cadastro no CRM / `NAO ESPECIALISTA` em caixa alta ou anuncio de orgaos/sistemas/doencas sem RQE (exceção única: dado real pendente do profissional com bloco estrutural pronto sem número inventado e formalizado em `Pendencias Humanas`).
- Promessa de resultado garantido, cura, causa ganha, métodos "milagrosos/revolucionarios", autoengrandecimento (`"o melhor"`), comparacao desleal ou sensacionalismo.
- Na Advocacia (OAB): citacao de honorarios, formas de pagamento, descontos ou `"consulta gratuita"` (inclusive em FAQ/CTAs), vitorias processuais ou casos concretos para ofertar servicos, ou rankings pagos.
- Na Medicina (CFM), Odontologia (CRO) e Psicologia (CFP): venda casada/premiacoes em descontos (CFM), preco como apelo promocional no CFP (`"preco social"`, `"desconto"`, `"cupom"`), ou "antes e depois" ativo sem conjunto completo (satisfatorias/insatisfatorias/complicacoes no CFM), sem nome+CRO em cada midia (CRO), sem TCLE ou com manipulacao/identificacao.
- Depoimentos ou embeds/widgets externos de avaliacoes (ex.: Google Reviews, Doctoralia) sem consentimento na saude/CFP, com quebra de sigilo ou contendo elogios/promessas de resultado/superioridade vedados pelo conselho, bem como formularios/`wa.me` coletando dados sigilosos no primeiro contato.

## 3. Matriz Obrigatória de Validação e Invariantes

Valide toda a página (textos, imagens, CTAs, depoimentos, FAQ e rodape) nos cenarios abaixo:

| Cenario | Condição / Perfil | Ferramenta | Alvo de Medicao |
|---|---|---|---|
| Identificacao e qualificacao | Hero, Sobre, Rodape e JSON-LD | Revisão DOM + briefing real | Registro + UF visiveis (ou pendencia formal); `MEDICO` + RQE (ou `NAO ESPECIALISTA` em caixa alta); Resp. Técnico em PJ |
| Varredura anti-promessa e tom | Headlines, servicos, CTAs, FAQ, `alt` e metadados SEO | Lint textual / regex + revisão etica | Zero promessas de resultado, zero sensacionalismo, zero comparacao/autoengrandecimento |
| Regras especificas do conselho | OAB (honorarios/pagamento/casos) / CFM / CRO / CFP (preco social) | Checklist normativo por conselho | 100% aderente a norma vigente do conselho da profissao |
| Midia, depoimentos e sigilo | Depoimentos, fotos de ambiente, equipamentos e galerias | Inspecao DOM / midia | Zero identificacao indevida, zero antes/depois irregular ativo, TCLE/texto educativo completo quando ativo |

Execute as 5 invariantes deterministicas na página:

1. **Identificacao profissional completa:** 100% dos registros obrigatorios (CRM/RQE, OAB, CRP, CRO, etc. e Responsavel Técnico quando PJ) visiveis e fieis aos dados reais, ou com bloco pronto sem número inventado e registrado em `Pendencias Humanas`.
2. **Linguagem sobria sem promessa de exito:** zero garantias de resultado, sensacionalismo, mercantilizacao agressiva ou comparacao concorrencial em copy, CTAs e metadados.
3. **Conformidade estrita da profissao:** zero violacoes as regras especificas do conselho ativo (honorarios/pagamento/casos na OAB; venda casada/RQE/equipamentos no CFM; preco social no CFP; nome+CRO no CRO).
4. **Sigilo e antes/depois regulamentado:** antes/depois ativo apenas onde permitido com todos os requisitos normativos e TCLE comprovado (removido/desativado no `snap_final/` caso contrario).
5. **Coerencia entre módulos:** regras de copy (`sub/workers-copy-e-autoridade.md`), vitrine (`sub/workers-portfolio-e-vitrine.md`) e conversao (`sub/workers-conversao-e-leads.md`) subordinadas as restrições deste protocolo sem contradicoes.

## 4. Trabalhadores (Escala Base de 10 Subagentes)

Herdam integralmente o Envelope Autocontido, os Contratos de Saída e a Escala Adaptativa da Seção 3 de `SKILL.md` (definindo `objetivo_refinado` e `blocos_ativos` no Trabalhador 1).

1. **Trabalhador 1 - Mapeador de Profissao, Conselho e Superficie Publicitaria (somente leitura):**
   - Entrada: `snap_0/` e dados do profissional/clinica/escritorio.
   - Saída: `inventario_etica.md` e registro inicial de `Pendencias Humanas` (atualizado pelo Trabalhador 10 a cada onda) definindo profissao, conselho regulador aplicavel (CFM, OAB, CFP, CRO, etc.), pessoa fisica vs PJ, registros fornecidos, presença de precos, depoimentos, casos e galerias antes/depois.
2. **Trabalhador 2 - Questionador de Risco Etico e Disciplinar (somente leitura):**
   - Entrada: `inventario_etica.md` e `baseline_onda0.md`.
   - Saída: `perguntas_etica.md` formulando perguntas diagnosticas fechadas, inclusive obvias e fundamentais de senso comum, cuja resposta no texto/imagem/registro define objetivamente se ha infracao ao conselho de classe (ex.: "Este anuncio promete resultado garantido, omite registro/RQE obrigatório ou exibe antes/depois sem os requisitos do conselho?").
3. **Trabalhador 3 - Auditor de Identificacao, RQE e Especialidades (somente leitura):**
   - Entrada: `inventario_etica.md`, `perguntas_etica.md`, `baseline_onda0.md` e codigo/rodape/bio.
   - Saída: lista priorizada (`arquivo:linha`) respondendo as perguntas diagnosticas e apontando violacoes da Seção 1.1 (falta de registro/UF, falta de `MEDICO` ou `RQE`, pos-graduacao sem cadastro/caixa alta ou anuncio de orgaos/doencas sem RQE, PJ sem Responsavel Técnico).
4. **Trabalhador 4 - Auditor de Copy, Promessas, Imagens e Sigilo (somente leitura):**
   - Entrada: `inventario_etica.md`, `perguntas_etica.md`, `baseline_onda0.md`, textos/CTAs/FAQ/mensagens `wa.me` e galerias/imagens.
   - Saída: lista priorizada (`arquivo:linha`) de violacoes das Seções 1.2 e 1.3 (promessas de resultado, sensacionalismo, honorarios/"consulta gratuita" na OAB, preco social no CFP, venda casada no CFM, CTAs agressivos, antes/depois sem requisitos do CFM/CRO/TCLE, identificacao de paciente e quebra de sigilo).
5. **Trabalhador 5 - Tribunal Pre-Edicao: Advogados RED e BLUE Isolados (filtro arquitetural, somente leitura):**
   - **Título Especialista:** Auditor de Conformidade Etica / Especialista em Conselhos de Classe (RED ataca qualquer risco disciplinar, promessa implicita ou omissao de registro/RQE; BLUE defende informacao técnica licita e clareza institucional a preservar, em isolamento estrito entre si -> Juiz Imparcial decide o filtro).
   - Entrada: plano da onda consolidado a partir dos Trabalhadores 2, 3 e 4 + `inventario_etica.md`.
   - Saída: `APROVADO` ou `VETADO` com prova técnica para qualquer violacao aplicavel da Seção 2, risco de manter trecho ambiguo punivel pelo conselho ou inventar número de registro/RQE.
6. **Trabalhador 6 - Aplicador de Bloco de Registro, Avisos e Remoção de Galerias Vedadas (escrita isolada em `work_etica/`):**
   - Entrada: onda aprovada da Onda 1 (insercao/estruturacao de identificacao obrigatória no sobre e rodape, bloco de texto educativo/riscos e marcas CRO em antes/depois permitido, ou desativacao/remocao estrutural de vitrines e banners vedados/incompletos) e limpeza final na Onda 3.
   - Saída: estrutura de identificacao e avisos obrigatorios conforme o conselho.
7. **Trabalhador 7 - Aplicador de Saneamento de Copy, CTAs, Precos e Depoimentos (escrita isolada em `work_etica/`):**
   - Entrada: onda aprovada das Ondas 2 e 3 (Seções 1.1, 1.2 e 1.3: substituicao de promessas/sensacionalismo por linguagem sobria e informativa, ajuste de `NAO ESPECIALISTA` e remoção de orgaos/doencas sem RQE, remoção de honorarios/pagamento/casos vedados na OAB e preco social no CFP, saneamento de CTAs, FAQ, `wa.me`, formularios, metadados `<title>`/`og:*` e filtragem de depoimentos).
   - Saída: copy, metadados e prova social 100% compativeis com o conselho da profissao.
8. **Trabalhador 8 - Verificador de Matriz Real (execução deterministica):**
   - Entrada: `work_etica/` (ou `snap_0/` na Onda 0; `snap_final_vK/` em eventual onda corretiva), `inventario_etica.md`, `baseline_onda0.md`, dados reais/briefing do profissional, comprovantes de TCLE e `Pendencias Humanas`.
   - Saída: `baseline_onda0.md` (Onda 0) ou `validacao_onda.md` (Ondas 1 a 3 e eventuais corretivas) executando varredura lexical anti-promessa, presença de registros/RQE no DOM renderizado e integridade visual após remocoes/ajustes.
9. **Trabalhador 9 - Tribunal dos Trabalhadores: Advogados RED e BLUE Isolados -> Juiz Imparcial (auditoria pos-edicao, somente leitura):**
   - **Título Especialista:** Auditor de Conformidade Etica / Revisor Normativo (BLUE defende conformidade e clareza informativa; RED ataca qualquer infracao ou ambiguidade punivel pelo conselho; Juiz Imparcial inicia em `VETADO` e decide apenas com base nas provas brutas).
   - Entrada exclusiva: diff real (`snap_{N-1}` vs `work_etica` por onda, ou `snap_0` vs `snap_final` (ou `snap_final_vK` mais recente) na passagem final), `baseline_onda0.md`, `validacao_onda.md`, dados reais/briefing do profissional, comprovantes de TCLE e registro factual de pendencias humanas. Proibido ler explicacoes dos Trabalhadores 6 e 7.
   - Saída: `APROVADO` ou `VETADO` com prova de linha/log/trace para qualquer violacao da Seção 2 no escopo da onda (ou integral na Onda 3 e passagem final, observando a exceção documentada de registro pendente em `Pendencias Humanas`).
10. **Trabalhador 10 - Consolidador de Evidências (somente leitura):**
    - Entrada: `baseline_onda0.md`, `validacao_onda.md`, veredito do Trabalhador 9 e registro de pendencias humanas.
    - Saída: decisão de ciclo (promover snapshot, rollback ou passagem final) e relatorio final no formato obrigatorio.

## 5. Fluxo em Ondas, Rollback e Passagem Final

Execute a Onda 0 em `snap_0/` e depois as Ondas 1 a 3 nesta ordem, promovendo `work_etica/` para `snap_N/` em cada onda de edição apenas após aprovacao simultanea dos Trabalhadores 8 e 9:

0. **Onda 0 - Baseline Obrigatório:** execute Trabalhador 1 (`inventario_etica.md` com `objetivo_refinado` e `blocos_ativos`), Trabalhador 8 diretamente em `snap_0/` (`baseline_onda0.md`), Trabalhador 2 (`perguntas_etica.md`) e **em seguida** Trabalhadores 3 e 4 sobre `snap_0/` usando `perguntas_etica.md`, sem criar `work_etica/` nem promover snapshot.
1. **Onda 1 - Identificacao Obrigatória e Estrutura de Avisos:** estruture blocos de registro profissional/RQE/Responsavel Técnico na bio e rodape e prepare estrutura de texto educativo ou remoção de galerias vedadas/sem TCLE (Trabalhador 6).
2. **Onda 2 - Saneamento de Copy, Precos, Depoimentos e CTAs:** remova promessas de resultado, sensacionalismo, honorarios/pagamento/casos vedados na OAB, preco social no CFP, venda casada e CTAs/mensagens agressivas, alinhando também `<title>`/`meta description`/`og:*` e FAQ (Trabalhador 7).
3. **Onda 3 - Antes/Depois, Sigilo e Limpeza Final:** valide textos educativos completos (conjunto/complicacoes no CFM ou nome+CRO no CRO) e anonimizacao/TCLE em antes/depois permitido - ou garanta remoção definitiva se vedado/incompleto - e valide sigilo em casos, formularios e depoimentos (Trabalhador 7 seguido sequencialmente de Trabalhador 6 para remover restos de secoes/assets vedados).

### Sequência por Onda, Rollback e Passagem Final

Siga a Sequência Padrão, Onda Única (`<= 3` arquivos), Pulo de Onda Vazia, Teto de 2 Rollbacks por onda e Teto de 2 Ondas Corretivas (`snap_final_vK/`) da Seção 4 de `SKILL.md`. Na Onda 3 e em eventual Onda Corretiva, valide 100% da matriz e das invariantes do dominio.

## 6. Critérios de Conclusao do Dominio

Encerre com um dos dois estados de dominio abaixo (interrupcao manual e teto global seguem `SKILL.md`):

- **APROVADO:** 100% da matriz de cenarios e das 5 invariantes aprovadas sem regressoes, zero violacoes da Seção 2 no diff acumulado e 1 passagem final limpa sobre `<snap_final | snap_final_vK>` sem edicoes pendentes (reaproveitando `validacao_onda.md` + T9/T10 quando `snap_final/` for promocao bit-a-bit da ultima onda, conforme `SKILL.md` Seção 4).
- **PRONTO_COM_PENDENCIAS_HUMANAS:** toda a copy, CTAs, estrutura de identificacao e remocao/bloqueio de itens vedados aprovados em passagem final limpa (galerias de antes/depois sem TCLE ou texto educativo completo devidamente removidas/desativadas no `snap_final/`), restando apenas confirmacao pelo profissional de número exato de registro/RQE/Responsavel Técnico ou envio futuro de TCLE e redacao medica para eventual reativacao de galeria.

## 7. Formato Obrigatório de Entrega

```markdown
# Resultado Etica Profissional e Conselhos: <APROVADO | PRONTO_COM_PENDENCIAS_HUMANAS>

- Snapshot final: `<snap_final | snap_final_vK>`
- Profissao / Conselho validado: <profissao / conselho e norma>
- Escala utilizada: <N> trabalhadores
- Ondas executadas: Onda 0, Onda 1, Onda 2, Onda 3, Passagem Final
- Rollbacks registrados: <quantidade>
- Passagem final imparcial (Trabalhadores 8, 9 e 10): <LIMPA | PENDENTE | REPROVADA>

## Comparativo Contra `baseline_onda0.md`

- Identificacao obrigatoria (registro, UF, RQE/Responsavel Tecnico): <antes -> depois>
- Promessas de resultado, sensacionalismo e CTAs agressivos: <antes -> depois>
- Restricoes especificas do conselho (OAB/CFM/CRO/CFP): <antes -> depois>
- Antes/depois, sigilo e texto educativo: <antes -> depois>

## Matriz de Validacao Final

| Secao / Superficie | Identificacao / RQE | Anti-Promessa / Tom | Regras do Conselho | Imagens / Sigilo | Status |
|---|---|---|---|---|---|

## Verificacao de Proibicoes

- Secao 2 (falta de registro/RQE nao justificada, promessa de resultado, autoengrandecimento, honorarios/casos OAB, venda casada CFM, preco social CFP, antes/depois irregular ativo, quebra de sigilo): <0 ocorrencias>

## Pendencias Humanas

- <Nenhuma | `conselho/secao/dado` | motivo objetivo | acao requerida>
```
