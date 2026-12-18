# Referência: Ports Multi-Plataforma, Empacotamento e Lojas

Execute este fluxo sempre que a tarefa envolver portar, empacotar, adaptar ou auditar uma aplicacao para multiplos alvos de distribuicao: Web para PWA instalavel, mobile iOS/Android (Capacitor, React Native ou Flutter), desktop Windows/macOS/Linux (Electron ou Tauri), extensao de navegador Manifest V3 (MV3), CLI/empacotamento multiplataforma e requisitos tecnicos de publicação na App Store, Google Play e Chrome Web Store.

**Redirecionamentos criticos:** layout fluido web e safe áreas -> `sub/workers-responsividade-total.md`; textos legais/LGPD -> `sub/workers-termos-e-privacidade.md`.

## 1. Regras Tecnicas de Ports e Plataformas

### 1.1 PWA, Offline, Service Worker e Instalação

- **Manifesto Web (`manifest.webmanifest`) válido:** declarar `name`, `short_name`, `start_url`, `scope`, `display` (`standalone` ou `minimal-ui`), `theme_color`, `background_color` e icones PNG `192x192`, `512x512` e `maskable` com área segura de recorte.
- **Service Worker versionado e atualização limpa:** definir estrategia explicita por tipo de recurso (`network-first` para HTML e APIs mutaveis, `cache-first` apenas para assets com hash imutavel), remover caches de versões antigas no evento `activate`, servir fallback offline dedicado (`/offline.html`) e coordenar `skipWaiting()` com recarga controlada para não quebrar chunks em abas abertas.
- **Instalabilidade e degradacao progressiva:** operar sob HTTPS (ou `localhost`), capturar `beforeinstallprompt` sem bloquear a navegação, detectar `display-mode: standalone` e degradar APIs ausentes no iOS Safari (Web Push, Background Sync, File System Access) sem erro não tratado.
- **Persistencia offline segura:** armazenar estado offline em IndexedDB respeitando cota (`navigator.storage.estimate()`), usar fila de sincronizacao idempotente e limpar integralmente caches e dados locais sensiveis no logout.

### 1.2 Mobile iOS/Android, Permissoes, Deep Links e Lojas

- **Bridge nativa e ciclo de vida (Capacitor, React Native e Flutter):** encapsular chamadas nativas atras de adaptadores por plataforma, preservar estado crítico em transicoes `foreground`/`background`/terminacao, tratar botao voltar fisico no Android e evitar chamadas sincronas bloqueantes na thread de UI.
- **Permissoes sob principio do menor privilegio:** declarar apenas permissoes efetivamente usadas no `AndroidManifest.xml` e `Info.plist` (com descricoes especificas em `NS*UsageDescription`), solicitar em tempo de uso (*just-in-time*) com contexto claro e manter degradacao funcional quando negadas (incluindo atalho para Ajustes do SO).
- **Deep Links, Universal Links e App Links verificados:** manter `/.well-known/apple-app-site-association` (AASA) e `/.well-known/assetlinks.json` consistentes com bundle ID/package name e fingerprints, validar esquema, host, rota e parametros recebidos contra allowlist antes de navegar e exigir autenticacao/confirmacao em ações sensiveis.
- **Requisitos tecnicos de App Store e Google Play:** cumprir target SDK vigente (Google Play API level atual e iOS SDK atual), suporte 64-bit, `PrivacyInfo.xcprivacy` (iOS Required Reason APIs), empacotamento assinado (`AAB` para Play e `IPA` para App Store), fluxo funcional de exclusao de conta dentro do app quando houver criação de conta e consistência técnica entre SDKs/permissoes do código e declaracoes de *App Privacy* / *Data Safety*.

### 1.3 Desktop (Electron/Tauri), Extensao MV3 e CLI

