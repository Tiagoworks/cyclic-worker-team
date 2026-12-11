# Referencia: Auditoria e Endurecimento de Seguranca

Execute este fluxo sempre que a tarefa envolver auditoria de seguranca, revisao de vulnerabilidades em codigo, controle de acesso, protecao de dados/banco/APIs ou endurecimento (hardening) de um app ou sistema.

Escopo exclusivo: falhas de seguranca verificaveis no codigo, permissoes, exposicao de segredos, configuracao e regras de acesso. Bugs funcionais comuns ficam em `references/workers-debug.md`; conformidade juridica e lojas ficam em `references/workers-termos-e-privacidade.md`.

## 1. Trabalhadores (Escala Base de 10 Subagentes)

Se o ambiente ou usuario possuir limite menor que 10 subagentes simultaneos, execute o Trabalhador 2 apos o 1 e os Trabalhadores 3 a 6 em ondas sequenciais; se o limite for maior que 10, subdivida as frentes quentes. Em qualquer limite, nunca misture Questionador, Auditor, Corretor e Advogado do Diabo na mesma instancia.

1. **Trabalhador 1 - Mapeador de Areas Sensiveis (somente leitura):** analisa o projeto antes da auditoria para identificar quais areas exigem seguranca naquele app (login/multi-usuario, upload, pagamento, banco/regras, chaves/IA, webhooks, integracoes externas). Produz `superficie_auditoria.md` com `arquivo:linha`, mapa de `sources -> sinks` e a Matriz `Perfis x Recursos` (Anonimo, Usuario A, Usuario B de outra conta, Admin/Sistema).
2. **Trabalhador 2 - Questionador de Superficie e Bypass (somente leitura):** le `superficie_auditoria.md` e formula perguntas binarias/diagnosticas, inclusive obvias de senso comum, cobrindo as 4 frentes de auditoria (Auth/Acesso, `sources -> sinks`, Segredos/Headers/Config e Logica de Negocio/TOCTOU/Rate Limit) cuja resposta no codigo define objetivamente se existe vulnerabilidade ou nao (ex.: "Se o usuario deslogar ou apagar a conta, o token e os dados ainda respondem?", "Se o Usuario B chamar a rota X com o ID do Usuario A, ha verificacao real de dono antes da escrita?" ou "Se o payload Y chegar ao sink Z sem autenticacao, existe guarda ou sanitizacao antes da execucao?"). Entrega a pauta com criterio objetivo `SIM/NAO` para direcionar os Trabalhadores 3 a 6.
3. **Trabalhador 3 - Auditor de Autenticacao, Acesso, Banco e Regras (somente leitura):** audita login, sessao, JWT/OAuth, recuperacao de conta e controle de dono (IDOR/BOLA/BFLA) cruzando cada rota/recurso na Matriz `Perfis x Recursos`, alem de regras de acesso de banco e storage (Firestore Rules, Storage Rules, Supabase RLS, politicas SQL), filtros obrigatorios de dono/tenant, buckets publicos e vazamento de PII ou stack traces em logs e respostas de erro. Checa obrigatoriamente propriedades vizinhas: entropia de token, protecao contra forca bruta e campos privados expostos na resposta.
4. **Trabalhador 4 - Auditor de Fluxo de Dados Source->Sink (somente leitura):** rastreia dados vindos de entradas externas atraves de multiplos arquivos ate operacoes criticas (queries de banco, renderizacao HTML, filesystem, processamento de upload, chamadas HTTP externas/SSRF e deserializacao).
5. **Trabalhador 5 - Auditor de Segredos, Configuracao e Dependencias (somente leitura):** executa scanners deterministicos disponiveis (SAST, secret scan, `npm audit`/`pip-audit`), busca chaves/tokens no codigo ou bundle cliente, audita CORS, CSP, headers de seguranca, flags de cookie (`HttpOnly`, `Secure`, `SameSite`), endpoints de debug e CVEs em dependencias.
6. **Trabalhador 6 - Auditor de Logica de Negocio e Interacoes Encadeadas (somente leitura):** audita ausencia de rate limit, protecao contra replay, condicoes de corrida (TOCTOU) em saldo/quota/cupom/assinatura, consumo sem limite de recursos/tokens de IA e combinacao de duas fraquezas menores que resultem em impacto maior.
7. **Trabalhador 7 - Advogado do Diabo de Triagem (filtro pre-correcao, somente leitura):** recebe todos os candidatos dos Trabalhadores 3 a 6 e tenta refutar cada um verificando se existe guarda real, sanitizacao ou caminho inalcancavel no codigo. Descarta falsos positivos apenas registrando prova de guarda executavel (`arquivo:linha` ou teste que bloqueia o ataque, impedindo inflar `clean_streak` por descarte facil) e aprova para o ledger apenas achados com caminho real comprovado.
8. **Trabalhador 8 - Corretor A (escrita isolada, conjunto de arquivos A):** corrige na raiz (servidor, banco ou regra de acesso; proibido mascarar apenas na UI) os itens do lote A e cria teste automatizado de seguranca/controle de acesso comprovando que o caminho indevido passa a ser bloqueado.
9. **Trabalhador 9 - Corretor B (escrita isolada, conjunto de arquivos B):** corrige na raiz o lote B em arquivos 100% disjuntos do Trabalhador 8 e cria teste automatizado de bloqueio para cada correcao.
10. **Trabalhador 10 - Advogado do Diabo de Reteste e Variantes (filtro pos-correcao, revisao imparcial):** recebe apenas o codigo alterado (ou diff cru) **sem ler a explicacao nem os comentarios dos Corretores** para neutralizar vies de confirmacao. Verifica se o patch realmente fecha a falha sem contornos obvios, reprova qualquer remendo cosmetico e executa busca por variantes do mesmo erro em rotas, handlers ou regras irmas.

