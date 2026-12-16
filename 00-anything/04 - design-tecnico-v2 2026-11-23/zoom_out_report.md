# Relatório de Revisão Arquitetural — Stage 5 (Initial Zoom Out Review)

* **Alvo Auditado:** [tecnico_brasfort_v2_design.md](./tecnico_brasfort_v2_design.md) (`Linhas 1..316`)
* **Revisor:** `egm-zoom-out` (Skeptical Architect)
* **Data:** 2026-11-23

---

## Veredito Executivo

O design da `v2` mantém o binário único abaixo de 1 MB em C# 5.0 / `.NET Framework 4.8` sem NuGet e sem arquivos `.resx`. Foram identificados **1 Major** e **3 Nits**:

### 1. [Major] Compatibilidade BCL no `csc.exe` v4.0.30319 (`Rfc2898DeriveBytes` / `FixedTimeEquals`) e Paridade entre C# e PowerShell
* **Escopo Afetado:** Linhas 13, 32, 77, 93–94, 188–190 e 209–211.
* **Racional:** `CryptographicOperations.FixedTimeEquals` não existe no `.NET Framework 4.8` (foi introduzido no .NET Core 2.1+) e a sobrecarga `Rfc2898DeriveBytes(..., HashAlgorithmName.SHA256)` no `csc.exe` v4.0.30319 / PowerShell 5.1 exige cuidado com sobrecargas ou implementação compatível com `mscorlib.dll` v4.0.30319. O script `scripts/New-AccessPasswordHash.ps1` pode invocar diretamente `AccessGate.GenerateHash(...)` (carregando `dist\TecnicoBrasfort.exe` ou `Add-Type`) para garantir 100% de paridade criptográfica sem duplicar algoritmo.

### 2. [Nit] Queda de Altitude na Seção de Arquitetura (`FeatureRange 1..165`)
* **Escopo Afetado:** Linhas 27, 30, 65, 72, 75, 78, 93, 100, 103, 107–109, 113, 148.
* **Racional:** Mover primitivas de código (`[STAThread]`, `Application.ThreadException`, `lock`, `TableLayoutPanel`, `/r:System.Windows.Forms.dll`) prioritariamente para o `Detailed Implementation Plan` (`Linhas 166+`).

### 3. [Nit] Reuso de `IHostEnvironment.AppendAllText` em vez de novo método `WriteAllText`
* **Escopo Afetado:** Itens 14, 15, 16 e 34 (Linhas 218–226, 287–289).
* **Racional:** `IHostEnvironment` da `v1` já possui `AppendAllText(string path, string content)`. Como `Fechamento_<HOSTNAME>_<YYYY-MM-DD>_<HHmmss>.txt` é único por execução, `AuditLogger.SaveTicketSummary` pode reutilizar `AppendAllText` sem expandir a interface `IHostEnvironment`.

### 4. [Nit] Preservar Sobrecargas Compatíveis da `v1` em `AuditLogger` e `Modules/*`
* **Escopo Afetado:** Itens 16, 20–25, 35 e 36.
* **Racional:** Manter sobrecargas sem parâmetros nos módulos (delegando para `(NullExecutionObserver.Instance, CancellationToken.None)`) e manter os construtores existentes do `AuditLogger` preserva 100% dos testes unitários da `v1` (`CoreTests.cs` e `ModulesTests.cs`) sem churn.
