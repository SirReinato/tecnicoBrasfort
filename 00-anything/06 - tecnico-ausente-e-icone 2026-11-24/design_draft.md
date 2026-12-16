# Modo Técnico Ausente e Ícone Padrão do Projeto

* **Author:** Renato França
* **Status:** Draft
* **Date:** 2026-11-24

--------------------------------------------------------------------------------

## Overview

Este documento especifica duas entregas combinadas para o **Tecnico Brasfort** (aplicação desktop portátil em C# 5.0 / .NET Framework 4.8 WinForms, compilada em executável único `/target:winexe`):

1. **Modo Técnico Ausente (`ExecutionProgressForm`):** adiciona um botão irreversível durante uma execução em andamento para desvincular e remover definitivamente o painel principal (`MainForm`), mantendo apenas a tela de execução visível até o encerramento completo do aplicativo.
2. **Ícone Padrão do Projeto:** gera um arquivo `.ico` próprio com múltiplas resoluções (`16x16`, `32x32`, `48x48` e `256x256`) alinhado à paleta da interface (`#303841`, `#76ABAE`, `#FF5722`), embutido em `dist/TecnicoBrasfort.exe` (`/win32icon:` e `<ApplicationIcon>`) e aplicado de forma centralizada às 7 janelas WinForms do sistema e ao `NotifyIcon`, com fallback para `SystemIcons.Shield`.

## The Problem

Hoje existem duas lacunas operacionais no uso em campo:

1. **Exposição do painel principal após o técnico sair da estação:** quando o técnico inicia uma fila demorada (como `Temp -> DISM -> SFC -> WinSxS`) e vai atender outra máquina em outra sala, o `MainForm` permanece ativo atrás da `ExecutionProgressForm`. Ao final da execução (ou ao restaurar do segundo plano), o usuário final pode fechar a tela de progresso e acessar combos, ações destrutivas ou Ferramentas Rápidas no painel principal.
2. **Ausência de identidade visual no executável e nas janelas:** `dist/TecnicoBrasfort.exe` é compilado sem `/win32icon:`, exibindo o ícone genérico de executável do Windows no Explorer e na barra de tarefas. Em runtime, os formulários utilizam `SystemIcons.Shield` ou não definem `Form.Icon` (`ActionHelpDialog`, `BackgroundStatusBannerForm` e o visualizador ad-hoc de logs em `MainForm.OnViewLogsClick`).

## Goals

* Permitir ativação irreversível do **Modo Técnico Ausente** durante uma execução em andamento na `ExecutionProgressForm`, removendo/ocultando permanentemente o `MainForm` da sessão.
* Preservar integralmente o fluxo padrão de progresso, log em tempo real, botão `Cancelar`, minimização para `BackgroundStatusBannerForm` + `NotifyIcon` (sem nunca reexibir o `MainForm`) e tela final de `Fechamento de Chamado`.
* Encerrar todo o processo do aplicativo imediatamente quando o usuário fechar a `ExecutionProgressForm` (`X` ou botão `Fechar`) após o término da fila no Modo Técnico Ausente.
* Gerar e embutir um ícone `.ico` multi-resolução (`16x16`, `32x32`, `48x48`, `256x256`) nas cores `#303841`, `#76ABAE` e `#FF5722` em `dist/TecnicoBrasfort.exe` e aplicá-lo às 7 janelas WinForms e ao `NotifyIcon` com fallback para `SystemIcons.Shield`.
* Manter conformidade estrita com C# 5.0 (`/warnaserror+`), zero `.resx`, zero NuGet, testes unitários headless passando e sincronização de `AGENTS.md`, `README.md` e `graphify-out/`.

## Non-Goals

* Bloqueio de tela do Windows em modo kiosk ou restrição de Task Manager.
* Bloqueio do botão `Cancelar` durante a execução ou bloqueio de `Copiar fechamento` / `Abrir pasta de logs` após a conclusão.
* Reautenticação por senha para reverter o Modo Técnico Ausente na mesma sessão (o modo é irreversível após confirmado).
* Uso de bibliotecas externas de imagem/ícones ou arquivos `.resx`.

## Critical User Journeys (CUJs)

### CUJ 1: Execução em Modo Técnico Ausente até o encerramento completo

* **Given**: O técnico autenticou no painel, selecionou procedimentos em `MainForm` e iniciou a execução na `ExecutionProgressForm`.
* **When**: O técnico clica em `"Técnico Ausente"`, confirma a ação irreversível, sai da sala e, ao término da fila, alguém na estação clica em `Fechar` ou no `X` da janela de execução.
* **Then**: O `MainForm` é permanentemente removido/ocultado (sem chance de retorno), a fila executa todas as etapas e exibe o `Fechamento de Chamado` e o aviso de reboot normalmente, e o fechamento final encerra todo o processo do `TecnicoBrasfort.exe`.

### CUJ 2: Minimização para segundo plano durante Modo Técnico Ausente

* **Given**: A fila está em andamento com o Modo Técnico Ausente ativo.
* **When**: O usuário ou técnico clica em `Minimizar para Segundo Plano` (ou no `X` durante a execução) e depois clica em `Expandir` no banner flutuante — ou aguarda a fila concluir para restauração automática.
* **Then**: Apenas a `ExecutionProgressForm` reaparece em primeiro plano; o `MainForm` nunca é reexibido nem restaurado.

### CUJ 3: Exibição uniforme do ícone padrão do projeto

* **Given**: O `TecnicoBrasfort.exe` foi compilado com o novo `.ico` multi-resolução e iniciado localmente ou via caminho UNC (`\\servidor\...`).
* **When**: O usuário visualiza o arquivo no Windows Explorer e abre qualquer janela do fluxo (`ElevationCredentialDialog`, `AccessGateDialog`, `MainForm`, `ActionHelpDialog`, `ExecutionProgressForm`, `BackgroundStatusBannerForm` + `NotifyIcon`, ou visualizador de logs).
* **Then**: Todas as superfícies exibem o mesmo ícone institucional em resolução adequada ao DPI, sem depender de leitura repetida na rede e com fallback seguro para `SystemIcons.Shield` em caso de falha.

## Technical Plan (Architecture)

### 1. Máquina de Estados Headless e Ciclo de Vida (`SessionApplicationContext`)

Para garantir testabilidade unitária em C# 5.0 sem dependência de WinForms, a lógica de transição do Modo Técnico Ausente é isolada em `Core/UnattendedSessionState.cs`:

* **Estado mantido:** `IsRunning`, `IsUnattendedMode` (irreversível após ativação) e `IsBackgroundMode`.
* **Regras de transição:**
  * `ActivateUnattended()` só é permitido enquanto `IsRunning == true`; marca `IsUnattendedMode = true`.
  * `ShouldShowOwnerOnRestore()` retorna `true` apenas quando `!IsUnattendedMode`.
  * `ShouldMinimizeInsteadOfClose(CloseReason)` retorna `true` quando `IsRunning == true && reason == CloseReason.UserClosing`.
  * `ShouldExitApplicationOnProgressClose()` retorna `IsUnattendedMode && !IsRunning` (ou seja, ao fechar após o término no Modo Técnico Ausente, o processo encerra).

No `Program.cs`, `Application.Run(mainForm)` é substituído por `SessionApplicationContext(mainForm)`:

```text
[Startup] -> SessionApplicationContext.MainForm = MainForm
   │
   ├─ Execução normal:
   │    MainForm.Show(ExecutionProgressForm) -> [Técnico fecha ExecutionProgressForm] -> volta ao MainForm
   │
   └─ Clique em "Técnico Ausente" (com confirmação Sim/Não):
        1. UnattendedSessionState.ActivateUnattended()
        2. ExecutionProgressForm.Owner = null; ShowInTaskbar = true
        3. SessionApplicationContext.PromoteToPrimary(ExecutionProgressForm)
        4. MainForm: desinscreve handlers e chama Close() + Dispose()
        5. Minimizar/Restaurar usa apenas ExecutionProgressForm <-> BackgroundStatusBannerForm
        6. Ao concluir e fechar ExecutionProgressForm ('X' ou 'Fechar') -> ApplicationContext encerra o processo
```

### 2. Ajustes de Interface na `ExecutionProgressForm`

* **Posicionamento no cabeçalho (`pnlHeader`):** para evitar colisão na barra inferior (que possui apenas `58px` livres em `800px` de largura e já se sobrepõe em `720px`), o botão `"Técnico Ausente"` fica no canto superior direito de `pnlHeader` (à esquerda do badge `Tempo: 00:00`), e `MinimumSize.Width` é ampliado de `720` para `780` para corrigir a sobreposição pré-existente na barra inferior.
* **Feedback visual e registro:** ao confirmar `Sim` no diálogo de ativação irreversível, o botão se converte em selo fixo `"Técnico Ausente: ATIVO"`, o título da janela recebe o sufixo `"[Tecnico Ausente]"` e o log em tempo real registra `[MODO TECNICO AUSENTE] Painel principal fechado permanentemente para esta sessao.`. Ao concluir a fila (`OnBatchCompleted`), o botão é desabilitado junto com `_btnMinimizeBg` e `_btnCancel`.

### 3. Ícone Padrão do Projeto e Provedor Centralizado (`UI/AppIconProvider.cs`)

* **Ativo `.ico` multi-resolução (`src/TecnicoBrasfort/Assets/app.ico`):** gerado via script `scripts/New-AppIcon.ps1` (PowerShell + `System.Drawing` com cabeçalho ICO binário multi-frame), contendo `16x16`, `32x32`, `48x48` e `256x256` em desenho geométrico de alto contraste alinhado à paleta (`#303841`, `#76ABAE`, `#FF5722`), sem texto para manter legibilidade em `16x16`.
* **Embutimento no binário:** `scripts/build.ps1` passa `/win32icon:$IconPath` para `csc.exe` na compilação de `TecnicoBrasfort.exe` (mantendo `TecnicoBrasfort.Tests.exe` sem `/win32icon:`), e `TecnicoBrasfort.csproj` define `<ApplicationIcon>Assets\app.ico</ApplicationIcon>`.
* **Provedor único em cache (`UI/AppIconProvider.cs`):** carrega uma única instância `Icon` por processo via `Icon.ExtractAssociatedIcon(Application.ExecutablePath)` (protegido por `try/catch`, com fallback para `SystemIcons.Shield`), evitando alocação repetida de handles `HICON` e leituras múltiplas em caminho UNC. Os formulários nunca chamam `Dispose()` sobre o ícone compartilhado.
* **Cobertura completa (7 janelas + bandeja):** `AppIconProvider.GetAppIcon()` é aplicado a `MainForm`, `ExecutionProgressForm`, `BackgroundStatusBannerForm` (`Form.Icon` e `_notifyIcon.Icon`), `AccessGateDialog`, `ActionHelpDialog`, `ElevationCredentialDialog` e ao `Form` avulso de visualização de logs em `MainForm.OnViewLogsClick`.

## Alternatives Considered

### Alternativa A: Manter `MainForm` apenas oculto (`Hide()`) com desvinculação de `Owner`
* **Prós:** alteração mínima em `Program.cs`, mantendo `Application.Run(mainForm)`.
* **Contras:** mantém `MainForm` vivo em memória durante toda a execução, deixando o processo exposto a callbacks assíncronos residuais (como `MessageBox.Show(this, ...)` em `OnBackupDriversClick`) e exigindo bloqueio explícito de reabertura.
* **Reason for Rejection:** Rejected by author: a destruição imediata via `SessionApplicationContext` elimina o `MainForm` da memória no momento em que o técnico ativa o modo ausente, impedindo reexibição ou diálogos residuais.

### Alternativa B: Embutir o `.ico` via `/win32icon:` + `/resource:` (stream embarcado no assembly)
* **Prós:** evita leitura de disco/UNC em runtime ao carregar o ícone e preserva os 4 frames de resolução diretamente do stream do assembly.
* **Contras:** duplica os bytes do `.ico` dentro do executável (como recurso PE e como manifest resource) e exige sincronizar identificadores lógicos entre `/resource:` no `scripts/build.ps1` e `<LogicalName>` no `.csproj`.
* **Reason for Rejection:** Rejected by author: utilizar apenas `/win32icon:` combinado com cache único via `Icon.ExtractAssociatedIcon` e fallback para `SystemIcons.Shield` mantém o binário mais enxuto e a compilação simples.

### Alternativa C: Adicionar o botão `"Técnico Ausente"` na barra inferior de `ExecutionProgressForm`
* **Prós:** agrupa todos os botões de ação no rodapé da janela.
* **Contras:** com `ClientSize` de `800px` há apenas `58px` livres entre `_btnCancel` e `_btnCopySummary`, e na largura mínima (`720px`) os botões já se sobrepõem em `38px`.
* **Reason for Rejection:** Rejected by author: posicionar o controle no cabeçalho (`pnlHeader`) evita colisão de layout e permite transformar o botão em selo visual de estado ativo.

## Non-Functional Requirements

* **Compatibilidade C# 5.0 e Zero `.resx`:** todo código deve compilar com `csc.exe` v4.0.30319 (`/warnaserror+`, `/target:winexe`) sem bibliotecas NuGet ou recursos `.resx`.
* **Resiliência em rede UNC (`\\servidor\...`):** `AppIconProvider` lê `Icon.ExtractAssociatedIcon` uma única vez em memória e protege falhas de I/O com fallback para `SystemIcons.Shield`.

## Detailed Implementation Plan

### Target Files to Create/Modify

#### 1. `src/TecnicoBrasfort/Core/UnattendedSessionState.cs` (Create)
* **Type / Scope:** Máquina de estados pura em C# 5.0 (sem dependências de WinForms) testável de forma headless.
* **Proposed Changes:** Definir a classe `UnattendedSessionState` com propriedades `IsRunning`, `IsUnattendedMode` e `IsBackgroundMode`, e métodos `Start()`, `Complete()`, `EnterBackground()`, `LeaveBackground()`, `TryActivateUnattended()` (retorna `bool`, só ativa quando `IsRunning && !IsUnattendedMode`), `ShouldShowOwnerOnRestore()` (`!IsUnattendedMode`), `ShouldMinimizeInsteadOfClose(bool isUserClosing)` (`IsRunning && isUserClosing`) e `ShouldExitApplicationOnProgressClose()` (`IsUnattendedMode && !IsRunning`).

#### 2. `scripts/New-AppIcon.ps1` (Create)
* **Type / Scope:** Script utilitário PowerShell para geração reproduzível do ícone multi-resolução.
* **Proposed Changes:** Desenhar via `System.Drawing` (GDI+) um emblema geométrico de escudo/ferramenta nas cores `#303841`, `#76ABAE` e `#FF5722` (sem texto) nos tamanhos `16x16`, `32x32`, `48x48` e `256x256`, gravando um arquivo `.ico` binário válido com os 4 frames em `src/TecnicoBrasfort/Assets/app.ico`.

#### 3. `src/TecnicoBrasfort/Assets/app.ico` (Create)
* **Type / Scope:** Ativo binário de ícone padrão do projeto (`16x16`, `32x32`, `48x48`, `256x256`).
* **Proposed Changes:** Gerado por `scripts/New-AppIcon.ps1` e versionado no repositório para uso no build.

#### 4. `src/TecnicoBrasfort/UI/AppIconProvider.cs` (Create)
* **Type / Scope:** Provedor estático em cache de ícone para WinForms (`UI/`).
* **Proposed Changes:** Expor `public static Icon GetAppIcon()` com cache `private static Icon _cachedIcon` e `lock`. Carrega uma única vez via `Icon.ExtractAssociatedIcon(Application.ExecutablePath)` dentro de `try/catch`; em caso de retorno nulo ou exceção, faz fallback para `SystemIcons.Shield`. Os formulários atribuem a referência compartilhada sem chamar `Dispose()`.

#### 5. `scripts/build.ps1` (Modify)
* **Type / Scope:** Pipeline de compilação (`csc.exe` v4.0.30319).
* **Proposed Changes:** Validar `Test-Path` de `src\TecnicoBrasfort\Assets\app.ico` e adicionar `/win32icon:$IconPath` aos argumentos de compilação do `TecnicoBrasfort.exe`. Manter `TecnicoBrasfort.Tests.exe` sem `/win32icon:`.

#### 6. `src/TecnicoBrasfort/TecnicoBrasfort.csproj` (Modify)
* **Type / Scope:** Manifesto de projeto MSBuild (`net48` / `LangVersion 5`).
* **Proposed Changes:** Adicionar `<ApplicationIcon>Assets\app.ico</ApplicationIcon>` dentro de `<PropertyGroup>`.

#### 7. `src/TecnicoBrasfort/Program.cs` (Modify)
* **Type / Scope:** Ponto de entrada `[STAThread]` e gerenciador de ciclo de vida WinForms.
* **Proposed Changes:** Criar classe `private sealed class SessionApplicationContext : ApplicationContext` iniciando com `MainForm` e expondo método `PromoteToPrimary(Form nextMainForm)` (define `MainForm = nextMainForm`, fecha e descarta o `MainForm` anterior). Substituir `Application.Run(mainForm)` por `Application.Run(context)` passando o delegate `PromoteToPrimary` ao construtor de `MainForm`.

#### 8. `src/TecnicoBrasfort/UI/MainForm.cs` (Modify)
* **Type / Scope:** Formulário principal e visualizador ad-hoc de logs.
* **Proposed Changes:** Receber `Action<Form> promoteProgressToPrimary` no construtor (com sobrecarga preservando compatibilidade se necessário), repassar o callback à `ExecutionProgressForm` em `OnExecuteSelectedClick`, aplicar `Icon = AppIconProvider.GetAppIcon()` no construtor de `MainForm` e também no `logForm` criado em `OnViewLogsClick`.

#### 9. `src/TecnicoBrasfort/UI/ExecutionProgressForm.cs` (Modify)
* **Type / Scope:** Tela de progresso modeless e controle do Modo Técnico Ausente.
* **Proposed Changes:**
  * Aplicar `Icon = AppIconProvider.GetAppIcon()` e ampliar `MinimumSize` de `(720, 560)` para `(780, 560)`.
  * Receber `Action<Form> promoteToPrimary` opcional no construtor e delegar estado para `UnattendedSessionState`.
  * Adicionar `_btnUnattended` no cabeçalho `pnlHeader` (à esquerda de `_lblElapsed`, ajustando largura/ancoragem de `_lblStep`).
  * No clique de `_btnUnattended`, exibir `MessageBox` `Sim/Não` confirmando a ação irreversível; ao confirmar, chamar `TryActivateUnattended()`, definir `Owner = null`, `ShowInTaskbar = true`, executar `promoteToPrimary(this)`, atualizar texto/cor do botão para selo `"Técnico Ausente: ATIVO"` (desabilitado), adicionar `"[Tecnico Ausente]"` ao `Text` da janela e registrar no log `[MODO TECNICO AUSENTE] Painel principal fechado permanentemente para esta sessao.`.
  * Em `RestoreFromBackground()`, consultar `_sessionState.ShouldShowOwnerOnRestore()` antes de chamar `_ownerForm.Show()`.
  * Em `OnBatchCompleted()`, chamar `_sessionState.Complete()`, desabilitar `_btnUnattended` e manter fluxo padrão de fechamento até clique em `X` ou `Fechar`.

#### 10. `src/TecnicoBrasfort/UI/BackgroundStatusBannerForm.cs`, `AccessGateDialog.cs`, `ActionHelpDialog.cs` e `ElevationCredentialDialog.cs` (Modify)
* **Type / Scope:** Consistência visual nas demais 5 janelas WinForms e bandeja do sistema.
* **Proposed Changes:** Substituir `SystemIcons.Shield` ou ausência de ícone por `Icon = AppIconProvider.GetAppIcon()` em cada formulário e em `_notifyIcon.Icon` no `BackgroundStatusBannerForm`.

#### 11. `tests/TecnicoBrasfort.Tests/V2CoreTests.cs` (Modify)
* **Type / Scope:** Testes unitários headless em C# 5.0.
* **Proposed Changes:** Adicionar testes para `UnattendedSessionState` validando: (a) ativação permitida apenas durante execução (`IsRunning == true`), (b) irreversibilidade da flag `IsUnattendedMode`, (c) `ShouldShowOwnerOnRestore()` retornando `false` no modo ausente, (d) `ShouldMinimizeInsteadOfClose` durante execução, e (e) `ShouldExitApplicationOnProgressClose()` após conclusão em modo ausente vs modo normal.

#### 12. `AGENTS.md`, `README.md` e `graphify-out/` (Modify)
* **Type / Scope:** Governança, documentação e grafo arquitetural (Regras 1 e 6 do `AGENTS.md`).
* **Proposed Changes:** Atualizar árvore de pastas, fluxo de ciclo de vida (`SessionApplicationContext`), regras de negócio e histórico em `AGENTS.md`; atualizar `README.md` com o Modo Técnico Ausente e o ícone padrão; executar `graphify update .`.

### Verification Plan

* **Geração do Ícone:** executar `powershell -ExecutionPolicy Bypass -File scripts/New-AppIcon.ps1` e validar a criação de `src/TecnicoBrasfort/Assets/app.ico` com os 4 frames (`16`, `32`, `48`, `256`).
* **Compilação e Testes Headless:** executar `powershell -ExecutionPolicy Bypass -File scripts/build.ps1 -RunTests` garantindo compilação `/warnaserror+` sem `.resx` e todos os testes de `TecnicoBrasfort.Tests.exe` passando (`0` falhas).
* **Grafo e Governança:** executar `graphify update .` e revisar `git status` para confirmar ausência de arquivos soltos na raiz.
* **Validação Manual GUI (checklist pós-build):** confirmar ícone do `dist/TecnicoBrasfort.exe` no Explorer, nas 7 janelas WinForms e na bandeja; iniciar fila, ativar `"Técnico Ausente"`, validar destruição do `MainForm`, testar minimizar/restaurar sem reexibir `MainForm` e fechar após término verificando encerramento total do processo.

--------------------------------------------------------------------------------

*Drafted with EGM*
