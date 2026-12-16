# Relatório Consolidado — Stage 9 (Implementation Readiness Test)

* **Alvo Auditado:** [tecnico_brasfort_v2_design.md](./tecnico_brasfort_v2_design.md) (`DetailedRange: Linhas 166..316`)
* **Revisores:** `egm-implementation-readiness`, `egm-codebase-details`, `egm-style`
* **Data:** 2026-11-23

---

## Resumo Executivo

* **🔴 Blockers:** 2
* **🟠 Majors:** 5
* **🟡 Nits:** 4

---

## 🔴 Blockers

1. **[Blocker | Todos os 3 revisores] Implementação explícita de `FixedTimeEquals` em C# 5.0 e paridade de `Rfc2898DeriveBytes` entre `AccessGate.cs` e `scripts/New-AccessPasswordHash.ps1`**
   * **Escopo:** Item 5 (Linhas 188–190) e Item 11 (Linhas 209–211).
   * **Correção:** Explicitar que `AccessGate.FixedTimeEquals(byte[] a, byte[] b)` é implementado manualmente em C# 5.0 via loop XOR bitwise (`CryptographicOperations.FixedTimeEquals` não existe no `net48`), usando PBKDF2 com salt de 16 bytes, subkey de 32 bytes e `AccessIterations >= 100000`, e fazendo `scripts/New-AccessPasswordHash.ps1` invocar diretamente `AccessGate.GenerateHash` do binário compilado (`dist\TecnicoBrasfort.exe`) para garantir 100% de compatibilidade no Windows PowerShell 5.1.

2. **[Blocker | `egm-implementation-readiness` & `egm-codebase-details`] Filtro exato no `scripts/build.ps1` para excluir `UI\*.cs` do build headless de testes**
   * **Escopo:** Item 4 (Linhas 185–187).
   * **Correção:** Especificar o filtro `Where-Object { $_.Name -ne "Program.cs" -and $_.Directory.Name -ne "UI" }` no `scripts/build.ps1`.

---

## 🟠 Majors

3. **[Major | `egm-implementation-readiness` & `egm-style`] Tabela completa dos 5 Combos e de todos os `ActionId` em `ActionCatalog.cs` e despacho no `BatchExecutionEngine.cs`**
   * **Escopo:** Item 17 (Linhas 227–229) e Item 19 (Linhas 233–235).
   * **Correção:** Listar todos os 19 `ActionId` em lote, as 5 Ferramentas Rápidas e a composição exata dos Combos 1 a 5, além da assinatura de `BatchExecutionEngine.Execute(...)`.

4. **[Major | `egm-implementation-readiness`] Sincronização multi-thread e marshal `BeginInvoke` nos formulários WinForms**
   * **Escopo:** Itens 9, 19, 30 e 31.
   * **Correção:** Especificar `BeginInvoke` com checagem `IsDisposed || !IsHandleCreated`, `ShowWithoutActivation` no banner e execução da fila em thread background.

5. **[Major | `egm-codebase-details`] Propagação de `CancellationToken` e remoção de `Console.Write("\r...")` em `DriversUpdatesModule`, `NetworkModule` e `ActiveDirectoryModule`**
   * **Escopo:** Itens 20–25 (Linhas 239–256).
   * **Correção:** Checar `cancellationToken.IsCancellationRequested` no loop de espera COM (`SearchPendingUpdates`), nos subcomandos de `ResetNetwork`/`RunConnectivityTests` e nas etapas de `RunDomainAndExchangeDiagnostics`, removendo `\r` na saída para WinForms.

6. **[Major | `egm-implementation-readiness` & `egm-codebase-details`] Sobrecargas retrocompatíveis nos 7 Módulos e no `AuditLogger`**
   * **Escopo:** Itens 16, 20–25, 35 e 36.
   * **Correção:** Manter sobrecargas compatíveis com a `v1` (delegando para `NullExecutionObserver.Instance` e `CancellationToken.None`) e adicionar sobrecargas com `(IExecutionObserver observer, CancellationToken cancellationToken)` retornando `ActionExecutionResult`.

---

## 🟡 Nits

7. **[Nit | `egm-implementation-readiness`]** Chamar `process.WaitForExit()` sem argumentos após o loop `WaitForExit(250)` no `ProcessRunner` para drenar buffers assíncronos (Linha 217).
8. **[Nit | `egm-style`]** Remover `"caso necessário"` na Linha 292 (`CoreTests.cs`).
9. **[Nit | `egm-style`]** Padronizar separadores de caminho e comando `npx graphify` / `graphify update .` no `Verification Plan` (Linhas 305–310).
10. **[Nit | `egm-codebase-details`]** Reutilizar `IHostEnvironment.AppendAllText` em `SaveTicketSummary` sem precisar criar `WriteAllText`.
