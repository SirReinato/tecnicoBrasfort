# Goldfish Annotated Review Report (v2)

**Status:** resolved
**Target:** `00-anything/04 - design-tecnico-v2 2026-11-23/tecnico_brasfort_v2_design.md` (`full file: Lines 1-316`)

## Prioritized Findings & AI Suggestions

### [Issue 1 (B-1)] [`egm-design` / `egm-style` / `egm-comprehension`] - Severity: Blocker
*   **Affected Scope:** [Lines 32, 76-77, 92-94, 146, 184, 202, 211](./tecnico_brasfort_v2_design.md#L32) (`AppConfig`, `AccessGate`, `config.example.json`)
*   **Discrepancy Description:** Se `AppConfig.RequireAccessPassword` tiver default `false` em memória quando `config.json` estiver ausente ou corrompido, copiar o `.exe` sem `config.json` burlaria a senha (*fail-open*).
*   **Rationale:** Definir `RequireAccessPassword = true` no construtor de `AppConfig` torna a política fail-closed incondicional na ausência ou erro de parse do `config.json`.
*   ***AI Suggestion:*** `PROPOSE FIX`
*   ***Justification:*** Fecha a brecha de contorno trivial da tela de senha em produção, mantendo `"RequireAccessPassword": false` apenas como chave explícita opcional em `config.example.json` para laboratório/testes.
*   ***Proposed Edit:***
    *   Location: `Goals` (Linha 32), Diagrama (Linha 77), `AccessGate` (Linhas 92–94), `Non-Functional Requirements` (Linha 146), `Models.cs` (Linha 202) e `AccessGate.cs` (Linha 211).
    *   Change: Especificar que `AppConfig.RequireAccessPassword` inicia como `true` por padrão em memória e que `AccessGate.IsConfigurationValid` bloqueia incondicionalmente quando `config.json` faltar ou falhar no parse.

---

### [Issue 2 (B-2)] [`egm-design` / `egm-zoom-out` / `egm-implementation-readiness` / `egm-codebase-details` / `egm-style`] - Severity: Blocker
*   **Affected Scope:** [Lines 93-94, 188-190, 209-211](./tecnico_brasfort_v2_design.md#L209-L211) (`New-AccessPasswordHash.ps1`, `AccessGate.cs`)
*   **Discrepancy Description:** `CryptographicOperations.FixedTimeEquals` não existe no `.NET Framework 4.8`, e `Rfc2898DeriveBytes(..., HashAlgorithmName.SHA256)` exige cuidados de sobrecarga entre C# 5.0 e Windows PowerShell 5.1.
*   **Rationale:** Implementar `FixedTimeEquals(byte[] a, byte[] b)` manualmente via acumulador XOR em C# 5.0 e fazer `scripts/New-AccessPasswordHash.ps1` invocar `AccessGate.GenerateHash` do binário compilado elimina erros de compilação e divergência de algoritmo.
*   ***AI Suggestion:*** `PROPOSE FIX`
*   ***Justification:*** Garante compilação limpa no `csc.exe` v4.0.30319 e paridade criptográfica 100% entre gerador PowerShell e validador C#.
*   ***Proposed Edit:***
    *   Location: Itens 5 e 11 (`scripts/New-AccessPasswordHash.ps1` e `AccessGate.cs`).
    *   Change: Explicitar `FixedTimeEquals` manual via XOR (`diff |= a[i] ^ b[i]`), derivação com `new Rfc2898DeriveBytes(Encoding.UTF8.GetBytes(password), saltBytes, iterations, HashAlgorithmName.SHA256)` extraindo `GetBytes(32)` (validando `iterations >= 100000`, `saltBytes.Length >= 16`, `hashBytes.Length == 32`), e `New-AccessPasswordHash.ps1` carregando `dist\TecnicoBrasfort.exe` (`Add-Type -Path`) para chamar `AccessGate.GenerateHash`.

---

### [Issue 3 (B-3)] [`egm-implementation-readiness` / `egm-codebase-details`] - Severity: Blocker
*   **Affected Scope:** [Lines 185-187](./tecnico_brasfort_v2_design.md#L185-L187) (Item 4: `scripts/build.ps1`)
*   **Discrepancy Description:** Falta o filtro exato de exclusão de `UI\*.cs` na compilação headless de `dist\TecnicoBrasfort.Tests.exe`.
*   **Rationale:** Sem o filtro exato de diretório, classes WinForms poderiam vazar para o binário de testes ou quebrar a compilação.
*   ***AI Suggestion:*** `PROPOSE FIX`
*   ***Justification:*** Torna a instrução de alteração de `scripts/build.ps1` determinística.
*   ***Proposed Edit:***
    *   Location: Item 4 (Linha 187).
    *   Change: Especificar `Where-Object { $_.Name -ne "Program.cs" -and $_.Directory.Name -ne "UI" }` no filtro de `$AppSourcesWithoutProgram` em `scripts/build.ps1`.

---

### [Issue 4 (M-1)] [`egm-comprehension` / `egm-style` / `egm-implementation-readiness`] - Severity: Major
*   **Affected Scope:** [Lines 29, 96, 227-235](./tecnico_brasfort_v2_design.md#L227-L235) (`ActionCatalog.cs`, `BatchExecutionEngine.cs`)
*   **Discrepancy Description:** Apenas o Combo 1 tem seus `ActionIds` listados; faltam a composição dos Combos 2 a 5, a lista completa dos 19 `ActionIds` em lote e a assinatura de despacho no `BatchExecutionEngine`.
*   **Rationale:** Especificar todos os 5 combos e todos os IDs evita adivinhação na implementação de `ActionCatalog.cs`, `BatchExecutionEngine.cs` e `V2CoreTests.cs`.
*   ***AI Suggestion:*** `PROPOSE FIX`
*   ***Justification:*** Fecha a última lacuna de especificação funcional antes do código.
*   ***Proposed Edit:***
    *   Location: Seção `ActionCatalog` (`FeatureRange` e Item 17 `ActionCatalog.cs` + Item 19 `BatchExecutionEngine.cs`).
    *   Change: Listar os 5 combos (`combo_limpeza`, `combo_rede_remoto`, `combo_rede_completo`, `combo_ad_exchange`, `combo_checkup`), os 19 `ActionId` em lote, as 5 Ferramentas Rápidas e a assinatura `BatchExecutionReport Execute(IList<ActionDefinition> actions, IExecutionObserver observer, CancellationToken cancellationToken)`.

---

### [Issue 5 (M-2)] [`egm-design` / `egm-zoom-out` / `egm-implementation-readiness`] - Severity: Major
*   **Affected Scope:** [Lines 85-86, 98, 108-109, 272-280](./tecnico_brasfort_v2_design.md#L272-L280) (`BackgroundStatusBannerForm`, `ExecutionProgressForm`, `MainForm`)
*   **Discrepancy Description:** `ShowDialog()` fechado por `Hide()` encerra o loop modal; `TopMost` sem `ShowWithoutActivation` rouba foco; `Alt+F4` fecha o banner; `Invoke` síncrono arrisca deadlock e `Backup de drivers` síncrono congelaria a UI.
*   **Rationale:** Usar `Show(this)` modeless no `ExecutionProgressForm`, `BeginInvoke` protegido por `IsDisposed || !IsHandleCreated`, `ShowWithoutActivation => true` + bloqueio de `CloseReason.UserClosing` no banner, `notifyIcon.Visible = false` antes de `Dispose()`, e execução de `Backup de drivers` via thread/fila assíncrona.
*   ***AI Suggestion:*** `PROPOSE FIX`
*   ***Justification:*** Garante estabilidade de threading WinForms e protege o atendimento em segundo plano contra fechamento acidental.
*   ***Proposed Edit:***
    *   Location: `UI/` (Itens 30, 31 e 32).
    *   Change: Documentar `Show(this)` modeless, `BeginInvoke` com checagem `IsDisposed || !IsHandleCreated`, `ShowWithoutActivation`, bloqueio de `UserClosing`, `SystemIcons.Shield` + `Visible = false` no `NotifyIcon`, e disparo assíncrono de `drv_backup`.

---

### [Issue 6 (M-3)] [`egm-design` / `egm-codebase-details` / `egm-implementation-readiness`] - Severity: Major
*   **Affected Scope:** [Lines 99, 215-217, 239-256](./tecnico_brasfort_v2_design.md#L215-L217) (`ProcessRunner.cs`, `Modules/*`)
*   **Discrepancy Description:** `Process.Kill()` no `net48` não mata processos filhos (`TiWorker`/`DismHost`), falta `WaitForExit()` final para drenar buffers assíncronos, e loops internos de `CleanTempFiles`, `NetworkModule`, `DriversUpdatesModule` (`\r`) e `ActiveDirectoryModule` precisam checar `CancellationToken`.
*   **Rationale:** Usar `taskkill.exe /F /T /PID <pid>` no cancelamento/timeout, `process.WaitForExit()` no término normal e checar `cancellationToken.IsCancellationRequested` entre etapas/loops dos módulos.
*   ***AI Suggestion:*** `PROPOSE FIX`
*   ***Justification:*** Evita processos órfãos e cancelamento lento em campo.
*   ***Proposed Edit:***
    *   Location: Item 13 (`ProcessRunner.cs`) e Itens 20–25 (`Modules/*`).
    *   Change: Especificar `taskkill.exe /F /T /PID`, `process.WaitForExit()` pós-loop, checagem de `CancellationToken` em `CleanTempFiles`/`ResetNetwork`/`RunConnectivityTests`/`SearchPendingUpdates`/`RunDomainAndExchangeDiagnostics`, e remoção de `\r` na saída de `SearchPendingUpdates`.

---

### [Issue 7 (M-4)] [`egm-design` / `egm-zoom-out`] - Severity: Major
*   **Affected Scope:** [Lines 100, 221-223](./tecnico_brasfort_v2_design.md#L221-L223) (`HostEnvironmentAdapter.cs`)
*   **Discrepancy Description:** Leitura padrão de `HKLM` pode sofrer redirecionamento WOW64 se rodar em 32-bit, ocultando `CBS\RebootPending`.
*   **Rationale:** Abrir `RegistryKey.OpenBaseKey(RegistryHive.LocalMachine, RegistryView.Registry64)`.
*   ***AI Suggestion:*** `PROPOSE FIX`
*   ***Justification:*** Garante leitura correta das chaves de reboot pendente do Windows 64-bit.
*   ***Proposed Edit:***
    *   Location: Item 15 (`HostEnvironmentAdapter.cs`).
    *   Change: Especificar uso de `RegistryView.Registry64` em `HasPendingSystemReboot()`.

---

### [Issue 8 (M-5)] [`egm-zoom-out` / `egm-codebase-details` / `egm-implementation-readiness` / `egm-style`] - Severity: Major
*   **Affected Scope:** [Lines 218-256, 287-295](./tecnico_brasfort_v2_design.md#L218-L226) (`IHostEnvironment`, `AuditLogger`, `Modules/*`, `CoreTests.cs`, `ModulesTests.cs`)
*   **Discrepancy Description:** Adicionar `WriteAllText` duplica `AppendAllText` já existente; quebrar assinaturas dos módulos e construtores de `AuditLogger` da `v1` gera churn desnecessário nos testes da `v1` (e Linha 292 usa *"caso necessário"*).
*   **Rationale:** Reutilizar `IHostEnvironment.AppendAllText` em `SaveTicketSummary` e preservar sobrecargas compatíveis da `v1` nos módulos e `AuditLogger` (delegando para `NullExecutionObserver.Instance` e `CancellationToken.None`).
*   ***AI Suggestion:*** `PROPOSE FIX`
*   ***Justification:*** Mantém 100% de compatibilidade com os testes da `v1` e reduz código boilerplate.
*   ***Proposed Edit:***
    *   Location: Itens 14, 15, 16, 20–25, 34, 35 e 36.
    *   Change: Remover `WriteAllText` (reutilizando `AppendAllText`), manter sobrecargas retrocompatíveis da `v1` nos módulos e `AuditLogger`, e remover `"caso necessário"` de `CoreTests.cs` (adicionando testes de `SaveTicketSummary` e `IExecutionObserver`).

---

### [Issue 9 (N-1)] [`egm-design`] - Severity: Nit
*   **Affected Scope:** [Lines 30, 33, 108, 271, 277](./tecnico_brasfort_v2_design.md#L271) (`ActionHelpDialog.cs`, `ExecutionProgressForm.cs`)
*   **Discrepancy Description:** `Clipboard.SetText` lança `ExternalException` quando a área de transferência está momentaneamente bloqueada por RDP/AnyDesk.
*   **Rationale:** Usar `Clipboard.SetDataObject(text, true, 5, 100)` com `try/catch (ExternalException)`.
*   ***AI Suggestion:*** `PROPOSE FIX`
*   ***Justification:*** Previne crash por bloqueio transitório de clipboard em atendimento remoto.
*   ***Proposed Edit:***
    *   Location: Itens 29 e 31.
    *   Change: Especificar `Clipboard.SetDataObject(text, true, 5, 100)` protegido por `try/catch (ExternalException)`.

---

### [Issue 10 (N-2)] [`egm-zoom-out` / `egm-structural`] - Severity: Nit
*   **Affected Scope:** [Lines 27-115](./tecnico_brasfort_v2_design.md#L27-L115) (`FeatureRange`)
*   **Discrepancy Description:** Flags de compilador (`/warnaserror+`, `/r:System.Windows.Forms.dll`) e nomes internos de atributos/controles (`[STAThread]`, `TableLayoutPanel`, `AccessSaltBase64`) descem a detalhes de código na seção arquitetural.
*   **Rationale:** Manter o `FeatureRange` em nível arquitetural, deixando identificadores de API e flags no `Detailed Implementation Plan`.
*   ***AI Suggestion:*** `PROPOSE FIX`
*   ***Justification:*** Melhora clareza e disciplina de altitude do documento.
*   ***Proposed Edit:***
    *   Location: Linhas 27–115.
    *   Change: Substituir flags/nomes internos por descrições conceituais mantendo os detalhes técnicos a partir da Linha 166.

---

### [Issue 11 (N-3)] [`egm-style`] - Severity: Nit
*   **Affected Scope:** [Lines 22, 29, 64, 128, 146, 305-310](./tecnico_brasfort_v2_design.md#L22) (`The Problem`, `Goals`, `CUJ 3`, `NFR`, `Verification Plan`)
*   **Discrepancy Description:** Expressões subjetivas (*"senha básica"*, *"controle simples"*, *"ordem técnica correta"*), rótulos sem acentuação no CUJ 3 e inconsistência de barra/comando `npx graphify` no `Verification Plan`.
*   **Rationale:** Padronização editorial e técnica.
*   ***AI Suggestion:*** `PROPOSE FIX`
*   ***Justification:*** Deixa o texto direto, sem adjetivação subjetiva e consistente com o `AGENTS.md`.
*   ***Proposed Edit:***
    *   Location: Linhas 22, 29, 64, 128, 146, 305–310.
    *   Change: Aplicar ajustes editoriais, acentuação nos rótulos do CUJ 3 e padronização de `npx graphify` / separadores de caminho.

---

### [Issue 12 (N-4)] [`egm-structural`] - Severity: Nit
*   **Affected Scope:** [Line 150](./tecnico_brasfort_v2_design.md#L150)
*   **Discrepancy Description:** Divisor horizontal antes de `### Additional Resources`.
*   **Rationale:** Segue o template literal `references/design_doc.md` e o documento `v1`.
*   ***AI Suggestion:*** `DECLINE`
*   ***Justification:*** Manter conformidade literal com o template base.
*   ***Proposed Edit:***
    *   Location: Nenhuma alteração necessária.
