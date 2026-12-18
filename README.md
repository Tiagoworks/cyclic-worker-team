# Cyclic Worker Team (Equipe Cíclica de Trabalhadores)

**Pare de depender de uma IA sozinha no mesmo contexto para tarefas complexas.**

A `cyclic-worker-team` é uma **Skill Agent** puramente agêntica (padrão aberto `SKILL.md`, em português do Brasil), otimizada para economia de janela de contexto com carregamento progressivo cujo único objetivo é **orquestrar trabalhadores em equipe para chegar a um resultado concreto (meta)**, sem limitar você a um único domínio. Ela não existe para ensinar conteúdo teórico à IA, mas para organizar execução, separação de papéis, isolamento e verificação até atingir a meta definida.

**Tipo:** Skill Agent (opera em etapas obrigatórias com gates de validação e carregamento progressivo de referências para economizar janela de contexto).

## Como ativar

Você pode acionar naturalmente em qualquer tarefa que precise de equipe até zerar falhas ou concluir uma entrega exigente, usando frases como:

- *"use os trabalhadores"*, *"chama os trabalhadores"*, *"bota os trabalhadores"*
- *"use os workers"*, *"chama os workers"*, *"bota os workers"*, *"tribunal dos trabalhadores"*, *"tribunal dos workers"*
- *"revisa tudo do app"*, *"caça todos os bugs"*, *"caça bugs na tela"*, *"chama os advogados e o juiz"*

Quando existir uma referência especializada em `references/` para a sua tarefa, a skill carrega essa referência; quando não existir, executa o **Fluxo Genérico Universal** sem travas de domínio.

## Como o motor funciona

1. **Meta ambiciosa e régua implacável na entrada:** toda execução começa travando o **resultado esperado** no padrão máximo de qualidade dentro do escopo (postura crítica, rigorosa, criteriosa, meticulosa, minuciosa, perfeccionista e intransigente, sem aceitar 'bom o bastante') e a condição binária que define quando os trabalhadores devem parar.
2. **Ordem em 2 estágios (Grupo 1 -> Tribunal dos Trabalhadores como filtro):**
   - **Grupo 1 (Exploração / Preparação / Execução):** mapeia o escopo, levanta evidências ou executa alterações em cópias isoladas (`work_<dom>/`), fora da árvore principal.
   - **Tribunal dos Trabalhadores (Advogados RED/BLUE + Juízes):** entra depois do Grupo 1 com **Advogados do Diabo RED e BLUE isolados entre si** e **Juízes Imparciais** avaliando apenas as provas brutas.
3. **Papéis puros de RED e BLUE + Títulos Especialistas:**
   - **BLUE (Advogado do Diabo de Defesa):** defende tudo mostrando e provando os pontos bons, fortes e que devem ser preservados.
   - **RED (Advogado do Diabo de Ataque):** ataca tudo mostrando e provando o que está ruim, frágil, arriscado ou quebrado.
   - **Segundo chapéu (Título de Foco):** além de serem Advogados do Diabo ou executores, recebem títulos específicos da missão como **QA**, **Reviewer**, **Pentester**, **Bug Hunter**, **Red Teamer**, **SDET** (Oráculo de testes), **Programador Sênior**, **QA Visual** ou **Designer UI/UX Sênior**.
4. **Mutação dinâmica contra busca vazia:** se uma rodada voltar sem resultados antes de provar a meta, a equipe muda dinamicamente recorte, dados/estados extremos, ferramentas determinísticas, fronteiras entre camadas e títulos de foco antes de aceitar o ciclo como limpo.
5. **Regra visual obrigatória ("altera -> vê a tela"):** em qualquer correção visível na interface, o executor renderiza no Sandbox imediatamente após editar e inspeciona o screenshot com foco exato no local alterado antes de seguir para a próxima edição.
6. **Zero duplicação e eficiência de tokens:** posse disjunta + *Claim-Lock* já na exploração (`Pending -> In Progress -> Completed`), perguntas fechadas com lista exata de alvos e teto rígido de saída, projeção filtrada do `ledger.md` (em vez de despejar tudo para todos) e regra clara de quando paralelizar subagentes vs. resolver direto.
7. **Snapshots imutáveis e higiene de contexto:** edições acontecem em `work_<dom>/` a partir de `snap_{N-1}/`, promovendo para `snap_N/` e `snap_final/` apenas com aprovação dupla (verificação determinística + Juiz). Ao bater 60% da janela de contexto, `> 15` chamadas ou 2 falhas seguidas, o trabalhador grava `handoff_<ID>.md` e passa o bastão para uma instância limpa.

