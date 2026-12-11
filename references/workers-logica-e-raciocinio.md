# Referencia: Logica Racional, Debate Critico e Decisao Citando o Codigo

Execute este fluxo sempre que a tarefa envolver criar logica nova do zero ou auditar, debater e corrigir falhas de raciocinio, regras de negocio, condicionais, calculos e decisoes em codigo existente, exigindo teste de mesa com valores reais e prova explicita em `arquivo:linha` (ou `regra:<id>` antes de o codigo existir).

Escopo exclusivo: vistoria de modo/escopo (app atual especifico/total ou desenvolvimento do zero), mapeamento de pontos de decisao, debate estruturado entre Diabos Criticos e Programadores, sentenca do Juiz, implementacao pura e verificacao por teste de mesa. Bugs gerais de infraestrutura/crash ficam em `references/workers-debug.md`; fluxos ponta a ponta/cascata ficam em `references/workers-fluxos-e-integridade.md`; seguranca/Rules ficam em `references/workers-backend.md`; refatoracao estrutural fica em `references/workers-arquitetura-e-refatoracao.md`.

## 1. Regras Tecnicas de Raciocinio Logico e Prova no Codigo

Aplique todas as regras abaixo em conjunto:

### 1.1 Vistoria de Modo, Escopo e Rastreamento de Pontos de Logica

- **Definicao de modo e recorte antes da analise:** identifique na Onda 0 se a tarefa opera em **Modo A (App Atual)** - restringindo ao modulo/fluxo escolhido pelo usuario ou varrendo o app inteiro quando pedido - ou **Modo B (Desenvolver do Zero)** - partindo dos requisitos e contratos antes de escrever codigo.
- **Citacao obrigatoria de codigo e intencao humana:** no Modo A, todo ponto de logica mapeado deve citar `arquivo:linha`, o trecho real da expressao/condicional/formula e a traducao em linguagem humana ("o que o codigo decide hoje" vs "o que faz sentido pela regra real"). No Modo B, enquanto o codigo nao existir em `snap_{N-1}/`, cada regra nova deve citar `regra:<id>` em `escopo_logica.md`, declarando entradas, precondicoes, decisao esperada, excecoes e saidas.

### 1.2 Debate Adversarial (Diabos Criticos vs Programadores) e Sentenca do Juiz

- **Critica com sugestao e prova:** os Diabos Criticos nunca emitem opiniao vaga; toda critica deve citar `arquivo:linha` (ou `regra:<id>` no Modo B), apresentar um **teste de mesa concreto** (valores reais que quebram ou produzem resultado ilogico) e incluir uma **sugestao objetiva** de mudanca.
- **Debate tecnico dos Programadores (contra-consenso):** para cada critica recebida, os Programadores devem registrar ao menos 1 risco de regressao ou contra-hipotese antes de aceitar a mudanca e responder com plano concreto de **como fazer ou corrigir** no codigo real ou **contestar com prova** (citando contratos, chamadores em `arquivo:linha` ou `regra:<id>`, testes ou invariantes que tornam a critica improcedente).
- **Arbitragem pelo Juiz da Logica (anonimizada):** o Juiz avalia os argumentos anonimizados (`Posicao A` vs `Posicao B`), registra 1 condicao que invalidaria sua propria sentenca e classifica cada ponto em tres estados na sentenca da onda (`sentenca_ondaN.md`): `APROVADO` (provado e racional, gerando tambem a especificacao pura `regras_aprovadas_ondaN.md` sem historico do debate), `DESCARTADO` (sem prova ou prejudicial a contrato valido) ou `PENDENCIA_HUMANA` (ambiguidade de negocio que exige decisao do usuario).

### 1.3 Clareza de Implementacao, Bordas e Teste de Mesa

- **Logica limpa e legivel:** implemente decisoes com *early returns*, nomes autoexplicativos, funcoes pequenas e separacao entre decisao pura e efeitos colaterais (I/O, rede, banco), evitando `if/else` aninhados opacos ou gambiarras que mascarem dado invalido.
- **Cobertura de bordas e ordem de avaliacao:** valide explicitamente condicoes booleanas (`&&`/`||`, negacoes, precedencia), limites (`<` vs `<=`, *off-by-one*), ordem de calculos (desconto, imposto, taxa, arredondamento), casos extremos (`0`, negativo, `NaN`, vazio, `null`/`undefined`, empate) e exaustividade de `switch`/estados.

