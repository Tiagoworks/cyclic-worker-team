# Referencia: Fluxos Ponta a Ponta, Estados e Integridade em Cascata

Execute este fluxo sempre que a tarefa envolver mapear, construir, corrigir ou auditar jornadas completas de ponta a ponta em apps web, mobile, APIs, sites ou programas desktop/CLI, garantindo transicoes fechadas da origem ao destino, tolerancia a falhas/concorrencia, zero becos sem saida e zero registros orfaos ou fantasmas.

Escopo exclusivo: grafo de dependencias entre entidades, contratos ponta a ponta (UI/CLI -> API/IPC -> DB/Storage -> Terceiros -> UI/SO), maquinas de estado, idempotencia, reservas e compensacoes (Saga/Outbox), sync offline/tempo real, ciclo de vida local (instalacao/update/desinstalacao) e exclusao/revogacao em cascata sem fantasmas. Seguranca de APIs/Rules fica em `references/workers-backend.md`; privacidade/retencao legal LGPD fica em `references/workers-termos-e-privacidade.md`; bugs isolados ficam em `references/workers-debug.md`; UX copy fica em `references/workers-ux-writing-e-i18n.md`.

## 1. Regras Tecnicas de Fluxos Ponta a Ponta e Integridade

Aplique todas as regras abaixo de forma transversal a qualquer familia de fluxo presente no sistema:

### 1.1 Contrato Universal de Fluxo, Maquina de Estados e Recuperacao

- **Caminho ponta a ponta fechado:** para todo fluxo critico, valide a cadeia completa `gatilho (UI/CLI/evento/webhook) -> precondicao/reautenticacao -> teardown ou lock previo -> processamento autoritativo -> persistencia/integracao -> limpeza local -> destino final valido`. Proiba loading infinito, erro silencioso, perda de contexto pos-login (`redirectTo` validado) ou redirecionamento para recurso recem-apagado/revogado (`404`/`403` pos-acao).
- **Maquina de estados autoritativa e controle de concorrencia:** defina estados e transicoes validas no servidor (ou kernel/daemon local), rejeitando transicoes invalidas com `409 Conflict` e edicoes concorrentes obsoletas via `ETag`/`If-Match` (`412 Precondition Failed`) ou `compare-and-swap` (CAS).
- **Resiliencia de interacao e cancelamento:** em formularios, wizards e chamadas remotas, trate timeout, queda de rede e expiracao de sessao preservando rascunho recuperavel, confirmando saida com alteracoes nao salvas, cancelando requisicoes em voo (`AbortController`) e bloqueando duplo envio (`disabled` + chave de idempotencia reutilizada nos retries).

### 1.2 Integridade Transversal por Classe de Fluxo

