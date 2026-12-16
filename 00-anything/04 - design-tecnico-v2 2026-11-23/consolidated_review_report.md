# Relatório Consolidado de Revisão (Full Flow Stages 5–9) — Tecnico Brasfort v2

* **Documento Auditado:** [tecnico_brasfort_v2_design.md](./tecnico_brasfort_v2_design.md) (`Linhas 1..316`)
* **Relatórios das Etapas:**
  * Stage 5 (Initial Zoom Out): [zoom_out_report.md](./zoom_out_report.md)
  * Stage 6 (Comprehension Test): [comprehension_report.md](./comprehension_report.md)
  * Stage 7 (Critic Review): [critic_report.md](./critic_report.md)
  * Stage 8 (Intermediate Zoom Out): [intermediate_zoom_out_report.md](./intermediate_zoom_out_report.md)
  * Stage 9 (Implementation Readiness): [implementation_readiness_report.md](./implementation_readiness_report.md)
* **Data:** 2026-11-23

---

## Resumo Executivo Consolidado (Após Desduplicação)

* **🔴 Blockers:** 3 itens acionáveis
* **🟡 Majors:** 5 itens acionáveis
* **🟢 Nits:** 4 itens acionáveis

---

## 🔴 Blockers (Impeditivos de Segurança, Compilação e Build)

### [B-1] Política Fail-Closed Incondicional por Padrão (`AppConfig.RequireAccessPassword = true`)
* **Origem:** Stage 6 (Nit 1), Stage 7 (Blocker 1 & Style Major 2), Stage 8 (Major 1).
* **Escopo:** Linhas 32, 76–77, 92–94, 146, 184, 202, 211.
* **Descrição:** Se `AppConfig.RequireAccessPassword` tiver default `false` em memória quando `config.json` estiver ausente ou corrompido, bastaria copiar o `.exe` sem `config.json` para burlar a senha (*fail-open*).
* **Ação:** Definir `RequireAccessPassword = true` no construtor de `AppConfig` (`Models.cs`) para que a ausência ou falha de parse do `config.json` sempre bloqueie a execução; manter `"RequireAccessPassword": false` apenas como chave explícita em `config.example.json` para uso opcional em laboratório/testes.

### [B-2] Compatibilidade de `FixedTimeEquals` e `Rfc2898DeriveBytes` no `csc.exe` v4.0.30319 e PowerShell 5.1
* **Origem:** Stage 5 (Major 1), Stage 7 (Blocker 2), Stage 8 (Major 1), Stage 9 (Blocker 1 & Codebase Major 1 & Style Major 1).
* **Escopo:** Linhas 93–94, 188–190 (Item 5) e 209–211 (Item 11).
* **Descrição:** `CryptographicOperations.FixedTimeEquals` não existe no `.NET Framework 4.8`, e o construtor de 4 argumentos `Rfc2898DeriveBytes(..., HashAlgorithmName.SHA256)` exige cuidado de sobrecarga entre C# e PowerShell 5.1.
* **Ação:**
  1. Implementar `AccessGate.FixedTimeEquals(byte[] a, byte[] b)` manualmente em C# 5.0 via acumulador XOR bitwise (`diff |= a[i] ^ b[i]`).
  2. Usar explicitamente `new Rfc2898DeriveBytes(passwordBytes, saltBytes, iterations, HashAlgorithmName.SHA256)` com `GetBytes(32)`, validando `iterations >= 100000`, `saltBytes.Length >= 16` e `hashBytes.Length == 32`.
  3. Fazer `scripts/New-AccessPasswordHash.ps1` carregar `dist\TecnicoBrasfort.exe` (`Add-Type -Path`) e invocar `TecnicoBrasfort.Core.AccessGate.GenerateHash(...)` diretamente, garantindo 100% de paridade criptográfica sem duplicar código.