## 2. Proibicoes (Gate de Veto)

Nas Ondas 1 e 2, aplique este gate estritamente ao escopo da onda corrente; na Onda 3 e na Passagem Final, aplique de forma integral para bloquear:

- Critica, resposta ou sentenca sem citacao de `arquivo:linha` + trecho de codigo (ou `regra:<id>` no Modo B antes da implementacao) e sem teste de mesa com entrada e saida concretas.
- Edicao de codigo pelo Aplicador fora de `regras_aprovadas_ondaN.md`, ou implementacao de critica classificada como `DESCARTADO` ou `PENDENCIA_HUMANA`.
- Remendo de sintoma (ex.: `if (!x) return 0;` silencioso, `try/catch` vazio ou clamp arbitrario) que esconda falha de logica na origem sem validacao ou tratamento definido na sentenca.
- Logica com falha em caso de borda provado (`0`, negativo, vazio, `null`, empate, *off-by-one*, divisao por zero ou ordem errada de calculo/arredondamento).
- Quebra de assinatura ou contrato de chamadores existentes sem ajuste aprovado pelo Juiz no mesmo escopo.
- Auditoria pos-edicao contaminada por `debate_ondaN.md`, itens `DESCARTADO` ou explicacoes do Aplicador (o Revisor Imparcial deve atuar estritamente sem esse contexto).

## 3. Matriz Obrigatoria de Validacao e Invariantes

Valide toda logica criada ou corrigida nos cenarios abaixo:

| Cenario | Condicao / Perfil | Ferramenta | Alvo de Medicao |
|---|---|---|---|
| Teste de mesa nominal | Entradas tipicas validas de negocio | Suite unitaria / execucao deterministica | Saida exata conforme regra humana aprovada pelo Juiz |
| Casos de borda e limites | `0`, negativo, vazio, `null`/`undefined`, `NaN`, limiar exato (`N-1`, `N`, `N+1`) e empate | Testes unitarios + Property-Based Testing (quando aplicavel) | Zero resultados absurdos, zero divisao por zero e limites corretos |
| Contradicao e ordem de calculo | Combinacoes de flags (ex.: cancelado + cupom + VIP), impostos/descontos e arredondamento | Testes de combinacao / tabela verdade | Precedencia correta e zero estado impossivel |
| Nao-regressao de chamadores | Chamadores reais da funcao/modulo alterado | Typecheck + suite existente + testes do diff | Zero quebra de contrato em consumidores ativos |

Execute as 5 invariantes deterministicas na logica:

1. **Rastreabilidade codigo-regra:** toda decisao no codigo corresponde a uma regra racional explicitada, sem condicao acidental nem ramo morto.
2. **Prova antes da edicao:** nenhuma alteracao entra em codigo sem critica provada, debate registrado e sentenca favoravel do Juiz.
3. **Execucao fiel a sentenca:** o Aplicador implementa exatamente `regras_aprovadas_ondaN.md`, mantendo decisao pura separada de I/O sempre que aplicavel.
4. **Resistencia a bordas:** entradas limite, nulas, negativas ou conflitantes produzem saida ou erro deterministico definido na regra.
5. **Revisao imparcial limpa:** o Revisor Imparcial aprova o diff bruto apenas com base no codigo, nos requisitos/regras aprovadas e nos testes, sem contexto do debate nem justificativas de quem editou.

## 4. Trabalhadores (Escala Base de 10 Subagentes)

Herdam integralmente o Envelope Autocontido, os Contratos de Saida e a Escala Adaptativa da Secao 2 de `SKILL.md` (definindo `objetivo_refinado` e `blocos_ativos` no Trabalhador 1).

1. **Trabalhador 1 - Vistoriador de Escopo e Modo (somente leitura):**
   - Entrada: pedido do usuario e `snap_0/`.
   - Saida: `escopo_logica.md` definindo Modo A (modulo especifico vs app inteiro) ou Modo B (desenvolvimento do zero com `regra:<id>`), lista de arquivos-alvo e contratos/chamadores impactados.
