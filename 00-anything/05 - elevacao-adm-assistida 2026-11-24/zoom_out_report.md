# Stage 5 — Initial Zoom Out Review (`elevacao_adm_assistida_design.md`, lines 1..204)

Overall, the root problem diagnosis (`EnableLUA = 0` ignoring `requireAdministrator` vs. `EnableLUA = 1` rejecting `CreateProcessWithLogonW` with Win32 `740`) is sound and addresses a real operational gap. However, from a high-altitude minimalism, YAGNI, and codebase-reuse perspective, the design introduces redundant configuration/code paths, speculative Win32 P/Invoke surface, cross-layer `SecureString` ceremony that contradicts its own NFR, duplicated registry/argument utilities already present in `Core/`, and implementation-level weeds inside `FeatureRange (1..157)`.

---

## Findings

### Z5-1. 🟡 Major — Redundant `SkipAccessGateWhenElevated` Flag vs. Existing `RequireAccessPassword: false`
* **Affected Scope:** `## Goals` (line 31), `## Technical Plan` (lines 78–92, 97–100), `## Alternatives Considered` (lines 124–135), `## Detailed Implementation Plan` (lines 168–176, 192).
* **Simplicity Rationale:** Under `v2.1`, no un-elevated process can ever reach `ConfigLoader` or `AccessGate` (lines 78–92, 192). Meanwhile, `AccessGate.cs` and `Models.cs` already enforce fail-closed blocking when `config.json` is missing, empty, or corrupted even when `"RequireAccessPassword": false`. Unless mixed `v2.0`/`v2.1` binaries sharing the exact same `config.json` file is a hard requirement, `SkipAccessGateWhenElevated` and `AccessGate.ShouldPromptForPassword` duplicate `"RequireAccessPassword": false` (and if retained while `RequireAccessPassword: true`, still force admins to populate PBKDF2 salt/hash values). Either justify mixed `v2.0`/`v2.1` coexistence explicitly or simplify by reusing `RequireAccessPassword: false`.

### Z5-2. 🟡 Major — Unachievable Memory-Safety NFR & Cross-Layer `SecureString` Ceremony
* **Affected Scope:** `## Technical Plan` (lines 86, 111, 114), `## Non-Functional Requirements` (line 152), `## Detailed Implementation Plan` (line 185).
* **Simplicity Rationale:** Line 152 mandates zero cleartext passwords in persistent managed memory (`SecureString` + `ZeroFreeBSTR`), yet WinForms `TextBox.Text` and `ValidateAdminCredentials(..., string password, ...)` allocate immutable `System.String` instances on the managed heap, and the un-elevated parent exits milliseconds after relaunch. Reconcile the NFR and signatures consistently (either pass `SecureString` end-to-end with `ZeroFreeGlobalAllocUnicode`/`ZeroFreeBSTR` and acknowledge WinForms `TextBox` buffer limits, or build `SecureString` locally inside `RelaunchWithCredentials`).

### Z5-3. 🟡 Major — Reinventing Existing `Core/` Utilities & Unnecessary Class/DTO Fragmentation
* **Affected Scope:** `## Technical Plan` (lines 72, 82, 101–112), `## Detailed Implementation Plan` (lines 177–182).
* **Simplicity Rationale:**
  1. `HostEnvironmentAdapter.OpenLocalMachineKey()` already implements `RegistryView.Registry64` with fallback to `RegistryView.Default`; reuse it instead of duplicating registry base-key logic.
  2. `BuildRetryArguments(string[] args)` forwards arbitrary CLI arguments even though `TecnicoBrasfort.exe` (`/target:winexe`) takes zero user CLI arguments; if retained, delegate to `ArgumentEscaper.JoinArguments`.
  3. Splitting static elevation helpers across two new `Core/` files (`ElevationPolicy.cs` + `ElevationService.cs`) can be kept lean if pure methods remain UI-free in `Core/`.

### Z5-4. 🟡 Major — Speculative Mapped-Drive P/Invoke (`WNetGetConnectionW` / `mpr.dll`)
* **Affected Scope:** `## The Problem` (line 22), `## Goals` (line 32), `## Technical Plan` (line 110), `## Detailed Implementation Plan` (line 182).
* **Simplicity Rationale:** `AGENTS.md` already mandates UNC paths (`\\servidor\...`) rather than mapped drives, and on `EnableLUA = 1` workstations Windows blocks mapped-drive `requireAdministrator` executables before `Main()` runs. Either drop `mpr.dll` P/Invoke in favor of a clear mapped-drive error message, or explicitly scope `WNetGetConnectionW` to `EnableLUA = 0` relaunch and add test/verification coverage.

### Z5-5. 🟡 Major — Altitude Drops ("Weeds") & Verbatim Duplication Inside `FeatureRange (1..157)`
* **Affected Scope:** `## Goals` (lines 26–33) and `### Mudanças nos Componentes` (lines 97–119) vs. `## Detailed Implementation Plan` (lines 160–196).
* **Simplicity Rationale:** `FeatureRange` embeds C# attributes (`[DataMember]`, `[OnDeserializing]`), exact boolean expressions (line 100 duplicated on line 176), Win32 numeric constants, and hex color codes. Keep `FeatureRange` focused on architecture, state transitions, and security invariants, reserving exact signatures and constants for `Detailed Implementation Plan`.

### Z5-6. 🟢 Nit — Custom Palette Skinning on `ElevationCredentialDialog`
* **Affected Scope:** `## Technical Plan` (line 114), `## Detailed Implementation Plan` (line 185).
* **Simplicity Rationale:** Existing startup/modal dialogs (`AccessGateDialog`, `ActionHelpDialog`) use clean WinForms `FixedDialog` styling (`Segoe UI`, `SystemIcons.Shield`, `Color.Firebrick`); align `ElevationCredentialDialog` with `AccessGateDialog` or keep palette usage minimal.

### Z5-7. 🟢 Nit — Hardcoding Internal Domain Literal `"BRASFORT\Workstation Administrators"` in `src/`
* **Affected Scope:** `## Goals` (line 30), `## Technical Plan` (lines 81, 111), `## Detailed Implementation Plan` (lines 182, 191).
* **Simplicity Rationale:** Per `AGENTS.md` Rule #5, avoid hardcoding `"BRASFORT\"` in `src/`; construct the group name dynamically at runtime (`Environment.UserDomainName + "\\Workstation Administrators"` or generic `Workstation Administrators` / `Administrators`).
