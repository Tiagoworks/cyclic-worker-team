# Referência: Atualização Total de Versões (Mais Recente Estavel)

Execute este fluxo sempre que a tarefa envolver atualizar dependências, lockfiles, runtimes, containers, CI/CD, SDKs mobile ou versões de APIs/modelos fixadas em código para a versão estavel mais recente.

**Redirecionamentos criticos:** bugs não causados por upgrade -> `workers-debug.md`; vulnerabilidades/hardening -> `workers-seguranca.md`.

## 1. Escopo Obrigatório de Itens Versionados

Mapeie todos os itens abaixo presentes no repositorio:

- **Dependências:** diretas, opcionais, peer e de desenvolvimento (`package.json`, `pyproject.toml`, `requirements*.txt`, `Pipfile`, `go.mod`, `Cargo.toml`, `pom.xml`, `build.gradle*`, `libs.versions.toml`, `Gemfile`, `composer.json`, `*.csproj`, `Directory.Packages.props`, `pubspec.yaml`).
- **Lockfiles:** `package-lock.json`, `pnpm-lock.yaml`, `yarn.lock`, `bun.lock*`, `poetry.lock`, `uv.lock`, `Cargo.lock`, `go.sum`, `Gemfile.lock`, `composer.lock`, `Podfile.lock`, `Package.resolved`, `pubspec.lock`.
- **Runtimes e toolchains:** `.nvmrc`, `.node-version`, `.python-version`, `.ruby-version`, `.tool-versions`, `mise.toml`, `rust-toolchain.toml`, `global.json`, `.sdkmanrc`, campos `engines`/`packageManager`, diretiva `go`.
- **Containers:** `Dockerfile*`, `docker-compose*.yml`, `.devcontainer/devcontainer.json`, imagens `FROM` e binarios versionados em `RUN`.
- **CI/CD e infraestrutura:** `.github/workflows/*.yml`, composite actions (`uses:`), `.gitlab-ci.yml`, `.circleci/config.yml`, runners, Terraform, Helm e Kubernetes.
- **Mobile Android e iOS:** `gradle-wrapper.properties`, AGP, Kotlin, `compileSdk`, `targetSdk`, `ndkVersion`, `buildToolsVersion`, `Podfile`, `project.pbxproj`, `SWIFT_VERSION`, `Package.swift`, `Fastfile`, `app.json`, `app.config.*`.
- **SDKs, CLIs e tooling:** Firebase, AWS, GCP, Azure, Stripe, Supabase, Prisma, Drizzle, Sentry, Playwright, Cypress, TypeScript, linters, formatadores e bundlers.
- **APIs e modelos no código:** rotas `/v1/`, `/v2/`, headers `Api-Version`, `Stripe-Version`, `anthropic-version`, webhooks versionados, schemas OpenAPI/GraphQL e IDs de modelos de IA.

**Exceção obrigatória para pisos de compatibilidade:** mantenha `minSdk`, `IPHONEOS_DEPLOYMENT_TARGET` e pisos minimos de `engines` inalterados por padrao. Se uma dependência mais recente exigir elevacao de piso, não eleve o piso automaticamente: mantenha a dependência na maior versão estavel compatível com o piso atual e registre a elevacao exigida como pendencia humana para aprovacao antes do corte de dispositivos ou runtimes suportados.

## 2. Politica de Versão Alvo e Pinning Imutavel

- Consulte ao vivo o registro oficial ou CLI de cada ecossistema (`npm view <pkg> dist-tags.latest`, API PyPI, Maven Central, crates.io, `go list -m -u`, `flutter pub outdated`, Docker Hub, GitHub Releases API, documentação oficial de API/SDK). Proibido inferir, estimar ou reaproveitar nomes de pacotes ou versões da memoria (bloqueio contra slopsquatting).
- Valide a existencia real do pacote e descarte toda versão marcada como `yanked` ou deprecada no registro oficial.
- Selecione exclusivamente a versão estavel (GA) mais recente, aplicando filtro estrito de pre-release por ecossistema:
  - SemVer: rejeite `-alpha`, `-beta`, `-rc`, `-canary`, `-nightly`, `-preview`, `-next`, `-experimental`, `-pre`, `-insiders`.
  - PyPI (PEP 440): rejeite identificadores `dev`, `a`/`alpha`, `b`/`beta`, `rc`/`c`.
  - Maven/Gradle: rejeite `-SNAPSHOT`, `-M<n>`, `-RC<n>`, `alpha<n>`, `beta<n>`.
  - Docker: rejeite tags mutaveis ou instaveis (`:latest`, `:canary`, `:next`, `:edge`).
