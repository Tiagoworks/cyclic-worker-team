# Referência: Caca de Bugs 100% por Tela Renderizada (Bugs Visuais e Fluxos de UI)

Aplique estas regras em conjunto com `SKILL.md` sempre que o objetivo for encontrar, reproduzir e zerar **erros visuais e falhas de experiência vistos diretamente pela tela renderizada** (web app, site, PWA, Electron, WebView mobile).

## 1. Principios Inegociaveis

1. **Sempre pela tela real acessível ao usuário:** toda navegação e interacao deve partir do que o usuário realmente enxerga e consegue clicar/tocar/teclar na tela (proibido pular telas via hack interno ou testar estados inalcancaveis).
2. **1 ciclo = todas as telas e variacoes preparadas vistas de uma vez:** um ciclo so fecha quando **100% das telas, rotas e variacoes mapeadas** forem abertas e inspecionadas (Gate de Cobertura 100%).
3. **Ordem em 2 estagios (Grupo 1 -> Tribunal dos Trabalhadores como filtro):** o **Grupo 1** prepara o mapa completo, renderiza, captura evidências (e corrige quando autorizado), e o **Tribunal dos Trabalhadores** (Advogados do Diabo RED e BLUE com títulos especialistas + Juizes Imparciais) entra **depois** como filtro rigoroso sobre as capturas e evidências reais.
4. **Altera -> Ve a tela com foco no local:** toda correcao visual aplicada em um componente ou tela exige renderização imediata e screenshot/DOM **focado exatamente na regiao alterada** antes de partir para a proxima alteracao.

## 2. Arquitetura em 2 Grupos e Títulos de Foco

### Grupo 1 - Mapeadores, Navegadores e Executores (Playwright / Browser Real)

- **Mapeador de Telas e Variacoes (Onda 0):** levanta o grafo completo de estados acessiveis ao usuário em `inventario_bugs_visuais.md`:
  - Todas as rotas/paginas e estados de sessao (logado, deslogado, permissoes).
  - Todas as variacoes interativas em cada tela: **modais, popups, drawers, dropdowns, tooltips, abas, acordeoes, menus responsivos**.
  - Estados de dados e formulario: **vazio (empty state), carregando (loading/skeleton), erro de validação, erro de API (500/offline), sucesso, textos curtos e textos longos**.
  - Viewports obrigatorios: **Desktop (`1440x900`)** e **Mobile (`375x812` ou `360x800`)**.
- **Navegadores / Capturadores em Lotes Disjuntos (Paralelo por Eficiência):** dividem o inventario em lotes sem sobreposicao e executam o roteiro automatizado (Playwright / ciclo `Planner -> Generator -> Healer`) capturando para cada tela/variacao:
  1. **Pre-filtro deterministico instantaneo:** `console.error`, `pageerror`, falhas de rede `4xx`/`5xx`, overflow horizontal (`scrollWidth > clientWidth`), imagens quebradas (`naturalWidth === 0`), elementos clicaveis fora da viewport ou sobrepostos e contraste insuficiente.
  2. **Screenshots e snapshot de acessibilidade/DOM:** evidências brutas organizadas por `tela_id` e `variacao_id`.
- **Executores Visuais (quando a tarefa incluir correcao):** aplicam o patch mínimo em `work_visual/` e, **a cada alteração visível**, renderizam imediatamente a tela/variacao afetada tirando screenshot **focado no local da alteração** (`altera -> ve a tela`) antes de seguir.

### Tribunal dos Trabalhadores (Advogados RED e BLUE + Juizes Imparciais)

Entra **somente depois** que o Grupo 1 entregar `cobertura == 100%` e as evidências brutas (screenshots, DOM, logs de console/rede), sem ver justificativas de quem corrigiu:

- **Advogado RED (Título: *QA Visual* ou *Especialista em Acessibilidade/UI*):** inspeciona cada tela/variacao capturada procurando tudo o que esta ruim na tela renderizada: texto cortado, sobreposicao, z-index quebrado, botao inacessivel no mobile, alinhamento torto, contraste ilegivel, loading infinito, modal cortado/fora da viewport, flash sem estilo, feedback ausente e erro de console/rede.
- **Advogado BLUE (Título: *Designer UI/UX Senior* ou *Programador Frontend Senior*):** atua **100% isolado do RED**, defendendo e registrando o que esta visualmente solido, legível, alinhado e funcional em cada tela (para nenhuma correcao futura quebrar o que ja esta bom).
- **Juizes Imparciais:** cruzam as capturas brutas + dossies isolados de RED e BLUE, descartam falsos positivos e aprovam ou reprovam cada tela/lote contra a Meta.