2. **Trabalhador 2 - Rastreador de Pontos de Logica (somente leitura):**
   - Entrada: `escopo_logica.md` e `snap_0/` (ou `work_logica/` na atualizacao entre ondas; `snap_{N-1}/` em rollback).
   - Saida: `pontos_logica.md` listando cada ponto de decisao, formula, condicional e fluxo de regra com `arquivo:linha` + trecho literal (ou `regra:<id>` no Modo B antes da primeira implementacao) e intencao humana esperada.
3. **Trabalhador 3 - Questionador Logico (somente leitura):**
   - Entrada: `pontos_logica.md`, `escopo_logica.md`, `baseline_onda0.md` e `snap_{N-1}/` (ou `snap_final/` / `snap_final_v{K-1}/` + lacuna/veredito de 9/10 em onda corretiva).
   - Saida: `perguntas_logica.md` formulando, para cada ponto de decisao ou regra, perguntas diagnosticas diretas e fechadas, inclusive obvias e fundamentais de senso comum e regra real (ex.: "Ao apagar a conta, o historico e excluido?", "Se o desconto for maior que o total, cobra negativo?"), cuja resposta no codigo/regra define objetivamente se existe problema ou nao (citando `arquivo:linha` ou `regra:<id>`).
4. **Trabalhador 4 - Diabo Critico de Coerencia, Bordas e Calculos (somente leitura):**
   - Entrada: `pontos_logica.md`, `perguntas_logica.md`, `escopo_logica.md`, `snap_{N-1}/` (ou `snap_final/` / `snap_final_v{K-1}/` + lacuna/veredito de 9/10 em onda corretiva) e `baseline_onda0.md`.
   - Saida: criticas citando `arquivo:linha` (ou `regra:<id>` no Modo B) + teste de mesa concreto respondendo as perguntas de `perguntas_logica.md` para expor contradicoes humanas, condicoes invertidas (`&&`/`||`, `<`/`<=`), *off-by-one*, ordem de calculo, arredondamento, `0`/vazio/`null`/empate e sugestao objetiva.
5. **Trabalhador 5 - Programador Debatedor de Solucoes (somente leitura no debate):**
   - Entrada: `perguntas_logica.md`, criticas e sugestoes do Trabalhador 4, `pontos_logica.md`, `snap_{N-1}/` (ou `snap_final/` / `snap_final_v{K-1}/` em onda corretiva) e `causa_rollback.md` (quando houver reabertura apos rollback).
   - Saida: `debate_ondaN.md` respondendo a cada critica com proposta exata de como fazer/corrigir no codigo ou refutacao tecnica com prova em `arquivo:linha` (ou contrato `regra:<id>` no Modo B) e chamadores.
6. **Trabalhador 6 - Juiz da Logica e Sentenca (somente leitura):**
   - Entrada: `pontos_logica.md`, `perguntas_logica.md`, argumentos de 4 e 5 anonimizados pelo orquestrador ou Trabalhador 10 como `Posicao A` vs `Posicao B` (sem identificacao de papel) e `causa_rollback.md` (quando houver reabertura).
   - Saida: `sentenca_ondaN.md` (com `APROVADO`, `DESCARTADO` e `PENDENCIA_HUMANA`) e o extrato puro `regras_aprovadas_ondaN.md` (contendo apenas a especificacao das regras aprovadas, sem `DESCARTADO` nem texto do debate).
7. **Trabalhador 7 - Construtor e Corretor de Logica (escrita isolada em `work_logica/`):**
   - Entrada: exclusivamente `regras_aprovadas_ondaN.md` + `snap_{N-1}/` (ou `snap_final/` / `snap_final_v{K-1}/` em onda corretiva).
   - Saida: codigo implementado/corrigido em `work_logica/` com funcoes puras legiveis, *early returns* e zero desvios fora da sentenca aprovada.
8. **Trabalhador 8 - Verificador de Teste de Mesa e Regressao (execucao deterministica):**
   - Entrada: `snap_0/` (na Onda 0, onde `regras_aprovadas_ondaN.md` ainda nao existe; no Modo B registra apenas o estado atual dos chamadores/suite existente em `baseline_onda0.md`), ou `work_logica/` / `snap_final/` + `regras_aprovadas_ondaN.md` (ou `regras_aprovadas_acumuladas.md` na Passagem Final) + `baseline_onda0.md`.
   - Saida: `baseline_onda0.md` (Onda 0), `validacao_ondaN.md` (Ondas 1 a 3 e corretivas) ou `validacao_final.md` (Passagem Final), convertendo cada regra aprovada em teste automatizado (nominal, bordas, combinacoes e nao-regressao).
