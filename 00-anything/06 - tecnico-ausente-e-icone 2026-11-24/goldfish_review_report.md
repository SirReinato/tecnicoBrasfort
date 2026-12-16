# Goldfish Annotated Review Report

* **Status:** resolved
* **Target:** `00-anything/06 - tecnico-ausente-e-icone 2026-11-24/tecnico_ausente_e_icone_design.md` (`full file`)

## Prioritized Findings & AI Suggestions

### [Issue B1] [`egm-design` / `egm-implementation-readiness` / `egm-codebase-details`] - Severity: Blocker
* **Affected Scope:** Lines 71–86, 150–167 ([tecnico_ausente_e_icone_design.md](tecnico_ausente_e_icone_design.md#L71-L86)) (`Program.cs`, `MainForm.cs`, `ExecutionProgressForm.cs`)
* **Discrepancy Description:** `MainForm.cs` (`L606–614`) subscribes inline anonymous delegates to `_activeProgressForm.ExecutionFinished` and `FormClosed` that mutate `_btnExecute.Enabled = true`. Anonymous delegates cannot be unsubscribed, so closing/disposing `MainForm` leaves it rooted and lets callbacks hit a disposed `_btnExecute`. Additionally, `Program.cs` (`L133–136`) wraps `MainForm` in `using (MainForm mainForm = ...)`, clashing with `SessionApplicationContext` ownership; toggling `ShowInTaskbar` after handle creation risks `RecreateHandle()` and premature `ApplicationContext.HandleDestroyed` exit; and `OnMinimizeBackgroundClick` (`ExecutionProgressForm.cs:450`) calls `_ownerForm.Hide()` without checking `ShouldShowOwnerOnRestore()`.
* **Rationale:** WinForms `ApplicationContext` terminates on `HandleDestroyed`, anonymous delegates cannot be detached, and `ShowInTaskbar` is already `true` by default on `ExecutionProgressForm`.
* ***AI Suggestion:*** `PROPOSE FIX`
* ***Justification:*** Refactoring the two delegates to named methods, detaching them before `Close() + Dispose()`, switching `Program.cs` to `using (SessionApplicationContext ...)`, setting `MainForm = nextMainForm` before closing the previous form, keeping `ShowInTaskbar = true` from the constructor, and guarding `_ownerForm.Hide()` eliminates every lifecycle crash/leak vector.
* ***Proposed Edit:***
  * Location: Technical Plan §1 (`L71–86`) and Detailed Implementation Plan Items 7, 8, 9 (`L150–167`)
  * Change: Specify named methods (`OnProgressExecutionFinished`, `OnProgressFormClosed`) + `DetachActiveProgressForm()` in `MainForm.cs`; `using (SessionApplicationContext context = new SessionApplicationContext())` and `MainForm = nextMainForm` before `previousForm.Close(); previousForm.Dispose();` in `Program.cs`; remove post-handle `ShowInTaskbar = true` toggle (`ShowInTaskbar` stays `true` from construction); guard `_ownerForm.Hide()` in `OnMinimizeBackgroundClick` with `_sessionState.ShouldShowOwnerOnRestore()`.

### [Issue B2] [`egm-implementation-readiness` / `egm-codebase-details`] - Severity: Blocker
* **Affected Scope:** Lines 150–156 ([tecnico_ausente_e_icone_design.md](tecnico_ausente_e_icone_design.md#L150-L156)) (`Program.cs`, `MainForm.cs`)
* **Discrepancy Description:** Item 7 specifies `SessionApplicationContext(mainForm)` while passing `context.PromoteToPrimary` to `new MainForm(...)`.
* **Rationale:** Creates a compile-time circular constructor dependency.
* ***AI Suggestion:*** `PROPOSE FIX`
* ***Justification:*** Parameterless `SessionApplicationContext` followed by `MainForm` construction and `context.MainForm = mainForm;` breaks the cycle cleanly.
* ***Proposed Edit:***
  * Location: Detailed Implementation Plan Item 7 (`L150–152`)
  * Change: Instantiate `new SessionApplicationContext()`, construct `MainForm` with `context.PromoteToPrimary`, set `context.MainForm = mainForm;`, and call `Application.Run(context)`.

### [Issue B3] [`egm-design`] - Severity: Blocker
* **Affected Scope:** Lines 66–91 ([tecnico_ausente_e_icone_design.md](tecnico_ausente_e_icone_design.md#L66-L91)) (`ExecutionProgressForm.cs`)
* **Discrepancy Description:** `MessageBox.Show` runs a nested message loop on the UI thread. `RunBatchWorker` can complete and marshal `OnBatchCompleted` (`IsRunning = false`) while the technician is reading the `Sim/Não` confirmation prompt. If `TryActivateUnattended()` rejects activation after `IsRunning` flips to `false`, the technician may walk away assuming `MainForm` was closed.
* **Rationale:** Without a post-dialog contract, a completed batch during confirmation either leaves `MainForm` open silently or destroys `MainForm` while `IsUnattendedMode == false`.
* ***AI Suggestion:*** `PROPOSE FIX`
* ***Justification:*** If the confirmation dialog was opened while `IsRunning == true` and the technician confirmed `Sim`, honoring the confirmed intent via `ActivateUnattendedAfterConfirmation()` ensures `MainForm` is still destroyed and closing the finished window exits the process.
* ***Proposed Edit:***
  * Location: Technical Plan §1 (`L66`) and Detailed Implementation Plan Items 1 & 9 (`L128, L164`)
  * Change: Add `ActivateUnattendedAfterConfirmation()` on `UnattendedSessionState` (sets `IsUnattendedMode = true` even if `Complete()` ran while the `Sim/Não` dialog was open) and call it after `DialogResult.Yes`.

### [Issue B4] [`egm-structural` / `egm-comprehension` / `egm-zoom-out` / `egm-implementation-readiness`] - Severity: Blocker
* **Affected Scope:** Lines 62–68 vs. 128 ([tecnico_ausente_e_icone_design.md](tecnico_ausente_e_icone_design.md#L62-L68)) (`Core/UnattendedSessionState.cs`)
* **Discrepancy Description:** Line 62 states `Core/UnattendedSessionState.cs` has zero WinForms dependency, yet Line 68 specifies `ShouldMinimizeInsteadOfClose(CloseReason)` (`System.Windows.Forms.CloseReason`) and Line 66 names `ActivateUnattended()`, contradicting Line 128 (`TryActivateUnattended()` and `ShouldMinimizeInsteadOfClose(bool isUserClosing)`).
* **Rationale:** `Core/` is compiled into headless `TecnicoBrasfort.Tests.exe` without WinForms UI references (`scripts/build.ps1:80-82`).
* ***AI Suggestion:*** `PROPOSE FIX`
* ***Justification:*** Syncing Technical Plan §1 with pure C# 5.0 primitives resolves both the WinForms leak and the internal naming contradiction.
* ***Proposed Edit:***
  * Location: Technical Plan §1 (`L64–69`)
  * Change: Align method names with `TryActivateUnattended()` and `ShouldShowOwnerOnRestore()` without any `System.Windows.Forms` types.

### [Issue B5] [`egm-zoom-out` / `egm-design` / `egm-style`] - Severity: Blocker
* **Affected Scope:** Lines 28, 52–56, 95–98, 107–110 ([tecnico_ausente_e_icone_design.md](tecnico_ausente_e_icone_design.md#L28-L56)) (`AppIconProvider.cs`)
* **Discrepancy Description:** Goals (`L28`) and CUJ 3 (`L56`) claim all windows and `NotifyIcon` render DPI-appropriate frames from the multi-resolution `.ico`, whereas `Icon.ExtractAssociatedIcon` (chosen by the author in Option A) extracts only a single `32x32` `HICON` and performs initial Shell/UNC I/O.
* **Rationale:** Claiming multi-resolution DPI rendering in runtime WinForms forms contradicts the chosen `ExtractAssociatedIcon` mechanism.
* ***AI Suggestion:*** `PROPOSE FIX`
* ***Justification:*** Preserving the author's explicit choice of Option A (`/win32icon:` + cached `ExtractAssociatedIcon`) while calibrating Goals (`L28`) and CUJ 3 (`L56`) to accurately state that Windows Explorer/shell renders the multi-resolution PE icon frames while WinForms windows and `NotifyIcon` reuse the single cached `HICON` removes the contradiction.
* ***Proposed Edit:***
  * Location: Goals (`L28`) and CUJ 3 (`L56`)
  * Change: Calibrate CUJ 3 and Goals to distinguish Windows Explorer/shell multi-resolution PE frames (`16/32/48/256`) from the cached runtime `HICON` shared by the 6 visible WinForms windows and `NotifyIcon`.

### [Issue M1] [`egm-zoom-out` / `egm-comprehension` / `egm-implementation-readiness` / `egm-codebase-details`] - Severity: Major
* **Affected Scope:** Lines 64–69, 126–128, 158–167, 172–174 ([tecnico_ausente_e_icone_design.md](tecnico_ausente_e_icone_design.md#L126-L174))
* **Discrepancy Description:** `ShouldExitApplicationOnProgressClose()` is dead code because `SessionApplicationContext` exits automatically when the promoted `ExecutionProgressForm` closes; `IsBackgroundMode` (`EnterBackground`/`LeaveBackground`) duplicates UI state unused by any decision rule; and Item 9 omits wiring `_sessionState` across `StartExecution()`, `OnMinimizeBackgroundClick()`, `RestoreFromBackground()`, `OnCancelClick()`, `OnFormClosing()`, and `OnBatchCompleted()`.
* **Rationale:** Dead methods increase maintenance surface and un-wired fields leave `ExecutionProgressForm` inconsistent.
* ***AI Suggestion:*** `PROPOSE FIX`
* ***Justification:*** Trimming `UnattendedSessionState` to `IsRunning`, `IsUnattendedMode`, `Start()`, `Complete()`, `TryActivateUnattended()`, `ActivateUnattendedAfterConfirmation()`, and `ShouldShowOwnerOnRestore()` — and wiring `_sessionState.IsRunning` across all 6 methods in `ExecutionProgressForm` — keeps the state helper minimal and 100% utilized.
* ***Proposed Edit:***
  * Location: Technical Plan §1 (`L64–69`), Detailed Implementation Plan Items 1, 9, 11 (`L126–128, L158–167, L172–174`)
  * Change: Remove `ShouldExitApplicationOnProgressClose()`, `IsBackgroundMode`, `EnterBackground()`, `LeaveBackground()`, and `ShouldMinimizeInsteadOfClose()`; explicitly wire `_sessionState.Start()`, `_sessionState.Complete()`, `_sessionState.IsRunning`, and `_sessionState.ShouldShowOwnerOnRestore()` in `ExecutionProgressForm`.

### [Issue M2] [`egm-design`] - Severity: Major
* **Affected Scope:** Lines 83, 104–105, 154–156 ([tecnico_ausente_e_icone_design.md](tecnico_ausente_e_icone_design.md#L154-L156)) (`MainForm.cs:687–699`)
* **Discrepancy Description:** `MainForm.OnBackupDriversClick` calls `BeginInvoke` from a background thread without `try/catch (ObjectDisposedException / InvalidOperationException)` and without checking `if (IsDisposed) return;` inside the delegate. Destroying `MainForm` while a driver backup is running can crash the process.
* **Rationale:** Disposal races on background-thread `BeginInvoke` throw unhandled exceptions in `AppDomain.UnhandledException`.
* ***AI Suggestion:*** `PROPOSE FIX`
* ***Justification:*** Adding a `SafeBeginInvoke` guard in `MainForm.OnBackupDriversClick` prevents crashes when `MainForm` is destroyed mid-backup.
* ***Proposed Edit:***
  * Location: Detailed Implementation Plan Item 8 (`L154–156`)
  * Change: Wrap `BeginInvoke` in `OnBackupDriversClick` with `try/catch (ObjectDisposedException / InvalidOperationException)` and check `if (IsDisposed) return;` inside the marshaled delegate.

### [Issue M3] [`egm-implementation-readiness` / `egm-design` / `egm-zoom-out` / `egm-codebase-details`] - Severity: Major
* **Affected Scope:** Lines 90–91, 158–167 ([tecnico_ausente_e_icone_design.md](tecnico_ausente_e_icone_design.md#L158-L167)) (`ExecutionProgressForm.cs`)
* **Discrepancy Description:** Item 9 omits exact `Location`/`Size`/`Anchor` for `_btnUnattended` and `_lblStep`; disabling a WinForms `Button` washes out `ForeColor`; `_lblStep` shrinks and needs `AutoEllipsis = true`; and `MessageBox.Show` needs `MessageBoxDefaultButton.Button2`.
* **Rationale:** Leaving layout coordinates, badge contrast, and default dialog button unspecified leaves UI decisions to implementation.
* ***AI Suggestion:*** `PROPOSE FIX`
* ***Justification:*** Specifying exact bounds, swapping `_btnUnattended` to a high-contrast `Label` badge on activation, enabling `_lblStep.AutoEllipsis = true`, keeping `MinimumSize = new Size(780, 560)` (or `MinimumSize = Size` in `OnLoad`), and using `MessageBoxDefaultButton.Button2` makes the UI plan unambiguous.
* ***Proposed Edit:***
  * Location: Technical Plan §2 (`L90–91`) and Detailed Implementation Plan Item 9 (`L160–167`)
  * Change: Specify `_btnUnattended` at `Location = new Point(456, 12)`, `Size = new Size(180, 26)`, `Anchor = AnchorStyles.Top | AnchorStyles.Right`, `_lblStep.Size = new Size(432, 26)` with `AutoEllipsis = true`, swapping `_btnUnattended.Visible = false` to a `Label` badge (`BackColor = ColorOrangeCta`, `ForeColor = Color.White`) at the same bounds upon confirmation, `MinimumSize = new Size(780, 560)`, and `MessageBoxDefaultButton.Button2`.

### [Issue M4] [`egm-design` / `egm-zoom-out`] - Severity: Major
* **Affected Scope:** Lines 48–50, 84, 158–170 ([tecnico_ausente_e_icone_design.md](tecnico_ausente_e_icone_design.md#L158-L170)) (`ExecutionProgressForm.cs`, `BackgroundStatusBannerForm.cs`)
* **Discrepancy Description:** `RestoreFromBackground()` does not reset `WindowState = FormWindowState.Normal` or call `Activate()` if `ExecutionProgressForm` was minimized via the taskbar, and `_bannerForm.Close()` while `_isRunning == true` triggers `e.Cancel = true` in `BackgroundStatusBannerForm.OnFormClosing`.
* **Rationale:** In Unattended Mode, `ExecutionProgressForm` is the sole taskbar window.
* ***AI Suggestion:*** `PROPOSE FIX`
* ***Justification:*** Resetting `WindowState` + `Activate()` in `RestoreFromBackground()` and adding `ForceClose()` on `BackgroundStatusBannerForm` resolves both issues in <10 LOC.
* ***Proposed Edit:***
  * Location: Detailed Implementation Plan Items 9 & 10 (`L165–170`)
  * Change: In `RestoreFromBackground()`, set `if (WindowState == FormWindowState.Minimized) WindowState = FormWindowState.Normal;` and call `Activate()`; add `ForceClose()` on `BackgroundStatusBannerForm` setting `_isRunning = false` before `Close()`.

### [Issue M5] [`egm-implementation-readiness` / `egm-design` / `egm-style`] - Severity: Major
* **Affected Scope:** Lines 95, 130–132, 182, 185 ([tecnico_ausente_e_icone_design.md](tecnico_ausente_e_icone_design.md#L130-L185)) (`scripts/New-AppIcon.ps1`, Verification Plan)
* **Discrepancy Description:** `System.Drawing.Icon.Save()` cannot generate a 4-frame multi-resolution `.ico`. Item 2 lacks the binary ICO structure (`ICONDIR` + 4x `ICONDIRENTRY` with `bWidth=0, bHeight=0` for `256x256`, `PixelFormat.Format32bppArgb`, `try/finally` GDI `Dispose()`, `$PSScriptRoot` output path), and Verification Plan (`L182, L185`) lacks measurable checks.
* **Rationale:** Without the binary ICO specification and observable checks, `.ico` generation and verification are underspecified.
* ***AI Suggestion:*** `PROPOSE FIX`
* ***Justification:*** Documenting the exact `ICONDIR`/`ICONDIRENTRY` layout, `PixelFormat.Format32bppArgb`, `try/finally` disposal, `$PSScriptRoot` path resolution, PowerShell byte verification, and observable GUI checks resolves the gap.
* ***Proposed Edit:***
  * Location: Detailed Implementation Plan Item 2 (`L130–132`) and Verification Plan (`L182, L185`)
  * Change: Specify `ICONDIR` (`count = 4`) + 4x `ICONDIRENTRY` (`16, 32, 48` 32-bit DIB BMP + `256` PNG encoded with `bWidth=0, bHeight=0`), `PixelFormat.Format32bppArgb`, `try/finally` `Dispose()`, `$PSScriptRoot` target path, PowerShell header check (`ICONDIR` count `4` and `16, 32, 48, 0`), and observable GUI checks (absent from taskbar/`Alt+Tab`).

### [Issue M6] [`egm-implementation-readiness`] - Severity: Major
* **Affected Scope:** Lines 172–174 ([tecnico_ausente_e_icone_design.md](tecnico_ausente_e_icone_design.md#L172-L174)) (`tests/TecnicoBrasfort.Tests/V2CoreTests.cs`)
* **Discrepancy Description:** `TestRunner.cs` requires explicit registration in `V2CoreTests.Register(Action<string, Action> register)`. Item 11 lacks exact test method names and concrete assertions.
* **Rationale:** Implementer needs exact test registration and edge-case assertions.
* ***AI Suggestion:*** `PROPOSE FIX`
* ***Justification:*** Naming the test method and listing concrete `Assert.True`/`Assert.False` assertions makes Item 11 directly actionable.
* ***Proposed Edit:***
  * Location: Detailed Implementation Plan Item 11 (`L172–174`)
  * Change: Register `UnattendedSessionState_TransitionsAndGuards_EnforceIrreversibility` in `V2CoreTests.Register`, asserting `TryActivateUnattended()` returns `false` before `Start()`, `true` once while running, `false` on duplicate call and after `Complete()`, `ActivateUnattendedAfterConfirmation()` sets `IsUnattendedMode = true` after `Complete()`, and `ShouldShowOwnerOnRestore()` returns `false` whenever `IsUnattendedMode == true`.

### [Issue M7] [`egm-structural` / `egm-style` / `egm-zoom-out` / `egm-codebase-details`] - Severity: Major
* **Affected Scope:** Lines 21, 25, 44, 71, 77, 97–98, 117–121, 140, 156, 162, 166, 168–170 ([tecnico_ausente_e_icone_design.md](tecnico_ausente_e_icone_design.md#L21-L170))
* **Discrepancy Description:** Multiple internal consistency and YAGNI issues: `"removendo/ocultando"` (`L25, L44`) contradicts `Close() + Dispose()`; ASCII diagram (`L77`) writes `MainForm.Show(ExecutionProgressForm)` instead of `ExecutionProgressForm.Show(MainForm)`; `SessionApplicationContext` file location (`Program.cs`) is implicit in §1; `Non-Functional Requirements` omits Feature 1 NFRs; Item 10 says `"demais 5 janelas"` for 4 files while `BackgroundStatusBannerForm` (`ControlBox = false`, `ShowInTaskbar = false`) only displays `_notifyIcon.Icon`; Item 8/9 suggest YAGNI constructor overloads (`"se necessário"`); Item 4 specifies a manual `lock` instead of `private static readonly Icon`; and Item 9 (`L166`) says `"manter fluxo padrão de fechamento"`.
* **Rationale:** Aligning wording, counts, ownership diagram, and YAGNI simplification eliminates contradictions across sections.
* ***AI Suggestion:*** `PROPOSE FIX`
* ***Justification:*** All 7 sub-items are direct textual corrections with zero trade-offs.
* ***Proposed Edit:***
  * Location: Lines 21, 25, 44, 71, 77, 97–98, 117–121, 140, 156, 162, 166, 168–170
  * Change: Replace `"removendo/ocultando"` with `"fechando e descartando"`; fix `ExecutionProgressForm.Show(MainForm)`; state `SessionApplicationContext` in `Program.cs`; add Feature 1 NFRs (deterministic disposal, zero leaked callbacks, headless state testability); update window counts to 6 visible WinForms windows + `NotifyIcon` (`"demais 4 formulários"`, updating `_notifyIcon.Icon` in `BackgroundStatusBannerForm`); remove compatibility constructor overloads; use `private static readonly Icon _cachedIcon = LoadAppIcon();` in `AppIconProvider`; and state explicitly in Item 9 that closing the promoted `ExecutionProgressForm` terminates the application.

### [Issue Nit-1] [`egm-implementation-readiness` / `egm-design` / `egm-structural` / `egm-style`] - Severity: Nit
* **Affected Scope:** Lines 91, 163–164 ([tecnico_ausente_e_icone_design.md](tecnico_ausente_e_icone_design.md#L91))
* **Discrepancy Description:** Mixed accented and unaccented UI strings (`"Técnico Ausente"` vs `"[Tecnico Ausente]"`). Existing `ExecutionProgressForm.cs` uses unaccented ASCII literals to avoid `csc.exe` codepage mojibake.
* **Rationale:** Consistent ASCII literals match existing UI files and compile cleanly under `csc.exe` v4.0.30319.
* ***AI Suggestion:*** `PROPOSE FIX`
* ***Justification:*** Standardizing on unaccented ASCII literals (`"Tecnico Ausente"`, `"Tecnico Ausente: ATIVO"`, `"[Tecnico Ausente]"`) avoids mojibake.
* ***Proposed Edit:***
  * Location: Lines 91, 163–164
  * Change: Standardize UI string literals to unaccented ASCII matching `ExecutionProgressForm.cs`.

### [Issue Nit-2] [`egm-implementation-readiness`] - Severity: Nit
* **Affected Scope:** Lines 138–140 ([tecnico_ausente_e_icone_design.md](tecnico_ausente_e_icone_design.md#L138-L140)) (`AppIconProvider.cs`)
* **Discrepancy Description:** Failure caching for `SystemIcons.Shield` is not explicitly stated.
* **Rationale:** Prevents repeated failing UNC I/O if `ExtractAssociatedIcon` fails on first load.
* ***AI Suggestion:*** `PROPOSE FIX`
* ***Justification:*** `private static readonly Icon _cachedIcon = LoadAppIcon();` returning `SystemIcons.Shield` on failure caches the fallback automatically.
* ***Proposed Edit:***
  * Location: Detailed Implementation Plan Item 4 (`L138–140`)
  * Change: Note that `LoadAppIcon()` returns `SystemIcons.Shield` on null/exception so `_cachedIcon` caches the fallback once.

### [Issue Nit-3] [`egm-style`] - Severity: Nit
* **Affected Scope:** Line 95 ([tecnico_ausente_e_icone_design.md](tecnico_ausente_e_icone_design.md#L95))
* **Discrepancy Description:** `"desenho geométrico de alto contraste"` does not name the concrete motif.
* **Rationale:** Naming the shield/chevron/wrench motif makes the icon spec concrete.
* ***AI Suggestion:*** `PROPOSE FIX`
* ***Justification:*** Low-cost clarity improvement.
* ***Proposed Edit:***
  * Location: Line 95
  * Change: Specify `"emblema geométrico de escudo (#303841) com borda (#76ABAE) e símbolo técnico (#FF5722)"`.

### [Issue Nit-4] [`egm-structural`] - Severity: Nit
* **Affected Scope:** Lines 42–56, 102–115 ([tecnico_ausente_e_icone_design.md](tecnico_ausente_e_icone_design.md#L42-L115))
* **Discrepancy Description:** Missing blank lines after `### Alternativa A/B/C`, mixed Portuguese/English labels (`Prós:` vs `Reason for Rejection:`), and colon outside bold in CUJs (`**Given**:`).
* **Rationale:** Uniform Markdown formatting across the document.
* ***AI Suggestion:*** `PROPOSE FIX`
* ***Justification:*** Clean structural polish.
* ***Proposed Edit:***
  * Location: Lines 42–56, 102–115
  * Change: Add blank lines after H3 headings, use `* **Motivo da rejeição:** Rejeitado pelo autor: ...`, and move colons inside bold in CUJs (`* **Given:**`).

### [Issue Nit-5] [`egm-style`] - Severity: Nit
* **Affected Scope:** Lines 13, 26, 40, 98, 110, 132 ([tecnico_ausente_e_icone_design.md](tecnico_ausente_e_icone_design.md#L13-L132))
* **Discrepancy Description:** Minor filler words (`"encerramento completo"`, `"integralmente"`, `"sem nunca"`, `"Cobertura completa"`, `"binário válido"`, `"enxuto/simples"`).
* **Rationale:** Tightens prose to plain technical facts.
* ***AI Suggestion:*** `PROPOSE FIX`
* ***Justification:*** Removes filler without changing meaning.
* ***Proposed Edit:***
  * Location: Lines 13, 26, 40, 98, 110, 132
  * Change: Strip redundant modifiers and replace `"enxuto/simples"` in Alternativa B with the concrete rationale (avoids duplicating `.ico` bytes and synchronizing `/resource:` with `<LogicalName>`).

### [Issue Nit-6] [`egm-comprehension` / `egm-implementation-readiness`] - Severity: Nit
* **Affected Scope:** Lines 29, 176–178, 184 ([tecnico_ausente_e_icone_design.md](tecnico_ausente_e_icone_design.md#L176-L184))
* **Discrepancy Description:** `graphify` and `AGENTS.md` Rules 1 & 6 lack brief context, and Item 12 does not list the exact 4 new files added to `AGENTS.md` Section 5.
* **Rationale:** Helps any reader/implementer follow governance requirements without guessing.
* ***AI Suggestion:*** `PROPOSE FIX`
* ***Justification:*** Brief parenthetical context + explicit file list makes Item 12 complete.
* ***Proposed Edit:***
  * Location: Detailed Implementation Plan Item 12 (`L176–178`)
  * Change: Enumerate `scripts/New-AppIcon.ps1`, `src/TecnicoBrasfort/Assets/app.ico`, `Core/UnattendedSessionState.cs`, `UI/AppIconProvider.cs`, and `SessionApplicationContext` in `AGENTS.md` Section 5/6, and note `graphify update .` updates the codebase architecture graph (`graphify-out/`).

### [Issue Nit-7] [`egm-zoom-out`] - Severity: Nit
* **Affected Scope:** Lines 130–136 ([tecnico_ausente_e_icone_design.md](tecnico_ausente_e_icone_design.md#L130-L136))
* **Discrepancy Description:** Questions keeping `scripts/New-AppIcon.ps1` permanently in `scripts/` and suggests splitting commits atomically per `AGENTS.md` Rule 2.
* **Rationale:** Keeping the PowerShell generator script makes future icon tweaks reproducible at zero runtime cost, and atomic commits are already standard in `AGENTS.md` Rule 2.
* ***AI Suggestion:*** `DECLINE`
* ***Justification:*** Reproducibility of the `.ico` asset justifies keeping `scripts/New-AppIcon.ps1`.

### [Issue Nit-8] [`egm-design`] - Severity: Nit
* **Affected Scope:** Line 91 ([tecnico_ausente_e_icone_design.md](tecnico_ausente_e_icone_design.md#L91))
* **Discrepancy Description:** Notes `[MODO TECNICO AUSENTE]` is logged only to `_txtLog` rather than `AuditLogger` / `Fechamento_*.txt`.
* **Rationale:** `AuditLogger` logs action execution results; Unattended Mode is a UI session guard.
* ***AI Suggestion:*** `DECLINE`
* ***Justification:*** Keeping `[MODO TECNICO AUSENTE]` in `_txtLog` avoids unnecessary `AuditLogger` schema changes.