- **Identidade, sessao, onboarding e vinculos:** garanta provisionamento atomico entre Auth e perfil/tenant/assinatura inicial (zero "meia-conta", inclusive em lazy registration que migra estado visitante). Transicoes de convites ou vinculos (`INVITED -> ACCEPTED | REVOKED | EXPIRED`) exigem transacao atomica/CAS com precondicao especifica (`status == INVITED && expiresAt > now` + destinatario autorizado no aceite; `status == INVITED` + emissor/admin na revogacao; `status == INVITED && expiresAt <= now` na expiracao), retornando `409`/`410` ao perdedor. Alteracoes de credencial ou papel exigem reautenticacao (`sudo mode`) e invalidacao das sessoes afetadas.
- **Transacoes, reservas, cobranca e integracoes externas:** exija `idempotencyKey` por operacao logica (reutilizada nos retries da mesma acao), armazenada com chave composta escopada `(tenantId/userId, operacao, idempotencyKey)`, TTL compativel com a janela de retries/webhooks e checagem de hash de payload (`409`/`422` em divergencia). Fluxos com disputa de recurso (estoque, horario/slot, assento, lance, limite de cota) devem usar reserva temporaria com expiracao automatica e liberacao em falha/timeout; fluxos financeiros com captura posterior, split/escrow ou inadimplencia (dunning/soft-hard cap) devem confirmar efeito apenas apos webhook assinado e executar compensacao/Saga em falha parcial.
- **Arquivos, midia, lixeira e jobs assincronos:** uploads grandes ou diretos (chunked/resumivel/URL pre-assinada) devem validar tamanho/MIME/hash (deduplicacao e quarentena/limpeza EXIF quando aplicavel) e vincular o ponteiro ao registro apenas apos confirmacao, limpando blobs orfaos em cancelamento. Lixeira logica deve suportar restauracao integra (recriando hierarquia/permissoes) e expurgo definitivo agendado; exportacoes e processamentos pesados devem rodar em job assincrono com notificacao e link temporario expiravel.
- **Tempo real, sync offline e multi-cliente:** operacoes offline devem enfileirar mutacoes localmente, resolver dependencias de IDs temporarios no reenvio, aplicar estrategia deterministica de conflito (`CRDT`, `OT`, `LWW` com relogio corrigido ou merge UI) e degradar transporte de forma transparente (`WebSocket -> SSE -> polling`), mantendo coerencia entre abas (`BroadcastChannel`) e revertendo atualizacoes otimistas em erro.
- **Ciclo de vida desktop, CLI e instalacao:** programas locais devem garantir single-instance/IPC ou lock de arquivo, escrita segura (`temp + fsync + rename` atomico), migracao de schema local com backup preventivo e rollback automatico por watchdog em falha de boot pos-update, controle de licenca/assentos (ativacao/liberacao na troca de maquina), flush limpo em `SIGINT`/`SIGTERM`/shutdown e desinstalacao completa (encerrar processos/servicos, remover binarios, caches, tarefas agendadas e chaves de keyring, respeitando modo de preservacao de dados quando selecionado).
- **Revogacao, moderacao, multi-tenant e exclusao em cascata:** bloqueio/mute/remocao de membro deve cortar visibilidade, permissoes e listeners em tempo real imediatamente. Em qualquer exclusao definitiva (conta, workspace ou recurso), classifique dependencias em: (a) **recursos exclusivos** -> hard delete em 100% dos filhos, subcolecoes, `collectionGroup` (com indices compostos), Storage (mantendo ponteiro no outbox ate confirmar remocao fisica), jobs, push tokens e assinaturas externas; (b) **recursos multi-tenant** -> nunca apagar dados de outros membros ativos, exigindo transferencia de posse ou remocao apenas do vinculo/ACL; (c) **retencao fiscal/legal** -> anonimizacao irreversivel de PII preservando integridade contabil.

### 1.3 Ordem de Teardown, Limites de Execucao e Concorrencia

- **Teardown deterministico no cliente (logout, revogacao, bloqueio ou exclusao):** execute na ordem `desinscrever listeners em tempo real (onSnapshot, WebSocket, SSE, Realtime) -> encerrar clientes de sync local (terminate/clearIndexedDbPersistence) -> acionar API de logout/revogacao/exclusao -> limpar localStorage, sessionStorage, IndexedDB, caches de queries e Service Worker -> redirecionar para rota publica segura`. Evita crashes `PERMISSION_DENIED`/`401` em voo e bloqueio de `IndexedDB`.
- **Particionamento e Saga/Outbox retomavel:** divida cascatas e lotes longos em blocos de no maximo `500` operacoes com cursor/checkpoint persistido e re-enfileiramento automatico (Cloud Tasks, Pub/Sub ou fila paginada) antes do timeout de serverless/Cloud Functions (`60s` a `540s`), garantindo retomada idempotente sem estado "zumbi".
- **Tombstone com escopo e protecao contra corrida:** indexe tombstones de entidades apagadas por `(entidadeId, deletionId, deletedAt)` com TTL pos-cascata (nunca por e-mail, OAuth ou ID reutilizavel nu). Triggers e webhooks atrasados devem comparar `eventTimestamp <= tombstone.deletedAt` para ignorar eventos tardios do ciclo antigo sem bloquear novo cadastro legitimo apos `DELETED`; enquanto `PENDING_DELETION` estiver ativo, novo cadastro com a mesma identidade deve retornar `409 Conflict` deterministico.