9. **Trabalhador 9 - Revisor Imparcial Pos-Edicao (somente leitura, zero contexto do debate):**
   - Entrada exclusiva: diff bruto (`snap_{N-1}` vs `work_logica` por onda, ultimo snapshot final valido (`snap_final` ou `snap_final_v{K-1}`) vs `work_logica` em onda corretiva, ou `snap_0` vs `snap_final` (ou `snap_final_vK` mais recente) na Passagem Final), `escopo_logica.md`, `regras_aprovadas_ondaN.md` (ou `regras_aprovadas_acumuladas.md` na Passagem Final), `Pendencias Humanas` abertas, `validacao_ondaN.md` (ou `validacao_final.md` na Passagem Final) e `baseline_onda0.md`. Proibido ler `debate_ondaN.md`, `sentenca_ondaN.md` com `DESCARTADOS` ou qualquer justificativa do Trabalhador 7.
   - Saida: `APROVADO` ou `VETADO` com prova em `arquivo:linha` para qualquer brecha logica, violacao da Secao 2 ou desvio das regras aprovadas.
10. **Trabalhador 10 - Consolidador de Evidencias e Ciclo (somente leitura):**
    - Entrada: `baseline_onda0.md`, `sentenca_ondaN.md`, `validacao_ondaN.md` (ou `validacao_final.md`), veredito do Trabalhador 9 e `Pendencias Humanas`.
    - Saida: decisao formal (promover `work_logica/` para `snap_N/` ou `snap_final/`, copiar `snap_{N-1}/` quando a onda nao tiver edicoes ou atingir teto de rollback, gravar `causa_rollback.md` respeitando o teto de 2 rollbacks por onda, consolidar `regras_aprovadas_acumuladas.md` para a Passagem Final) e relatorio final no formato obrigatorio.

## 5. Fluxo em Ondas, Rollback e Passagem Final

Execute a Onda 0 em `snap_0/` e depois as Ondas 1 a 3 nesta ordem (`N = 1` de `snap_0/` para `snap_1/`, `N = 2` de `snap_1/` para `snap_2/`, `N = 3` de `snap_2/` para `snap_final/`), promovendo `work_logica/` apenas apos aprovacao simultanea dos Trabalhadores 8 e 9 consolidada pelo Trabalhador 10:

0. **Onda 0 - Vistoria, Baseline e Mapeamento:** execute Trabalhador 1 (`escopo_logica.md`), Trabalhador 8 diretamente em `snap_0/` (`baseline_onda0.md`, sem exigir `regras_aprovadas_ondaN.md`), Trabalhador 2 (`pontos_logica.md`) e Trabalhador 3 (`perguntas_logica.md` + auditoria anti-bajulacao de premissas do pedido em `SKILL.md` Secao 4), sem criar `work_logica/` nem promover snapshot.
1. **Onda 1 - Logica Central, Regras de Dominio e Correcoes Criticas:** execute Questionador (3) -> Diabo Critico (4) -> Debate (5) -> Sentenca (6) -> Implementacao/Correcao principal (7) sobre regras de negocio, calculos e maquinas de decisao.
2. **Onda 2 - Casos de Borda, Integracao entre Modulos e Limpeza Condicional:** execute nova rodada de Questionador (3) -> Diabo Critico (4) -> Debate (5) -> Sentenca (6) sobre os chamadores, bordas de entrada e simplificacao de `if/else` sem alterar comportamento aprovado, aplicando via Trabalhador 7.
3. **Onda 3 - Validacao Integral de Teste de Mesa, Contratos e Limpeza Final:** execute o ciclo completo (`3 -> 4 -> 5 -> 6 -> 7 -> 2 -> 8 -> 9 -> 10`, dispensando o debate `3 -> 4 -> 5 -> 6` se houver apenas remocao de codigo morto sem novas regras) antes de promover para `snap_final/`.

### Sequencia por Onda, Rollback e Passagem Final

Siga a Sequencia Padrao, Onda Unica (`<= 3` arquivos), Pulo de Onda Vazia, Teto de 2 Rollbacks por onda e Teto de 2 Ondas Corretivas (`snap_final_vK/`) da Secao 3 de `SKILL.md`. Na Onda 3 e em eventual Onda Corretiva, valide 100% da matriz e das invariantes do dominio.