- Fixe referências imutaveis em CI e containers:
  - GitHub Actions: fixe por SHA completo de 40 caracteres com comentario da tag estavel (`uses: owner/repo@<sha-40> # vX.Y.Z`), verificando que o commit pertence ao repositorio oficial.
  - Docker: fixe por tag semantica + digest (`FROM imagem:X.Y.Z@sha256:<digest>`).

## 3. Trabalhadores (Escala Base de 10 Subagentes)

Herdam integralmente o Envelope Autocontido, os Contratos de Saída e a Escala Adaptativa da Seção 3 de `SKILL.md` (definindo `objetivo_refinado` e `blocos_ativos` no Trabalhador 1).

1. **Trabalhador 1 - Mapeador de Inventario (somente leitura):**
   - Entrada: `snap_0/`.
   - Saída: `inventario_versoes.md` com `ID | Item | Categoria | Arquivo:Linha | Versao Atual`.
2. **Trabalhador 2 - Consultor de Registros (somente leitura + consulta ao vivo):**
   - Entrada: `inventario_versoes.md`.
   - Saída: `alvo_estavel.md` com `ID | Item | Versao Atual | Mais Recente Estavel | Salto (patch/minor/major/pin/runtime/api) | Fonte Oficial | Data`. Rejeita pre-releases e versões `yanked`.
3. **Trabalhador 3 - Analisador de Breaking Changes (somente leitura + pesquisa oficial):**
   - Entrada: `alvo_estavel.md` (itens `major`, `runtime`, `targetSdk` e `api`) + `snap_{N-1}/`.
   - Saída: `plano_migracao.md` mapeando cada breaking change oficial, codemod disponível e `arquivo:linha` afetado no repositorio.
4. **Trabalhador 4 - Tribunal dos Trabalhadores Pre-Upgrade (Advogados RED e BLUE isolados + Juiz Imparcial, somente leitura):**
   - Entrada: `alvo_estavel.md`, `plano_migracao.md` e plano da onda atual.
   - Saída: BLUE (*Arquiteto de Dependências* / *Engenheiro de Release*) e RED (*Reviewer de Compatibilidade* / *QA de Dependências*) atuam isolados; o Juiz Imparcial emite `APROVADO` ou `VETADO` com prova técnica (conflito de peer dependency, matriz runtime/compilador/AGP/Gradle/JDK, pre-release ou tag mutavel não pinada).
5. **Trabalhador 5 - Aplicador de Infraestrutura e Runtimes (escrita isolada em `work_upgrade/`):**
   - Entrada: onda aprovada de runtimes, Docker, CI/CD e configuracoes de build mobile.
   - Saída: manifestos/workflows/Dockerfiles atualizados com pinning imutavel.
6. **Trabalhador 6 - Aplicador de Dependências e Lockfiles (escrita isolada em `work_upgrade/`):**
   - Entrada: onda aprovada de dependências (escopo e manifestos compartilhados estritamente disjuntos de T5 e T7 na mesma onda).
   - Saída: manifestos atualizados e lockfiles regenerados de forma limpa pelo gerenciador oficial.
7. **Trabalhador 7 - Aplicador de Código e APIs (escrita isolada em `work_upgrade/`):**
   - Entrada: `plano_migracao.md` e onda aprovada de migração de código, APIs externas e modelos.
   - Saída: código e testes migrados usando codemods e guias oficiais, sem atalhos proibidos.
8. **Trabalhador 8 - Verificador de Build, Release e Testes (execução deterministica):**
   - Entrada: `work_upgrade/` (ou `snap_0/` na Onda 0; `snap_final/` ou `snap_final_vK/` na passagem final) e `baseline_onda0.md` (nas Ondas 1 a 6 e passagem final).
   - Saída: `baseline_onda0.md` (na Onda 0) ou `validacao_onda.md` (nas Ondas 1 a 6) com comandos exatos, exit codes e logs brutos de: instalação travada, typecheck, lint (incluindo `NewApi` no Android e avisos de deprecacao), testes unitarios/integracao, build de **RELEASE** (R8/ProGuard, archive iOS ou imagem Docker final) e smoke test nos fluxos criticos.
9. **Trabalhador 9 - Tribunal dos Trabalhadores Pos-Upgrade (Advogados RED e BLUE isolados + Juiz Imparcial, somente leitura):**
   - Entrada exclusiva: diff real (`snap_{N-1}` vs `work_upgrade` por onda, ou `snap_0` vs `snap_final` (ou `snap_final_vK` mais recente) na passagem final), resumo deterministico de lockfiles gerado pelo Trabalhador 8 (<= 80 linhas: registries alterados, singletons duplicados, pre-releases e delta de pacotes), `alvo_estavel.md`, escopo da onda atual, `plano_migracao.md`, `baseline_onda0.md`, `validacao_onda.md` e o registro factual de bloqueios upstream e pendencias humanas (apenas logs brutos, matrizes e URLs oficiais). Proibido ler explicacoes, justificativas ou resumos dos Trabalhadores 5, 6 e 7.
   - Saída: BLUE (*Programador Senior* / *Engenheiro de Release*) e RED (*Reviewer* / *QA*) avaliam em isolamento; o Juiz Imparcial emite `APROVADO` ou `VETADO` com prova de linha/log para qualquer atalho proibido, registry inesperado, singleton duplicado, pre-release, downgrade silencioso, teste enfraquecido ou item omitido sem bloqueio/pendencia comprovada.