- **Desktop Electron e Tauri:** no Electron, exigir `contextIsolation: true`, `nodeIntegration: false`, `sandbox: true`, CSP estrita e ponte IPC tipada via `preload` com validação de canal e payload; no Tauri, restringir `capabilities`, scopes de filesystem e comandos expostos ao mínimo necessario. Garantir portabilidade de caminhos (`path.join`, diretorios de configuração do SO), instancia única quando aplicavel, assinatura/notarizacao de binarios e auto-update apenas via HTTPS com verificação criptografica de assinatura.
- **Extensao de navegador Manifest V3:** usar `background.service_worker` efemero persistindo estado em `chrome.storage` (nunca depender de variaveis globais em memoria volatil), proibir código remoto dinamico (`eval`, `new Function`, scripts externos), restringir `host_permissions` ao mínimo necessario (preferindo `activeTab`), validar origem e formato de mensagens entre content script, popup e service worker e respeitar proposito único da Chrome Web Store.
- **CLI e empacotamento multiplataforma:** fornecer entrypoint com shebang portavel, declarar `bin` e `files` no manifesto do pacote, padronizar exit codes (`0` sucesso, `!= 0` erro), suportar `--help`, `--version` e saída estruturada (`--json` quando aplicavel), tratar `SIGINT`/`SIGTERM`, caminhos e encoding UTF-8 em Windows/macOS/Linux e publicar artefatos reproduziveis com checksums (`SHA256SUMS`).

## 2. Proibicoes (Gate de Veto)

Vete qualquer plano ou diff que contenha um dos itens abaixo:

- **Segredos no bundle cliente:** incluir chaves privadas de API, tokens de servico, segredos OAuth, senhas de keystore ou certificados privados em código Web/PWA, `APK`/`AAB`/`IPA`, pacotes Electron/Tauri, extensao MV3 ou CLI distribuida.
- **Permissoes excessivas ou ociosas:** declarar `<all_urls>`, `tabs`/`history` sem uso em MV3, permissoes perigosas sem chamada real no Android/iOS, `NS*UsageDescription` genericas ou escopo amplo de shell/filesystem em Electron/Tauri.
- **Auto-update sem assinatura criptografica:** baixar ou aplicar atualizacoes binarias ou de código sem verificação de assinatura digital válida e HTTPS autenticado, ou injetar código executavel dinamico proibido pelas regras da App Store/Google Play.
- **Deep link ou IPC sem validação:** consumir URLs, custom schemes, intents Android ou mensagens IPC/`chrome.runtime.onMessage` sem validar origem, esquema, allowlist de rotas e parametros antes de navegar ou acionar operacoes privilegiadas.
- **Service worker prendendo cache velho:** registrar service worker sem versionamento de cache, sem limpeza no `activate`, usando `cache-first` irrestrito para `index.html`/manifesto/APIs ou acionando `skipWaiting()` + `clients.claim()` sem coordenacao causando erro de chunks.
- **APIs web quebrando em sandbox nativo:** assumir `window`, `document`, `window.location.origin` HTTP, `window.open`, cookies de terceiros ou APIs exclusivas de browser dentro de WKWebView/Capacitor, sandbox Electron/Tauri ou Service Worker MV3 sem feature detection e adaptador.
- **Configuração insegura de runtime desktop/MV3:** habilitar `nodeIntegration: true`, `contextIsolation: false` ou `webSecurity: false` no Electron, expor shell arbitrario no Tauri ou executar scripts remotos em extensao MV3.

## 3. Matriz Obrigatória de Validação e Invariantes

Valide todos os alvos ativos definidos em `objetivo_refinado` e `inventario_ports.md`:

| Alvo / Plataforma | Artefatos / Ambiente | Foco de Validação | Evidência Esperada |
|---|---|---|---|
| PWA / Web Instalavel | `manifest.webmanifest`, `sw.js`, build prod + Lighthouse/Playwright | Instalabilidade, offline, upgrade de cache, degradacao iOS | Manifesto válido, offline funcional, `0` caches orfaos |
| Mobile iOS / Android | `Info.plist`, `PrivacyInfo.xcprivacy`, `AndroidManifest.xml`, AAB/IPA ou emulador | Permissoes minimas, deep links, ciclo de vida, target SDK, exclusao de conta | Build limpo, permissoes 100% mapeadas, AASA/`assetlinks.json` validos |
| Desktop (Electron / Tauri) | `main`/`preload` ou `tauri.conf.json`/`capabilities`, pacote desktop | Isolamento, IPC/allowlist, paths multi-OS, auto-update assinado | Flags de sandbox verificadas, empacotamento verde |
| Extensao MV3 | `manifest.json` (v3), service worker, content scripts, `.zip` | Zero código remoto, `host_permissions` mínimo, `chrome.storage` | Carga MV3 sem erros, CSP e permissoes validadas |
| CLI / Empacotamento | Pacote/binario (`npm pack`, wheel, binario) em diretorio isolado | `--help`, `--version`, exit codes, portabilidade OS, `SHA256SUMS` | Smoke test com exit code `0` e checksums gerados |
| Prontidao de Lojas | Checklist técnico App Store, Google Play e Chrome Web Store | Zero segredos no bundle, assinatura, privacidade técnica | Varredura de bundle limpa e checklist técnico fechado |

