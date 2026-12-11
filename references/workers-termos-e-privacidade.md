# Referencia: Termos de Uso e Politica de Privacidade

Execute este fluxo sempre que a tarefa envolver criar, revisar, adequar ou auditar Termos de Uso, Politica de Privacidade, consentimento ou conformidade de loja/terceiros de um app ou sistema.

## 1. Papeis e Contratos de Saida

Cada subagente opera em escopo isolado e entrega apenas o formato definido abaixo. Nenhum subagente pode aprovar o proprio trabalho.

### Mapeador do Codigo (somente leitura)

Varra `snap_0/` e produza `inventario_factual.md` declarando no topo `objetivo_refinado` (`escopo_in`, `escopo_out`, `invariantes`, `metricas_alvo`, `criterio_binario_pronto`) e `blocos_ativos` (plataformas, SDKs e legislacao aplicavel), contendo exclusivamente fatos provados com `arquivo:linha`:

- Dados pessoais coletados, armazenados ou transmitidos (campo, origem, destino).
- Cookies, `localStorage`, `sessionStorage`, IndexedDB e identificadores de dispositivo.
- SDKs, APIs e servicos de terceiros (IA, pagamento, analytics, OAuth, mapas, push, crash reporting).
- Plataformas de distribuicao identificadas (Web, Google Play, App Store) e configuracoes de manifesto/permissao.
- Fluxos existentes de consentimento, revogacao e exclusao de conta/dados (ou marcacao explicita `AUSENTE`).

### Questionador de Exposicao e Consentimento (somente leitura)

Com base em `inventario_factual.md`, no codigo e nos documentos vigentes, produza `perguntas_diagnosticas.md` formulando perguntas diretas, inclusive obvias e fundamentais de senso comum (ex.: "Ao apagar a conta, o historico e excluido no prazo prometido?"), cuja resposta no codigo ou no texto define objetivamente se existe problema real:

- **Coleta nao declarada:** ha campo pessoal, cookie, storage, permissao ou SDK presente no codigo que nao consta explicitamente na Politica de Privacidade?
- **Tracker antes do aceite e consentimento reversivel:** algum script de analytics, pixel, crash reporting ou SDK nao essencial dispara antes do consentimento explicito, impede o uso do app ao recusar cookies (*cookie wall*), falha em desligar/limpar SDKs ao revogar o aceite ou omite o registro de data/versao do termo aceito no backend?
- **Promessa sem fluxo real:** alguma clausula nos Termos ou na Politica promete prazo, revogacao, exportacao ou exclusao de conta/dados sem endpoint, tela ou fluxo funcional correspondente no codigo?
- Cada pergunta deve ter criterio binario verificavel (`SIM` / `NAO`) e apontar o par `arquivo:linha` (ou `AUSENTE`) e a secao do texto a conferir.

### Pesquisador de Normas (somente leitura)

Com base em `inventario_factual.md` e `perguntas_diagnosticas.md`, produza `matriz_normativa.md` listando apenas exigencias aplicaveis com fonte identificavel:

- Legislacao vigente da jurisdicao do app (ex.: LGPD, CDC, Marco Civil, GDPR) com artigo/inciso aplicavel.
- Clausulas obrigatorias de divulgacao ou restricao de cada servico terceiro encontrado no inventario.
- Requisitos atuais de cada loja/plataforma de destino (ex.: Google Play Data Safety e exclusao de conta; diretrizes da App Store).

### Advogado (redacao factual)

Redija ou atualize os documentos de Termos de Uso e Politica de Privacidade vinculando cada clausula a uma entrada de `inventario_factual.md`, `matriz_normativa.md` e as respostas de `perguntas_diagnosticas.md`.

- Proibido usar clausulas genericas ou presumir comportamentos nao comprovados no codigo.
- Se faltar base legal, finalidade clara, mecanismo de consentimento ou requisito obrigatorio de terceiro/loja, emita item de bloqueio tecnico para o Implementador em vez de disfarcar no texto.
- Dados que nao existem no repositorio e nao podem ser inventados (ex.: CNPJ, razao social, endereco legal, contato do DPO, foro) devem receber marcador explicito `[PREENCHER_HUMANO: <campo>]` e entrar na lista de pendencias humanas.

### Implementador (escrita isolada no codigo/UI)

Aplique no repositorio apenas as mudancas exigidas pelo Advogado (incluindo respostas de `perguntas_diagnosticas.md`) ou pelas criticas abertas do Advogado do Diabo:

- Rotas/paginas `/termos` e `/privacidade` acessiveis e links visiveis nos pontos de entrada/cadastro.
- Mecanismo de consentimento explicito (proibido checkbox pre-marcado ou *cookie wall*), bloqueio de trackers/SDKs nao essenciais antes do aceite, desligamento/limpeza ao revogar e registro de data/versao do termo aceito no backend.
- Fluxos tecnicos obrigatorios (ex.: exclusao de conta/dados, exportacao ou revogacao) quando exigidos pela matriz normativa.