## 2. Proibicoes (Gate de Veto)

Nas Ondas 1 e 2, aplique este gate estritamente ao escopo da onda corrente; na Onda 3 e na Passagem Final, aplique de forma integral para bloquear:

- Fluxo ponta a ponta com dead-end (`404`/`403` pos-mutacao, loading infinito, redirecionamento perdido, erro sem recuperacao) ou transicao invalida/concorrente aceita sem `409`/`412`.
- Cadastro/onboarding gerando meia-conta, ou transicao de convite sem transacao atomica/CAS especifica (`ACCEPTED` com destinatario + `expiresAt > now`, `REVOKED` com emissor, `EXPIRED` com `expiresAt <= now`).
- Transacao, reserva ou webhook sem `idempotencyKey` por operacao logica escopada `(tenantId/userId, operacao, idempotencyKey)`, sem TTL ou sem checagem de hash (`409`/`422`), ou reserva/upload cancelado deixando estoque travado ou blob orfao.
- Sync offline/tempo real perdendo mutacoes dependentes, sem resolucao deterministica de conflito, ou app/CLI local gravando sem atomicidade, sem backup de migracao ou deixando processos/servicos/caches orfaos na desinstalacao.
- Revogacao ou exclusao executada antes de desinscrever listeners em tempo real e encerrar sync local, ou deixando sessao/token/cache residual no cliente.
- Exclusao de conta/recurso deixando subcolecoes, `collectionGroup`, Storage, Auth, assinaturas ou push tokens fantasmas; apagando dados de terceiros em multi-tenant; ou fazendo hard delete de registros fiscais/legais em vez de anonimizacao irreversivel de PII.
- Worker de cascata/Saga sem lotes (`<= 500` ops) e checkpoint contra timeout, tombstone sem escopo `(entidadeId, deletionId, deletedAt)` + TTL bloqueando re-cadastro legitimo, ausencia de `409` durante `PENDING_DELETION`, ou acao destrutiva sem confirmacao/reautenticacao.

## 3. Matriz Obrigatoria de Validacao e Invariantes

Valide todos os fluxos aplicaveis ao projeto nos cenarios abaixo:

| Cenario | Condicao / Perfil | Ferramenta | Alvo de Medicao |
|---|---|---|---|
| Entrada, transacao e reservas | Onboarding, convite concorrente, wizard/double-submit, reserva expirada e payload divergente | E2E / Integracao + Emulador/DB local | Zero meia-conta; CAS em convite (`409`/`410`); `idempotencyKey` escopada com TTL (`409`/`422`); liberacao de reserva |
| Arquivos, offline/RT e ciclo local | Upload interrompido/lixeira, edicao offline com conflito, fallback WS->SSE, update/desinstalacao (quando aplicavel) | E2E / CLI / Integracao | Zero blob orfao, convergencia sem perda de dados, `ETag` `412`, rollback de update/schema e limpeza pos-remocao |
| Revogacao, navegacao e anti-fantasma | Troca de papel/bloqueio, deep link quebrado, exclusao com dados proprios, multi-tenant e fiscais | Assertions em DB/`collectionGroup`/Auth/Storage/Browser | Teardown previo de listeners, `0` orfaos proprios, `0` tokens/caches residuais, multi-tenant intacto e PII anonimizado |
| Falha parcial, corrida e re-cadastro | Lotes `>500` ops com erro injetado, webhook atrasado e re-cadastro durante/apos exclusao | Teste concorrente + retry | Checkpoint retoma 100% sem zumbi; `eventTimestamp <= tombstone.deletedAt` bloqueia ressurreicao; `409` em `PENDING_DELETION` e re-cadastro apos `DELETED` |

