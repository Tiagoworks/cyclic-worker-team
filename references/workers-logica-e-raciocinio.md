# Referência: Lógica Racional, Debate Crítico e Decisão Citando o Código

Execute este fluxo sempre que a tarefa envolver criar lógica nova do zero ou auditar, debater e corrigir falhas de raciocinio, regras de negocio, condicionais, calculos e decisões em código existente, exigindo teste de mesa com valores reais e prova explicita em `arquivo:linha` (ou `regra:<id>` antes de o código existir).

**Redirecionamentos criticos:** crashes/bugs de infra -> `workers-debug.md`; estados em cascata -> `workers-fluxos-e-integridade.md`; seguranca/Rules -> `workers-backend.md`.

## 1. Regras Tecnicas de Raciocinio Logico e Prova no Código

Aplique todas as regras abaixo em conjunto:

### 1.1 Vistoria de Modo, Escopo e Rastreamento de Pontos de Lógica

- **Definição de modo e recorte antes da análise:** identifique na Onda 0 se a tarefa opera em **Modo A (App Atual)** - restringindo ao modulo/fluxo escolhido pelo usuário ou varrendo o app inteiro quando pedido - ou **Modo B (Desenvolver do Zero)** - partindo dos requisitos e contratos antes de escrever codigo.
- **Citacao obrigatória de código e intencao humana:** no Modo A, todo ponto de lógica mapeado deve citar `arquivo:linha`, o trecho real da expressao/condicional/formula e a traducao em linguagem humana ("o que o código decide hoje" vs "o que faz sentido pela regra real"). No Modo B, enquanto o código não existir em `snap_{N-1}/`, cada regra nova deve citar `regra:<id>` em `escopo_logica.md`, declarando entradas, precondicoes, decisão esperada, exceções e saidas.

### 1.2 Tribunal dos Trabalhadores: Debate Adversarial (RED e BLUE Isolados) e Sentenca do Juiz Imparcial

- **Ataque com sugestao e prova (Advogado RED - Reviewer / Arquiteto):** os Advogados RED nunca emitem opiniao vaga; toda crítica deve citar `arquivo:linha` (ou `regra:<id>` no Modo B), apresentar um **teste de mesa concreto** (valores reais que quebram ou produzem resultado ilogico) e incluir uma **sugestao objetiva** de mudanca.
- **Defesa técnica e contra-consenso (Advogado BLUE - Programador Senior):** atuando em isolamento estrito do RED, os Advogados BLUE defendem pontos solidos que devem ser preservados, registram ao menos 1 risco de regressao ou contra-hipotese antes de aceitar mudanças e respondem com plano concreto de **como fazer ou corrigir** no código real ou **contestar com prova** (citando contratos, chamadores em `arquivo:linha` ou `regra:<id>`, testes ou invariantes que tornam o ataque improcedente).
- **Arbitragem pelo Juiz Imparcial da Lógica (anonimizada):** o Juiz Imparcial do Tribunal dos Trabalhadores avalia os argumentos anonimizados (`Posicao A` vs `Posicao B`), registra 1 condição que invalidaria sua propria sentenca e classifica cada ponto em tres estados na sentenca da onda (`sentenca_ondaN.md`): `APROVADO` (provado e racional, gerando também a especificacao pura `regras_aprovadas_ondaN.md` sem histórico do debate), `DESCARTADO` (sem prova ou prejudicial a contrato válido) ou `PENDENCIA_HUMANA` (ambiguidade de negocio que exige decisão do usuário).

### 1.3 Clareza de Implementacao, Bordas e Teste de Mesa

- **Lógica limpa e legível:** implemente decisões com *early returns*, nomes autoexplicativos, funções pequenas e separacao entre decisão pura e efeitos colaterais (I/O, rede, banco), evitando `if/else` aninhados opacos ou gambiarras que mascarem dado invalido.
- **Cobertura de bordas e ordem de avaliacao:** valide explicitamente condições booleanas (`&&`/`||`, negacoes, precedencia), limites (`<` vs `<=`, *off-by-one*), ordem de calculos (desconto, imposto, taxa, arredondamento), casos extremos (`0`, negativo, `NaN`, vazio, `null`/`undefined`, empate) e exaustividade de `switch`/estados.

