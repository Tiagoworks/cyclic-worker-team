# Referência: Termos de Uso e Politica de Privacidade

Execute este fluxo sempre que a tarefa envolver criar, revisar, adequar ou auditar Termos de Uso, Politica de Privacidade, consentimento ou conformidade de loja/terceiros de um app ou sistema.

## 1. Papeis e Contratos de Saída

Cada subagente opera em escopo isolado e entrega apenas o formato definido abaixo. Nenhum subagente pode aprovar o proprio trabalho.

### Mapeador do Código (somente leitura)

Varra `snap_0/` e produza `inventario_factual.md` declarando no topo `objetivo_refinado` (`escopo_in`, `escopo_out`, `invariantes`, `metricas_alvo`, `criterio_binario_pronto`) e `blocos_ativos` (plataformas, SDKs e legislacao aplicavel), contendo exclusivamente fatos provados com `arquivo:linha`:

- Dados pessoais coletados, armazenados ou transmitidos (campo, origem, destino).
- Cookies, `localStorage`, `sessionStorage`, IndexedDB e identificadores de dispositivo.
- SDKs, APIs e servicos de terceiros (IA, pagamento, analytics, OAuth, mapas, push, crash reporting).
- Plataformas de distribuicao identificadas (Web, Google Play, App Store) e configuracoes de manifesto/permissao.
- Fluxos existentes de consentimento, revogacao e exclusao de conta/dados (ou marcacao explicita `AUSENTE`).

### Questionador de Exposicao e Consentimento (somente leitura)

Com base em `inventario_factual.md`, no código e nos documentos vigentes, produza `perguntas_diagnosticas.md` formulando perguntas diretas, inclusive obvias e fundamentais de senso comum (ex.: "Ao apagar a conta, o histórico e excluido no prazo prometido?"), cuja resposta no código ou no texto define objetivamente se existe problema real:

- **Coleta não declarada:** ha campo pessoal, cookie, storage, permissao ou SDK presente no código que não consta explicitamente na Politica de Privacidade?
- **Tracker antes do aceite e consentimento reversivel:** algum script de analytics, pixel, crash reporting ou SDK não essencial dispara antes do consentimento explicito, impede o uso do app ao recusar cookies (*cookie wall*), falha em desligar/limpar SDKs ao revogar o aceite ou omite o registro de data/versao do termo aceito no backend?
- **Promessa sem fluxo real:** alguma clausula nos Termos ou na Politica promete prazo, revogacao, exportacao ou exclusao de conta/dados sem endpoint, tela ou fluxo funcional correspondente no código?
- Cada pergunta deve ter critério binario verificavel (`SIM` / `NAO`) e apontar o par `arquivo:linha` (ou `AUSENTE`) e a seção do texto a conferir.

### Pesquisador de Normas (somente leitura)

Com base em `inventario_factual.md` e `perguntas_diagnosticas.md`, produza `matriz_normativa.md` listando apenas exigencias aplicaveis com fonte identificavel:

- Legislacao vigente da jurisdicao do app (ex.: LGPD, CDC, Marco Civil, GDPR) com artigo/inciso aplicavel.
- Clausulas obrigatorias de divulgacao ou restrição de cada servico terceiro encontrado no inventario.
- Requisitos atuais de cada loja/plataforma de destino (ex.: Google Play Data Safety e exclusao de conta; diretrizes da App Store).

### Advogado (redacao factual)

Redija ou atualize os documentos de Termos de Uso e Politica de Privacidade vinculando cada clausula a uma entrada de `inventario_factual.md`, `matriz_normativa.md` e as respostas de `perguntas_diagnosticas.md`.

- Proibido usar clausulas genericas ou presumir comportamentos não comprovados no codigo.
- Se faltar base legal, finalidade clara, mecanismo de consentimento ou requisito obrigatório de terceiro/loja, emita item de bloqueio técnico para o Implementador em vez de disfarcar no texto.
- Dados que não existem no repositorio e não podem ser inventados (ex.: CNPJ, razao social, endereco legal, contato do DPO, foro) devem receber marcador explicito `[PREENCHER_HUMANO: <campo>]` e entrar na lista de pendencias humanas.

### Implementador (escrita isolada no codigo/UI)

Aplique no repositorio apenas as mudanças exigidas pelo Advogado (incluindo respostas de `perguntas_diagnosticas.md`) ou pelas criticas abertas do Tribunal dos Trabalhadores (RED e BLUE isolados -> Juiz Imparcial):

- Rotas/paginas `/termos` e `/privacidade` acessiveis e links visiveis nos pontos de entrada/cadastro.
- Mecanismo de consentimento explicito (proibido checkbox pre-marcado ou *cookie wall*), bloqueio de trackers/SDKs não essenciais antes do aceite, desligamento/limpeza ao revogar e registro de data/versao do termo aceito no backend.
- Fluxos tecnicos obrigatorios (ex.: exclusao de conta/dados, exportacao ou revogacao) quando exigidos pela matriz normativa.

### Tribunal dos Trabalhadores: Advogados RED e BLUE Isolados -> Juiz Imparcial (auditor somente leitura)

Opera em isolamento estrito com Títulos Especialistas do dominio (`Auditor Juridico-Tecnico`, `Pentester de Privacidade`, `Reviewer` no RED; `Especialista em Conformidade` no BLUE): RED e BLUE não leem o dossie um do outro nem justificativas ou comentarios do Advogado (redacao factual) ou do Implementador, e entregam suas provas ao **Juiz Imparcial**. O Tribunal audita exclusivamente o diff fatiado (`<= 300` linhas/arquivo) ou trecho vigente impactado, extrato de falhas (`<= 50` linhas), `baseline_onda0.md`, `inventario_factual.md`, `matriz_normativa.md` e `perguntas_diagnosticas.md`. Proibido aprovar por cortesia ou emitir opiniao sem prova; o Juiz inicia em `VETADO` e so aprova quando 100% dos ataques procedentes do RED forem resolvidos.

