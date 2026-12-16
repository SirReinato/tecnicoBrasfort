# Relatório de Revisão Arquitetural — Stage 8 (Intermediate Zoom Out Review)

* **Alvo Auditado:** [tecnico_brasfort_v2_design.md](./tecnico_brasfort_v2_design.md) (`Linhas 1..316`)
* **Contexto Cruzado:**
  * [AGENTS.md](../../AGENTS.md)
  * [zoom_out_report.md](./zoom_out_report.md) (Stage 5)
  * [comprehension_report.md](./comprehension_report.md) (Stage 6)
  * [critic_report.md](./critic_report.md) (Stage 7)
* **Revisor:** `egm-zoom-out` (Skeptical Architect)
* **Data:** 2026-11-23

---

## Veredito Executivo e Síntese de Interação (Stages 5, 6 e 7)

As mitigações propostas nos **Stages 6 e 7** convergem com a baseline de simplicidade do **Stage 5**, sem introduzir dependências externas ou quebrar o C# 5.0 / `csc.exe` v4.0.30319.

### 1. [Major] Convergência Criptográfica BCL (`Rfc2898DeriveBytes` + `FixedTimeEquals`) e Política Fail-Closed por Padrão
* **Escopo Afetado:** Linhas 13, 32, 76–77, 92–94, 146, 184, 188–190 e 209–211.
* **Diretriz:**
  * Implementar `FixedTimeEquals` manualmente via acumulador XOR em C# 5.0 e fazer `scripts/New-AccessPasswordHash.ps1` carregar `dist\TecnicoBrasfort.exe` (`Add-Type -Path`) chamando `AccessGate.GenerateHash(...)` para eliminar duplicação de algoritmo entre PowerShell 5.1 e C#.
  * Definir `AppConfig.RequireAccessPassword = true` no construtor em memória (`Models.cs`) para garantir política fail-closed incondicional caso `config.json` seja removido, mantendo `"RequireAccessPassword": false` apenas como exemplo explícito em `config.example.json`.

### 2. [Major] Disciplina de Altitude entre `FeatureRange` (`1..165`) e `DetailedRange` (`166..316`)
* **Escopo Afetado:** `Linhas 1..165` vs. `Linhas 166..299`.
* **Diretriz:**
  * Manter as `Linhas 1..165` em nível de contratos e garantias arquiteturais (incluindo a tabela dos 5 Combos), alocando as primitivas de implementação do Stage 7 (`BeginInvoke` com checagem de handle, `taskkill /F /T /PID`, `ShowWithoutActivation`, `RegistryView.Registry64`, `Clipboard.SetDataObject(..., true, 5, 100)`) nos itens específicos do `Detailed Implementation Plan` (`Linhas 166+`).

### 3. [Nit] Ciclo de Vida Modeless de `ExecutionProgressForm` (`Show(this)`) para Suportar Segundo Plano e Ferramentas Rápidas
* **Escopo Afetado:** Linhas 65, 82–86, 109, 272–280.
* **Diretriz:** Exibir `ExecutionProgressForm` via `Show(this)` (modeless controlado pelo `MainForm`, desabilitando apenas o botão de iniciar nova fila enquanto roda), permitindo `Hide()` seguro ao minimizar para o `BackgroundStatusBannerForm` e mantendo as Ferramentas Rápidas acessíveis.

### 4. [Nit] Reuso Estrito da `v1` em `IHostEnvironment.AppendAllText`, `AuditLogger` e `Modules/*`
* **Escopo Afetado:** Itens 14, 15, 16, 20–25, 34, 35 e 36.
* **Diretriz:** Reutilizar `IHostEnvironment.AppendAllText` em `SaveTicketSummary` (sem criar `WriteAllText`) e preservar sobrecargas compatíveis da `v1` em `AuditLogger` e `Modules/*` para manter `CoreTests.cs` e `ModulesTests.cs` intactos.
