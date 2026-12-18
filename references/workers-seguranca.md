# Referência: Auditoria e Endurecimento de Segurança

Execute este fluxo sempre que a tarefa envolver auditoria de segurança, revisão de vulnerabilidades em código, controle de acesso, proteção de dados/banco/APIs ou endurecimento (hardening) de um app ou sistema.

**Redirecionamentos criticos:** bugs funcionais comuns -> `workers-debug.md`; conformidade juridica/lojas -> `sub/workers-termos-e-privacidade.md`; arquitetura de APIs -> `workers-backend.md`.

## 1. Trabalhadores (Escala Base de 10 Subagentes)

Se o ambiente ou usuário possuir limite menor que 10 subagentes simultaneos, execute o Trabalhador 2 após o 1 e os Trabalhadores 3 a 6 em ondas sequenciais; se o limite for maior que 10, subdivida as frentes quentes. Em qualquer limite, nunca misture Questionador, Auditor, Corretor e membros do Tribunal dos Trabalhadores (RED, BLUE ou Juiz Imparcial) na mesma instancia.

1. **Trabalhador 1 - Mapeador de Áreas Sensiveis (somente leitura):** análise o projeto antes da auditoria para identificar quais áreas exigem segurança naquele app (login/multi-usuario, upload, pagamento, banco/regras, chaves/IA, webhooks, integracoes externas). Produza `superficie_auditoria.md` com `arquivo:linha`, mapa de `sources -> sinks` e a Matriz `Perfis x Recursos` (Anonimo, Usuário A, Usuário B de outra conta, Admin/Sistema).
2. **Trabalhador 2 - Questionador de Superficie e Bypass (somente leitura):** leia `superficie_auditoria.md` e formule perguntas binarias/diagnosticas, inclusive obvias de senso comum, cobrindo as 4 frentes de auditoria (Auth/Acesso, `sources -> sinks`, Segredos/Headers/Config e Lógica de Negocio/TOCTOU/Rate Limit) cuja resposta no código defina objetivamente se existe vulnerabilidade ou não (ex.: "Se o usuário deslogar ou apagar a conta, o token e os dados ainda respondem?", "Se o Usuário B chamar a rota X com o ID do Usuário A, ha verificação real de dono antes da escrita?" ou "Se o payload Y chegar ao sink Z sem autenticação, existe guarda ou sanitizacao antes da execução?"). Entregue a pauta com critério objetivo `SIM/NAO` para direcionar os Trabalhadores 3 a 6.
3. **Trabalhador 3 - Auditor de Autenticação, Acesso, Banco e Regras (somente leitura):** audite login, sessao, JWT/OAuth, recuperacao de conta e controle de dono (IDOR/BOLA/BFLA) cruzando cada rota/recurso na Matriz `Perfis x Recursos`, além de regras de acesso de banco e storage (Firestore Rules, Storage Rules, Supabase RLS, politicas SQL), filtros obrigatorios de dono/tenant, buckets publicos e vazamento de PII ou stack traces em logs e respostas de erro. Cheque obrigatoriamente propriedades vizinhas: entropia de token, proteção contra forca bruta e campos privados expostos na resposta.
4. **Trabalhador 4 - Auditor de Fluxo de Dados Source->Sink (somente leitura):** rastreie dados vindos de entradas externas atraves de multiplos arquivos até operacoes criticas (queries de banco, renderização HTML, filesystem, processamento de upload, chamadas HTTP externas/SSRF e deserializacao).
5. **Trabalhador 5 - Auditor de Segredos, Configuração e Dependências (somente leitura):** execute scanners deterministicos disponiveis (SAST, secret scan, `npm audit`/`pip-audit`), busque chaves/tokens no código ou bundle cliente e audite CORS, CSP, headers de segurança, flags de cookie (`HttpOnly`, `Secure`, `SameSite`), endpoints de debug e CVEs em dependencias.
6. **Trabalhador 6 - Auditor de Lógica de Negocio e Interacoes Encadeadas (somente leitura):** audite ausência de rate limit, proteção contra replay, condições de corrida (TOCTOU) em saldo/quota/cupom/assinatura, consumo sem limite de recursos/tokens de IA e combinacao de duas fraquezas menores que resultem em impacto maior.
7. **Trabalhador 7 - Tribunal dos Trabalhadores de Triagem (Advogados RED e BLUE isolados + Juiz Imparcial, filtro pre-correcao, somente leitura):** BLUE (*Blue Teamer*) defende guardas existentes tentando refutar candidatos com prova executavel (`arquivo:linha` ou teste que bloqueia o ataque); RED (*Pentester* / *Red Teamer*) ataca provando explorabilidade real dos candidatos dos Trabalhadores 3 a 6; o Juiz Imparcial descarta falsos positivos apenas mediante prova de guarda executavel (impedindo inflar `clean_streak` por descarte fácil) e aprova para o ledger apenas achados com caminho real comprovado.
8. **Trabalhador 8 - Corretor A (escrita isolada, conjunto de arquivos A):** corrija na raiz (servidor, banco ou regra de acesso; proibido mascarar apenas na UI) os itens do lote A e crie teste automatizado de seguranca/controle de acesso comprovando que o caminho indevido passa a ser bloqueado.
9. **Trabalhador 9 - Corretor B (escrita isolada, conjunto de arquivos B):** corrija na raiz o lote B em arquivos 100% disjuntos do Trabalhador 8 e crie teste automatizado de bloqueio para cada correcao.
10. **Trabalhador 10 - Tribunal dos Trabalhadores de Reteste e Variantes (Advogados RED e BLUE isolados + Juiz Imparcial, filtro pos-correcao, somente leitura):** BLUE (*Blue Teamer*) e RED (*Red Teamer* / *Reviewer*) recebem em isolamento apenas o código alterado (ou diff cru) **sem ler a explicacao nem os comentarios dos Corretores** para neutralizar vies de confirmacao; RED tenta contornar o patch e busca variantes do mesmo erro em rotas, handlers ou regras irmas, enquanto BLUE válida a solidez da correcao, e o Juiz Imparcial reprova qualquer remendo cosmetico ou falha aberta.