## 3. Meta de Parada (`10/10` Ciclos Limpos), Cobertura e Mutacao Dinamica

- **Meta de parada:** **`10` ciclos limpos consecutivos (`10/10`)** sem encontrar nenhum erro ou bug novo (visual, de interacao, de acessibilidade ou de console/rede).
- **Gate de Cobertura 100% por Ciclo (Regra Dura):**
  - Cada ciclo analisa **todas as telas e variacoes preparadas de uma vez**.
  - O ciclo so pode ser contabilizado se `telas_vistas == telas_mapeadas` e `variacoes_vistas == variacoes_mapeadas`.
  - Se qualquer tela, modal ou popup falhar por timeout, crash ou navegação incompleta, o ciclo recebe status **`INCOMPLETO`**, **não conta no `10/10`** e exige completar a cobertura antes de ir ao Tribunal dos Trabalhadores.
- **Zera o contador ao achar ou editar:**
  - Qualquer bug novo confirmado (incluindo `console.error` ou `5xx` silencioso) zera imediatamente `clean_streak = 0`.
  - Após corrigir (validando cada edição com *"altera -> ve a tela com foco no local"*), dispara novo ciclo completo com cobertura 100% para reiniciar a contagem rumo a `10/10`.
- **Rotacao Obrigatória de Lentes + Mutacao Dinamica quando Sem Resultados:**
  - Para impedir que o fluxo repita a mesma checagem rasa 10 vezes, **cada ciclo consecutivo rumo ao `10/10` muda dinamicamente o angulo e os dados** (se um ciclo vier zerado sem variar lente/estado, a mutacao e obrigatória no ciclo seguinte antes de validar como limpo):
    1. **Ciclo tipo A (Desktop + Fluxo Padrão):** todas as telas, abas, modais e popups em `1440x900`.
    2. **Ciclo tipo B (Mobile + Touch + Teclado Virtual):** `360x800`, menus recolhidos, scroll horizontal, modais em tela pequena.
    3. **Ciclo tipo C (Dados Extremos e Estados Limite):** nomes/textos gigantes, listas vazias e com 100+ itens, emojis/caracteres especiais, imagens lentas/quebradas.
    4. **Ciclo tipo D (Rede Hostil e Erros):** throttling 3G, erro `500` simulado, offline/reconexao, submissao dupla (double-click).
    5. **Ciclo tipo E (Navegação, Foco, Teclado e Zoom 200%):** `Tab`/`Shift+Tab`/`Esc` em modais, `F5`, botao voltar/avancar do navegador e zoom `200%`.
    6. **Ciclo tipo F (Tema, Contraste e Z-Index Encadeado):** Dark/Light mode, modal abrindo tooltip/dropdown por cima, hover/focus/active.
  - Entre os ciclos, alterne também o título do Advogado RED (*QA Visual -> Designer UI/UX Senior -> Especialista em Acessibilidade -> Pentester de Interface*).
- **Higiene de contexto e Sandbox sem browser:** se o contexto do navegador/agente passar de 60% da janela, `> 15` chamadas ou 2 falhas seguidas, grave `handoff_<ID>.md` e troque por instancia limpa. Se o Sandbox não tiver browser/Playwright disponível, **não aprove visualmente por leitura de código:** registre `PENDENCIA_HUMANA` comprovada.

## 4. Critério de Entrega Final

Encerre como `APROVADO` somente quando `clean_streak == 10/10` com cobertura `100%` verificada por ciclo e zero erros visuais ou de console/rede abertos:

```markdown
# Resultado Caca de Bugs por Tela Renderizada: <APROVADO | PENDENCIA_HUMANA | PARADA_SOLICITADA | TETO_ATINGIDO>

- Snapshot final: `<snap_final | snap_final_vK>`
- Meta alcancada: <resumo do objetivo visual>
- Ciclos completos executados: <total> (sequencia limpa final: <clean_streak>/10, cobertura por ciclo: 100%)
- Lentes e mutacoes aplicadas: <viewports, estados extremos, erros de rede, teclado/zoom, temas>

## Bugs Visuais Corrigidos e Evidencias

- `<ID>` | `<Tela / Modal / Variacao>` | `<Viewport>` | Problema visual: <descricao objetiva> | Foco pos-edicao ("altera -> ve a tela"): <ok> | Filtro Juiz: <aprovado>

## Pendencias Humanas ou Bloqueios (se houver)

- `<ID | Nenhuma>` | `<motivo objetivo e acao requerida>`
```
