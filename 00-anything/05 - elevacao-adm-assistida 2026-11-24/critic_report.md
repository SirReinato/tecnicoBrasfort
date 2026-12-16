# Stage 7 — Critic Review Report (`FeatureRange: lines 1..157`)

Synthesized findings from **Design Critic**, **Structural Reviewer**, and **Style Reviewer** on `elevacao_adm_assistida_design.md` (`lines 1..157`).

---

## 🔴 Blockers

### D7-1. Desynchronization Between Registry (`EnableLUA`) and Active Kernel (Pending Reboot) + Filtered Split Tokens (`TokenElevationTypeLimited`)
* **Source:** `egm-design` | **Scope:** lines 17–20, 26–30, 78–86, 102–112.
* **Finding:** Changes to `EnableLUA` in Registry only take effect in `ntoskrnl`/`lsass` after a reboot:
  1. If GPO wrote `EnableLUA = 1` without rebooting (kernel still `EnableLUA = 0`), `ReadUacPolicy()` chooses `RelaunchWithRunAs(--elevated-attempt)`, which silently fails to prompt and triggers a false `BlockedLoop` lockout.
  2. If Registry has `EnableLUA = 0` while kernel is still `EnableLUA = 1` (e.g., launched with `__COMPAT_LAYER=RunAsInvoker`), `LogonUserW` returns a filtered split token (`TokenElevationTypeLimited = 3`) where `WindowsPrincipal.IsInRole(Administrator)` is `false` even for valid `Workstation Administrators` members, and `RelaunchWithCredentials` fails with Win32 `740`.
* **Remediation:**
  1. Replace the single `--elevated-attempt` flag with two distinct single-shot flags (`--elevated-runas` and `--elevated-cred`) and clear `__COMPAT_LAYER` before relaunching: if `--elevated-runas` arrives un-elevated, fall back once to `ElevationCredentialDialog` (`--elevated-cred`).
  2. In `ValidateAdminCredentials`, if `IsInRole(Administrator)` is `false`, inspect `GetTokenInformation(TokenElevationType)` / `TokenLinkedToken`; if `TokenElevationTypeLimited` has an admin linked token (or `RelaunchWithCredentials` hits Win32 `740`), fall back to `RelaunchWithRunAs`.

### D7-2. Win32 UPN `NULL` Domain Contract in `LogonUserW`, `UseShellExecute = false`, and Missing `%TEMP%` Directory
* **Source:** `egm-design` | **Scope:** lines 29, 86, 105, 111–112.
* **Finding:**
  1. `LogonUserW` requires `lpszDomain = null` (`NULL` pointer, **not** `""`) when `lpszUsername` is a UPN (`user@domain`).
  2. In `.NET Framework 4.8`, `ProcessStartInfo.UseShellExecute` defaults to `true`; omitting `UseShellExecute = false` in `RelaunchWithCredentials` throws `InvalidOperationException`.
  3. With `LoadUserProfile = false`, if the technician has never logged into the workstation interactively, `TEMP`/`TMP` may point to a non-existent `C:\Users\Default\AppData\Local\Temp`, breaking `DISM.exe`.
* **Remediation:** Pass `string.IsNullOrEmpty(domain) ? null : domain` to `LogonUserW`, reject empty `UserName`, specify `UseShellExecute = false` and `LoadUserProfile = false` on `ProcessStartInfo`, and ensure `Path.GetTempPath()` exists on elevated startup (falling back `TEMP`/`TMP` to `C:\Windows\Temp` if missing).

---

## 🟡 Majors

### D7-3. Memory-Hygiene Contradiction (`SecureString` vs `string password`) & `seclogon` (`1058`) Assigned to Wrong Win32 API
* **Source:** `egm-design`, `egm-style` | **Scope:** lines 64–66, 85–86, 111–114, 152.
* **Finding:** `LogonUserW` talks to `lsass.exe` and succeeds even when `seclogon` is disabled (`1058` only occurs in `CreateProcessWithLogonW`), and `ValidateAdminCredentials` takes `string password` while line 152 claims `SecureString` + `ZeroFreeBSTR`. Also add Win32 error codes `1909` (locked out), `1330` (password expired), `1311` (no logon servers), and `1385`.
* **Remediation:** Accept `SecureString` in `ValidateAdminCredentials` (`Marshal.SecureStringToBSTR` + `ZeroFreeBSTR` in `finally`), execute `RelaunchWithCredentials` inside `ElevationCredentialDialog` before closing with `DialogResult.OK` so `1058`/`5`/`267` appear inline, and calibrate line 152 regarding WinForms `TextBox` buffers (`_txtPassword.Clear()`).

