# Referencia: Caca e Correcao de Bugs em Jogos com Controle de PC

Aplique estas regras em conjunto com `SKILL.md` para testar, gravar, diagnosticar e zerar bugs em jogos (Web/HTML5/Canvas, Electron, Godot, Unity, Unreal ou nativos Desktop) usando controle real de PC.

## 1. Principios Inegociaveis

1. **Jogar como usuario real pela janela:** toda acao usa input real (teclado, mouse, gamepad virtual) sobre a janela renderizada do jogo (flags/saves de warp de cena sao permitidos apenas em modo de teste para reproduzir rapidamente o ponto exato do bug).
2. **1 ciclo = todas as cenas, modos e variacoes mapeadas testadas de uma vez:** um ciclo so fecha com **Gate de Cobertura 100%** (`cenas_testadas == cenas_mapeadas` e `modos_testados == modos_mapeados`).
3. **Ordem em 2 estagios (Grupo 1 -> Tribunal dos Trabalhadores como filtro):** Grupo 1 mapeia, joga, grava video/prints/logs e aplica correcoes; Tribunal dos Trabalhadores (Advogados RED e BLUE isolados + Juizes Imparciais) entra **depois** avaliando apenas frames, videos curtos, prints e logs brutos.
4. **Altera -> Joga/Ve a cena com foco no local:** toda correcao no codigo do jogo exige reabrir a cena afetada, executar a sequencia de input do bug e inspecionar print/frames focados na regiao alterada antes da proxima edicao.
5. **Proibido aprovar gameplay ou visual por leitura de codigo:** sem display, browser ou controle de PC funcional no ambiente para rodar o jogo, registre `PENDENCIA_HUMANA` comprovada.

## 2. Forma dos Trabalhadores e Titulos de Foco

- **T1 Mapeador de Cenas e Inputs (leitura):** levanta em `inventario_jogos_pc.md` todas as cenas/fases, menus, HUD, loja, inventario, pausa, save/load, resolucoes e tabela de controles (teclado, mouse, gamepad), congelando a **Meta** e o criterio binario de parada.
- **T2 Questionador de Gameplay e Borda (leitura):** formula perguntas binarias (`SIM/NAO`) antes de testar/editar (ex.: *"Pausar no meio do ataque ou pulo trava o estado do personagem?"*, *"Dar Continue apos Load duplica itens ou corrompe HP?"*, *"Alt+Tab ou troca de resolucao quebra HUD e camera?"*).

### Grupo 1 - Execucao, Controle de PC, Captura e Correcao

- **Jogadores de QA (`QA de Jogos` / `Bug Hunter`):**
  - *Web/Electron/Canvas:* controlam via Playwright (`page.keyboard`, `page.mouse`, inspeção de WebGL/Canvas e `console.error`).
  - *Desktop nativo:* injetam input real no sistema operacional (`SendInput`, `pydirectinput` ou gamepad virtual `vgamepad` no Windows para DirectX/RawInput; `xdotool` ou `ydotool` no Linux).
  - *Conduta de teste:* forcam quinas/bordas de mapa, colisoes, spam de teclas, cancelamento de animacao, pause/inventario durante combate, troca rapida de cena e save/load repetido.
- **Capturadores de Midia e Telemetria:**
  - *Screenshots:* `page.screenshot()` (Playwright), `mss`/DXGI Desktop Duplication (Windows DirectX/Vulkan) ou `scrot`/`maim`/`grim` mirando a janela do jogo (Linux).
  - *Video (modo replay/por cena):* `recordVideo` + `tracing` (Playwright) ou `ffmpeg` (`ddagrab`/`gdigrab` no Windows; `x11grab`/PipeWire no Linux) iniciando por cena e **salvando o arquivo apenas quando houver falha ou suspeita de bug** (descarta se passar).
  - *Extracao inteligente de frames:* usa `ffmpeg` para cruzar o timestamp da anomalia/crash/queda de FPS e extrair **5 a 15 fps nos segundos ao redor da falha** + frames espacados da rodada + logs sincronizados da engine/console.
- **Oraculo `SDET` de Jogo (quando houver codigo/testes):** cria e trava teste de regressao de fisica/estado (`Frozen-Test` + `PBT+EBT`) antes do patch.
- **Corretores (`Programador Senior`):** editam arquivos disjuntos em `work_jogos/` (1 arquivo -> `± 10` linhas + AST; multi-arquivo -> `Best-of-N`), cumprindo *"altera -> joga/ve a cena com foco no local"*.