## 2. Proibicoes (Gate de Veto)

Nas Ondas 1 e 2, aplique este gate estritamente ao escopo da onda corrente; na Onda 3 e na Passagem Final, aplique de forma integral para bloquear:

- Crítica, resposta ou sentenca sem citacao de `arquivo:linha` + trecho de código (ou `regra:<id>` no Modo B antes da implementacao) e sem teste de mesa com entrada e saída concretas.
- Edição de código pelo Aplicador fora de `regras_aprovadas_ondaN.md`, ou implementacao de crítica classificada como `DESCARTADO` ou `PENDENCIA_HUMANA`.
- Remendo de sintoma (ex.: `if (!x) return 0;` silencioso, `try/catch` vazio ou clamp arbitrario) que esconda falha de lógica na origem sem validação ou tratamento definido na sentenca.
- Lógica com falha em caso de borda provado (`0`, negativo, vazio, `null`, empate, *off-by-one*, divisao por zero ou ordem errada de calculo/arredondamento).
- Quebra de assinatura ou contrato de chamadores existentes sem ajuste aprovado pelo Juiz no mesmo escopo.
- Auditoria pos-edicao contaminada por `debate_ondaN.md`, itens `DESCARTADO` ou explicacoes do Aplicador (o Tribunal dos Trabalhadores / Juiz Imparcial deve atuar estritamente sem esse contexto).

## 3. Matriz Obrigatória de Validação e Invariantes

Valide toda lógica criada ou corrigida nos cenarios abaixo:

| Cenario | Condição / Perfil | Ferramenta | Alvo de Medicao |
|---|---|---|---|
| Teste de mesa nominal | Entradas tipicas validas de negocio | Suite unitaria / execução deterministica | Saída exata conforme regra humana aprovada pelo Juiz |
| Casos de borda e limites | `0`, negativo, vazio, `null`/`undefined`, `NaN`, limiar exato (`N-1`, `N`, `N+1`) e empate | Testes unitarios + Property-Based Testing (quando aplicavel) | Zero resultados absurdos, zero divisao por zero e limites corretos |
| Contradicao e ordem de calculo | Combinacoes de flags (ex.: cancelado + cupom + VIP), impostos/descontos e arredondamento | Testes de combinacao / tabela verdade | Precedencia correta e zero estado impossível |
| Nao-regressao de chamadores | Chamadores reais da funcao/modulo alterado | Typecheck + suite existente + testes do diff | Zero quebra de contrato em consumidores ativos |

Execute as 5 invariantes deterministicas na lógica:

1. **Rastreabilidade codigo-regra:** toda decisão no código corresponde a uma regra racional explicitada, sem condição acidental nem ramo morto.
2. **Prova antes da edição:** nenhuma alteração entra em código sem crítica provada, debate registrado e sentenca favoravel do Juiz.
3. **Execução fiel a sentenca:** o Aplicador implementa exatamente `regras_aprovadas_ondaN.md`, mantendo decisão pura separada de I/O sempre que aplicavel.
4. **Resistencia a bordas:** entradas limite, nulas, negativas ou conflitantes produzem saída ou erro deterministico definido na regra.
5. **Revisão imparcial limpa:** o Tribunal dos Trabalhadores Pos-Edicao (RED e BLUE isolados -> Juiz Imparcial) aprova o diff bruto apenas com base no código, nos requisitos/regras aprovadas e nos testes, sem contexto do debate nem justificativas de quem editou.

## 4. Trabalhadores (Escala Base de 10 Subagentes)

Herdam integralmente o Envelope Autocontido, os Contratos de Saída e a Escala Adaptativa da Seção 3 de `SKILL.md` (definindo `objetivo_refinado` e `blocos_ativos` no Trabalhador 1).