### D7-4. Desktop/OneDrive KFM Hydration & `WNetGetConnectionW` `"X:"` Contract
* **Source:** `egm-design` | **Scope:** lines 22, 32, 44–48, 110–112.
* **Finding:** `WorkingDirectory = System32` fixes `267`, but `CreateProcessWithLogonW` still reads the `.exe` and `config.json` from the user's Desktop (which may fail with `5` on redirected folders or `362` on unhydrated OneDrive KFM files). Also `WNetGetConnectionW` requires `"Z:"` without trailing backslash and `ERROR_MORE_DATA (234)` handling.

### D7-5. `UacPolicyState` Default `0` Lockout Trap & `AccessGate.IsConfigurationValid` Hash Prerequisite
* **Source:** `egm-design` | **Scope:** lines 31, 82–91, 99–103, 109, 152.
* **Finding:** Initialize `UacPolicyState` to Windows OS defaults (`EnableLua = true`, `ConsentPromptBehaviorUser = 3`) so missing registry keys never trigger `BlockedConsentDeny (0)`, and document that `RequireAccessPassword: true` still requires valid `AccessSaltBase64`/`AccessHashBase64` in `config.json` even when `SkipAccessGateWhenElevated: true` (plus the local-admin threat boundary).

### S7-1. Missing Template Sections (`Open Questions`, `Additional Resources`, `Future Improvements`, `Build e Testes Headless`) & Reference Links
* **Source:** `egm-structural` | **Scope:** lines 41–43, 95–119, 150–157.
* **Finding:** Add `## Open Questions`, `### Build e Testes Headless`, `## Additional Resources` (linking `AGENTS.md`, `concepts_brief.md`, and `tecnico_brasfort_v2_design.md`), and `## Future Improvements`.

### S7-2. Mermaid Flowchart Escaping (`#92;`), Decision Diamond, and Terminal Cancel/Exit Edges
* **Source:** `egm-structural` | **Scope:** lines 76–93.
* **Finding:** Replace `DOMAIN\\` with `DOMINIO#92;`, add a diamond node for `ElevationPolicy.Evaluate(...)`, and show parent exit (`-> Encerra`) and cancel transitions on `RUNAS`, `CRED`, `DLG`, and `GATE`, restoring Portuguese diacritics.

### S7-3. Split Compound `CUJ 4` Into Two Atomic Journeys
* **Source:** `egm-structural` | **Scope:** lines 62–66.
* **Finding:** Separate `config.json` fail-closed integrity (`CUJ 4`) from `seclogon` disabled (`1058`) diagnosis (`CUJ 5`).

### ST7-1. Calibrate Windows Subsystem Wording & Fix Language Mixing
* **Source:** `egm-style` | **Scope:** lines 18–20, 80–91, 134.
* **Finding:** Replace *"no kernel do Windows"* (line 18) with *"nos subsistemas Win32 de elevação e logon do Windows"*, and replace *"Rejected by author:"* (line 134) with *"Rejeitada pelo autor:"*.

---

## 🟢 Nits

* **ST7-2 / S7-4 / S7-6:** Remove decorative adverbs/superlatives (*"autenticamente"*, *"claramente"*, *"100%"*, *"máxima"*), standardize title as `Detecção Automática de Privilégio Administrativo e Elevação Assistida (Tecnico Brasfort v2.1)`, standardize `WNetGetConnectionW`, place colons inside bold (`**Given:**`), and normalize list bullet spacing (`*   `).
* **D7-6:** When `Environment.UserDomainName` equals `Environment.MachineName` (local account logged into a domain-joined PC), fall back to `IPGlobalProperties.GetIPGlobalProperties().DomainName` (if non-empty) for the pre-filled domain prefix.