- **Passagem final (Trabalhadores 8, 9 e 10):** apos promover a Onda 3 para `snap_final/` bit-a-bit, o Trabalhador 10 consolida `regras_aprovadas_acumuladas.md` (uniao das regras das ondas promovidas + corretivas, excluindo itens congelados em `Pendencias Humanas`), reaproveita `validacao_onda3.md` da Onda 3 como `validacao_final.md` (reexecutando T8 apenas em eventual Onda Corretiva `snap_final_vK/`) e o Trabalhador 9 audita em revisao imparcial o diff `snap_0` vs snapshot final vigente (`snap_final/` ou `snap_final_vK/`) contra `escopo_logica.md`, `regras_aprovadas_acumuladas.md`, `Pendencias Humanas`, `baseline_onda0.md` e `validacao_final.md`. Se 8 reprovar, 9 vetar ou 10 apontar lacuna sem pendencia humana comprovada, abra onda corretiva derivada do ultimo snapshot final valido (`snap_final/` ou `snap_final_v{K-1}/`) seguindo o ciclo completo (`3 -> 4` sobre a lacuna -> `5 -> 6 -> 7 -> 2 -> 8 -> 9 -> 10`) antes de promover para `snap_final_vK/` (preservando `snap_final/` imutavel e usando o `snap_final_vK/` mais recente na nova Passagem Final), com teto de 2 ondas corretivas (se lacuna tecnica persistir apos 2 tentativas, registre bloqueio factual e encerre como `TETO_ATINGIDO`).

## 6. Criterios de Conclusao do Dominio

Encerre com um dos dois estados de dominio abaixo (interrupcao manual e teto global seguem `SKILL.md`):

- **APROVADO:** 100% das regras aprovadas pelo Juiz implementadas, todas as 5 invariantes e testes de mesa aprovados sem regressoes, zero violacoes da Secao 2 no diff acumulado e 1 passagem final imparcial limpa sobre `<snap_final | snap_final_vK>` sem edicoes pendentes (reaproveitando `validacao_onda.md` + T9/T10 na promocao bit-a-bit de `snap_final/`, conforme `SKILL.md` Secao 3).
- **PRONTO_COM_PENDENCIAS_HUMANAS:** toda a logica e testes possiveis aprovados em passagem final limpa, restando exclusivamente definicao de regra comercial/negocio externa formalizada em `Pendencias Humanas` (atingir o teto de rollbacks/corretivas com falha tecnica aberta encerra como `TETO_ATINGIDO`).

## 7. Formato Obrigatorio de Entrega

```markdown
# Resultado Logica Racional e Debate: <APROVADO | PRONTO_COM_PENDENCIAS_HUMANAS | PARADA_SOLICITADA | TETO_ATINGIDO>

- Modo e escopo: <Modo A (especifico/app inteiro) | Modo B (do zero)>
- Snapshot final: `<snap_final | snap_final_vK>`
- Escala utilizada: <N> trabalhadores
- Ondas executadas: Onda 0, Onda 1, Onda 2, Onda 3, Passagem Final
- Rollbacks registrados: <quantidade>
- Passagem final imparcial (Trabalhadores 8, 9 e 10): <LIMPA>

## Resumo do Debate e Sentenca do Juiz

- Pontos de logica mapeados: <quantidade>
- Criticas aprovadas pelo Juiz: <quantidade> | Descartadas no debate: <quantidade> | Pendencias humanas: <quantidade>
- Principais decisoes citando codigo:
  - `<arquivo:linha ou regra:id>` - <regra/falha provada -> solucao aplicada + teste de mesa>

## Matriz de Validacao Final

| Regra / Modulo | Teste Nominal | Casos de Borda | Contradicoes / Ordem | Nao-Regressao | Status |
|---|---|---|---|---|---|

## Verificacao de Proibicoes

- Secao 2 (sem citacao/teste de mesa, fora das regras aprovadas, remendo de sintoma, falha de borda, quebra de contrato, revisao contaminada): <0 ocorrencias>

## Pendencias Humanas

- <Nenhuma | `arquivo:linha ou regra:id` | ambiguidade de negocio | decisao requerida>
```