1. **Trabalhador 1 - Vistoriador de Escopo e Modo (somente leitura):**
   - Entrada: pedido do usuário e `snap_0/`.
   - Saída: `escopo_logica.md` definindo Modo A (módulo específico vs app inteiro) ou Modo B (desenvolvimento do zero com `regra:<id>`), lista de arquivos-alvo e contratos/chamadores impactados.
2. **Trabalhador 2 - Rastreador de Pontos de Lógica (somente leitura):**
   - Entrada: `escopo_logica.md` e `snap_0/` (ou `work_logica/` na atualização entre ondas; `snap_{N-1}/` em rollback).
   - Saída: `pontos_logica.md` listando cada ponto de decisão, formula, condicional e fluxo de regra com `arquivo:linha` + trecho literal (ou `regra:<id>` no Modo B antes da primeira implementacao) e intencao humana esperada.
3. **Trabalhador 3 - Questionador Logico (somente leitura):**
   - Entrada: `pontos_logica.md`, `escopo_logica.md`, `baseline_onda0.md` e `snap_{N-1}/` (ou `snap_final/` / `snap_final_v{K-1}/` + lacuna/veredito de 9/10 em onda corretiva).
   - Saída: `perguntas_logica.md` formulando, para cada ponto de decisão ou regra, perguntas diagnosticas diretas e fechadas, inclusive obvias e fundamentais de senso comum e regra real (ex.: "Ao apagar a conta, o histórico e excluido?", "Se o desconto for maior que o total, cobra negativo?"), cuja resposta no codigo/regra define objetivamente se existe problema ou não (citando `arquivo:linha` ou `regra:<id>`).
4. **Trabalhador 4 - Advogado RED Pre-Edicao: Coerencia, Bordas e Calculos (Reviewer / Arquiteto, somente leitura isolada):**
   - Entrada: `pontos_logica.md`, `perguntas_logica.md`, `escopo_logica.md`, `snap_{N-1}/` (ou `snap_final/` / `snap_final_v{K-1}/` + lacuna/veredito de 9/10 em onda corretiva) e `baseline_onda0.md`.
   - Saída: ataques citando `arquivo:linha` (ou `regra:<id>` no Modo B) + teste de mesa concreto respondendo as perguntas de `perguntas_logica.md` para expor contradicoes humanas, condições invertidas (`&&`/`||`, `<`/`<=`), *off-by-one*, ordem de calculo, arredondamento, `0`/vazio/`null`/empate e sugestao objetiva.
5. **Trabalhador 5 - Advogado BLUE Pre-Edicao: Defesa Técnica e Soluções (Programador Senior, somente leitura isolada):**
   - Entrada: `perguntas_logica.md`, criticas e sugestoes do Trabalhador 4, `pontos_logica.md`, `snap_{N-1}/` (ou `snap_final/` / `snap_final_v{K-1}/` em onda corretiva) e `causa_rollback.md` (quando houver reabertura após rollback).
   - Saída: `debate_ondaN.md` defendendo o que deve ser preservado e respondendo a cada crítica com proposta exata de como fazer/corrigir no código ou refutacao técnica com prova em `arquivo:linha` (ou contrato `regra:<id>` no Modo B) e chamadores.
6. **Trabalhador 6 - Juiz Imparcial da Lógica e Sentenca (Tribunal dos Trabalhadores Pre-Edicao, somente leitura):**
   - Entrada: `pontos_logica.md`, `perguntas_logica.md`, argumentos de 4 (RED) e 5 (BLUE) anonimizados pelo orquestrador ou Trabalhador 10 como `Posicao A` vs `Posicao B` (sem identificacao de papel) e `causa_rollback.md` (quando houver reabertura).
   - Saída: `sentenca_ondaN.md` (com `APROVADO`, `DESCARTADO` e `PENDENCIA_HUMANA`) e o extrato puro `regras_aprovadas_ondaN.md` (contendo apenas a especificacao das regras aprovadas, sem `DESCARTADO` nem texto do debate).
