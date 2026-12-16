# Modo Técnico Ausente e Ícone Padrão do Projeto

* **Author:** Renato França
* **Status:** Approved
* **Date:** 2026-11-24

--------------------------------------------------------------------------------

## Overview

Este documento especifica duas entregas combinadas para o **Tecnico Brasfort** (aplicação desktop portátil em C# 5.0 / .NET Framework 4.8 WinForms, compilada em executável único `/target:winexe`):

1. **Modo Técnico Ausente (`ExecutionProgressForm`):** adiciona um botão irreversível durante uma execução em andamento para desvincular, fechar e descartar definitivamente o painel principal (`MainForm`), mantendo apenas a tela de execução visível até o encerramento do aplicativo.
2. **Ícone Padrão do Projeto:** gera um arquivo `.ico` próprio com múltiplas resoluções (`16x16`, `32x32`, `48x48` e `256x256`) alinhado à paleta da interface (`#303841`, `#76ABAE`, `#FF5722`), embutido em `dist/TecnicoBrasfort.exe` (`/win32icon:` e `<ApplicationIcon>`) e aplicado via provedor centralizado em cache às 6 janelas WinForms visíveis do sistema e ao `NotifyIcon`, com fallback para `SystemIcons.Shield`.

## The Problem

Hoje existem duas lacunas operacionais no uso em campo:

1. **Exposição do painel principal após o técnico sair da estação:** quando o técnico inicia uma fila demorada (como `Temp -> DISM -> SFC -> WinSxS`) e vai atender outra máquina em outra sala, o `MainForm` permanece ativo atrás da `ExecutionProgressForm`. Ao final da execução (ou ao restaurar do segundo plano), o usuário final pode fechar a tela de progresso e acessar combos, ações destrutivas ou Ferramentas Rápidas no painel principal.
2. **Ausência de identidade visual no executável e nas janelas:** `dist/TecnicoBrasfort.exe` é compilado sem `/win32icon:`, exibindo o ícone genérico de executável do Windows no Explorer e na barra de tarefas. Em runtime, os formulários utilizam `SystemIcons.Shield` ou não definem `Form.Icon` (`ActionHelpDialog` e o visualizador ad-hoc de logs em `MainForm.OnViewLogsClick`), enquanto `BackgroundStatusBannerForm` usa `SystemIcons.Shield` no `NotifyIcon`.

## Goals

* Permitir ativação irreversível do **Modo Técnico Ausente** durante uma execução em andamento na `ExecutionProgressForm`, fechando e descartando permanentemente o `MainForm` da sessão.
* Preservar o fluxo padrão de progresso, log em tempo real, botão `Cancelar`, minimização para `BackgroundStatusBannerForm` + `NotifyIcon` (sem reexibir o `MainForm`) e tela final de `Fechamento de Chamado`.
* Encerrar todo o processo do aplicativo imediatamente quando o usuário fechar a `ExecutionProgressForm` (`X` ou botão `Fechar`) após o término da fila no Modo Técnico Ausente.
* Gerar e embutir um ícone `.ico` multi-resolução (`16x16`, `32x32`, `48x48`, `256x256`) nas cores `#303841`, `#76ABAE` e `#FF5722` em `dist/TecnicoBrasfort.exe` (exibido em resoluções apropriadas pelo Windows Explorer/shell) e aplicar o ícone em cache nas 6 janelas WinForms visíveis e no `NotifyIcon` com fallback para `SystemIcons.Shield`.
* Manter conformidade estrita com C# 5.0 (`/warnaserror+`), zero `.resx`, zero NuGet, testes unitários headless passando e sincronização com `AGENTS.md` (Regras 1 e 6), `README.md` e `graphify-out/` (grafo estrutural do projeto via `graphify update .`).

## Non-Goals

* Bloqueio de tela do Windows em modo kiosk ou restrição de Task Manager.
* Bloqueio do botão `Cancelar` durante a execução ou bloqueio de `Copiar fechamento` / `Abrir pasta de logs` após a conclusão.
* Reautenticação por senha para reverter o Modo Técnico Ausente na mesma sessão (o modo é irreversível após confirmado).
* Uso de bibliotecas externas de imagem/ícones ou arquivos `.resx`.

## Critical User Journeys (CUJs)

### CUJ 1: Execução em Modo Técnico Ausente até o encerramento

* **Given:** O técnico autenticou no painel, selecionou procedimentos em `MainForm` e iniciou a execução na `ExecutionProgressForm`.
* **When:** O técnico clica em `"Tecnico Ausente"`, confirma a ação irreversível, sai da sala e, ao término da fila, alguém na estação clica em `Fechar` ou no `X` da janela de execução.
* **Then:** O `MainForm` é fechado e descartado permanentemente, a fila executa todas as etapas e exibe o `Fechamento de Chamado` e o aviso de reboot normalmente, e o fechamento final encerra todo o processo do `TecnicoBrasfort.exe`.

### CUJ 2: Minimização para segundo plano durante Modo Técnico Ausente

* **Given:** A fila está em andamento com o Modo Técnico Ausente ativo.
* **When:** O usuário ou técnico clica em `Minimizar para Segundo Plano` (ou no `X` durante a execução) e depois clica em `Expandir` no banner flutuante — ou aguarda a fila concluir para restauração automática.
* **Then:** Apenas a `ExecutionProgressForm` reaparece em primeiro plano (restaurando `WindowState = Normal` se minimizada pela barra de tarefas); o `MainForm` já foi descartado e não reaparece.

### CUJ 3: Exibição uniforme do ícone padrão do projeto

* **Given:** O `TecnicoBrasfort.exe` foi compilado com o novo `.ico` multi-resolução e iniciado localmente ou via caminho UNC (`\\servidor\...`).
* **When:** O usuário visualiza o arquivo no Windows Explorer e abre qualquer janela do fluxo (`ElevationCredentialDialog`, `AccessGateDialog`, `MainForm`, `ActionHelpDialog`, `ExecutionProgressForm`, visualizador de logs ou bandeja via `BackgroundStatusBannerForm._notifyIcon`).
* **Then:** O Windows Explorer e a barra de tarefas exibem os frames multi-resolução do `.ico` embutido no PE, enquanto as 6 janelas WinForms visíveis e o `NotifyIcon` compartilham a instância em cache obtida via `Icon.ExtractAssociatedIcon` na primeira abertura (sem leituras repetidas na rede UNC), com fallback para `SystemIcons.Shield` em caso de falha.

## Technical Plan (Architecture)

### 1. Máquina de Estados Headless e Ciclo de Vida (`SessionApplicationContext` em `Program.cs`)

Para garantir testabilidade unitária em C# 5.0 sem dependência de WinForms, a lógica de transição do Modo Técnico Ausente é isolada em `Core/UnattendedSessionState.cs`:

* **Estado mantido:** `IsRunning` (`bool`) e `IsUnattendedMode` (`bool`, irreversível após ativação).
* **Regras de transição:**
  * `Start()` define `IsRunning = true`.
  * `Complete()` define `IsRunning = false`, preservando `IsUnattendedMode`.
  * `TryActivateUnattended()` retorna `true` e marca `IsUnattendedMode = true` apenas quando `IsRunning && !IsUnattendedMode`.
  * `ActivateUnattendedAfterConfirmation()` marca `IsUnattendedMode = true` mesmo que a fila tenha concluído (`Complete()`) enquanto o diálogo modal `Sim/Não` estava aberto na UI thread, evitando que o técnico saia da sala com o `MainForm` ainda aberto.
  * `ShouldShowOwnerOnRestore()` retorna `!IsUnattendedMode`.

Em `Program.cs`, a classe interna `private sealed class SessionApplicationContext : ApplicationContext` substitui `Application.Run(mainForm)` com instanciação sem ciclo:

```text
[Startup] -> SessionApplicationContext context = new SessionApplicationContext();
             MainForm mainForm = new MainForm(..., context.PromoteToPrimary);
             context.MainForm = mainForm;
             Application.Run(context);
   │
   ├─ Execução normal:
   │    ExecutionProgressForm.Show(MainForm) -> [Fecha ExecutionProgressForm] -> volta ao MainForm
   │
   └─ Clique em "Tecnico Ausente" (diálogo modal Sim/Não com botão padrão "Não"):
        1. UnattendedSessionState.TryActivateUnattended() (ou ActivateUnattendedAfterConfirmation() se concluiu durante o modal)
        2. ExecutionProgressForm.Owner = null (ShowInTaskbar já é true desde o construtor; não alternar após criar handle)
        3. SessionApplicationContext.PromoteToPrimary(ExecutionProgressForm) -> atribui MainForm = ExecutionProgressForm ANTES de fechar o MainForm anterior
        4. MainForm.DetachActiveProgressForm() desinscreve handlers nomeados (ExecutionFinished, FormClosed) -> MainForm.Close() + Dispose()
        5. Minimizar/Restaurar opera apenas entre ExecutionProgressForm <-> BackgroundStatusBannerForm
        6. Ao concluir e fechar ExecutionProgressForm ('X' ou 'Fechar') -> ApplicationContext encerra o processo
```

### 2. Ajustes de Interface na `ExecutionProgressForm`

* **Posicionamento no cabeçalho (`pnlHeader`):** para evitar colisão na barra inferior (que possui apenas `58px` livres em `800px` de largura e já se sobrepõe em `720px`), `_btnUnattended` é posicionado no canto superior direito de `pnlHeader` em `Location = new Point(456, 12)`, `Size = new Size(180, 26)`, `Anchor = AnchorStyles.Top | AnchorStyles.Right` (à esquerda de `_lblElapsed` em `X = 644`), reduzindo `_lblStep.Size` para `new Size(432, 26)` com `AutoEllipsis = true`. `MinimumSize` passa de `(720, 560)` para `(780, 560)` para eliminar a sobreposição na barra inferior.
* **Feedback visual e registro (strings ASCII para `csc.exe`):** ao confirmar `Sim` no diálogo (`MessageBoxDefaultButton.Button2`), `_btnUnattended.Visible` torna-se `false` e dá lugar a um `Label` de alto contraste (`_lblUnattendedActive`, `BackColor = ColorOrangeCta`, `ForeColor = Color.White`, texto `"Tecnico Ausente: ATIVO"`) nas mesmas coordenadas; o título da janela recebe `"[Tecnico Ausente]"` e o log em tempo real registra `[MODO TECNICO AUSENTE] Painel principal fechado permanentemente para esta sessao.`. Ao concluir a fila (`OnBatchCompleted`), `_btnUnattended.Enabled = false` é garantido junto com `_btnMinimizeBg` e `_btnCancel`.

### 3. Ícone Padrão do Projeto e Provedor Centralizado (`UI/AppIconProvider.cs`)

* **Ativo `.ico` multi-resolução (`src/TecnicoBrasfort/Assets/app.ico`):** gerado via script `scripts/New-AppIcon.ps1` (PowerShell + `System.Drawing` com cabeçalho ICO binário multi-frame), contendo `16x16`, `32x32`, `48x48` e `256x256` em emblema geométrico de escudo (`#303841`) com borda (`#76ABAE`) e símbolo técnico (`#FF5722`), sem texto para manter legibilidade em `16x16`.
* **Embutimento no binário:** `scripts/build.ps1` passa `/win32icon:$IconPath` para `csc.exe` na compilação de `TecnicoBrasfort.exe` (mantendo `TecnicoBrasfort.Tests.exe` sem `/win32icon:`), e `TecnicoBrasfort.csproj` define `<ApplicationIcon>Assets\app.ico</ApplicationIcon>`.
* **Provedor único em cache (`UI/AppIconProvider.cs`):** usa campo estático inicializado uma única vez (`private static readonly Icon _cachedIcon = LoadAppIcon();`, thread-safe pela inicialização de tipo do CLR sem `lock` manual) que chama `Icon.ExtractAssociatedIcon(Application.ExecutablePath)` dentro de `try/catch` e retorna `SystemIcons.Shield` em caso de `null` ou exceção (evitando novas leituras em rede UNC). Os formulários nunca chamam `Dispose()` sobre o ícone compartilhado.
* **Cobertura (6 janelas visíveis + bandeja):** `AppIconProvider.GetAppIcon()` é aplicado a `MainForm`, `ExecutionProgressForm`, `AccessGateDialog`, `ActionHelpDialog`, `ElevationCredentialDialog`, ao `Form` avulso de visualização de logs em `MainForm.OnViewLogsClick` e ao `_notifyIcon.Icon` de `BackgroundStatusBannerForm` (cujo formulário usa `FixedToolWindow` sem barra de ícone própria).

## Alternatives Considered

### Alternativa A: Manter `MainForm` apenas oculto (`Hide()`) com desvinculação de `Owner`

* **Prós:** alteração mínima em `Program.cs`, mantendo `Application.Run(mainForm)`.
* **Contras:** mantém `MainForm` vivo em memória durante toda a execução, deixando o processo exposto a callbacks assíncronos residuais (como `MessageBox.Show(this, ...)` em `OnBackupDriversClick`) e exigindo bloqueio explícito de reabertura.
* **Motivo da rejeição:** Rejeitado pelo autor: a destruição imediata via `SessionApplicationContext` elimina o `MainForm` da memória no momento em que o técnico ativa o modo ausente, impedindo reexibição ou diálogos residuais.

### Alternativa B: Embutir o `.ico` via `/win32icon:` + `/resource:` (stream embarcado no assembly)

* **Prós:** evita leitura de disco/UNC em runtime ao carregar o ícone e preserva os 4 frames de resolução diretamente do stream do assembly.
* **Contras:** duplica os bytes do `.ico` dentro do executável (como recurso PE e como manifest resource) e exige sincronizar identificadores lógicos entre `/resource:` no `scripts/build.ps1` e `<LogicalName>` no `.csproj`.
* **Motivo da rejeição:** Rejeitado pelo autor: utilizar apenas `/win32icon:` combinado com cache único via `Icon.ExtractAssociatedIcon` e fallback para `SystemIcons.Shield` evita duplicar bytes do `.ico` no executável e elimina a necessidade de sincronizar `/resource:` com `<LogicalName>`.

### Alternativa C: Adicionar o botão `"Tecnico Ausente"` na barra inferior de `ExecutionProgressForm`

* **Prós:** agrupa todos os botões de ação no rodapé da janela.
* **Contras:** com `ClientSize` de `800px` há apenas `58px` livres entre `_btnCancel` e `_btnCopySummary`, e na largura mínima (`720px`) os botões já se sobrepõem em `38px`.
* **Motivo da rejeição:** Rejeitado pelo autor: posicionar o controle no cabeçalho (`pnlHeader`) evita colisão de layout e permite transformar o botão em selo visual de estado ativo.

## Non-Functional Requirements

* **Compatibilidade C# 5.0 e Zero `.resx`:** todo código deve compilar com `csc.exe` v4.0.30319 (`/warnaserror+`, `/target:winexe`) sem bibliotecas NuGet ou recursos `.resx`.
* **Destruição determinística e segurança cross-thread:** o encerramento do `MainForm` ao ativar o Modo Técnico Ausente deve desinscrever delegates de progresso e proteger callbacks assíncronos (como `OnBackupDriversClick`) contra `ObjectDisposedException` / `InvalidOperationException`, sem alternar `ShowInTaskbar` após a criação do handle.
* **Testabilidade headless:** as regras de transição do Modo Técnico Ausente residem em `Core/` sem referência a `System.Windows.Forms` para execução direta no `TecnicoBrasfort.Tests.exe`.
* **Resiliência em rede UNC (`\\servidor\...`) e GDI:** `AppIconProvider` lê `Icon.ExtractAssociatedIcon` uma única vez em memória, faz cache inclusive do fallback `SystemIcons.Shield` e nunca descarta a instância compartilhada por formulário.

--------------------------------------------------------------------------------

## Detailed Implementation Plan

### Target Files to Create/Modify

#### 1. `src/TecnicoBrasfort/Core/UnattendedSessionState.cs` (Create)
* **Type / Scope:** Máquina de estados pura em C# 5.0 (namespace `TecnicoBrasfort.Core`, sem dependências de WinForms) para testes headless.
* **Proposed Changes:** Definir `public sealed class UnattendedSessionState` com propriedades `public bool IsRunning { get; private set; }` e `public bool IsUnattendedMode { get; private set; }`, além dos métodos:
  * `public void Start()` (`IsRunning = true`).
  * `public void Complete()` (`IsRunning = false`).
  * `public bool TryActivateUnattended()` (retorna `true` e define `IsUnattendedMode = true` apenas se `IsRunning && !IsUnattendedMode`).
  * `public void ActivateUnattendedAfterConfirmation()` (define `IsUnattendedMode = true` para honrar confirmação já aprovada caso a fila termine durante o `MessageBox`).
  * `public bool ShouldShowOwnerOnRestore()` (retorna `!IsUnattendedMode`).

#### 2. `scripts/New-AppIcon.ps1` (Create)
* **Type / Scope:** Script utilitário PowerShell para geração reproduzível do ícone multi-resolução.
* **Proposed Changes:** Resolver o caminho de saída via `$PSScriptRoot` (`Join-Path (Split-Path -Parent $PSScriptRoot) "src\TecnicoBrasfort\Assets\app.ico"`), criar o diretório `Assets\` se ausente, desenhar via `System.Drawing` (`PixelFormat.Format32bppArgb`, `SmoothingMode.AntiAlias`, descartando todos os objetos GDI em `try/finally`) o emblema geométrico de escudo (`#303841`) com borda (`#76ABAE`) e símbolo técnico (`#FF5722`) nos tamanhos `16`, `32`, `48` e `256`. Gravar o arquivo `.ico` com cabeçalho `ICONDIR` (`reserved=0, type=1, count=4`), quatro registros `ICONDIRENTRY` (`bWidth`/`bHeight` = `16`, `32`, `48`, e `0` para `256`; `Planes=1, BitCount=32`) e payloads PNG por frame.

#### 3. `src/TecnicoBrasfort/Assets/app.ico` (Create)
* **Type / Scope:** Ativo binário de ícone padrão do projeto (`16x16`, `32x32`, `48x48`, `256x256`).
* **Proposed Changes:** Gerado por `scripts/New-AppIcon.ps1` e versionado no repositório para uso no build.

#### 4. `src/TecnicoBrasfort/UI/AppIconProvider.cs` (Create)
* **Type / Scope:** Provedor estático em cache de ícone para WinForms (`UI/`).
* **Proposed Changes:** Expor `public static Icon GetAppIcon()` apoiado por `private static readonly Icon _cachedIcon = LoadAppIcon();`. O método `LoadAppIcon()` invoca `Icon.ExtractAssociatedIcon(Application.ExecutablePath)` dentro de `try/catch`; em caso de retorno `null` ou exceção, retorna `SystemIcons.Shield` (armazenando o fallback em `_cachedIcon` para não repetir falhas sobre UNC). Os formulários atribuem a referência sem chamar `Dispose()`.

#### 5. `scripts/build.ps1` (Modify)
* **Type / Scope:** Pipeline de compilação (`csc.exe` v4.0.30319).
* **Proposed Changes:** Validar `Test-Path` de `src\TecnicoBrasfort\Assets\app.ico` e adicionar `/win32icon:$IconPath` aos argumentos de compilação do `TecnicoBrasfort.exe`. Manter `TecnicoBrasfort.Tests.exe` sem `/win32icon:`.

#### 6. `src/TecnicoBrasfort/TecnicoBrasfort.csproj` (Modify)
* **Type / Scope:** Manifesto de projeto MSBuild (`net48` / `LangVersion 5`).
* **Proposed Changes:** Adicionar `<ApplicationIcon>Assets\app.ico</ApplicationIcon>` dentro de `<PropertyGroup>`.

#### 7. `src/TecnicoBrasfort/Program.cs` (Modify)
* **Type / Scope:** Ponto de entrada `[STAThread]` e gerenciador de ciclo de vida WinForms.
* **Proposed Changes:** Criar `private sealed class SessionApplicationContext : ApplicationContext` com construtor sem parâmetros e método `public void PromoteToPrimary(Form nextMainForm)` (define `MainForm = nextMainForm` **antes** de fechar e descartar o `Form` anterior). No `Main`, substituir `using (MainForm mainForm = ...)` por `using (SessionApplicationContext context = new SessionApplicationContext())`, instanciar `MainForm` passando `context.PromoteToPrimary`, atribuir `context.MainForm = mainForm;` e executar `Application.Run(context)`.

#### 8. `src/TecnicoBrasfort/UI/MainForm.cs` (Modify)
* **Type / Scope:** Formulário principal, backup de drivers e visualizador ad-hoc de logs.
* **Proposed Changes:**
  * Atualizar o único construtor de `MainForm` para receber `Action<Form> promoteProgressToPrimary` e repassar à `ExecutionProgressForm` em `OnExecuteSelectedClick`.
  * Refatorar os delegates anônimos de `_activeProgressForm.ExecutionFinished` e `_activeProgressForm.FormClosed` para métodos nomeados (`OnProgressExecutionFinished`, `OnProgressFormClosed`), guardando `_btnExecute.Enabled = true` com `if (!IsDisposed && !_btnExecute.IsDisposed)` e criando `DetachActiveProgressForm()` chamado em `OnFormClosing` / `Dispose(bool)`.
  * Proteger `BeginInvoke` em `OnBackupDriversClick` com `try/catch (ObjectDisposedException / InvalidOperationException)` e `if (IsDisposed) return;` dentro do delegate.
  * Aplicar `Icon = AppIconProvider.GetAppIcon()` no construtor de `MainForm` e no `logForm` criado em `OnViewLogsClick`.

#### 9. `src/TecnicoBrasfort/UI/ExecutionProgressForm.cs` (Modify)
* **Type / Scope:** Tela de progresso modeless e controle do Modo Técnico Ausente.
* **Proposed Changes:**
  * Atualizar o construtor para receber `Action<Form> promoteToPrimary` (obrigatório pelo único chamador `MainForm`), aplicar `Icon = AppIconProvider.GetAppIcon()` e ampliar `MinimumSize` de `(720, 560)` para `(780, 560)` (`ShowInTaskbar` permanece `true` desde a criação).
  * Substituir `_isRunning` por `_sessionState` (`UnattendedSessionState`) em `StartExecution()` (`Start()`), `OnBatchCompleted()` (`Complete()`), `OnMinimizeBackgroundClick()`, `OnCancelClick()` e `OnFormClosing()`.
  * Ajustar `_lblStep` para `Size = new Size(432, 26)` com `AutoEllipsis = true`; adicionar `_btnUnattended` (`"Tecnico Ausente"`) em `Location = new Point(456, 12)`, `Size = new Size(180, 26)`, `Anchor = AnchorStyles.Top | AnchorStyles.Right`, e um `Label` `_lblUnattendedActive` oculto nas mesmas coordenadas (`BackColor = ColorOrangeCta`, `ForeColor = Color.White`, texto `"Tecnico Ausente: ATIVO"`).
  * Ao clicar em `_btnUnattended`, se `_sessionState.IsRunning`, exibir `MessageBox.Show(this, ..., MessageBoxButtons.YesNo, MessageBoxIcon.Warning, MessageBoxDefaultButton.Button2)`. Ao confirmar `DialogResult.Yes`, chamar `_sessionState.ActivateUnattendedAfterConfirmation()` (cobrindo conclusão ocorrida durante o modal), definir `Owner = null`, invocar `_promoteToPrimary(this)`, alternar `_btnUnattended.Visible = false` e `_lblUnattendedActive.Visible = true`, atualizar `Text` com `"[Tecnico Ausente]"` e registrar `[MODO TECNICO AUSENTE] Painel principal fechado permanentemente para esta sessao.` no log.
  * Em `OnMinimizeBackgroundClick()`, consultar `_sessionState.ShouldShowOwnerOnRestore()` antes de chamar `_ownerForm.Hide()`.
  * Em `RestoreFromBackground()`, consultar `_sessionState.ShouldShowOwnerOnRestore()` antes de `_ownerForm.Show()`, restaurar `if (WindowState == FormWindowState.Minimized) WindowState = FormWindowState.Normal;`, chamar `Activate()`, e fechar `_bannerForm` via `_bannerForm.ForceClose()`.
  * Em `OnBatchCompleted()`, chamar `_sessionState.Complete()` e garantir `_btnUnattended.Enabled = false`; quando promovida como `MainForm` no `SessionApplicationContext`, fechar a `ExecutionProgressForm` (`X` ou `Fechar`) encerra todo o aplicativo.

#### 10. `src/TecnicoBrasfort/UI/BackgroundStatusBannerForm.cs`, `AccessGateDialog.cs`, `ActionHelpDialog.cs` e `ElevationCredentialDialog.cs` (Modify)
* **Type / Scope:** Consistência visual nos demais 4 formulários WinForms e bandeja do sistema.
* **Proposed Changes:** Aplicar `AppIconProvider.GetAppIcon()` a `Icon` em `AccessGateDialog`, `ActionHelpDialog` e `ElevationCredentialDialog`, e a `_notifyIcon.Icon` em `BackgroundStatusBannerForm`. Em `BackgroundStatusBannerForm`, adicionar `public void ForceClose()` que define `_isRunning = false` antes de chamar `Close()`.

#### 11. `tests/TecnicoBrasfort.Tests/V2CoreTests.cs` (Modify)
* **Type / Scope:** Testes unitários headless em C# 5.0.
* **Proposed Changes:** Registrar `UnattendedSessionState_TransitionsAndGuards_EnforceIrreversibility` em `V2CoreTests.Register(Action<string, Action> register)`, validando com `Assert.True` / `Assert.False`: (a) `TryActivateUnattended()` retorna `false` antes de `Start()`, `true` na primeira chamada com `IsRunning == true`, `false` na segunda chamada e `false` após `Complete()`; (b) `ActivateUnattendedAfterConfirmation()` ativa `IsUnattendedMode == true` mesmo após `Complete()`; (c) `ShouldShowOwnerOnRestore()` retorna `true` inicialmente e `false` após ativação (inclusive depois de `Complete()`).

#### 12. `AGENTS.md`, `README.md` e `graphify-out/` (Modify)
* **Type / Scope:** Governança, documentação e grafo arquitetural (Regras 1 e 6 do `AGENTS.md`).
* **Proposed Changes:** Atualizar a árvore de pastas da Seção 5 do `AGENTS.md` com `scripts/New-AppIcon.ps1`, `src/TecnicoBrasfort/Assets/app.ico`, `Core/UnattendedSessionState.cs`, `UI/AppIconProvider.cs` e `SessionApplicationContext` (`Program.cs`); atualizar fluxo de ciclo de vida, descrição de `scripts/build.ps1`, regras de negócio e histórico; atualizar `README.md` com o Modo Técnico Ausente e ícone padrão; executar `graphify update .` para sincronizar `graphify-out/`.

### Verification Plan

* **Geração e Verificação Binária do Ícone:** executar `powershell -ExecutionPolicy Bypass -File scripts/New-AppIcon.ps1` e validar os bytes de `src/TecnicoBrasfort/Assets/app.ico` via `[System.IO.File]::ReadAllBytes` confirmando cabeçalho `ICONDIR` (`type == 1`, `count == 4`) e larguras das 4 entradas (`16, 32, 48, 0`).
* **Compilação e Testes Headless:** executar `powershell -ExecutionPolicy Bypass -File scripts/build.ps1 -RunTests` garantindo compilação `/warnaserror+` sem `.resx` e todos os testes de `TecnicoBrasfort.Tests.exe` passando (`0` falhas).
* **Grafo e Governança:** executar `graphify update .` e revisar `git status` para confirmar ausência de arquivos soltos na raiz.
* **Validação Manual GUI (checklist pós-build):** confirmar ícone do `dist/TecnicoBrasfort.exe` no Explorer, nas 6 janelas WinForms visíveis e no `NotifyIcon`; iniciar fila, clicar em `"Tecnico Ausente"`, confirmar `Sim`, verificar ausência do `MainForm` na barra de tarefas e no `Alt+Tab`, testar minimizar/restaurar sem reexibir `MainForm` e fechar após término verificando encerramento do processo.

--------------------------------------------------------------------------------

*Drafted with EGM*
