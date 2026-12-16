# Stage 8 — Intermediate Zoom Out Review (`elevacao_adm_assistida_design.md`, lines 1..204)

Evaluated `elevacao_adm_assistida_design.md` against `AGENTS.md`, the `v2` codebase, and the proposed mitigations from Stage 5 (`zoom_out_report.md`), Stage 6 (`comprehension_report.md`), and Stage 7 (`critic_report.md`).

## Verdict on Stage 6 & Stage 7 Mitigations

| Proposed Mitigation (Stage 6 / Stage 7) | Zoom-Out Verdict | Rationale |
| :--- | :--- | :--- |
| **Dual retry flags (`--elevated-runas` / `--elevated-cred`) + clear `__COMPAT_LAYER`** (`D7-1`) | **Adopt** | Zero-bloat string flags keep `ElevationPolicy.Evaluate` pure/headless and prevent false `BlockedLoop` lockouts when `EnableLUA` changed without a reboot. |
| **`TokenLinkedToken` inspection in `ValidateAdminCredentials`** (`D7-1`) | **Trim / Simplify** | Reading 4-byte `TokenElevationType == 3` (`TokenElevationTypeLimited`) + catching Win32 `740` on relaunch achieves the exact same fallback in ~10 lines without secondary token/identity ceremony. |
| **Inline `RelaunchWithCredentials` inside `ElevationCredentialDialog`** (`C6-3`, `D7-3`) | **Adopt** | Eliminates cross-layer `SecureString` properties/fields, surfaces `1058`/`5`/`267`/`362` inline, and collapses `Program.cs`'s credential branch to `ShowDialog() == DialogResult.OK`. |
| **Process-local `%TEMP%` fallback with `LoadUserProfile = false`** (`D7-2`) | **Adopt (Keep Local)** | 4-line BCL directory check prevents `DISM.exe` failures without creating `C:\Users\<tech>` profiles on user workstations or expanding `IHostEnvironment`. |
| **`UacPolicyState` OS defaults (`true`, `3`) & zero-edit `EnvironmentContext` note** (`C6-1`, `C6-2`, `D7-5`) | **Adopt** | Prevents `default(int) == 0` false lockouts and clarifies why `EnvironmentContext.cs` already preserves `InteractiveUser` vs `ElevatedAdmin` with zero changes. |

---

## Findings

### Z8-1. 🟡 Major — Trim `TokenLinkedToken` P/Invoke Ceremony; Use `TokenElevationType == 3` + Win32 `740` Fallback
* **Scope:** lines 78–112, 178–192, and `D7-1`.
* **Rationale:** `GetTokenInformation(TokenElevationType)` returning `TokenElevationTypeLimited (3)` only occurs for split admin tokens under an active `EnableLUA = 1` kernel. Checking that 4-byte `int` + catching `Win32Exception(740)` handles pending-reboot desync without `TokenLinkedToken`.

### Z8-2. 🟡 Major — Adopt Inline Relaunch in `ElevationCredentialDialog` to Eliminate Cross-Layer `SecureString` Ceremony & Calibrate NFR
* **Scope:** lines 85–86, 111–116, 152, 182–192.
* **Rationale:** Calling `ValidateAdminCredentials` + `RelaunchWithCredentials` inside `ElevationCredentialDialog` keeps `SecureString` local to a single `using` block (`_txtPassword.Clear()` + `ZeroFreeBSTR` in `finally`), surfaces `1058`/`5`/`267`/`362` inline, and avoids `Dispose()` member-hiding traps.

### Z8-3. 🟡 Major — Reconcile `SkipAccessGateWhenElevated` Against Dummy PBKDF2 Hash Ceremony
* **Scope:** lines 31, 87–100, 168–176.
* **Rationale:** Since elevation now runs before `ConfigLoader`, either: (a) justify `SkipAccessGateWhenElevated` for `v2.0`/`v2.1` shared `config.json` compatibility and relax hash requirement when `SkipAccessGateWhenElevated && isElevatedAdmin`, or (b) clarify why `SkipAccessGateWhenElevated` is kept alongside `RequireAccessPassword`.

### Z8-4. 🟡 Major — Reuse `HostEnvironmentAdapter.OpenLocalMachineKey` and `ArgumentEscaper.JoinArguments`
* **Scope:** lines 101–112, 177–183.
* **Rationale:** Promote `HostEnvironmentAdapter.OpenLocalMachineKey()` to `public static` and reuse `ArgumentEscaper.JoinArguments` for retry flags; keep `%TEMP%` fallback out of `IHostEnvironment`.

### Z8-5. 🟡 Major — Keep Implementation Weeds Out of `FeatureRange` & Scope Mapped-Drive Handling Cleanly
* **Scope:** lines 26–33, 95–119, 160–196.
* **Rationale:** Keep `FeatureRange` focused on component boundaries, state transitions, and security invariants while placing exact P/Invoke signatures, C# attributes, and Win32 error tables in `Detailed Implementation Plan`.

### Z8-6. 🟢 Nit — Domain Pre-fill on Local Logon, No Hardcoded `"BRASFORT\"` in `src/`, and Standard `FixedDialog` Styling
* **Scope:** lines 81, 111–114, 182–191.
* **Rationale:** Leave prefix blank when `Environment.UserDomainName == Environment.MachineName`, avoid hardcoding `"BRASFORT\"` in `src/` (`AGENTS.md` Rule #5), and match `AccessGateDialog` `FixedDialog` styling.