### [B-3] Filtro Explícito de Exclusão de `UI\*.cs` no `scripts/build.ps1` para Testes Headless
* **Origem:** Stage 9 (Blocker 2 & Codebase Major 4).
* **Escopo:** Linha 187 (Item 4: `scripts/build.ps1`).
* **Descrição:** O filtro de compilação de `dist\TecnicoBrasfort.Tests.exe` precisa excluir de forma determinística todos os arquivos de `src\TecnicoBrasfort\UI\`.
* **Ação:** Especificar `Where-Object { $_.Name -ne "Program.cs" -and $_.Directory.Name -ne "UI" }` no `scripts/build.ps1`.

---

## 🟡 Majors (Especificação de Catálogo, Concorrência WinForms, Cancelamento e Registro 64-bit)

### [M-1] Especificação Completa dos 5 Combos e de Todos os `ActionId` em `ActionCatalog.cs` e `BatchExecutionEngine.cs`
* **Origem:** Stage 6 (Nit 2), Stage 7 (Style Major 1), Stage 8 (Major 2), Stage 9 (Major 3 & Style Major 2).
* **Escopo:** Linhas 29, 96, 227–235 (Itens 17 e 19).
* **Ação:** Listar no documento os nomes e `ActionIds` exatos dos **5 Combos** (`combo_limpeza`, `combo_rede_remoto`, `combo_rede_completo`, `combo_ad_exchange`, `combo_checkup`), todos os 19 `ActionId` em lote e as 5 Ferramentas Rápidas, além da assinatura de despacho do `BatchExecutionEngine`.

### [M-2] Marshal Assíncrono (`BeginInvoke`), Ciclo de Vida Modeless (`Show(this)`) e Proteção do `BackgroundStatusBannerForm`
* **Origem:** Stage 7 (Majors 3 e 5), Stage 8 (Major 2 & Nit 3), Stage 9 (Major 4).
* **Escopo:** Linhas 85–86, 98, 108–109, 272–280 (Itens 30, 31 e 32).
* **Ação:**
  1. Usar `BeginInvoke` protegido por `if (IsDisposed || !IsHandleCreated) return;` na atualização da UI.
  2. Exibir `ExecutionProgressForm` via `Show(this)` (modeless controlado pelo `MainForm`, desabilitando apenas novo disparo de fila enquanto ativo) para que `Hide()` ao minimizar para o `BackgroundStatusBannerForm` não encerre o formulário, e executar `Backup de drivers` em worker thread.
  3. No `BackgroundStatusBannerForm`, sobrescrever `ShowWithoutActivation { get { return true; } }`, bloquear `CloseReason.UserClosing` (`Alt+F4`) enquanto a fila roda, usar `SystemIcons.Shield` no `NotifyIcon` e definir `notifyIcon.Visible = false` antes de `Dispose()`.

### [M-3] Encerramento de Árvore de Processos (`taskkill /F /T /PID`) e Propagação de `CancellationToken` nos Módulos
* **Origem:** Stage 7 (Major 4), Stage 9 (Codebase Majors 2 e 3 & Nit 7).
* **Escopo:** Linhas 99, 215–217 (Item 13) e 239–256 (Itens 20–25).
* **Ação:** No cancelamento/timeout do `ProcessRunner`, executar `taskkill.exe /F /T /PID <pid>` antes de `process.Kill()` (e chamar `process.WaitForExit()` sem argumentos após o loop `WaitForExit(250)` quando concluir normalmente); verificar `cancellationToken.IsCancellationRequested` nos loops de `CleanTempFiles`, `ResetNetwork`, `RunConnectivityTests`, `SearchPendingUpdates` (removendo `\r` da saída COM) e `RunDomainAndExchangeDiagnostics`.

### [M-4] Consulta 64-bit (`RegistryView.Registry64`) em `HasPendingSystemReboot()`
* **Origem:** Stage 7 (Major 6), Stage 8 (Major 2).
* **Escopo:** Linha 100 e Linhas 221–223 (Item 15: `HostEnvironmentAdapter.cs`).
* **Ação:** Especificar `RegistryKey.OpenBaseKey(RegistryHive.LocalMachine, RegistryView.Registry64)` ao verificar `CBS\RebootPending` e `WindowsUpdate\Auto Update\RebootRequired`.

### [M-5] Sobrecargas Retrocompatíveis nos 7 Módulos e no `AuditLogger` + Reuso de `AppendAllText`
* **Origem:** Stage 5 (Nits 3 e 4), Stage 8 (Nit 4), Stage 9 (Major 6, Style Nit 3 & Codebase Nit 5).
* **Escopo:** Itens 14, 15, 16, 20–25, 34, 35 e 36.
* **Ação:** Manter sobrecargas sem parâmetros nos módulos (delegando para `NullExecutionObserver.Instance` e `CancellationToken.None`) e manter os construtores da `v1` em `AuditLogger`, reutilizando `IHostEnvironment.AppendAllText` em `SaveTicketSummary` (sem criar `WriteAllText`).

---

## 🟢 Nits (Resiliência de Clipboard, Altitude e Estilo)

### [N-1] Retry em `Clipboard.SetDataObject(text, true, 5, 100)` para Sessões Remotas (RDP/AnyDesk)
* **Origem:** Stage 7 (Nit 8), Stage 8 (Major 2).
* **Escopo:** Itens 29 e 31 (`ActionHelpDialog.cs` e `ExecutionProgressForm.cs`).

### [N-2] Disciplina de Altitude no `FeatureRange` (`Linhas 1..165`)
* **Origem:** Stage 5 (Nit 2), Stage 7 (Structural Nit 2), Stage 8 (Major 2).
* **Escopo:** Linhas 27–115.

### [N-3] Ajustes Editoriais e Ortográficos (`CUJ 3`, `The Problem`, `Goals`, `Verification Plan`)
* **Origem:** Stage 7 (Style Nits 3, 4 e 5), Stage 9 (Style Nit 4).
* **Escopo:** Linhas 22, 29, 64, 128, 146, 305–310.

### [N-4] Divisor Horizontal antes de `### Additional Resources` (Template Default)
* **Origem:** Stage 7 (Structural Nit 1).
* **Escopo:** Linha 150.