### Contrato Obrigatório de Achado (Trabalhadores 3 a 6 -> Trabalhador 7)

Achados sem evidência completa de código sao descartados pelo Trabalhador 7 e não alteram o contador de parada:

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

1. **Ciclo 1 (Objetivo Refinado, Baseline, Reconhecimento, Perguntas e Nível 1):** execute o Trabalhador 1 para mapear `superficie_auditoria.md` e propor o `objetivo_refinado` -> congele o `objetivo_refinado` no topo de `superficie_auditoria.md` e `ledger.md` -> execute a verificação deterministica inicial (scanners, build e testes) em `snap_0/` gerando `baseline_onda0.md` -> execute o Trabalhador 2 para formular perguntas binarias sobre `superficie_auditoria.md` -> despache os Trabalhadores 3 a 6 sobre `snap_0/` respondendo as perguntas e priorizando as áreas sensiveis mapeadas -> submeta os candidatos ao Trabalhador 7 -> registre itens aprovados no ledger.
2. **Ciclo K (`K >= 2`) em paralelo:**

   - Particione os itens abertos do ledger (prioridade `CRITICA` -> `ALTA` -> `MEDIA`; achados `BAIXA` sao registrados como informativos sem zerar `clean_streak`) em arquivos disjuntos para os Trabalhadores 8 e 9 atuarem em `work_sec/`.
   - Em paralelo, atualize a pauta de perguntas com o Trabalhador 2 para frentes `NAO_COBERTA` ou variantes e despache os Trabalhadores 3 a 6 sobre o ultimo snapshot promovido (`snap_0/` antes da primeira promocao ou `snap_{N-1}/` após promocoes) seguindo o Mapa de Calor e a Escada Anti-Estagnacao.
   - Quando os Trabalhadores 8 e 9 concluirem, passe exclusivamente o diff cru de `work_sec/` (sem comentarios nem justificativas dos corretores) ao Trabalhador 10 + scanners deterministicos + build/testes.
   - Promova `work_sec/` para `snap_N/` somente se o Trabalhador 10, os scanners e os testes passarem com zero violacoes. Em caso de falha de 10/scanners/testes, registre a causa no `ledger.md`, descarte `work_sec/` restaurando `snap_{N-1}/`, registre eventual variante via Trabalhador 7 (zerando `clean_streak` se confirmar vulnerabilidade `CRITICA`/`ALTA`/`MEDIA`) e reprograme o lote limpo para os Corretores 8 e 9 no ciclo seguinte. Ao atingir `20/20` (ou ordem de encerramento), promova o ultimo `snap_N/` válido para `snap_final/` e execute 1 Passagem Final imparcial (Trabalhador 10 sobre o diff acumulado `snap_0` vs snapshot final vigente `snap_final/` ou `snap_final_vK/`, junto aos scanners deterministicos e build/testes); se houver regressao ou lacuna, abra onda corretiva derivada do ultimo snapshot final válido (`snap_final/` ou `snap_final_v{K-1}/`), valide em `work_sec/` e promova para `snap_final_vK/` repetindo a Passagem Final sobre o `snap_final_vK/` mais recente até obter 1 passagem limpa, respeitando o teto global de 2 ondas corretivas (`SKILL.md` Seção 5 e 6).