10. **Trabalhador 10 - Auditor de Inventario Final (somente leitura):**
    - Entrada: ultimo snapshot final promovido (`snap_final/` ou `snap_final_vK/`), `inventario_versoes.md`, `alvo_estavel.md` e registro factual de bloqueios upstream e pendencias humanas (breaking changes não documentados, pisos de compatibilidade e credenciais).
    - Saída: confirmacao de cobertura de 100% do inventario e veredito final do dominio.

## 4. Fluxo em Ondas, Rollback e Bloqueio de Atalhos

Execute a Onda 0 em `snap_0/` e depois as Ondas 1 a 6 nesta ordem (invertendo ou adiantando Onda 2/3 antes da Onda 1 quando uma dependência exigir piso de runtime ou toolchain mais novo), promovendo `work_upgrade/` para `snap_N/` em cada onda de atualização apenas após aprovacao simultanea dos Trabalhadores 8 e 9:

0. **Onda 0 - Baseline Obrigatório:** execute o Trabalhador 1 (`inventario_versoes.md`), o Trabalhador 2 (`alvo_estavel.md`), a auditoria anti-bajulacao/questionamento de premissas do pedido (`SKILL.md` Seção 5) via Trabalhadores 1 e 4 sobre `snap_0/` (ex.: conflito de pedido com piso `minSdk`/runtime travado) e o Trabalhador 8 diretamente em `snap_0/` (`baseline_onda0.md`: instalação travada, typecheck, lint, testes, build de RELEASE e smoke test) sem criar `work_upgrade/` nem promover snapshot. Se houver falhas pre-existentes, registre-as em `baseline_onda0.md` como linha de corte explicita antes de alterar qualquer versao.
1. **Onda 1 - Patches e Minors Agrupados:** atualize patches e minors (incluindo correcoes de CVE), agrupando pacotes da mesma familia/monorepo (ex.: `@babel/*`, `react` + `react-dom`, plugins de lint).
2. **Onda 2 - Runtimes, Docker e CI/CD:** atualize Node/Python/JDK/Go/Rust, imagens Docker com `@sha256:...` e GitHub Actions com `@<sha-40> # vX.Y.Z`.
3. **Onda 3 - Tooling de Build, Lint e Testes:** atualize compiladores, bundlers, linters, formatadores, frameworks de teste e AGP/Gradle/Xcode.
4. **Onda 4 - Majors de Dependências (1 Major por Vez):** atualize exatamente **1 major contiguo por salto** (`v1 -> v2 -> v3`, proibido pular majors intermediarios), rodando codemods e guias oficiais com validação completa entre cada salto.
5. **Onda 5 - `targetSdk` Android (Onda Dedicada):** atualize `targetSdk` isolado de bumps de bibliotecas, validando mudanças comportamentais de sistema e build release com R8/ProGuard.
6. **Onda 6 - APIs Externas, Webhooks e Modelos no Código (Onda Dedicada):** atualize headers/versoes de API (ex.: Stripe, webhooks, billing) e IDs de modelos de IA validando payloads e contratos de integracao.

### Sequência por Onda, Rollback e Passagem Final

Siga a Sequência Padrão, Onda Única (`<= 3` arquivos), Pulo de Onda Vazia, Teto de 2 Rollbacks por onda e Teto de 2 Ondas Corretivas (`snap_final_vK/`) da Seção 4 de `SKILL.md`. Na ultima onda aplicavel e em eventual Onda Corretiva, valide 100% dos gates de build, testes e segurança do dominio.

- **Passagem final (Trabalhadores 8, 9 e 10):** após promover a ultima onda aplicavel para `snap_final/` bit-a-bit, reaproveite `validacao_onda.md` da ultima onda e dispare o Trabalhador 9 (diff `snap_0` vs `snap_final/` em revisão imparcial) e o Trabalhador 10 (em eventual Onda Corretiva `snap_final_vK/`, reexecute T8 antes de T9 e T10). Se o Trabalhador 8 falhar, o Trabalhador 9 vetar ou o Trabalhador 10 apontar item omitido sem bloqueio/pendencia comprovada, abra uma onda corretiva derivada do ultimo snapshot final válido (`snap_final/` ou `snap_final_v{K-1}/`), submeta ao Trabalhador 4 antes de editar em `work_upgrade/`, promova para `snap_final_vK/` (preservando `snap_final/` imutavel e usando o `snap_final_vK/` mais recente na nova Passagem Final) após aprovacao de 8 e 9 e repita a passagem final de 8, 9 e 10 até obter 1 passagem limpa sem edicoes pendentes.

