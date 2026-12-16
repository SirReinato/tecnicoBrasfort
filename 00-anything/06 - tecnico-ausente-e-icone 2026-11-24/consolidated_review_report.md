# Consolidated Review Report

* **Target:** `00-anything/06 - tecnico-ausente-e-icone 2026-11-24/tecnico_ausente_e_icone_design.md`
* **Date:** 2026-11-24
* **Stages Executed:** Stage 5 (Initial Zoom Out), Stage 6 (Comprehension), Stage 7 (Critic: Design, Structural, Style), Stage 8 (Intermediate Zoom Out), Stage 9 (Implementation Readiness, Codebase Details, Style)

---

## Summary Counts

| Severity | Deduplicated Count |
| :--- | :---: |
| 🔴 **Blocker** | **5** |
| 🟡 **Major** | **7** |
| 🟢 **Nit** | **8** |

---

## 🔴 Blockers (Must Resolve Before Implementation)

### B1 — Event Unsubscription & `MainForm` Disposal Lifecycle (`Program.cs`, `MainForm.cs`, `ExecutionProgressForm.cs`)
* **Sources:** Stage 7 Design #2, Stage 9 Readiness #1, Stage 9 Codebase #2, Stage 6 #3, Stage 8 #3/#5.
* **Finding:**
  * `MainForm.cs` (`L606–614`) subscribes inline anonymous delegates to `_activeProgressForm.ExecutionFinished` and `FormClosed` that mutate `_btnExecute.Enabled = true`. Anonymous delegates cannot be unsubscribed, so closing/disposing `MainForm` leaves it rooted and lets callbacks hit a disposed `_btnExecute`.
  * `Program.cs` (`L133–136`) wraps `MainForm` in `using (MainForm mainForm = ...)`, which clashes with `SessionApplicationContext` ownership.
  * Toggling `ShowInTaskbar` after handle creation triggers `RecreateHandle()`, risking dropped `SafeBeginInvoke` callbacks and premature `ApplicationContext.HandleDestroyed` exit (`ShowInTaskbar` is already `true` by default).
  * `OnMinimizeBackgroundClick` (`ExecutionProgressForm.cs:450`) calls `_ownerForm.Hide()` without checking `ShouldShowOwnerOnRestore()`.
* **Required Fix:**
  1. Refactor `ExecutionFinished` and `FormClosed` handlers in `MainForm.cs` to named methods/stored delegate fields, guard `_btnExecute.Enabled = true` with `if (!IsDisposed && !_btnExecute.IsDisposed)`, and unsubscribe them in `DetachActiveProgressForm()` / `Dispose(bool)`.
  2. Replace `using (MainForm ...)` in `Program.cs` with `using (SessionApplicationContext context = ...)`; in `PromoteToPrimary(Form nextMainForm)`, assign `MainForm = nextMainForm` **before** calling `previousForm.Close()` and `previousForm.Dispose()`.
  3. Clear `Owner = null` without toggling `ShowInTaskbar` after handle creation, and guard `_ownerForm.Hide()` with `_sessionState.ShouldShowOwnerOnRestore()`.

### B2 — Circular Initialization Order in `Program.cs` (`SessionApplicationContext` vs. `MainForm`)
* **Sources:** Stage 9 Readiness #2, Stage 9 Codebase #1.
* **Finding:** Specifying `new SessionApplicationContext(mainForm)` while passing `context.PromoteToPrimary` to `new MainForm(...)` creates a compile-time circular constructor dependency.
* **Required Fix:** Specify parameterless `SessionApplicationContext context = new SessionApplicationContext()`, construct `MainForm` passing `context.PromoteToPrimary`, assign `context.MainForm = mainForm;`, and call `Application.Run(context)`.

### B3 — WinForms Modal-Loop Race During `"Técnico Ausente"` Confirmation (`ExecutionProgressForm.cs`)
* **Sources:** Stage 7 Design #1, Stage 8 #5.
* **Finding:** `MessageBox.Show` runs a nested message loop on the UI thread. `RunBatchWorker` can complete and marshal `OnBatchCompleted` (`IsRunning = false`) while the technician is reading the `Sim/Não` prompt. If `TryActivateUnattended()` rejects activation after `IsRunning` flips to `false`, the technician may walk away believing `MainForm` was closed.
* **Required Fix:** Define explicit post-dialog behavior: either check `if (!_sessionState.TryActivateUnattended()) return;` with an explicit warning message so the technician does not leave `MainForm` open by mistake, or honor confirmed intent when the prompt opened while running.