Execute as 5 invariantes deterministicas nos fluxos:

1. **Fluxos fechados e atomicos:** toda jornada (entrada, onboarding, convite com CAS, transacao/reserva, arquivo/lixeira, ciclo local, revogacao e saida) possui precondicao, recuperacao de erro e destino valido sem meia-conta nem dead-end.
2. **Idempotencia, concorrencia e teardown seguro:** mutacoes/webhooks usam `idempotencyKey` escopada com hash e TTL; conflitos usam `ETag`/CAS; revogacoes e exclusoes fazem teardown de listeners antes de invalidar sessao e limpam 100% do cliente.
3. **Zero fantasmas com respeito a posse e lei:** exclusoes e desinstalacoes removem 100% dos recursos exclusivos (DB/`collectionGroup`/Storage/Auth/terceiros/sistema local), preservam dados multi-tenant de terceiros e anonimizam PII fiscal/legal.
4. **Resiliencia a falha parcial, offline e corrida:** lotes `<= 500` ops com checkpoint/Saga e filas offline concluem sem timeout nem zumbi; tombstones `(entidadeId, deletionId, deletedAt)` + TTL bloqueiam apenas eventos antigos (`eventTimestamp <= tombstone.deletedAt`), retornam `409` durante `PENDING_DELETION` e liberam re-cadastro apos `DELETED`.
5. **Protecao em acoes destrutivas:** exclusoes irreversiveis e revogacoes criticas exigem confirmacao explicita, reautenticacao recente e invalidacao imediata de sessoes.

## 4. Trabalhadores (Escala Base de 10 Subagentes)

Herdam integralmente o Envelope Autocontido, os Contratos de Saida e a Escala Adaptativa da Secao 2 de `SKILL.md` (definindo `objetivo_refinado` e `blocos_ativos` no Trabalhador 1).

1. **Trabalhador 1 - Mapeador de Fluxos Ponta a Ponta e Grafo de Dependencias (somente leitura):**
   - Entrada: `snap_0/` (na Onda 0) ou `snap_{N-1}/` / `<snap_final | snap_final_v{K-1}>` (gerando `inventario_fluxos_work.md` provisorio antes da auditoria de cada onda/corretiva, promovido a `inventario_fluxos.md` somente na promocao do snapshot): todas as jornadas do sistema (identidade/convites, transacoes/reservas/webhooks, arquivos/lixeira/jobs, offline/tempo real, ciclo desktop/CLI se aplicavel, revogacoes e exclusoes), rotas, IPC/CLI, APIs, schemas, `collectionGroup` + indices compostos, Storage, Auth e caches locais.
   - Saida: `inventario_fluxos.md` atualizado mapeando cada fluxo ponta a ponta e o grafo completo de dependencias.
2. **Trabalhador 2 - Questionador de Estados, Transicoes e Cascata (somente leitura):**
   - Regra de pauta: incluir perguntas obvias e fundamentais de senso comum (ex.: "Ao apagar a conta, o historico, arquivos e sessoes sao excluidos?").
   - Entrada: `inventario_fluxos.md`, `baseline_onda0.md` e codigo/rotas/workers mapeados pelo Trabalhador 1.
   - Saida: `perguntas_fluxos.md` com lista de perguntas diagnosticas fechadas (Sim/Nao ou criterio binario objetivo) por fluxo critico, cuja resposta direta no codigo ou fluxo define objetivamente se existe dead-end, estado orfao, dupla execucao ou dado fantasma, alimentando os Trabalhadores 3 e 4.
3. **Trabalhador 3 - Auditor de Estados, Entrada, Transacoes e Dead-Ends (somente leitura):**
   - Entrada: `inventario_fluxos.md`, `baseline_onda0.md`, perguntas diagnosticas do Trabalhador 2 e fluxos UI/CLI/backend.
   - Saida: lista priorizada (`arquivo:linha`) com respostas objetivas as perguntas do Trabalhador 2 e violacoes de maquina de estados, meia-conta, convites sem CAS, reservas sem expiracao, falta de `idempotencyKey` escopada/TTL/hash, ordem incorreta de teardown de listeners, perda de rascunho e dead-ends.