7. **Trabalhador 7 - Construtor e Corretor de Lógica (Programador Senior, escrita isolada em `work_logica/`):**
   - Entrada: exclusivamente `regras_aprovadas_ondaN.md` + `snap_{N-1}/` (ou `snap_final/` / `snap_final_v{K-1}/` em onda corretiva).
   - Saída: código implementado/corrigido em `work_logica/` com funções puras legiveis, *early returns* e zero desvios fora da sentenca aprovada.
8. **Trabalhador 8 - Verificador de Teste de Mesa e Regressao (SDET / QA, execução deterministica):**
   - Entrada: `snap_0/` (na Onda 0, onde `regras_aprovadas_ondaN.md` ainda não existe; no Modo B registra apenas o estado atual dos chamadores/suite existente em `baseline_onda0.md`), ou `work_logica/` / `snap_final/` + `regras_aprovadas_ondaN.md` (ou `regras_aprovadas_acumuladas.md` na Passagem Final) + `baseline_onda0.md`.
   - Saída: `baseline_onda0.md` (Onda 0), `validacao_ondaN.md` (Ondas 1 a 3 e corretivas) ou `validacao_final.md` (Passagem Final), convertendo cada regra aprovada em teste automatizado (nominal, bordas, combinacoes e nao-regressao).
9. **Trabalhador 9 - Tribunal dos Trabalhadores Pos-Edicao: Advogados RED e BLUE Isolados -> Juiz Imparcial (Reviewer / QA, somente leitura, zero contexto do debate):**
   - Entrada exclusiva: diff bruto (`snap_{N-1}` vs `work_logica` por onda, ultimo snapshot final válido (`snap_final` ou `snap_final_v{K-1}`) vs `work_logica` em onda corretiva, ou `snap_0` vs `snap_final` (ou `snap_final_vK` mais recente) na Passagem Final), `escopo_logica.md`, `regras_aprovadas_ondaN.md` (ou `regras_aprovadas_acumuladas.md` na Passagem Final), `Pendencias Humanas` abertas, `validacao_ondaN.md` (ou `validacao_final.md` na Passagem Final) e `baseline_onda0.md`. Proibido ler `debate_ondaN.md`, `sentenca_ondaN.md` com `DESCARTADOS` ou qualquer justificativa do Trabalhador 7.
   - Saída: `APROVADO` ou `VETADO` com prova em `arquivo:linha` para qualquer brecha lógica, violacao da Seção 2 ou desvio das regras aprovadas.
10. **Trabalhador 10 - Consolidador de Evidências e Ciclo (somente leitura):**
    - Entrada: `baseline_onda0.md`, `sentenca_ondaN.md`, `validacao_ondaN.md` (ou `validacao_final.md`), veredito do Trabalhador 9 e `Pendencias Humanas`.
    - Saída: decisão formal (promover `work_logica/` para `snap_N/` ou `snap_final/`, copiar `snap_{N-1}/` quando a onda não tiver edicoes ou atingir teto de rollback, gravar `causa_rollback.md` respeitando o teto de 2 rollbacks por onda, consolidar `regras_aprovadas_acumuladas.md` para a Passagem Final) e relatorio final no formato obrigatorio.

## 5. Fluxo em Ondas, Rollback e Passagem Final

Execute a Onda 0 em `snap_0/` e depois as Ondas 1 a 3 nesta ordem (`N = 1` de `snap_0/` para `snap_1/`, `N = 2` de `snap_1/` para `snap_2/`, `N = 3` de `snap_2/` para `snap_final/`), promovendo `work_logica/` apenas após aprovacao simultanea dos Trabalhadores 8 e 9 consolidada pelo Trabalhador 10:

0. **Onda 0 - Vistoria, Baseline e Mapeamento:** execute Trabalhador 1 (`escopo_logica.md`), Trabalhador 8 diretamente em `snap_0/` (`baseline_onda0.md`, sem exigir `regras_aprovadas_ondaN.md`), Trabalhador 2 (`pontos_logica.md`) e Trabalhador 3 (`perguntas_logica.md` + auditoria anti-bajulacao de premissas do pedido em `SKILL.md` Seção 5), sem criar `work_logica/` nem promover snapshot.
1. **Onda 1 - Lógica Central, Regras de Dominio e Correcoes Criticas:** execute Questionador (3) -> Advogado RED (4) -> Advogado BLUE (5) -> Juiz Imparcial (6) -> Implementacao/Correcao principal (7) sobre regras de negocio, calculos e maquinas de decisao.
2. **Onda 2 - Casos de Borda, Integração entre Módulos e Limpeza Condicional:** execute nova rodada de Questionador (3) -> Advogado RED (4) -> Advogado BLUE (5) -> Juiz Imparcial (6) sobre os chamadores, bordas de entrada e simplificacao de `if/else` sem alterar comportamento aprovado, aplicando via Trabalhador 7.
3. **Onda 3 - Validação Integral de Teste de Mesa, Contratos e Limpeza Final:** execute o ciclo completo (`3 -> 4 -> 5 -> 6 -> 7 -> 2 -> 8 -> 9 -> 10`, dispensando o debate `3 -> 4 -> 5 -> 6` se houver apenas remoção de código morto sem novas regras) antes de promover para `snap_final/`.

### Sequência por Onda, Rollback e Passagem Final

Siga a Sequência Padrão, Onda Única (`<= 3` arquivos), Pulo de Onda Vazia, Teto de 2 Rollbacks por onda e Teto de 2 Ondas Corretivas (`snap_final_vK/`) da Seção 4 de `SKILL.md`. Na Onda 3 e em eventual Onda Corretiva, valide 100% da matriz e das invariantes do dominio.

- **Passagem final (Trabalhadores 8, 9 e 10):** após promover a Onda 3 para `snap_final/` bit-a-bit, o Trabalhador 10 consolida `regras_aprovadas_acumuladas.md` (uniao das regras das ondas promovidas + corretivas, excluindo itens congelados em `Pendencias Humanas`), reaproveita `validacao_onda3.md` da Onda 3 como `validacao_final.md` (reexecutando T8 apenas em eventual Onda Corretiva `snap_final_vK/`) e o Trabalhador 9 audita em revisão imparcial o diff `snap_0` vs snapshot final vigente (`snap_final/` ou `snap_final_vK/`) contra `escopo_logica.md`, `regras_aprovadas_acumuladas.md`, `Pendencias Humanas`, `baseline_onda0.md` e `validacao_final.md`. Se 8 reprovar, 9 vetar ou 10 apontar lacuna sem pendencia humana comprovada, abra onda corretiva derivada do ultimo snapshot final válido (`snap_final/` ou `snap_final_v{K-1}/`) seguindo o ciclo completo (`3 -> 4` sobre a lacuna -> `5 -> 6 -> 7 -> 2 -> 8 -> 9 -> 10`) antes de promover para `snap_final_vK/` (preservando `snap_final/` imutavel e usando o `snap_final_vK/` mais recente na nova Passagem Final), com teto de 2 ondas corretivas (se lacuna técnica persistir após 2 tentativas, registre bloqueio factual e encerre como `TETO_ATINGIDO`).

## 6. Critérios de Conclusao do Dominio

Encerre com um dos dois estados de dominio abaixo (interrupcao manual e teto global seguem `SKILL.md`):

- **APROVADO:** 100% das regras aprovadas pelo Juiz implementadas, todas as 5 invariantes e testes de mesa aprovados sem regressoes, zero violacoes da Seção 2 no diff acumulado e 1 passagem final imparcial limpa sobre `<snap_final | snap_final_vK>` sem edicoes pendentes (reaproveitando `validacao_onda.md` + T9/T10 na promocao bit-a-bit de `snap_final/`, conforme `SKILL.md` Seção 4).
- **PRONTO_COM_PENDENCIAS_HUMANAS:** toda a lógica e testes possiveis aprovados em passagem final limpa, restando exclusivamente definição de regra comercial/negocio externa formalizada em `Pendencias Humanas` (atingir o teto de rollbacks/corretivas com falha técnica aberta encerra como `TETO_ATINGIDO`).

## 7. Formato Obrigatório de Entrega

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
