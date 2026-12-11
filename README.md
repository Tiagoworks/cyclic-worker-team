# Cyclic Worker Team

**Pare de aceitar código "quase pronto" de uma IA sozinha no mesmo contexto.**

A `cyclic-worker-team` orquestra subagentes isolados com acesso a terminal e browser em um fluxo rigoroso de engenharia: **objetivo refinado antes de editar**, **times Red e Blue de advogados especialistas**, **execução em cópias isoladas (snapshots)** e **verificação real com testes e screenshots no Sandbox**. Quem escreve o código nunca é quem aprova o resultado.

## Por que um contexto único quebra depois do MVP

No protótipo inicial, pedir ajustes soltos em um único chat costuma funcionar. Depois do MVP, dezenas de arquivos, migrations sem downtime, webhooks idempotentes, pipelines RAG multi-tenant e requisitos de lojas passam a competir na mesma janela de contexto. Um ajuste em uma ponta gera regressão silenciosa na outra.

Quando um único agente investiga, planeja, edita e "confirma" que tudo funcionou, ele cai em três armadilhas previsíveis: **bajulação** (aceita premissas ruins do pedido), **viés de confirmação** (aprova o próprio remendo) e **contexto poluído** (logs antigos contaminam novas tentativas).

A `cyclic-worker-team` resolve isso na arquitetura:

1. **Objetivo refinado antes da primeira linha de código:** na Onda 0, o Mapeador levanta os arquivos reais e o orquestrador congela `objetivo_refinado` (`escopo_in`, `escopo_out`, `invariantes`, `metricas_alvo`, `criterio_binario_pronto`) e `blocos_ativos`. Nenhum subagente trabalha no vago.
2. **Separação real de poderes (sem auto-aprovação):**
   - **Mapeador e Auditores (somente leitura):** localizam a causa-raiz com prova (`arquivo:linha`), sem permissão para editar.
   - **Questionador:** faz as perguntas óbvias e incômodas de senso comum antes de qualquer patch (*"Ao apagar a conta, o histórico e os anexos somem de verdade?"*).
   - **Advogado Pré-Edição:** barra planos incompletos, remendos ou colisões de arquivos antes de abrir escrita.
   - **Aplicadores:** editam apenas em diretórios isolados (`work_<dom>/`), fora da árvore principal, em arquivos 100% disjuntos.
   - **Verificador Determinístico:** prova por execução real (build, typecheck, testes, scanners) e, sempre que a edição altera algo visível na tela (layout, redimensionamento, UI, fluxos), renderiza no Sandbox via **Playwright + captura de screenshot** para conferir o resultado real.
   - **Times Red e Blue (Advogados Especialistas no estilo Advogado do Diabo):** advogados com domínio próprio (UX, programação, lógica, segurança, dados) auditam o diff fatiado (`<= 300` linhas/arquivo) sem ler justificativas dos Aplicadores: o **Time Red** percorre todos os pontos provando o que está ruim/quebrado; o **Time Blue** percorre todos os pontos provando o que está sólido e não pode regredir. Nenhum dos dois faz crítica ou elogio vazio.
3. **Snapshots imutáveis fora da árvore Git:** cada onda parte de uma cópia imutável (`snap_{N-1}/`) em diretório temporário (sem sujar `git status`), só promove para `snap_N/` com aprovação dupla (Verificador + Advogado Imparcial) e descarta falhas restaurando o snapshot anterior (teto de 2 rollbacks e 2 ondas corretivas).
4. **Custo controlado e escala adaptativa:** o `SKILL.md` carrega apenas 1 referência por rodada (dentre 24 especialidades pós-MVP), despacha cada subagente com recorte cirúrgico (`<= 300` linhas por diff, sem reler o repositório inteiro), compacta escopos pequenos (`<= 3` arquivos) em **Onda Única**, pula ondas vazias e adapta a escala ao limite do ambiente.

## As 24 frentes especializadas (do código ao pós-MVP em produção)

- **Trilha 1 (Código, Dados, Testes e Operação):** Debug em Ciclos (`workers-debug.md`), Lógica e Regras de Negócio (`workers-logica-e-raciocinio.md`), Fluxos e Integridade (`workers-fluxos-e-integridade.md`), Segurança (`workers-seguranca.md`), Backend e BaaS (`workers-backend.md`), Arquitetura e Refatoração (`workers-arquitetura-e-refatoracao.md`), Atualização de Versões (`workers-atualizacao-versoes.md`), Testes e QA (`workers-testes-e-qa.md`), Performance, Banco e Filas (`workers-performance-e-dados.md`), DevOps e Observabilidade (`workers-devops-e-observabilidade.md`), Pagamentos e Billing (`workers-pagamentos-e-billing.md`) e IA em Produção (`workers-ia-em-producao.md`).
- **Trilha 2 (UI, Frontend e Plataformas):** Acessibilidade WCAG 2.2 AA (`workers-acessibilidade.md`), Responsividade Total (`workers-responsividade-total.md`), Animações 60fps (`workers-animacoes-e-microinteracoes.md`), Identidade Visual e Design System (`workers-identidade-visual-e-design-system.md`), UX Writing e i18n (`workers-ux-writing-e-i18n.md`) e Ports Multi-Plataforma e Lojas (`workers-ports-e-plataformas.md`).
- **Trilha 3 (Conteúdo, Conversão e Conformidade):** SEO Técnico e Local (`workers-seo.md`), Termos e LGPD (`workers-termos-e-privacidade.md`), Conversão e Leads (`workers-conversao-e-leads.md`), Copy e Autoridade (`workers-copy-e-autoridade.md`), Ética Profissional e Conselhos (`workers-etica-profissional-e-conselhos.md`) e Portfólio e Vitrine (`workers-portfolio-e-vitrine.md`).

## Quando não usar

Para edições pontuais de 1 passo sem ciclos de auditoria, geração visual simples, ideação aberta ou perguntas rápidas, use execução direta.

## Como usar

1. **Pré-requisitos:** ambiente/agente com suporte a subagentes isolados, leitura/escrita de arquivos e execução em terminal.
2. **Instalação:** copie a pasta `cyclic-worker-team/` para o diretório de skills do seu ambiente (`.claude/skills/`, `.agents/skills/`, `.github/skills/` ou `.gemini/skills/`) ou importe `cyclic-worker-team.zip` pela aba **Releases**.
3. **Acionamento:** peça uma execução rigorosa em equipe, auditoria em ciclos/ondas ou evolução pós-MVP (ex.: *"Use a cyclic-worker-team para auditar e endurecer a segurança e os webhooks de billing deste app até zerar falhas"*). Na primeira interação, a skill solicita confirmação para disparar subagentes isolados e entrega ao final o artefato/snapshot validado (`snap_final/` ou `snap_final_vK/`) com diff/patch pronto para aplicar no repositório original, relatório de validação do domínio e eventual lista objetiva de `Pendencias Humanas`.

## Autor

Criado por [Tiagoworks](https://github.com/Tiagoworks) sob licença MIT.