### Mapa de Calor e Realocacao Dinamica

No fim de cada ciclo, classifique cada área e perspectiva do app no ledger:

- **QUENTE:** gerou falha confirmada nos ultimos ciclos.
- **NAO_COBERTA:** área existente no app ou perspectiva ainda não auditada.
- **FRIA:** passou limpa sem novos achados.

Regras de dinamismo:

- Se a frente de um auditor ficar `FRIA`, realoque esse trabalhador no ciclo seguinte para reforcar uma área `QUENTE`, abrir uma perspectiva `NAO_COBERTA` ou auditar variantes em módulos irmaos.
- Se um auditor não encontrar prova concreta em uma hipótese após 2 tentativas, registre a hipótese como descartada e mude de área ou perspectiva.

### Escada Anti-Estagnacao (3 Níveis + Recombinacao)

Nenhum auditor repete a mesma perspectiva em ciclos consecutivos. Ao esgotar um nível, avance automaticamente:

- **Nível 1:** falhas diretas nas áreas sensiveis listadas em `superficie_auditoria.md` e respostas as perguntas binarias do Trabalhador 2.
- **Nível 2:** propriedades vizinhas (quem auditou controle de dono passa a auditar campos de resposta e gestao de sessao/token) + scripts deterministicos customizados (AST/regex varrendo todo o repositorio por padroes inseguros).
- **Nível 3:** fronteiras entre camadas (`frontend <-> API <-> banco/storage <-> workers <-> webhooks/terceiros`) e combinacao de duas fraquezas menores em impacto maior.

### Credenciais Ja Expostas

Se o código ou histórico contiver chave/token real exposto, remova do código, substitua por variavel de ambiente e registre `[ACAO_HUMANA: revogar e rotacionar credencial <nome>]`.

## 3. Regra de Parada (Condições Binarias)

Mantenha o contador `clean_streak` (`ciclos_limpos_consecutivos`):

- Incrementa `+1` somente quando um ciclo completo com perspectivas ineditas termina com `0` novas vulnerabilidades aprovadas pelo Trabalhador 7 e reteste limpo pelo Trabalhador 10.
- Zera imediatamente para `0/20` sempre que o Trabalhador 7 confirmar qualquer nova vulnerabilidade real de severidade `CRITICA`, `ALTA` ou `MEDIA`.

Encerre o loop somente quando uma das condições abaixo for verdadeira (`MAX_CICLOS = 40`, ou teto menor definido na sessao):

- **APROVADO:** `0` vulnerabilidades `CRITICA`, `ALTA` ou `MEDIA` verificadas abertas, `0` segredos expostos no código, scanners/build/testes verdes, **`clean_streak == 20/20`** e 1 passagem final imparcial limpa sobre `snap_final/` (ou `snap_final_vK/`).
- **PRONTO_COM_PENDENCIAS_HUMANAS:** mesmas exigencias de `APROVADO` no repositorio (incluindo `20/20`), restando exclusivamente ações externas humanas marcadas com `[ACAO_HUMANA: ...]`.
- **PARADA_SOLICITADA:** o usuário ordenou encerrar antes de `20/20`.
- **TETO_ATINGIDO:** limite máximo de ciclos (`MAX_CICLOS = 40` ou teto da sessao) atingido, entregando o ultimo `snap_N/` válido como `snap_final/` e a lista de pendencias abertas.

## 4. Formato Obrigatório de Entrega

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