## As 26 frentes especializadas (`references/` e `references/sub/`)

- **Trilha 1 (Código, Dados, Testes e Operação):** Debug em Ciclos e Tribunal Adversarial (`workers-debug.md`), Caça de Bugs por Tela Renderizada (`workers-bugs-visuais.md`), Lógica e Regras de Negócio (`workers-logica-e-raciocinio.md`), Fluxos e Integridade (`workers-fluxos-e-integridade.md`), Segurança (`workers-seguranca.md`), Backend e BaaS (`workers-backend.md`), Arquitetura e Refatoração (`workers-arquitetura-e-refatoracao.md`), Atualização de Versões (`sub/workers-atualizacao-versoes.md`), Testes e QA (`workers-testes-e-qa.md`), Performance, Banco e Filas (`sub/workers-performance-e-dados.md`), DevOps e Observabilidade (`sub/workers-devops-e-observabilidade.md`), Pagamentos e Billing (`sub/workers-pagamentos-e-billing.md`) e IA em Produção (`sub/workers-ia-em-producao.md`).
- **Trilha 2 (UI, Frontend e Plataformas):** Acessibilidade WCAG 2.2 AA (`sub/workers-acessibilidade.md`), Responsividade Total (`sub/workers-responsividade-total.md`), Animações 60fps (`sub/workers-animacoes-e-microinteracoes.md`), Identidade Visual e Design System (`sub/workers-identidade-visual-e-design-system.md`), UX Writing e i18n (`sub/workers-ux-writing-e-i18n.md`), Ports Multi-Plataforma e Lojas (`sub/workers-ports-e-plataformas.md`) e Jogos com Controle de PC (`sub/workers-jogos-pc.md`).
- **Trilha 3 (Conteúdo, Conversão e Conformidade):** SEO Técnico e Local (`sub/workers-seo.md`), Termos e LGPD (`sub/workers-termos-e-privacidade.md`), Conversão e Leads (`sub/workers-conversao-e-leads.md`), Copy e Autoridade (`sub/workers-copy-e-autoridade.md`), Ética Profissional e Conselhos (`sub/workers-etica-profissional-e-conselhos.md`) e Portfólio e Vitrine (`sub/workers-portfolio-e-vitrine.md`).

## Destaques das trilhas de Debug e Tela Renderizada

- **Debug em código (`workers-debug.md`):** inclui modo cirúrgico (`± 10` linhas + AST) para bug de 1 arquivo, **Protocolo de Tribunal Adversarial Cego** (10 ciclos acumulativos RED x 10 ciclos acumulativos BLUE isolados + 10 Juízes simultâneos por convergência), gatilho `debug(5)` para PDB/DAP, Oráculo **SDET** (`Frozen-Test` + `PBT + EBT`), Diff Gate contra *swallowed errors* e *over-mocking* e segunda opinião *cross-model* sem poder de veto sobre bugs reais.
- **Jogos com controle de PC (`sub/workers-jogos-pc.md`):** joga pela janela real (Playwright/WebGL ou `SendInput`/`pydirectinput`/`vgamepad`/`xdotool`), grava vídeo por cena com `ffmpeg` (salvando só na falha), extrai frames ao redor do erro, passa pelo Tribunal dos Trabalhadores (RED/BLUE + Juízes) e exige `10/10` ciclos limpos com cobertura 100%.
- **Caça 100% por tela renderizada (`workers-bugs-visuais.md`):** abre todas as telas, rotas, modais, popups, drawers, abas e formulários em Desktop e Mobile como usuário real acessível, exige **Gate de Cobertura 100%** por ciclo (se faltar tela, marca `INCOMPLETO` e não conta), filtra tudo pelo Tribunal dos Trabalhadores (RED/BLUE + Juízes) e só para após **10 ciclos limpos consecutivos (`10/10`)** com rotação forçada de lentes e dados extremos.

## Estrutura do repositório

```text
cyclic-worker-team/
├── SKILL.md
├── README.md
├── LICENSE
└── references/
    ├── (8 arquivos centrais mais frequentes)
    └── sub/
        └── (18 arquivos especializados sob demanda)
```

## Licença

MIT. Consulte `LICENSE`.