Execute as 5 invariantes mensuraveis nos alvos aplicaveis:

1. **Zero segredos no bundle final (`secret_leaks == 0`):** varredura deterministica nos artefatos compilados/empacotados retorna `0` chaves privadas, tokens de servico ou credenciais de assinatura.
2. **Paridade estrita de permissoes (`unused_permissions == 0`):** `100%` das permissoes declaradas em `AndroidManifest.xml`, `Info.plist`, `capabilities` (Tauri) ou `manifest.json` (MV3) possuem chamada real provada em `arquivo:linha`, sem wildcards injustificados.
3. **Atualização limpa de Service Worker e offline (`stale_cache_count == 0`):** simulacao de upgrade de versão remove `100%` dos caches obsoletos em `activate` e o carregamento offline entrega fallback funcional sem erros não tratados.
4. **Fronteiras de Deep Link e IPC validadas (`unvalidated_entry_points == 0`):** `100%` dos handlers de deep link, custom scheme, IPC Electron/Tauri e mensagens MV3 validam origem, esquema e payload contra allowlist antes de agir.
5. **Build, empacotamento e sandbox sem quebra (`target_build_pass_rate == 100%`):** `100%` dos alvos ativos compilam, empacotam e passam no smoke test deterministico com `0` erros de API web ausente (`ReferenceError`/`TypeError`) em WebView, desktop sandbox ou Service Worker MV3.

## 4. Trabalhadores (Escala Base de 10 Subagentes)

Herdam integralmente papeis, isolamento de fase e escala adaptativa da Seção 3 de `SKILL.md`. Deltas de entrada e saída por trabalhador:

1. **Trabalhador 1 - Mapeador de Plataformas e Empacotamento (somente leitura):**
   - Entrada: `snap_0/`.
   - Objetivo: mapear 100% dos alvos e pontos de empacotamento e propor `objetivo_refinado` (`escopo_in`, `escopo_out`, `invariantes`, `metricas_alvo`, `criterio_binario_pronto`) + `blocos_ativos`.
   - Saída: `inventario_ports.md` mapeando manifestos, permissoes, Service Workers, deep links, bridges nativas, configs desktop/MV3/CLI e scripts de build/signing com `arquivo:linha`.
2. **Trabalhador 2 - Questionador de Plataformas e Lojas (somente leitura):**
   - Entrada: `inventario_ports.md` e `baseline_onda0.md`.
   - Saída: `perguntas_ports.md` com perguntas diagnosticas fechadas (`SIM`/`NAO`), inclusive obvias de senso comum (ex.: "Se o app abrir sem internet após um novo deploy, o Service Worker limpa o cache velho sem quebrar chunks?", "Existe permissao no manifesto sem uso real no código?", "Um deep link com host ou parametro inesperado e bloqueado antes de navegar?", "O bundle final expoe algum segredo ou quebra em WebView/MV3 sem `window`?").
3. **Trabalhador 3 - Auditor de PWA, Offline e Sandbox Web-to-Native (somente leitura):**
   - Entrada: `inventario_ports.md`, `perguntas_ports.md`, `baseline_onda0.md` e `snap_{N-1}/`.
   - Saída: achados priorizados (`arquivo:linha`) sobre manifesto PWA, Service Worker/cache, offline, degradacao iOS Safari e compatibilidade de APIs web em WebView/sandbox nativo.
4. **Trabalhador 4 - Auditor de Mobile, Desktop, MV3, CLI e Lojas (somente leitura):**
   - Entrada: `inventario_ports.md`, `perguntas_ports.md`, `baseline_onda0.md` e `snap_{N-1}/`.
   - Saída: achados priorizados (`arquivo:linha`) sobre permissoes, `AndroidManifest.xml`, `Info.plist`, `PrivacyInfo.xcprivacy`, deep links/AASA/`assetlinks.json`, isolamento Electron/Tauri, auto-update assinado, conformidade MV3, portabilidade CLI e bloqueios tecnicos de lojas.
