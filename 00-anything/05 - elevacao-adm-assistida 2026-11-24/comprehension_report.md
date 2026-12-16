## Feature Spec paraphrase

**How the existing system works, per this document:**
`TecnicoBrasfort.exe` (v2.0) is a C# 5.0 WinForms technician tool (compiled via `csc.exe` `/warnaserror+` without `.resx` or NuGet packages) that declares `requireAdministrator` in `app.manifest`, loads settings from `config.json` via `ConfigLoader`, enforces a fail-closed password prompt (`AccessGate` / `AccessGateDialog`) before opening `MainForm`, and logs actions via `AuditLogger`. Across the Brasfort workstation fleet, UAC settings vary: on machines where UAC is disabled (`EnableLUA = 0`) and a standard domain user is logged in, Windows silently ignores `requireAdministrator` and launches the app unprivileged, causing administrative operations (`sfc /scannow`, `DISM`, `netsh`, `Spooler` restart, and writing logs to `C:\Users\Public\Desktop\TecnicoBrasfort_Logs`) to fail. Furthermore, Windows prevents a single relaunch strategy from working everywhere (`Verb = "runas"` does not prompt for credentials when `EnableLUA = 0`, while launching with explicit credentials fails with Win32 error `740` when `EnableLUA = 1`), and requiring the technician to pass `AccessGateDialog` after already authenticating an admin account introduces double-authentication friction.

**What this proposes:**
Before loading configuration or showing `AccessGateDialog`, `Program.cs` will inspect the current Windows token (`WindowsBuiltInRole.Administrator`) and 64-bit UAC registry policies (`EnableLUA` and `ConsentPromptBehaviorUser`) to automatically guide elevation. If unprivileged under `EnableLUA = 1`, it either blocks with a clear GPO auto-deny diagnostic (`ConsentPromptBehaviorUser == 0`) or relaunches once via `runas` with a `--elevated-attempt` loop guard and `WorkingDirectory = System32`; if unprivileged under `EnableLUA = 0`, it opens a custom `ElevationCredentialDialog` pre-filled with the user's domain, pre-validates credentials and local `Administrators` membership inline via `LogonUserW` (providing specific diagnostics for bad passwords, missing `BRASFORT\Workstation Administrators` GPO, or disabled `seclogon`), resolves mapped network drives to UNC paths via `WNetGetConnectionW`, and relaunches with `SecureString` credentials. Once genuinely elevated, a new opt-in `SkipAccessGateWhenElevated` flag in a valid, intact `config.json` (defaulting to `false`) lets the app bypass `AccessGateDialog` and open `MainForm` directly without ever trusting CLI flags for access-gate bypass.

## Detailed Implementation Plan paraphrase

The implementation modifies seven existing files and creates three new C# 5.0 source files, keeping pure decision logic separated from Win32/UI concerns so it can be unit-tested headless. Specifically, it adds `SkipAccessGateWhenElevated` (default `false`) to `AppConfig` in `Core/Models.cs` and `config.example.json`, adds `AccessGate.ShouldPromptForPassword(ConfigLoadResult, bool)` in `Core/AccessGate.cs`, creates headless decision/parsing helpers in `Core/ElevationPolicy.cs` (`Evaluate`, `ParseCredentials`, retry-flag helpers), creates Win32/Registry64 integration in `Core/ElevationService.cs` (`IsCurrentProcessAdministrator`, `ReadUacPolicy`, `ResolveExecutablePath`, `ValidateAdminCredentials`, `RelaunchWithRunAs`, `RelaunchWithCredentials`), creates the `.resx`-free `UI/ElevationCredentialDialog.cs`, wires the startup elevation state machine at the top of `Program.Main`, and updates `AGENTS.md` and `README.md`. Verification runs `scripts/build.ps1 -RunTests` to validate strict C# 5.0 compilation and new unit tests in `V2CoreTests.cs`, followed by manual testing on an `EnableLUA = 0` workstation (`TI-1709`) from a standard user's Desktop to confirm inline error diagnostics, credential elevation, `AccessGateDialog` bypass, `MainForm` user/admin header display, `sfc /scannow`, and public log writing.

---

## Comprehension Gaps, Undefined Terms & Self-Containment Issues

### C6-1. 🟡 Major — Unexplained Preservation of `InteractiveUser` vs `ElevatedAdmin` and Undefined `AuditLogger`
* **Affected Scope:** lines 32, 48, 91, 160–196, 204.
* **Discrepancy Description & Rationale:** Line 32 sets a goal to preserve `ElevatedAdmin` vs `InteractiveUser` in `AuditLogger`, and lines 48, 91, and 204 require `MainForm` to render `Admin: BRASFORT\<tecnico> | Usuario: BRASFORT\joaozinho.teste` after credential relaunch, without explaining how existing `EnvironmentContext` resolves the interactive user (`explorer.exe` owner in the same `SessionId`) without needing edits to `AuditLogger` or `MainForm`.

### C6-2. 🟡 Major — Unspecified Registry Fallback Defaults in `ReadUacPolicy()` Risk False `BlockedConsentDeny`
* **Affected Scope:** lines 82–85, 103–104, 109, 179, 182.
* **Discrepancy Description & Rationale:** `ConsentPromptBehaviorUser == 0` triggers `BlockedConsentDeny`, which collides with C#'s `default(int) == 0`, whereas the Windows OS default when unconfigured is `3` (and `EnableLUA` OS default is `1`). Fallback defaults must be stated explicitly.

### C6-3. 🟡 Major — Ambiguous Cancellation and Post-Validation Relaunch Error Handling in `Program.cs`
* **Affected Scope:** lines 66, 84–86, 112, 185, 189–192.
* **Discrepancy Description & Rationale:** Behavior and exit codes when the user cancels `ElevationCredentialDialog` or UAC (`1223`), and how post-validation `Process.Start` errors (`5`, `267`, `1058`) are surfaced (`ElevationCredentialDialog` inline vs `MessageBox` in `Program.cs`), are ambiguous.

### C6-4. 🟡 Major — Signature vs. Memory-Security Contradiction in `ValidateAdminCredentials`
* **Affected Scope:** lines 111, 114, 152, 182, 185.
* **Discrepancy Description & Rationale:** Line 152 requires `SecureString` and `ZeroFreeBSTR` in `finally`, while line 111 defines `ValidateAdminCredentials(..., string password, ...)` with a managed `string`.

### C6-5. 🟢 Nit — Unstated Existing Contracts (`ConfigLoader`, `AccessGate.IsConfigurationValid`, `AppConfig.SetDefaults`)
* **Affected Scope:** lines 79, 87, 90, 98–100, 116, 173–176, 192.
* **Discrepancy Description & Rationale:** Explain briefly that `SetDefaults()` is an existing helper in `Core/Models.cs` invoked by both `AppConfig()` and `[OnDeserializing]`, and state the signature of `AccessGate.IsConfigurationValid`.

### C6-6. 🟢 Nit — Unstated `scripts/build.ps1` Discovery Assumptions, Working Directory, and Unlinked `AGENTS.md` Sections
* **Affected Scope:** lines 72, 127, 162–199.
* **Discrepancy Description & Rationale:** Note briefly why `scripts/build.ps1` requires no edits (automatic `.cs` globbing + `UI/`/`Program.cs` filter) and add clickable links to `AGENTS.md`.