### Contrato Obrigatorio de Achado (Trabalhadores 3 a 6 -> Trabalhador 7)

Achados sem evidencia completa de codigo sao descartados pelo Trabalhador 7 e nao alteram o contador de parada:

```markdown
- ID: SEC-XXX
- Severidade: CRITICA | ALTA | MEDIA | BAIXA
- Area: Auth/Acesso/Banco | Fluxo-Source-Sink | Segredos/Config | Logica/Encadeamento
- Localizacao: caminho/arquivo:linha (origem -> destino se atravessar arquivos)
- Perfil envolvido: Anonimo | Usuario comum | Outro dono | Autenticado
- Caminho de falha: condicao exata no codigo + guarda ausente ou insuficiente
- Impacto verificavel: dado exposto, acao nao autorizada ou recurso comprometido
```

## 2. Loop de Ciclos, Dinamismo e Anti-Estagnacao

Mantenha isolamento por snapshot (`snap_0/` imutavel para leitura e `work_sec/` mutavel para os Trabalhadores 8 e 9).

### Fluxo Operacional

1. **Ciclo 1 (Objetivo Refinado, Baseline, Reconhecimento, Perguntas e Nivel 1):** execute o Trabalhador 1 para mapear `superficie_auditoria.md` e propor o `objetivo_refinado` -> congele o `objetivo_refinado` no topo de `superficie_auditoria.md` e `ledger.md` -> execute a verificacao deterministica inicial (scanners, build e testes) em `snap_0/` gerando `baseline_onda0.md` -> execute o Trabalhador 2 para formular perguntas binarias sobre `superficie_auditoria.md` -> despache os Trabalhadores 3 a 6 sobre `snap_0/` respondendo as perguntas e priorizando as areas sensiveis mapeadas -> submeta os candidatos ao Trabalhador 7 -> registre itens aprovados no ledger.
2. **Ciclo K (`K >= 2`) em paralelo:**

   - Particione os itens abertos do ledger (prioridade `CRITICA` -> `ALTA` -> `MEDIA`; achados `BAIXA` sao registrados como informativos sem zerar `clean_streak`) em arquivos disjuntos para os Trabalhadores 8 e 9 atuarem em `work_sec/`.
   - Em paralelo, atualize a pauta de perguntas com o Trabalhador 2 para frentes `NAO_COBERTA` ou variantes e despache os Trabalhadores 3 a 6 sobre o ultimo snapshot promovido (`snap_0/` antes da primeira promocao ou `snap_{N-1}/` apos promocoes) seguindo o Mapa de Calor e a Escada Anti-Estagnacao.
   - Quando os Trabalhadores 8 e 9 concluirem, passe exclusivamente o diff cru de `work_sec/` (sem comentarios nem justificativas dos corretores) ao Trabalhador 10 + scanners deterministicos + build/testes.
   - Promova `work_sec/` para `snap_N/` somente se o Trabalhador 10, os scanners e os testes passarem com zero violacoes. Em caso de falha de 10/scanners/testes, registre a causa no `ledger.md`, descarte `work_sec/` restaurando `snap_{N-1}/`, registre eventual variante via Trabalhador 7 (zerando `clean_streak` se confirmar vulnerabilidade `CRITICA`/`ALTA`/`MEDIA`) e reprograme o lote limpo para os Corretores 8 e 9 no ciclo seguinte. Ao atingir `20/20` (ou ordem de encerramento), promova o ultimo `snap_N/` valido para `snap_final/` e execute 1 Passagem Final imparcial (Trabalhador 10 sobre o diff acumulado `snap_0` vs snapshot final vigente `snap_final/` ou `snap_final_vK/`, junto aos scanners deterministicos e build/testes); se houver regressao ou lacuna, abra onda corretiva derivada do ultimo snapshot final valido (`snap_final/` ou `snap_final_v{K-1}/`), valide em `work_sec/` e promova para `snap_final_vK/` repetindo a Passagem Final sobre o `snap_final_vK/` mais recente ate obter 1 passagem limpa, respeitando o teto global de 2 ondas corretivas (`SKILL.md` Secao 3 e 5).