### B4 — Headless `Core/UnattendedSessionState.cs` Contract Contradiction (`L62, L66, L68` vs. `L128`)
* **Sources:** Stage 7 Structural #1, Stage 6 #1, Stage 5 #1, Stage 7 Design #8, Stage 9 Readiness #4, Stage 9 Codebase #4.
* **Finding:** Line 62 states `Core/UnattendedSessionState.cs` has zero WinForms dependency (required for `TecnicoBrasfort.Tests.exe`), but Line 68 specifies `ShouldMinimizeInsteadOfClose(CloseReason)` (`System.Windows.Forms.CloseReason`) and Line 66 names `ActivateUnattended()`, contradicting Line 128 (`TryActivateUnattended()` and `ShouldMinimizeInsteadOfClose(bool isUserClosing)`).
* **Required Fix:** Remove `CloseReason` from Technical Plan §1 and align all method names and signatures with `Core/UnattendedSessionState.cs` (`bool` / pure C# 5.0).

### B5 — Contradiction Between Multi-Resolution DPI Claims (CUJ 3 / Goals) and `Icon.ExtractAssociatedIcon`
* **Sources:** Stage 8 #1, Stage 5 #2, Stage 7 Design #3, Stage 7 Style #1.
* **Finding:** Goals (`L28`) and CUJ 3 (`L56`) claim all windows and `NotifyIcon` render DPI-appropriate frames from the multi-resolution `.ico` without repeated network reads. However, `Icon.ExtractAssociatedIcon(Application.ExecutablePath)` extracts only a single `32x32` `HICON` (downscaling for `16x16` title bars/tray) and performs Shell/disk I/O on first call over UNC.
* **Required Fix:** Either calibrate Goals (`L28`) and CUJ 3 (`L52–56`) to accurately state that Windows Explorer/Shell uses the multi-resolution PE frames while WinForms windows/tray share the single extracted `32x32` `HICON` cached on first load, or switch to `/resource:` embedded stream (`new Icon(stream)`).

---

## 🟡 Majors (Significant Design or Readiness Gaps)

### M1 — Trim Dead/Redundant Members in `UnattendedSessionState` & Wire All Remaining Methods
* **Sources:** Stage 5 #1, Stage 8 #2, Stage 6 #2, Stage 9 Readiness #4, Stage 9 Codebase #3.
* **Finding:** `ShouldExitApplicationOnProgressClose()` is dead code because `SessionApplicationContext` exits automatically when the promoted `ExecutionProgressForm` closes; `IsBackgroundMode` (`EnterBackground`/`LeaveBackground`) duplicates UI state unused by any decision rule. Additionally, Item 9 omits wiring `_sessionState` across `StartExecution()`, `OnMinimizeBackgroundClick()`, `RestoreFromBackground()`, `OnCancelClick()`, `OnFormClosing()`, and `OnBatchCompleted()`.
* **Required Fix:** Trim `UnattendedSessionState` to the minimal methods actually consumed (`IsRunning`, `IsUnattendedMode`, `Start()`, `Complete()`, `TryActivateUnattended()`, `ShouldShowOwnerOnRestore()`) and explicitly state where each replaces `_isRunning` in `ExecutionProgressForm`.

### M2 — Unhandled Cross-Thread Crash Risk in `MainForm.OnBackupDriversClick` (`MainForm.cs:687–699`)
* **Sources:** Stage 7 Design #4, Stage 8 #5, Stage 6 #6.
* **Finding:** `MainForm.OnBackupDriversClick` calls `BeginInvoke` from a background thread without `try/catch (ObjectDisposedException / InvalidOperationException)` and without checking `if (IsDisposed) return;` inside the delegate. Destroying `MainForm` while a driver backup is running can crash the process.
* **Required Fix:** Add a `SafeBeginInvoke` guard (catching `ObjectDisposedException` and `InvalidOperationException`, plus `if (IsDisposed) return;` inside the delegate) in `MainForm.cs`.

### M3 — Missing Exact Header Layout Coordinates, Active Badge Contrast, `AutoEllipsis`, DPI `MinimumSize`, and `MessageBoxDefaultButton.Button2`
* **Sources:** Stage 9 Readiness #3, Stage 7 Design #5, Stage 8 #3/#5, Stage 9 Codebase #6.
* **Finding:** Item 9 omits exact `Location`/`Size`/`Anchor` for `_btnUnattended` and `_lblStep`; disabling a WinForms `Button` washes out `ForeColor` into system gray; `_lblStep` shrinks and needs `AutoEllipsis = true`; `MinimumSize` should be finalized cleanly (e.g., `(780, 560)` or `MinimumSize = Size` in `OnLoad` without custom `Graphics.DpiX` math); confirmation `MessageBox.Show` needs `MessageBoxDefaultButton.Button2` to prevent accidental Enter confirmation.
* **Required Fix:** Specify exact bounds (`_btnUnattended` at `(456, 12)` `180x26` `Top | Right`, `_lblStep` `432x26` + `AutoEllipsis = true`), swap to a readable high-contrast `Label` badge on activation, specify `MinimumSize`, and mandate `MessageBoxDefaultButton.Button2`.

### M4 — `RestoreFromBackground` Un-Minimize & Programmatic Force-Close on `BackgroundStatusBannerForm`
* **Sources:** Stage 7 Design #6, Stage 8 #5.
* **Finding:** `RestoreFromBackground()` does not restore `WindowState = FormWindowState.Normal` or call `Activate()` if the user minimized the promoted `ExecutionProgressForm` via the taskbar. Also, `_bannerForm.Close()` while `_isRunning == true` hits `e.Cancel = true` in `BackgroundStatusBannerForm.OnFormClosing`.
* **Required Fix:** Reset `if (WindowState == FormWindowState.Minimized) WindowState = FormWindowState.Normal;` + `Activate()` in `RestoreFromBackground()`, and add a programmatic force-close method/flag on `BackgroundStatusBannerForm`.

### M5 — Binary `.ico` Encoding Contract (`scripts/New-AppIcon.ps1`) & Measurable Verification
* **Sources:** Stage 9 Readiness #5, Stage 7 Design #7, Stage 9 Style #5.
* **Finding:** `System.Drawing.Icon.Save()` cannot generate a 4-frame multi-resolution `.ico`. Item 2 lacks the binary ICO structure (`ICONDIR` + 4x `ICONDIRENTRY`, `bWidth=0, bHeight=0` for `256x256`, `PixelFormat.Format32bppArgb`, `try/finally` GDI `Dispose()`, `$PSScriptRoot` output path), and Verification Plan (`L182, L185`) lacks measurable checks.
* **Required Fix:** Document exact binary ICO layout (`16/32/48` DIB BMP or verified PNG + `256` PNG with `0,0` byte dimensions), GDI disposal, `$PSScriptRoot` resolution, and concrete PowerShell byte verification + observable GUI checks.

### M6 — Missing Test Registration & Concrete Edge-Case Assertions in `V2CoreTests.cs`
* **Sources:** Stage 9 Readiness #6.
* **Finding:** `TestRunner.cs` requires explicit registration in `V2CoreTests.Register(Action<string, Action> register)`. Item 11 lacks exact test names and edge-case assertions.
* **Required Fix:** List exact test method name(s) in `V2CoreTests.Register` and concrete `Assert.True`/`Assert.False` assertions for `TryActivateUnattended()` before `Start()`, while running, on duplicate call, after `Complete()`, and `ShouldShowOwnerOnRestore()`.

### M7 — Document Consistency, Accuracy & YAGNI Cleanup
* **Sources:** Stage 7 Structural #2/#3/#4/#5, Stage 7 Style #2, Stage 8 #4, Stage 9 Codebase #5, Stage 9 Style #1/#2/#3, Stage 6 #4.
* **Finding:**
  1. `Goals` (`L25`) & `CUJ 1` (`L44`) say `"removendo/ocultando"` contradicting `Close() + Dispose()`; update to `"fechando e descartando"`.
  2. ASCII diagram (`L77`) inverts ownership call: `MainForm.Show(ExecutionProgressForm)` -> `ExecutionProgressForm.Show(MainForm)`.
  3. Technical Plan §1 omits explicit file path for `SessionApplicationContext` (`Program.cs`).
  4. `Non-Functional Requirements` (`L117–121`) omits Feature 1 NFRs (deterministic disposal, zero leaked callbacks, headless testability).
  5. Item 10 (`L168–169`) says `"demais 5 janelas WinForms"` for 4 listed files; also `BackgroundStatusBannerForm` (`FixedToolWindow`, `ControlBox = false`, `ShowInTaskbar = false`) only displays `_notifyIcon.Icon` (6 visible window icons + `NotifyIcon`).
  6. Drop YAGNI compatibility constructor overloads (`"se necessário"` in Item 8, optional callback in Item 9) and manual `lock` in `AppIconProvider` (use `private static readonly Icon _cachedIcon = LoadAppIcon();`).
  7. Clarify closing behavior in Item 9 (`L166`): closing promoted `ExecutionProgressForm` terminates the application cleanly.

---

## 🟢 Nits (Clarity, Formatting & Minor Polish)

1. **Diacritics / `csc.exe` Encoding Consistency (`L91`, `L163–164`):** Standardize UI string literals to unaccented ASCII (matching existing `ExecutionProgressForm.cs` strings) or explicit `\u00e9` escapes so `csc.exe` v4.0.30319 does not produce codepage mojibake.
2. **Cache `SystemIcons.Shield` on Failure (`Item 4`):** Ensure `AppIconProvider` caches the fallback `SystemIcons.Shield` so failing UNC reads are never retried on subsequent window opens.
3. **Concrete Geometric Motif (`L95`):** Replace `"desenho geométrico de alto contraste"` with the actual emblem motif drawn by `scripts/New-AppIcon.ps1`.
4. **H3 Spacing, Mixed Labels & Colon Placement (`L42–56`, `L102–115`):** Add blank lines after `### Alternativa A/B/C`, standardize `Reason for Rejection:` to Portuguese (`Motivo da rejeição:`), and align colon placement in CUJs (`* **Given:**`).
5. **Filler & Subjective Phrasing (`L13, L26, L40, L98, L110, L132`):** Remove `"encerramento completo"`, `"integralmente"`, `"sem nunca"`, `"Cobertura completa"`, `"binário válido"`, and replace subjective `"enxuto/simples"` with concrete rationale.
6. **Governance & Tooling Context (`L29, L176–178, L184`):** Briefly clarify what `graphify` (`graphify update .`) and `AGENTS.md` Rules 1 & 6 refer to, and list the exact files added to `AGENTS.md` Section 5.
7. **Tooling Surface & Commit Split (`L130–136`):** Confirm whether `scripts/New-AppIcon.ps1` stays permanently in `scripts/` and implement/commit the two features atomically per `AGENTS.md` Rule 2.
8. **Persistent Audit Trail (`L91`):** Decide whether `[MODO TECNICO AUSENTE]` remains UI-log-only or also emits a lightweight `AuditLogger` entry.

---

## Traceability Matrix

| Consolidated ID | Originating Stage Findings |
| :--- | :--- |
| **B1** | Stage 7 Design #2, Stage 9 Readiness #1, Stage 9 Codebase #2, Stage 6 #3, Stage 8 #3/#5 |
| **B2** | Stage 9 Readiness #2, Stage 9 Codebase #1 |
| **B3** | Stage 7 Design #1, Stage 8 #5 |
| **B4** | Stage 7 Structural #1, Stage 6 #1, Stage 5 #1, Stage 7 Design #8, Stage 9 Readiness #4, Stage 9 Codebase #4 |
| **B5** | Stage 8 #1, Stage 5 #2, Stage 7 Design #3, Stage 7 Style #1 |
| **M1** | Stage 5 #1, Stage 8 #2, Stage 6 #2, Stage 9 Readiness #4, Stage 9 Codebase #3 |
| **M2** | Stage 7 Design #4, Stage 8 #5, Stage 6 #6 |
| **M3** | Stage 9 Readiness #3, Stage 7 Design #5, Stage 8 #3/#5, Stage 9 Codebase #6 |
| **M4** | Stage 7 Design #6, Stage 8 #5 |
| **M5** | Stage 9 Readiness #5, Stage 7 Design #7, Stage 9 Style #5 |
| **M6** | Stage 9 Readiness #6 |
| **M7** | Stage 7 Structural #2/#3/#4/#5, Stage 7 Style #2, Stage 8 #4, Stage 9 Codebase #5, Stage 9 Style #1/#2/#3, Stage 6 #4 |
| **Nits 1–8** | Stage 5 #4/#6, Stage 6 #5, Stage 7 Design #9, Stage 7 Structural #6/#7/#8/#9, Stage 7 Style #3/#4/#5/#6, Stage 9 Readiness #7/#8/#9, Stage 9 Style #4/#6 |
