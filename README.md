# Cyclic Worker Team

**Pare de aceitar código "quase pronto" de uma IA sozinha no mesmo contexto.**

A `cyclic-worker-team` é uma **Agent Skill** em português do Brasil (padrão aberto `SKILL.md`) que orquestra subagentes isolados com acesso a terminal e browser para auditar, depurar e deixar projetos existentes prontos para produção. O fluxo segue quatro travas reais de engenharia: objetivo refinado antes de tocar no código, times Red e Blue de advogados especialistas, edição em cópias isoladas (snapshots) e verificação prática com testes e screenshots no Sandbox. Quem escreve o código nunca é quem aprova o resultado.

## Por que um contexto único quebra depois do MVP

No protótipo inicial, pedir ajustes soltos em um único chat costuma dar conta. Depois do MVP, a conta muda: dezenas de arquivos, migrations sem downtime, webhooks idempotentes, pipelines RAG multi-tenant e requisitos de lojas passam a disputar a mesma janela de contexto. Um conserto em uma ponta quebra outra sem avisar.

Quando o mesmo agente investiga, planeja, edita e "confirma" que tudo funcionou, ele escorrega em três falhas recorrentes: aceita premissas ruins do pedido por bajulação, aprova o próprio remendo por viés de confirmação e mistura logs antigos com novas tentativas até perder o fio da causa-raiz.

## Como a skill resolve isso na arquitetura

1. **Objetivo refinado antes da primeira linha de código:** na Onda 0, o Mapeador levanta os arquivos reais e o orquestrador congela `objetivo_refinado` (`escopo_in`, `escopo_out`, `invariantes`, `metricas_alvo`, `criterio_binario_pronto`) e `blocos_ativos`. Nenhum subagente trabalha no escuro.
2. **Separação real de poderes (sem auto-aprovação):**
   - **Mapeador e Auditores (somente leitura):** apontam a causa-raiz com prova (`arquivo:linha`), sem permissão para editar.
   - **Questionador:** faz as perguntas diretas e incômodas de senso comum antes de qualquer patch (*"Ao apagar a conta, o histórico e os anexos somem de verdade?"*).
   - **Advogado Pré-Edição:** barra planos incompletos, remendos e colisões de arquivos antes de abrir escrita.
   - **Aplicadores:** editam apenas em diretórios isolados (`work_<dom>/`), fora da árvore principal, em arquivos 100% disjuntos.
   - **Verificador Determinístico:** prova por execução real (build, typecheck, testes e scanners). Quando a mudança afeta algo visível na tela (layout, redimensionamento, UI ou fluxos), renderiza no Sandbox via **Playwright com captura de screenshot** para conferir o resultado real.
   - **Times Red e Blue (Advogados Especialistas):** auditam o diff fatiado (`<= 300` linhas por arquivo) sem ler justificativas dos Aplicadores. O **Time Red** percorre todos os pontos provando o que está ruim ou quebrado; o **Time Blue** percorre todos os pontos provando o que está sólido e não pode regredir. Nenhum dos dois faz crítica genérica nem elogio vazio.
3. **Snapshots imutáveis fora da árvore Git:** cada onda parte de uma cópia imutável (`snap_{N-1}/`) em diretório temporário, sem sujar o `git status`. A promoção para `snap_N/` exige aprovação dupla (Verificador + Advogado Imparcial), e qualquer falha restaura o snapshot anterior (com teto de 2 rollbacks e 2 ondas corretivas).
4. **Custo controlado e escala adaptativa:** o `SKILL.md` carrega apenas 1 referência por rodada (entre 24 especialidades pós-MVP), despacha cada subagente com recorte fatiado (`<= 300` linhas por diff, sem reler o repositório inteiro), compacta escopos pequenos (`<= 3` arquivos) em **Onda Única**, pula ondas vazias e ajusta a escala ao limite do ambiente.

## As 24 frentes especializadas (do código ao pós-MVP)