---

## Matriz de Rastreabilidade (Traceability Matrix)

| ID Consolidado | Prioridade | Achados Brutos Mapeados (Stages 5 a 9) |
| :--- | :---: | :--- |
| **B-1** | 🔴 Blocker | Stage 6 Nit #1, Stage 7 Design Blocker #1, Stage 7 Style Major #2, Stage 8 Major #1 |
| **B-2** | 🔴 Blocker | Stage 5 Major #1, Stage 7 Design Blocker #2, Stage 8 Major #1, Stage 9 IR Blocker #1, Stage 9 Codebase Major #1, Stage 9 Style Major #1 |
| **B-3** | 🔴 Blocker | Stage 9 IR Blocker #2, Stage 9 Codebase Major #4 |
| **M-1** | 🟡 Major | Stage 6 Nit #2, Stage 7 Style Major #1, Stage 8 Major #2, Stage 9 IR Major #3, Stage 9 Style Major #2 |
| **M-2** | 🟡 Major | Stage 7 Design Major #3, Stage 7 Design Major #5, Stage 8 Major #2, Stage 8 Nit #3, Stage 9 IR Major #4 |
| **M-3** | 🟡 Major | Stage 7 Design Major #4, Stage 9 IR Nit #6, Stage 9 Codebase Major #2, Stage 9 Codebase Major #3 |
| **M-4** | 🟡 Major | Stage 7 Design Major #6, Stage 8 Major #2 |
| **M-5** | 🟡 Major | Stage 5 Nit #3, Stage 5 Nit #4, Stage 8 Nit #4, Stage 9 IR Major #5, Stage 9 Codebase Nit #5, Stage 9 Style Nit #3 |
| **N-1** | 🟢 Nit | Stage 7 Design Nit #7, Stage 8 Major #2 |
| **N-2** | 🟢 Nit | Stage 5 Nit #2, Stage 7 Structural Nit #2, Stage 8 Major #2 |
| **N-3** | 🟢 Nit | Stage 7 Style Nit #3, Stage 7 Style Nit #4, Stage 7 Style Nit #5, Stage 9 Style Nit #4 |
| **N-4** | 🟢 Nit | Stage 7 Structural Nit #1 |
