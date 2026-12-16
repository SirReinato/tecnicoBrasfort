### What this proposes

Este documento propõe evoluir o **Tecnico Brasfort** da versão `v1` (linha de comando) para a `v2`: uma aplicação desktop nativa em **Windows Forms (WinForms)** escrita em **C# 5.0 estrito / .NET Framework 4.8** (`/target:winexe`, binário único abaixo de 1 MB, sem arquivos `.resx` nem pacotes NuGet em runtime, compilada diretamente via `csc.exe` v4.0.30319). A nova interface (`MainForm` e modais em `UI/`) permite selecionar múltiplas ações por checkboxes, aplicar 5 combos pré-configurados (como o Combo 1 na ordem `Temp -> DISM /RestoreHealth -> SFC /scannow -> WinSxS`), consultar botões `[?]` com explicação e comando copiável (`ActionHelpDialog`), e acionar uma seção separada de 5 Ferramentas Rápidas. No núcleo (`Core/` e `Modules/`), o plano desacopla os 7 módulos e o `AuditLogger` de `Console.WriteLine` por meio de `IExecutionObserver` e `ActionExecutionResult`, adiciona autenticação inicial (`AccessGate` + `AccessGateDialog`) validada contra hash PBKDF2-SHA256 com salt em `config.json` (gerado por `scripts/New-AccessPasswordHash.ps1`, com política fail-closed), executa filas tolerantes a falhas com cancelamento cooperativo (`BatchExecutionEngine` + `ExecutionProgressForm`), oferece modo em segundo plano com banner compacto `TopMost` para o usuário final + ícone na bandeja (`BackgroundStatusBannerForm`), consolida a detecção de reinicialização necessária e grava automaticamente em disco o resumo de fechamento de chamado (`TicketSummaryBuilder` + `AuditLogger.SaveTicketSummary`), mantendo os testes unitários 100% headless (`V2CoreTests.cs`).

### How the existing system works, per this document

Segundo o documento, a `v1` do **Tecnico Brasfort** é um executável de console (`CLI`) compilado em C# 5.0 / `.NET Framework 4.8` via `scripts/build.ps1` e `csc.exe` v4.0.30319 (com manifesto `app.manifest` exigindo `requireAdministrator`), onde um menu em console (`UI/ConsoleMenu.cs`) aciona unitariamente comandos de manutenção do Windows e Active Directory distribuídos em 7 módulos (`MaintenanceModule`, `NetworkModule`, `PrintingModule`, `DiagnosticsModule`, `DriversUpdatesModule`, `ActiveDirectoryModule` e `AuditModule`). Esses módulos e o `AuditLogger` atualmente escrevem saídas diretamente via `Console.WriteLine` (e `Console.ReadLine` no `AuditModule`), utilizam `ConfigLoader`, `ProcessRunner`/`IProcessRunner` e `HostEnvironmentAdapter`/`IHostEnvironment` para ler `config.json` e executar processos externos, e gravam logs de auditoria em `ProgramData`. O projeto já conta com um executor nativo de testes unitários headless (`tests/TecnicoBrasfort.Tests/TestRunner.cs`, `CoreTests.cs` e `ModulesTests.cs`) que utiliza dublês como `FakeProcessRunner` e `FakeHostEnvironment` e é acionado via `scripts/build.ps1 -RunTests`.

---

### Achados de Compreensão (Comprehension Findings)

1. **Severity**: Nit
   * **Affected Scope**: `Core/AccessGate.cs` (linhas 32, 93-94, 146, 209-211) vs. `Detailed Implementation Plan` (linha 184) e `Verification Plan` (linha 312)
   * **Discrepancy Description & Rationale**: Explicitar se `AppConfig.RequireAccessPassword` passa a ter valor padrão `true` em memória quando `config.json` não existe (garantindo bloqueio fail-closed incondicional caso alguém copie apenas o `.exe` sem `config.json`), já que o `config.example.json` da linha 184 traz `false` como exemplo.

2. **Severity**: Nit
   * **Affected Scope**: `MainForm` / `ActionCatalog` — Definição dos 5 Combos (linhas 13, 29, 96, 229, 280)
   * **Discrepancy Description & Rationale**: O documento especifica os IDs e a ordem do Combo 1 (`maint_temp`, `maint_dism`, `maint_sfc`, `maint_winsxs`), mas não lista no próprio texto os nomes e `ActionIds` dos Combos 2 a 5.