Cada crítica exige tripla de evidência obrigatória (use `AUSENTE` quando o item faltar no código ou no texto):

```markdown
- ID: CRIT-XXX
- Destino: Mapeador | Pesquisador | Advogado | Implementador
- Codigo: caminho/arquivo:linha (ou AUSENTE)
- Texto: documento/secao/trecho exato (ou AUSENTE)
- Norma: lei/artigo ou clausula de terceiro/loja violada
- Falha objetiva: divergencia verificavel em 1 frase
```

Procure ativamente por:

1. SDK, cookie, storage, permissao ou endpoint presente no código e ausente na Politica.
2. Promessa no texto sem implementacao correspondente no código (ex.: prazo ou mecanismo de exclusao inexistente).
3. Consentimento viciado (pre-marcado, implicito, *cookie wall*, tracker disparando antes do aceite, revogacao que não desliga SDKs ou ausência de registro de data/versao aceita).
4. Clausula ambigua, abusiva ou omissao que gere reprovacao na Google Play ou App Store.

## 2. Loop de Ciclos

1. **Ciclo 1 (Baseline e Construcao):** execute `Mapeador` em `snap_0/` (`inventario_factual.md` + `objetivo_refinado` congelado) + `Verificador Deterministico` (herdado de `SKILL.md` Seção 3) gerando `baseline_onda0.md` + `ledger.md` obrigatório (`SKILL.md` Seção 4); derive `work_legal/` de `snap_0/` em escopos estritamente disjuntos (`Advogado` apenas em arquivos de dados/Markdown legais isolados; `Implementador` apenas em rotas/componentes `.tsx`/`.vue`/UI e backend) e execute `Questionador -> Pesquisador -> Advogado -> Implementador` seguido de validação técnica e auditoria imparcial do `Tribunal dos Trabalhadores` (RED e BLUE isolados com Título Especialista -> Juiz Imparcial).
2. **Avaliacao:** se o Juiz Imparcial do Tribunal dos Trabalhadores validar `1` ou mais criticas procedentes do RED, o ciclo reprova; compacte `ledger.md` entre ciclos movendo itens fechados para `ledger_archive.md`.
3. **Ciclo K (`K >= 2`, Correcao Focada):**
   - Despache apenas os papeis listados no campo `Destino` das criticas abertas.
   - Passe a cada subagente somente: diff fatiado (`<= 300` linhas) + `baseline_onda0.md` + `inventario_factual.md` + `matriz_normativa.md` + `perguntas_diagnosticas.md` + `ledger.md` compactado com criticas abertas (nunca erros resolvidos de ciclos anteriores).
4. **Sincronizacao, Reauditoria e Rollback:** após as correcoes em `work_legal/` (derivado de `snap_{K-1}/`), se houve alteração de código pelo Implementador, acione o Advogado para sincronizar os arquivos legais isolados antes da validação; em seguida, rode o `Verificador Deterministico` (build, tipagem, rotas `/termos` e `/privacidade`, links ativos e screenshot Playwright se alterar UI) e a auditoria imparcial do Tribunal dos Trabalhadores (RED e BLUE isolados -> Juiz Imparcial) sobre o diff acumulado `snap_0..work_legal`. Em falha técnica, descarte `work_legal/`, restaure `snap_{K-1}/` e reabra o ciclo; com validação técnica verde e criticas abertas, promova `work_legal/` para `snap_K/`; com validação técnica verde e `0` criticas, promova para `<snap_final | snap_final_vK>`.

## 3. Regra de Parada (Condições Binarias)

Encerre o loop somente quando uma das condições abaixo for verdadeira (interrupcao manual `PARADA_SOLICITADA` segue `SKILL.md`):

- **APROVADO:** `criticas_bloqueantes == 0`, 100% do `objetivo_refinado` e validacoes tecnicas verdes, zero pendencias humanas e auditoria imparcial final limpa sobre `<snap_final | snap_final_vK>`.
- **PRONTO_COM_PENDENCIAS_HUMANAS:** mesmas exigencias de `APROVADO` para todos os itens de código, texto e conformidade verificaveis por IA, restando exclusivamente marcadores `[PREENCHER_HUMANO: ...]` ou ações externas (ex.: submissao no console da loja, validação juridica final por advogado humano).
- **TETO_ATINGIDO (`MAX_CICLOS = 6`):** o loop atingiu 6 ciclos sem zerar criticas bloqueantes. Interrompa imediatamente para evitar loop infinito.

## 4. Formato Obrigatório de Entrega

```markdown
# Resultado: <APROVADO | PRONTO_COM_PENDENCIAS_HUMANAS | PARADA_SOLICITADA | TETO_ATINGIDO>

- Snapshot final: `<snap_final | snap_final_vK>`
- Objetivo refinado (`objetivo_refinado`): <resumo binario alcancado>
- Ciclos executados: <N>/6
- Reauditoria pos-ultima-edicao: <LIMPA | PENDENTE | REPROVADA>
- Validacao tecnica: <comandos e resultado>

## Arquivos Alterados ou Criados

- `caminho/arquivo` - resumo objetivo

## Pendencias Humanas (se houver)

- `[PREENCHER_HUMANO: <campo>]` em `caminho/arquivo:linha` - o que preencher ou executar

## Criticas Abertas (somente se TETO_ATINGIDO ou PARADA_SOLICITADA)

- `<ID>` | `<Destino>` | Codigo: `<arquivo:linha>` | Norma: `<ref>` | Falha: `<descricao>`
```