### Mapa de Calor e Realocacao Dinamica

No fim de cada ciclo, classifique cada area e perspectiva do app no ledger:

- **QUENTE:** gerou falha confirmada nos ultimos ciclos.
- **NAO_COBERTA:** area existente no app ou perspectiva ainda nao auditada.
- **FRIA:** passou limpa sem novos achados.

Regras de dinamismo:

- Se a frente de um auditor ficar `FRIA`, realoque esse trabalhador no ciclo seguinte para reforcar uma area `QUENTE`, abrir uma perspectiva `NAO_COBERTA` ou auditar variantes em modulos irmaos.
- Se um auditor nao encontrar prova concreta em uma hipotese apos 2 tentativas, registre a hipotese como descartada e mude de area ou perspectiva.

### Escada Anti-Estagnacao (3 Niveis + Recombinacao)

Nenhum auditor repete a mesma perspectiva em ciclos consecutivos. Ao esgotar um nivel, avance automaticamente:

- **Nivel 1:** falhas diretas nas areas sensiveis listadas em `superficie_auditoria.md` e respostas as perguntas binarias do Trabalhador 2.
- **Nivel 2:** propriedades vizinhas (quem auditou controle de dono passa a auditar campos de resposta e gestao de sessao/token) + scripts deterministicos customizados (AST/regex varrendo todo o repositorio por padroes inseguros).
- **Nivel 3:** fronteiras entre camadas (`frontend <-> API <-> banco/storage <-> workers <-> webhooks/terceiros`) e combinacao de duas fraquezas menores em impacto maior.

### Credenciais Ja Expostas

Se o codigo ou historico contiver chave/token real exposto, remova do codigo, substitua por variavel de ambiente e registre `[ACAO_HUMANA: revogar e rotacionar credencial <nome>]`.

## 3. Regra de Parada (Condicoes Binarias)

Mantenha o contador `clean_streak` (`ciclos_limpos_consecutivos`):

- Incrementa `+1` somente quando um ciclo completo com perspectivas ineditas termina com `0` novas vulnerabilidades aprovadas pelo Trabalhador 7 e reteste limpo pelo Trabalhador 10.
- Zera imediatamente para `0/20` sempre que o Trabalhador 7 confirmar qualquer nova vulnerabilidade real de severidade `CRITICA`, `ALTA` ou `MEDIA`.

Encerre o loop somente quando uma das condicoes abaixo for verdadeira (`MAX_CICLOS = 40`, ou teto menor definido na sessao):

- **APROVADO:** `0` vulnerabilidades `CRITICA`, `ALTA` ou `MEDIA` verificadas abertas, `0` segredos expostos no codigo, scanners/build/testes verdes, **`clean_streak == 20/20`** e 1 passagem final imparcial limpa sobre `snap_final/` (ou `snap_final_vK/`).
- **PRONTO_COM_PENDENCIAS_HUMANAS:** mesmas exigencias de `APROVADO` no repositorio (incluindo `20/20`), restando exclusivamente acoes externas humanas marcadas com `[ACAO_HUMANA: ...]`.
- **PARADA_SOLICITADA:** o usuario ordenou encerrar antes de `20/20`.
- **TETO_ATINGIDO:** limite maximo de ciclos (`MAX_CICLOS = 40` ou teto da sessao) atingido, entregando o ultimo `snap_N/` valido como `snap_final/` e a lista de pendencias abertas.

## 4. Formato Obrigatorio de Entrega

```markdown
# Resultado Seguranca: <APROVADO | PRONTO_COM_PENDENCIAS_HUMANAS | PARADA_SOLICITADA | TETO_ATINGIDO>

- Snapshot final: `<snap_final | snap_final_vK>`
- Ciclos executados: <total>
- Sequencia limpa final: <clean_streak>/20
- Scanners e testes executados: <comandos e resultado>

## Vulnerabilidades Corrigidas

- `<ID>` | `<Severidade>` | `<Area>` | `<arquivo:linha>` | Correcao: <resumo> | Reteste imparcial: <aprovado>

## Acoes Humanas Obrigatorias (se houver)

- `[ACAO_HUMANA: <acao>]` - motivo e urgencia

## Pendencias Abertas (somente se PARADA_SOLICITADA ou TETO_ATINGIDO)

- `<ID>` | `<Severidade>` | `<arquivo:linha>` | Caminho: <resumo>
```