- **Trilha 1 (Código, Dados, Testes e Operação):** Debug em Ciclos (`workers-debug.md`), Lógica e Regras de Negócio (`workers-logica-e-raciocinio.md`), Fluxos e Integridade (`workers-fluxos-e-integridade.md`), Segurança (`workers-seguranca.md`), Backend e BaaS (`workers-backend.md`), Arquitetura e Refatoração (`workers-arquitetura-e-refatoracao.md`), Atualização de Versões (`workers-atualizacao-versoes.md`), Testes e QA (`workers-testes-e-qa.md`), Performance, Banco e Filas (`workers-performance-e-dados.md`), DevOps e Observabilidade (`workers-devops-e-observabilidade.md`), Pagamentos e Billing (`workers-pagamentos-e-billing.md`) e IA em Produção (`workers-ia-em-producao.md`).
- **Trilha 2 (UI, Frontend e Plataformas):** Acessibilidade WCAG 2.2 AA (`workers-acessibilidade.md`), Responsividade Total (`workers-responsividade-total.md`), Animações 60fps (`workers-animacoes-e-microinteracoes.md`), Identidade Visual e Design System (`workers-identidade-visual-e-design-system.md`), UX Writing e i18n (`workers-ux-writing-e-i18n.md`) e Ports Multi-Plataforma e Lojas (`workers-ports-e-plataformas.md`).
- **Trilha 3 (Conteúdo, Conversão e Conformidade):** SEO Técnico e Local (`workers-seo.md`), Termos e LGPD (`workers-termos-e-privacidade.md`), Conversão e Leads (`workers-conversao-e-leads.md`), Copy e Autoridade (`workers-copy-e-autoridade.md`), Ética Profissional e Conselhos (`workers-etica-profissional-e-conselhos.md`) e Portfólio e Vitrine (`workers-portfolio-e-vitrine.md`).

## Quando não usar

Para construir um backend ou gateway de pagamento do zero, use `construir-backend-e-apis`. Para edições pontuais de um passo, geração visual simples, ideação aberta ou perguntas rápidas, use execução direta.

## Estrutura da skill

```text
cyclic-worker-team/
├── SKILL.md
├── README.md
├── LICENSE
└── references/
    ├── workers-acessibilidade.md
    ├── workers-animacoes-e-microinteracoes.md
    ├── workers-arquitetura-e-refatoracao.md
    ├── workers-atualizacao-versoes.md
    ├── workers-backend.md
    ├── workers-conversao-e-leads.md
    ├── workers-copy-e-autoridade.md
    ├── workers-debug.md
    ├── workers-devops-e-observabilidade.md
    ├── workers-etica-profissional-e-conselhos.md
    ├── workers-fluxos-e-integridade.md
    ├── workers-ia-em-producao.md
    ├── workers-identidade-visual-e-design-system.md
    ├── workers-logica-e-raciocinio.md
    ├── workers-pagamentos-e-billing.md
    ├── workers-performance-e-dados.md
    ├── workers-portfolio-e-vitrine.md
    ├── workers-ports-e-plataformas.md
    ├── workers-responsividade-total.md
    ├── workers-seguranca.md
    ├── workers-seo.md
    ├── workers-termos-e-privacidade.md
    ├── workers-testes-e-qa.md
    └── workers-ux-writing-e-i18n.md
```

## Instalação e uso

Exige um ambiente ou agente com suporte a subagentes isolados, leitura e escrita de arquivos e execução em terminal. Baixe `cyclic-worker-team.zip` na aba Releases e importe pela interface de skills, ou copie a pasta `cyclic-worker-team/` para o diretório de skills do seu agente:

- **Chats e apps com suporte a Agent Skills (upload do `.zip`):** Claude (Claude.ai), Gemini (web e Chrome), ChatGPT (planos com Skills) e Grok Build
- **Claude Code:** `~/.claude/skills/cyclic-worker-team` ou `.claude/skills/cyclic-worker-team`
- **Google Antigravity, Codex, Grok Build, OpenCode, Roo Code e padrão aberto:** `.agents/skills/cyclic-worker-team`
- **Cursor:** `.cursor/skills/cyclic-worker-team`
- **GitHub Copilot e VS Code:** `.github/skills/cyclic-worker-team`
- **Gemini CLI:** `~/.gemini/skills/cyclic-worker-team` ou `.gemini/skills/cyclic-worker-team`

Para acionar, peça uma auditoria em ciclos ou endurecimento pós-MVP (ex.: *"Use a cyclic-worker-team para auditar e endurecer a segurança e os webhooks de billing deste app até zerar falhas"*). Na primeira interação, a skill pede sua confirmação para disparar subagentes isolados e, no fim, entrega o snapshot validado (`snap_final/` ou `snap_final_vK/`) com diff pronto para aplicar, relatório de validação e lista objetiva de pendências humanas se houver alguma.

## Licença

Distribuído sob a licença MIT por [Tiagoworks](https://github.com/Tiagoworks). Consulte [LICENSE](LICENSE).
