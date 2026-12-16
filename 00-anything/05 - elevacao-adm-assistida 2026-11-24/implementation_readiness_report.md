# Stage 9 — Implementation Readiness Report (`DetailedRange: lines 158..204`)

Synthesized findings from **Implementation Readiness Reviewer**, **Codebase Details Auditor**, and **Style Reviewer** on `elevacao_adm_assistida_design.md` (`lines 158..204`).

---

## 🔴 Blockers

### IR9-1. `AGENTS.md` Wrong Section Numbers & Missing Mandatory Governance Updates
* **Source:** `egm-codebase-details`, `egm-style`, `egm-implementation-readiness` | **Scope:** lines 162–164, 197–204.
* **Finding:** Line 164 cites *"Seções 3 e 5"*, whereas `config.json` keys live in **Seção 4** (Seção 3 is CLI commands). Adding the new `Core/` and `UI/` files and `SkipAccessGateWhenElevated` also requires updating **Seções 2, 4, 5, 6, 7, 8**, appending an entry to **`## 📜 Histórico de alterações deste arquivo`**, and running **`graphify update .`** in the Verification Plan.

### IR9-2. `seclogon` (`1058`) & Desktop ACL (`5`, `267`) Error Flow Across `ValidateAdminCredentials`, `ElevationCredentialDialog`, and `Program.cs`
* **Source:** `egm-codebase-details`, `egm-implementation-readiness` | **Scope:** lines 180–192.
* **Finding:** `LogonUserW` succeeds via `lsass.exe` even when `seclogon` is disabled; `1058`, `5`, `267`, and `740` only occur during `CreateProcessWithLogonW` (`RelaunchWithCredentials`). Furthermore, `Program.cs` must call `RelaunchWithCredentials` while `SecureString` is still alive (or invoke the relaunch callback directly inside `ElevationCredentialDialog` before closing with `DialogResult.OK` so `1058`/`5`/`267` errors render inline, while `DialogResult != OK` and UAC `1223` exit quietly with code `1` and successful relaunch exits with code `0`).

### IR9-3. Win32 P/Invoke Contracts (`LogonUserW` `null` Domain on UPN, `SecureString` Signature, `WNetGetConnectionW` `"X:"` Slicing, `UseShellExecute = false`)
* **Source:** `egm-implementation-readiness`, `egm-codebase-details` | **Scope:** lines 177–185.
* **Finding:**
  1. Specify exact signature `ValidateAdminCredentials(string domain, string userName, SecureString password, out bool isSplitTokenAdmin, out string errorMessage)` using `Marshal.SecureStringToBSTR` + `Marshal.ZeroFreeBSTR` in `finally`, and pass `string.IsNullOrEmpty(domain) ? null : domain` to `LogonUserW`.
  2. Specify `UseShellExecute = false` and `LoadUserProfile = false` in `RelaunchWithCredentials` (preventing `.NET Framework 4.8` `InvalidOperationException`).
  3. Specify `WNetGetConnectionW` slicing `"Z:"` (`exePath.Substring(0, 2)`, no trailing `\`) with `ERROR_MORE_DATA (234)` retry.

---

## 🟡 Majors

### IR9-4. `Dispose(bool disposing)` Override Requirement Under `/warnaserror+` (`CS0108`)
* **Source:** `egm-codebase-details` | **Scope:** line 185.
* **Finding:** `System.Windows.Forms.Form.Dispose()` is non-virtual; `ElevationCredentialDialog` must override `protected override void Dispose(bool disposing)` (calling `base.Dispose(disposing)`) to avoid `CS0108` under `csc.exe /warnaserror+`.

### IR9-5. Reuse `ArgumentEscaper.JoinArguments` & `HostEnvironmentAdapter.OpenLocalMachineKey`, and Keep `Core/` UI-Free
* **Source:** `egm-codebase-details`, `egm-implementation-readiness` | **Scope:** lines 177–182.
* **Finding:** Promote `HostEnvironmentAdapter.OpenLocalMachineKey()` to `internal static` and reuse it in `ReadUacPolicy()`; format retry arguments via `ArgumentEscaper.JoinArguments`; pass `exePath` from `Program.cs` (or `Assembly.GetEntryAssembly().Location`) so `Core/ElevationService.cs` never references `System.Windows.Forms`.

### IR9-6. `UacPolicyState` OS Defaults (`EnableLua = true`, `ConsentPromptBehaviorUser = 3`), `ShouldPromptForPassword` Guard, and Distinct Block Messages
* **Source:** `egm-implementation-readiness`, `egm-codebase-details`, `egm-style` | **Scope:** lines 174–192.
* **Finding:** Default `UacPolicyState` to `EnableLua = true` and `ConsentPromptBehaviorUser = 3`; guard `AccessGate.ShouldPromptForPassword` with `AccessGate.IsConfigurationValid(loadResult, out error)` first; separate `BlockedConsentDeny` vs `BlockedLoop` messages; and write complete method signatures instead of `(...)` ellipses.

### IR9-7. Expand Verification Plan (`EnableLUA = 1`, Valid Hash Config, Fail-Closed Check, `graphify update .`) & Unit Test Cases
* **Source:** `egm-style`, `egm-codebase-details`, `egm-implementation-readiness` | **Scope:** lines 193–204.
* **Finding:** Specify `"RequireAccessPassword": true` with valid PBKDF2 hash + `"SkipAccessGateWhenElevated": true` in manual verification, add `EnableLUA = 1` and fail-closed `config.json` checks, add `graphify update .`, and unit-test empty-username/UPN/spaces-quoting and Win32 error formatting in `V2CoreTests.cs`.

---

## 🟢 Nits

* **IR9-8:** Set `_txtUser.SelectionStart = _txtUser.Text.Length; _txtUser.SelectionLength = 0;` in `ElevationCredentialDialog.OnShown` so typing does not overwrite the pre-filled `DOMAIN\` prefix.
* **IR9-9:** Map exact Win32 account codes (`1326`, `1330`, `1331`, `1793`, `1907`, `1909`, `1311`, `1385`), wrap `WindowsIdentity` instances in `using`, normalize repository-root-relative file paths (strip `../../`), and include `SkipAccessGateWhenElevated = $false` in `scripts/New-AccessPasswordHash.ps1` output snippet.