4. **Trabalhador 4 - Auditor de Cascata, Arquivos, Concorrencia e Offline/Saga (somente leitura):**
   - Entrada: `inventario_fluxos.md`, `baseline_onda0.md`, perguntas diagnosticas do Trabalhador 2, rotinas de revogacao/exclusao/arquivos/instalacao, triggers, webhooks, workers e camada de sync.
   - Saida: lista priorizada (`arquivo:linha`) com respostas objetivas as perguntas do Trabalhador 2 e violacoes em subcolecoes/`collectionGroup`, multi-tenant, retencao fiscal, Storage/uploads/lixeira, sessoes/tokens/assinaturas ativas, cache residual/residuos locais de desktop/CLI, cascatas/Sagas >500 ops sem lote/checkpoint, conflitos offline/ETag sem resolucao, ponteiro apagado antes do Storage, `idempotencyKey` por tentativa, tombstone sem escopo/TTL ou falta de `409`/reautenticacao.
5. **Trabalhador 5 - Staff Engineer Advogado do Diabo Pre-Edicao (filtro arquitetural, somente leitura):**
   - Entrada: plano da onda consolidado a partir dos Trabalhadores 2, 3 e 4 + `inventario_fluxos.md`.
   - Saida: `APROVADO` ou `VETADO` com prova tecnica para qualquer violacao aplicavel da Secao 2 (quebra de atomicidade/CAS, colisao de idempotencia, perda offline, dano multi-tenant/fiscal, bloqueio de re-cadastro ou estouro de batch/timeout).
6. **Trabalhador 6 - Engenheiro de Maquinas de Estado, Sagas, Sync e Limpeza Assincrona (escrita isolada em `work_fluxos/`):**
   - Entrada: onda aprovada da Onda 1 (maquinas de estado autoritativas, CAS em convites/reservas, `idempotencyKey` escopada com TTL/hash, Sagas/outbox e lotes `<= 500` ops com checkpoint, tombstones `(entidadeId, deletionId, deletedAt)` + TTL + `409`, `collectionGroup`/Storage/lixeira/terceiros, guarda multi-tenant, anonimizacao PII fiscal e contratos de ciclo local/IPC) e limpeza de fluxos mortos/endpoints orfaos no inicio da Onda 3.
   - Saida: motor backend/local ponta a ponta atomico, idempotente e livre de fantasmas.
7. **Trabalhador 7 - Engenheiro de Fluxos UI/CLI, Teardown Local e Integracao Ponta a Ponta (escrita isolada em `work_fluxos/`):**
   - Entrada: onda aprovada da Onda 2 (fluxos UI/CLI fechados: rascunho/recuperacao, `AbortController`, anti-double-submit mantendo `idempotencyKey`, fila offline/reconciliacao, confirmacao/reautenticacao, teardown ordenado `unsubscribe listeners -> terminate sync -> API -> purge storage/cache/SW -> redirect` e tratamento de estados/erros) e suite final E2E/integracao na Onda 3 apos limpeza do Trabalhador 6.
   - Saida: jornadas ponta a ponta fechadas da origem ao destino e validadas por testes.
8. **Trabalhador 8 - Engenheiro de QA e Verificador de Fluxos Ponta a Ponta (execucao deterministica):**
   - Entrada: `work_fluxos/` (ou `snap_0/` na Onda 0; `snap_final/` ou `snap_final_vK/` na passagem final) e `baseline_onda0.md`.
   - Saida: `baseline_onda0.md` (Onda 0) ou `validacao_onda.md` (Ondas 1 a 3, corretivas e passagem final) executando toda a matriz da Secao 3 aplicavel ao projeto em emulador/DB local + Playwright/CLI.
