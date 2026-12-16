# Relatório Consolidado — Stage 7 (Critic Review)

* **Alvo Auditado:** [tecnico_brasfort_v2_design.md](./tecnico_brasfort_v2_design.md) (`FeatureRange: Linhas 1..165`)
* **Revisores:** `egm-design`, `egm-structural`, `egm-style`
* **Data:** 2026-11-23

---

## Resumo Executivo

* **🔴 Blockers:** 2
* **🟠 Majors:** 5
* **🟡 Nits:** 6

---

## 🔴 Blockers

1. **[Blocker | `egm-design` & `egm-style`] Contorno da política Fail-Closed se `RequireAccessPassword` tiver default `false` quando `config.json` faltar**
   * **Escopo:** Linhas 32, 76–77, 92–94, 146.
   * **Correção:** Definir `AppConfig.RequireAccessPassword = true` por padrão no construtor (de modo que a ausência ou corrupção de `config.json` sempre bloqueie a abertura em produção, a menos que um `config.json` íntegro explicite `"RequireAccessPassword": false` em ambiente de laboratório).

2. **[Blocker | `egm-design`] `CryptographicOperations.FixedTimeEquals` inexistente no `.NET Framework 4.8` e parâmetros PBKDF2**
   * **Escopo:** Linhas 13, 32, 53, 77, 93–94, 146.
   * **Correção:** Implementar `FixedTimeEquals(byte[] a, byte[] b)` manualmente em C# 5.0 via acumulador XOR bitwise, validar `AccessIterations >= 100000`, salt >= 16 bytes e subkey de 32 bytes, e usar algoritmo idêntico entre C# e `New-AccessPasswordHash.ps1` (ex.: invocando `AccessGate.GenerateHash` do próprio binário no script PowerShell).

---

## 🟠 Majors

3. **[Major | `egm-design`] Marshal assíncrono (`BeginInvoke` + checagem `IsDisposed`/`IsHandleCreated`) e execução assíncrona de Backup de Drivers nas Ferramentas Rápidas**
   * **Escopo:** Linhas 65, 82–86, 97–99, 147.
   * **Correção:** Usar `BeginInvoke` protegido por `if (IsDisposed || !IsHandleCreated) return;` e executar `Backup de drivers` fora da thread de UI.

4. **[Major | `egm-design`] Encerramento de árvore de processos no cancelamento (`taskkill.exe /F /T /PID`) e propagação de `CancellationToken` em loops internos**
   * **Escopo:** Linhas 31, 99.
   * **Correção:** No cancelamento/timeout do `ProcessRunner`, executar `taskkill.exe /F /T /PID <pid>` antes de `process.Kill()` e checar `CancellationToken` nos loops de arquivos (`CleanTempFiles`), rede (`Ping`/`TcpClient`) e COM (`SearchPendingUpdates`).

5. **[Major | `egm-design`] Ciclo de vida do `BackgroundStatusBannerForm` (`ShowWithoutActivation`, `Alt+F4`, `NotifyIcon.Visible = false`) e transição sem `ShowDialog` fechado por `Hide()`**
   * **Escopo:** Linhas 31, 53, 85–86, 109, 134.
   * **Correção:** Sobrescrever `ShowWithoutActivation { get { return true; } }`, interceptar `CloseReason.UserClosing` no banner enquanto a fila roda, definir `notifyIcon.Visible = false` antes de `Dispose()` e alternar visibilidade do `ExecutionProgressForm` sem encerrar seu loop modal prematuramente.

6. **[Major | `egm-design`] Leitura 64-bit do Registro (`RegistryView.Registry64`) em `HasPendingSystemReboot()` e distinção de reboot pré-existente**
   * **Escopo:** Linhas 31, 59, 100.
   * **Correção:** Abrir `HKLM` com `RegistryView.Registry64` para ler `CBS\RebootPending` e `WindowsUpdate\Auto Update\RebootRequired`.

7. **[Major | `egm-style`] Especificar no documento os nomes e ações de todos os 5 combos**
   * **Escopo:** Linhas 13, 29, 96.
   * **Correção:** Listar explicitamente a composição dos Combos 1 a 5.

---

## 🟡 Nits

8. **[Nit | `egm-design`]** Usar `Clipboard.SetDataObject(text, true, 5, 100)` com `try/catch (ExternalException)` para evitar falha de clipboard em RDP/AnyDesk (Linhas 30, 33, 108).
9. **[Nit | `egm-structural`]** Divisor horizontal na linha 150 antes de `### Additional Resources`.
10. **[Nit | `egm-structural`]** Enxugar flags de compilador e propriedades internas nas linhas `27..115` do `FeatureRange`.
11. **[Nit | `egm-style`]** Substituir *"senha básica"* / *"controle simples"* por *"senha única validada via hash"* (Linhas 22, 128).
12. **[Nit | `egm-style`]** Simplificar *"na ordem técnica correta"* para *"na sequência"* (Linha 29).
13. **[Nit | `egm-style`]** Padronizar acentuação nos rótulos do CUJ 3 (Linha 64).