### Tribunal dos Trabalhadores (Advogados RED e BLUE + Juizes Imparciais) (Pos-Captura e Pos-Edicao)

Entra **somente depois** que o Grupo 1 entregar `cobertura == 100%` e as evidencias brutas (frames extraidos, prints, logs de engine/FPS/console e diff fatiado `<= 300` linhas), sem ler justificativas de quem editou:

- **Advogado RED (`QA de Jogos` / `Reviewer` / `Pentester de Gameplay`):** ataca frames, prints e logs procurando *softlock*, *clipping*, colisao furada, queda de FPS/freeze, texto/HUD cortado, desync, memory leak, crash silencioso e *exploit* de inventario/economia.
- **Advogado BLUE (`Game Designer Senior` / `Programador Senior`):** atua **100% isolado do RED**, defendendo o que esta fluido, responsivo, alinhado e funcional na jogabilidade e no visual para evitar regressoes.
- **Juizes Imparciais + Consolidador:** pesam frames + logs + pareceres isolados de RED e BLUE contra a Meta, validam Diff Gate (`exit 2`, anti-*swallowed errors* e anti-*over-mocking*) e decidem `APROVADO` ou `VETADO`.

## 3. Sequencia Operacional, Parada (`10/10`) e Mutacao Dinamica

1. **Onda 0:** travar Meta -> T1 mapeia cenas/inputs -> T2 questiona bordas -> baseline de build/FPS/logs em `snap_0/`.
2. **Grupo 1 (Captura por Ciclo):** executar roteiro de jogo com controle de PC em lotes cobrindo 100% das cenas/modos -> gravar video/prints/telemetria -> validar **Gate de Cobertura 100%** (faltou cena = `INCOMPLETO`, nao conta).
3. **Tribunal dos Trabalhadores (Filtro):** extrair frames ao redor de anomalias -> enviar evidencias brutas para RED || BLUE isolados -> Juizes decidem.
4. **Correcao (se houver bug):** zera `clean_streak = 0` -> Oraculo `SDET` trava teste (se aplicavel) -> Corretor corrige -> cumpre *"altera -> joga/ve a cena com foco no local"* -> Diff Gate (`exit 2`) -> reinicia ciclo completo.
5. **Parada e Mutacao Dinamica (`10/10` ciclos limpos consecutivos):** cada ciclo consecutivo sem achar bug muda dinamicamente a lente e as condicoes antes de contar como limpo:
   - *Ciclo tipo A (Fluxo Completo):* menu -> gameplay -> combate/acao -> loja/inventario -> pausa -> vitoria/derrota/retry.
   - *Ciclo tipo B (Estresse de Input e Animacao):* spam de teclas, combos rapidos, pause/inventario no frame exato de dano ou transicao.
   - *Ciclo tipo C (Fisica, Colisao e Entidades):* bordas, cantos, camera extrema, muitas entidades/particulas simultaneas e monitoramento de FPS.
   - *Ciclo tipo D (Janela, Resolucao e Foco):* `Alt+Tab`, minimizar/restaurar, troca entre tela cheia/janela e resolucoes Desktop/aspect ratios distintos.
   - *Ciclo tipo E (Estado Sujo e Persistencia):* save/load repetido, reiniciar fase, desconexao de rede/controle e textos longos no HUD.
- **Higiene de contexto:** `1 bug critico = 1 sessao limpa`; ao atingir 60% da janela, `> 15` chamadas ou 2 falhas seguidas, gravar `handoff_<ID>.md` e reiniciar instancia limpa.

## 4. Criterio de Entrega Final

```markdown
# Resultado Jogos com Controle de PC: <APROVADO | PENDENCIA_HUMANA | PARADA_SOLICITADA | TETO_ATINGIDO>

- Snapshot final: `<snap_final | snap_final_vK>`
- Meta alcancada: <resumo do objetivo no jogo>
- Ciclos completos executados: <total> (sequencia limpa final: <clean_streak>/10, cobertura por ciclo: 100%)
- Midia e telemetria: <prints focados, videos de falha/validacao, frames analisados, FPS/console>

## Bugs Corrigidos e Evidencias

- `<ID>` | `<Cena / Modo>` | `<Input / Reproducao>` | Problema: <descricao> | Frame/Print pos-edicao: <ok> | Filtro Juiz: <aprovado>

## Pendencias Humanas ou Bloqueios (se houver)

- `<ID | Nenhuma>` | `<motivo objetivo e acao requerida>`
```