### Advogado do Diabo (auditor somente leitura)

Audite em revisao imparcial exclusivamente o diff fatiado (`<= 300` linhas/arquivo) ou trecho vigente impactado, extrato de falhas (`<= 50` linhas), `baseline_onda0.md`, `inventario_factual.md`, `matriz_normativa.md` e `perguntas_diagnosticas.md` (proibido ler justificativas ou comentarios do Advogado ou do Implementador). Proibido aprovar por cortesia ou emitir opiniao sem prova.

Cada critica exige tripla de evidencia obrigatoria (use `AUSENTE` quando o item faltar no codigo ou no texto):

```markdown
- ID: CRIT-XXX
- Destino: Mapeador | Pesquisador | Advogado | Implementador
- Codigo: caminho/arquivo:linha (ou AUSENTE)
- Texto: documento/secao/trecho exato (ou AUSENTE)
- Norma: lei/artigo ou clausula de terceiro/loja violada
- Falha objetiva: divergencia verificavel em 1 frase
```

Procure ativamente por:

1. SDK, cookie, storage, permissao ou endpoint presente no codigo e ausente na Politica.
2. Promessa no texto sem implementacao correspondente no codigo (ex.: prazo ou mecanismo de exclusao inexistente).
3. Consentimento viciado (pre-marcado, implicito, *cookie wall*, tracker disparando antes do aceite, revogacao que nao desliga SDKs ou ausencia de registro de data/versao aceita).
4. Clausula ambigua, abusiva ou omissao que gere reprovacao na Google Play ou App Store.

## 2. Loop de Ciclos

1. **Ciclo 1 (Baseline e Construcao):** execute `Mapeador` em `snap_0/` (`inventario_factual.md` + `objetivo_refinado` congelado) + `Verificador Deterministico` (herdado de `SKILL.md` Secao 2) gerando `baseline_onda0.md` + `ledger.md` obrigatorio (`SKILL.md` Secao 3); derive `work_legal/` de `snap_0/` em escopos estritamente disjuntos (`Advogado` apenas em arquivos de dados/Markdown legais isolados; `Implementador` apenas em rotas/componentes `.tsx`/`.vue`/UI e backend) e execute `Questionador -> Pesquisador -> Advogado -> Implementador` seguido de validacao tecnica e auditoria imparcial do `Advogado do Diabo`.
2. **Avaliacao:** se o Advogado do Diabo retornar `1` ou mais criticas validas, o ciclo reprova; compacte `ledger.md` entre ciclos movendo itens fechados para `ledger_archive.md`.
3. **Ciclo K (`K >= 2`, Correcao Focada):**
   - Despache apenas os papeis listados no campo `Destino` das criticas abertas.
   - Passe a cada subagente somente: diff fatiado (`<= 300` linhas) + `baseline_onda0.md` + `inventario_factual.md` + `matriz_normativa.md` + `perguntas_diagnosticas.md` + `ledger.md` compactado com criticas abertas (nunca erros resolvidos de ciclos anteriores).
4. **Sincronizacao, Reauditoria e Rollback:** apos as correcoes em `work_legal/` (derivado de `snap_{K-1}/`), se houve alteracao de codigo pelo Implementador, acione o Advogado para sincronizar os arquivos legais isolados antes da validacao; em seguida, rode o `Verificador Deterministico` (build, tipagem, rotas `/termos` e `/privacidade`, links ativos e screenshot Playwright se alterar UI) e a auditoria imparcial do Advogado do Diabo sobre o diff acumulado `snap_0..work_legal`. Em falha tecnica, descarte `work_legal/`, restaure `snap_{K-1}/` e reabra o ciclo; com validacao tecnica verde e criticas abertas, promova `work_legal/` para `snap_K/`; com validacao tecnica verde e `0` criticas, promova para `<snap_final | snap_final_vK>`.

## 3. Regra de Parada (Condicoes Binarias)

Encerre o loop somente quando uma das condicoes abaixo for verdadeira (interrupcao manual `PARADA_SOLICITADA` segue `SKILL.md`):

- **APROVADO:** `criticas_bloqueantes == 0`, 100% do `objetivo_refinado` e validacoes tecnicas verdes, zero pendencias humanas e auditoria imparcial final limpa sobre `<snap_final | snap_final_vK>`.
- **PRONTO_COM_PENDENCIAS_HUMANAS:** mesmas exigencias de `APROVADO` para todos os itens de codigo, texto e conformidade verificaveis por IA, restando exclusivamente marcadores `[PREENCHER_HUMANO: ...]` ou acoes externas (ex.: submissao no console da loja, validacao juridica final por advogado humano).
- **TETO_ATINGIDO (`MAX_CICLOS = 6`):** o loop atingiu 6 ciclos sem zerar criticas bloqueantes. Interrompa imediatamente para evitar loop infinito.

## 4. Formato Obrigatorio de Entrega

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