9. **Trabalhador 9 - Principal Reviewer de Fluxos e Integridade Pos-Edicao (auditoria imparcial, somente leitura):**
   - Entrada exclusiva: diff real (`snap_{N-1}` vs `work_fluxos` por onda, ou `snap_0` vs `snap_final` (ou `snap_final_vK` mais recente) na passagem final), `inventario_fluxos_work.md` (por onda/corretiva) ou `inventario_fluxos.md` (na passagem final), `baseline_onda0.md`, `validacao_onda.md` e registro factual de pendencias humanas. Proibido ler explicacoes dos Trabalhadores 6 e 7.
   - Saida: `APROVADO` ou `VETADO` com prova de linha/log/trace para qualquer violacao da Secao 2 no escopo da onda (ou integral na Onda 3 e passagem final).
10. **Trabalhador 10 - Tech Lead Consolidador de Evidencias (somente leitura):**
    - Entrada: `baseline_onda0.md`, `validacao_onda.md`, veredito do Trabalhador 9 e registro de pendencias humanas.
    - Saida: decisao formal de ciclo (autorizar promocao de `work_fluxos/` para `snap_N/`, exigir rollback ou aprovar Passagem Final) e relatorio final no formato obrigatorio.

## 5. Fluxo em Ondas, Rollback e Passagem Final

Execute a Onda 0 em `snap_0/` e depois as Ondas 1 a 3 nesta ordem, promovendo `work_fluxos/` para `snap_N/` em cada onda de edicao apenas apos aprovacao simultanea dos Trabalhadores 8 e 9 consolidada pelo Trabalhador 10:

0. **Onda 0 - Baseline Obrigatorio:** execute Trabalhador 1 (`inventario_fluxos.md`), Trabalhador 8 diretamente em `snap_0/` (`baseline_onda0.md`), Trabalhador 2 (perguntas diagnosticas fechadas sobre `inventario_fluxos.md` e `baseline_onda0.md`) e Trabalhadores 3 e 4 respondendo as perguntas e auditando o baseline, sem criar `work_fluxos/` nem promover snapshot.
1. **Onda 1 - Maquinas de Estado, Atomicidade, Sagas e Cascata Idempotente:** implemente estados autoritativos, CAS em convites/reservas, `idempotencyKey` escopada com TTL/hash, Sagas/outbox, lotes `<= 500` ops + checkpoint, tombstones `(entidadeId, deletionId, deletedAt)` + TTL + `409`, protecao multi-tenant, anonimizacao PII fiscal, limpeza Storage/terceiros e integridade de ciclo local (Trabalhador 6).
2. **Onda 2 - Fluxos UI/CLI, Offline/RT, Teardown Local e Redirecionamento:** feche as jornadas do cliente com recuperacao de rascunho/erro/sessao, `AbortController`, anti-double-submit, fila offline/otimista, confirmacao/reautenticacao, sequencia `unsubscribe listeners -> terminate sync -> API -> purge storage/cache/SW -> redirect` e navegacao sem dead-ends (Trabalhador 7).
3. **Onda 3 - Limpeza Final e Validacao Integral Ponta a Ponta:** primeiro remova fluxos mortos, endpoints orfaos e referencias legadas (Trabalhador 6); em seguida, finalize e execute a suite completa cobrindo todas as classes de fluxo aplicaveis sobre o codigo limpo (Trabalhador 7).

### Sequencia por Onda, Rollback e Passagem Final

Siga a Sequencia Padrao, Onda Unica (`<= 3` arquivos), Pulo de Onda Vazia, Teto de 2 Rollbacks por onda e Teto de 2 Ondas Corretivas (`snap_final_vK/`) da Secao 3 de `SKILL.md`. Na Onda 3 e em eventual Onda Corretiva, valide 100% da matriz e das invariantes do dominio.