5. **Trabalhador 5 - Tribunal Pre-Edicao: Advogados RED e BLUE Isolados (filtro arquitetural, somente leitura):**
   - **Título Especialista:** Arquiteto Multiplataforma / Especialista em Lojas (RED ataca vazamento de segredos, permissoes ociosas, quebra em sandbox ou conflito entre plataformas; BLUE defende portabilidade, adaptadores e fluxo offline a preservar, em isolamento estrito entre si -> Juiz Imparcial decide o filtro).
   - Entrada: plano consolidado da onda (Trabalhadores 2, 3 e 4) + `inventario_ports.md`.
   - Saída: `APROVADO` ou `VETADO` contra qualquer proibicao da Seção 2, regressao no alvo web base ou conflito entre plataformas.
6. **Trabalhador 6 - Aplicador de PWA, Bridges e Runtime Seguro (escrita isolada em `work_ports/`):**
   - Entrada: plano aprovado de PWA, Service Worker, fallback offline, adaptadores web/nativos, ciclo de vida e validação de deep links/IPC no código de aplicacao.
   - Saída: código de runtime, adaptadores e camada PWA atualizados em `work_ports/`.
7. **Trabalhador 7 - Aplicador de Manifestos Nativos, Desktop, MV3 e Empacotamento (escrita isolada em `work_ports/`):**
   - Entrada: plano aprovado de manifestos Android/iOS, configs Electron/Tauri, `manifest.json` MV3, empacotamento CLI e scripts de build/assinatura (arquivos 100% disjuntos do Trabalhador 6).
   - Saída: manifestos, configuracoes de plataforma e scripts de empacotamento atualizados em `work_ports/` (em arquivos compartilhados como `package.json` e config de bundler, T6 edita apenas na Onda 1 e T7 apenas nas Ondas 2/3; em `Onda Unica`, T7 atua sequencialmente após T6, nunca ambos em paralelo).
8. **Trabalhador 8 - Verificador de Matriz e Empacotamento (execução deterministica):**
   - Entrada: `snap_0/` (Onda 0), `work_ports/` (Ondas 1 a 3 e corretivas) ou `<snap_final | snap_final_vK>` (passagem final) e `baseline_onda0.md`.
   - Saída: `baseline_onda0.md` ou `validacao_onda.md` com resultados objetivos da Matriz, das 5 invariantes, varredura de segredos no bundle, builds e smoke tests por alvo ativo (em sandbox Linux sem Xcode/macOS, Android SDK/Gradle, empacotamento desktop cross-OS ou browser/Lighthouse, validar estaticamente manifestos/entitlements/configs e registrar builds nativos ausentes em `Pendencias Humanas`).
9. **Trabalhador 9 - Tribunal dos Trabalhadores: Advogados RED e BLUE Isolados -> Juiz Imparcial (auditoria pos-edicao, somente leitura):**
   - **Título Especialista:** Arquiteto Multiplataforma / Reviewer de Segurança e Lojas (BLUE defende portabilidade e builds limpos; RED executa ataques em borda de plataforma/sandbox, erro/offline/permissao negada e contrato de loja/assinatura; Juiz Imparcial inicia em `VETADO` e decide apenas com base nas provas brutas).
   - Entrada exclusiva: diff fatiado, `baseline_onda0.md`, `validacao_onda.md` e pendencias humanas comprovadas (sem justificativas dos Trabalhadores 6 e 7).
   - Saída: `APROVADO` ou `VETADO` após registrar 3 ataques concretos (borda de plataforma/sandbox, erro/offline/permissao negada e contrato de loja/assinatura), vetando qualquer violacao da Seção 2 ou da Seção 5 de `SKILL.md`.
10. **Trabalhador 10 - Consolidador de Evidências (somente leitura):**
    - Entrada: `baseline_onda0.md`, `validacao_onda.md`, veredito do Trabalhador 9 e pendencias humanas.
    - Saída: decisão de promocao/rollback e relatorio final no formato da Seção 6.

## 5. Fluxo em Ondas (Deltas do Dominio)

Herda integralmente o pipeline de snapshots (`snap_0/`, `work_ports/`, `snap_N/`, `snap_final/`, `snap_final_vK/`), sequência padrão por onda, rollback, passagem final imparcial e estados de parada das Seções 4 e 6 de `SKILL.md`. Deltas do dominio:

0. **Onda 0 - Baseline de Alvos e Perguntas:** execute Trabalhador 1 (`inventario_ports.md` com `objetivo_refinado`), Trabalhador 8 diretamente em `snap_0/` (`baseline_onda0.md` com builds atuais, validação de manifestos e varredura de segredos) e Trabalhadores 2 (`perguntas_ports.md`), 3 e 4 sobre `snap_0/`.
1. **Onda 1 - Runtime Portavel, PWA e Fronteiras Seguras:** corrija adaptadores de APIs web em sandbox nativo, manifesto PWA, Service Worker versionado com limpeza de cache, fallback offline e validação de deep links/IPC (Trabalhador 6; configs base disjuntas no Trabalhador 7).
2. **Onda 2 - Manifestos Nativos, Desktop, MV3 e Permissoes Minimas:** endureca `AndroidManifest.xml`, `Info.plist`, `PrivacyInfo.xcprivacy`, AASA/`assetlinks.json`, isolamento Electron/Tauri, auto-update assinado, `manifest.json` MV3 e portabilidade de CLI (Trabalhador 7; ajustes de consumo de permissao no código no Trabalhador 6 em arquivos disjuntos).
3. **Onda 3 - Empacotamento, Lojas e Validação Completa:** feche scripts de build/empacotamento reproduzivel, `SHA256SUMS`, eliminacao de segredos no bundle, requisitos tecnicos de loja (ex.: exclusao de conta in-app, target SDK) e valide `100%` da Matriz e das 5 invariantes em `work_ports/`.

Deltas especificos de encerramento e escopo cruzado (complementando `SKILL.md` Seção 6):

- **Pendencias Humanas legitimas (`PRONTO_COM_PENDENCIAS_HUMANAS`):** certificados e chaves de assinatura ausentes (Apple Developer/Provisioning, Android keystore, code signing Windows/macOS, notarizacao), credenciais de console de loja (App Store Connect, Google Play Console, Chrome Web Store), hospedagem externa de AASA/`assetlinks.json` em produção ou testes em hardware fisico indisponivel.
- **Separacao de escopo:** falhas de layout responsivo ou textos legais encontradas durante a auditoria sao registradas como encaminhamento para `references/sub/workers-responsividade-total.md` ou `references/sub/workers-termos-e-privacidade.md`, sem alterar layout fluido nem redacao juridica dentro de `work_ports/`.

## 6. Formato Obrigatório de Entrega

```markdown
# Resultado Ports e Plataformas: <APROVADO | PRONTO_COM_PENDENCIAS_HUMANAS | PARADA_SOLICITADA | TETO_ATINGIDO>

- Snapshot final: `<snap_final | snap_final_vK>`
- Objetivo refinado (`objetivo_refinado`): <escopo_in, invariantes, metricas e criterio_binario_pronto por alvo>
- Ondas executadas: <Onda 0, Onda 1..3 | Onda Unica>, Passagem Final
- Rollbacks registrados: <quantidade>
- Passagem final imparcial (Trabalhadores 8, 9 e 10): <LIMPA | PENDENTE | REPROVADA>

## Comparativo Contra `baseline_onda0.md`

- Segredos no bundle (`secret_leaks`): <antes -> depois>
- Permissoes ociosas (`unused_permissions`): <antes -> depois>
- Caches obsoletos de SW (`stale_cache_count`): <antes -> depois>
- Entradas Deep Link/IPC sem validacao (`unvalidated_entry_points`): <antes -> depois>
- Taxa de build/smoke test por alvo (`target_build_pass_rate`): <antes -> depois>

## Matriz de Validacao Final

| Alvo / Plataforma | Build / Empacotamento | Invariantes (1-5) | Prontidao de Loja | Status |
|---|---|---|---|---|

## Verificacao de Proibicoes (Gate de Veto)

- Segredos no bundle, permissoes excessivas, auto-update sem assinatura, deep link/IPC sem validacao, SW prendendo cache velho, APIs web quebrando em sandbox nativo, runtime desktop/MV3 inseguro: <0 ocorrencias>

## Alteracoes Aplicadas

- `<alvo>` -> `<arquivo:linha | metrica>` -> `<decisao/resultado>`

## Pendencias Humanas

- <Nenhuma | `[ACAO_HUMANA: <item>]` | alvo/arquivo | evidencia objetiva>
```