### Regras de Lockfiles e Atalhos Proibidos

Vete imediatamente qualquer onda que viole um dos itens abaixo:

- Editar manualmente ou deletar lockfile para destravar resolucao.
- Executar `pod update` global ou apagar `Podfile.lock` (use `pod update <Pod>` localmente e `pod install` no CI).
- Instalar sem modo travado no CI (exija `npm ci`, `pnpm install --frozen-lockfile`, `cargo build --locked`, `pod install` ou equivalente).
- Introduzir registry/fonte inesperada ou duplicacao silenciosa de singletons (ex.: duas versões de `react` ou `graphql`) no diff do lockfile.
- Usar `--force`, `--legacy-peer-deps`, `--ignore-engines`, `--no-strict-peer-dependencies`, `--skip-integrity-check` ou `overrides`/`resolutions` para mascarar conflito não resolvido.
- Adicionar `@ts-ignore`, `@ts-nocheck`, `@ts-expect-error` sem teste negativo pre-existente, cast para `any`, `eslint-disable`, `biome-ignore`, `# type: ignore`, `# noqa`, `@SuppressLint("NewApi")` ou afrouxar regras em `tsconfig.json`/linter.
- Desativar testes (`skip`, `xit`, `@pytest.mark.skip`, `@Ignore`), remover assercoes, usar `--no-verify` ou `|| true` em comandos de validacao.

### Bloqueio Upstream Factual

Declare bloqueio upstream apenas quando a versão estavel mais recente conflitar comprovadamente com outra dependência ja na versão estavel mais recente ou requisito imutavel de plataforma, sem release estavel upstream que resolva:

- Atualize o item até a maior versão estavel compatível disponível hoje.
- Registre obrigatoriamente: item, versão inicial, maior versão compatível aplicada, versão mais recente bloqueada, erro bruto ou matriz oficial e URL oficial da issue/release upstream.

## 5. Critérios de Conclusao do Dominio

Encerre com um dos dois estados de dominio abaixo (interrupcao manual e teto global seguem as regras do orquestrador em `SKILL.md`):

- **APROVADO:** 100% dos itens de `inventario_versoes.md` estao na versão estavel mais recente confirmada ao vivo, todos os lockfiles estao integros, zero atalhos proibidos, validacoes de release/testes/smoke verdes (ou sem nenhuma regressao em relação a linha de corte registrada em `baseline_onda0.md`) e 1 passagem final limpa sobre `<snap_final | snap_final_vK>` sem edicoes pendentes (reaproveitando `validacao_onda.md` + T9/T10 na promocao bit-a-bit de `snap_final/`, conforme `SKILL.md` Seção 4).
- **PRONTO_COM_PENDENCIAS_HUMANAS:** todos os itens atualizaveis estao na versão estavel mais recente e validados sem regressoes em relação a linha de corte de `baseline_onda0.md` (incluindo passagem final limpa dos Trabalhadores 8, 9 e 10), restando exclusivamente bloqueios upstream comprovados, breaking changes não documentados escalados ou elevacao de pisos de compatibilidade (`minSdk` / `IPHONEOS_DEPLOYMENT_TARGET` / pisos minimos de `engines`) ou credenciais que exijam decisão humana.

## 6. Formato Obrigatório de Entrega

```markdown
# Resultado Atualizacao de Versoes: <APROVADO | PRONTO_COM_PENDENCIAS_HUMANAS>

- Snapshot final: `<snap_final | snap_final_vK>`
- Data das consultas ao vivo: <YYYY-MM-DD>
- Passagem final imparcial (Trabalhadores 8, 9 e 10): <LIMPA>

## Inventario Consolidado

| Item | Categoria | Arquivo | Versao Inicial | Versao Aplicada | Mais Recente Estavel | Salto | Status | Fonte |
|---|---|---|---|---|---|---|---|---|

## Ondas Executadas e Rollbacks

- Onda <N>: <itens> | Compatibilidade (T4): <APROVADO/VETADO> | Pos-Upgrade (T9): <APROVADO/VETADO> | Rollback: <Nao / Sim + motivo>

## Evidencias de Validacao (RELEASE + Testes + Smoke)

- `<comando>` -> exit `<codigo>` | resumo objetivo

## Bloqueios Upstream e Pendencias Humanas

- `<Item>` | Aplicada: `<X>` | Bloqueada: `<Y>` | Prova/URL: `<link ou erro>` | Acao humana: `<decisao necessaria>`
```