- **Passagem final (Trabalhadores 8, 9 e 10):** apos promover a Onda 3 para `snap_final/` bit-a-bit, reaproveite `validacao_onda.md` (que ja cobriu 100% da matriz na Onda 3, incluindo Playwright + screenshot em qualquer fluxo que altere tela) e submeta o diff `snap_0` vs `snap_final/` + `inventario_fluxos.md` atualizado + `baseline_onda0.md` + `validacao_onda.md` + pendencias humanas ao Trabalhador 9 em revisao imparcial + T10 (reexecutando T8 apenas em eventual Onda Corretiva `snap_final_vK/`). Se 8 reprovar, 9 vetar ou 10 apontar lacuna sem pendencia humana comprovada, abra onda corretiva derivada do ultimo snapshot final valido (`snap_final/` ou `snap_final_v{K-1}/`), planejada via Trabalhador 5, executada em `work_fluxos/` pelo Aplicador correspondente (6, 7, ou 6 seguido de 7) e revalidada por 1, 8, 9 e 10 antes de promover para `snap_final_vK/` (preservando `snap_final/` imutavel e usando o `snap_final_vK/` mais recente na nova Passagem Final), repetindo ate obter 1 passagem limpa sem edicoes pendentes.

## 6. Criterios de Conclusao do Dominio

Encerre com um dos dois estados de dominio abaixo (interrupcao manual e teto global seguem `SKILL.md`):

- **APROVADO:** 100% da matriz de cenarios aplicavel e das 5 invariantes aprovadas sem regressoes, zero dead-ends e zero dados fantasmas em todas as camadas, zero violacoes da Secao 2 no diff acumulado e 1 passagem final limpa sobre `<snap_final | snap_final_vK>` sem edicoes pendentes (reaproveitando `validacao_onda.md` + T9/T10 na promocao bit-a-bit de `snap_final/`, conforme `SKILL.md` Secao 3).
- **PRONTO_COM_PENDENCIAS_HUMANAS:** todas as jornadas, Sagas/cascatas idempotentes, sync, UI/CLI e testes locais aprovados em passagem final limpa, restando apenas acao externa humana (ex.: configuracao de webhook de gateway/terceiro ou credencial ausente no ambiente).

## 7. Formato Obrigatorio de Entrega

```markdown
# Resultado Fluxos Ponta a Ponta e Integridade: <APROVADO | PRONTO_COM_PENDENCIAS_HUMANAS>

- Snapshot final: `<snap_final | snap_final_vK>`
- Classes de fluxo auditadas: <identidade/convites, transacoes/reservas, arquivos/lixeira, offline/RT, ciclo local, revogacao/exclusao>
- Escala utilizada: <N> trabalhadores
- Ondas executadas: Onda 0, Onda 1, Onda 2, Onda 3, Passagem Final
- Rollbacks registrados: <quantidade>
- Passagem final imparcial (Trabalhadores 8, 9 e 10): <LIMPA>

## Comparativo Contra `baseline_onda0.md`

- Jornadas fechadas ponta a ponta: <antes -> depois>
- Registros fantasmas, blobs orfaos e residuos locais: <antes -> depois>
- Idempotencia, CAS/reservas, offline/conflitos, multi-tenant, fiscal, falha parcial (>500 ops) e corrida/re-cadastro: <antes -> depois>

## Matriz de Validacao Final

| Classe de Fluxo | Estados / CAS / Idempotencia | Arquivos / Offline / Ciclo Local | Cascata / Multi-Tenant / Legal | Teardown / UI / Cliente | Status |
|---|---|---|---|---|---|

## Verificacao de Proibicoes

- Secao 2 (dead-ends, meia-conta/CAS, idempotencia/reservas, offline/ciclo local, teardown/cache residual, orfaos DB/`collectionGroup`/Storage/Auth, multi-tenant/fiscal, timeout/tombstone): <0 ocorrencias>

## Pendencias Humanas

- <Nenhuma | `fluxo/servico` | motivo objetivo | acao requerida>
```
