# Stage 9 — Implementation Readiness Test (`DetailedRange: 122..189`)

* **Target:** `tecnico_ausente_e_icone_design.md` (lines 122–189)
* **Reviewers:** `egm-implementation-readiness`, `egm-codebase-details`, `egm-style`

## Implementation Readiness (`egm-implementation-readiness`) & Codebase Details (`egm-codebase-details`)
1. **[Blocker] Missing Event Unsubscription & Disposal Lifecycle for `MainForm` Destruction (`Items 7–9, L150–167`):** `MainForm.cs:606–614` subscribes anonymous delegates to `_activeProgressForm.ExecutionFinished` and `FormClosed`. Plan must refactor them to named/stored fields, guard `_btnExecute.Enabled = true`, unsubscribe in `DetachActiveProgressForm()`/`OnFormClosing`, replace `using (MainForm ...)` in `Program.cs:133` with `using (SessionApplicationContext ...)`, set `MainForm = nextMainForm` BEFORE `previousForm.Close()/Dispose()`, and guard `_ownerForm.Hide()` in `OnMinimizeBackgroundClick` (`L450`).
2. **[Blocker] Circular Initialization Order in `Program.cs` (`Items 7–8, L150–156`):** `new SessionApplicationContext(mainForm)` and `new MainForm(..., context.PromoteToPrimary)` form a constructor cycle. Specify parameterless `new SessionApplicationContext()`, construct `MainForm` with `context.PromoteToPrimary`, then assign `context.MainForm = mainForm;` before `Application.Run(context)`.
3. **[Major] Missing Exact WinForms Layout Coordinates, Sizing, Colors, and Confirmation Dialog Spec (`Item 9, L158–167`):** Specify exact `Location`/`Size`/`Anchor` for `_btnUnattended` (e.g., `(456, 12)`, `180x26`, `Top | Right`) and `_lblStep` (`432x26`, `AutoEllipsis = true`), active badge contrast (e.g., swapping to a `Label` badge so disabled `Button` doesn't render washed-out gray), and `MessageBox.Show` with `MessageBoxDefaultButton.Button2`.
4. **[Major] Underspecified / Inconsistent Method Signatures & Unused Method in `UnattendedSessionState` (`Items 1, 8, 9, 11`):** Sync Architecture (`L66, L68`) with Item 1 (`L128`); wire `_sessionState` to replace `_isRunning`/`_isBackgroundMode` across `StartExecution`, `OnMinimizeBackgroundClick`, `RestoreFromBackground`, `OnCancelClick`, `OnFormClosing`, `OnBatchCompleted`; remove or explicitly wire `ShouldExitApplicationOnProgressClose()`; clarify single constructor vs optional `promoteToPrimary`.
5. **[Major] Binary Multi-Resolution `.ico` Encoding Details Missing for `scripts/New-AppIcon.ps1` (`Item 2, L130–132; Verification L182`):** Specify `ICONDIR` + 4x `ICONDIRENTRY` (`16, 32, 48, 0` for `256`), `PixelFormat.Format32bppArgb`, `$PSScriptRoot` output path resolution, and concrete PowerShell header verification check.
6. **[Major] Missing Test Registration and Concrete Edge-Case Assertions in `V2CoreTests.cs` (`Item 11, L172–174`):** Specify exact test method names registered in `V2CoreTests.Register` and concrete `Assert.True`/`Assert.False` edge cases.
7. **[Nit] `AppIconProvider` failure caching (`Item 4`):** cache fallback `SystemIcons.Shield` so failing UNC reads are not retried.
8. **[Nit] Diacritic / encoding consistency under `csc.exe` (`Item 9`):** existing UI uses unaccented ASCII literals; standardize to avoid codepage mojibake.
9. **[Nit] Window count off-by-one in Item 10 (`L169`):** `"demais 5 janelas WinForms"` -> `"demais 4 formulários WinForms"`.

## Stage 9 Style (`egm-style`)
1. **[Major] Numerical mismatch in window count (`Item 10, L168–169`):** 4 files listed, text says 5.
2. **[Major] Ambiguous closing-flow phrasing (`Item 9, L166`):** clarify mode-specific exit behavior when closing promoted `ExecutionProgressForm`.
3. **[Major] Non-committal hedge (`"se necessário"`, `Item 8, L156`):** commit to exact constructor signature.
4. **[Nit] Underspecified optional parameter, button color, and diacritic inconsistency (`Item 9, L162, L164`).**
5. **[Nit] Unmeasurable verification phrasing (`Verification Plan, L182, L185`):** specify binary header read and observable GUI checks.
6. **[Nit] Redundant filler `"binário válido"` (`Item 2, L132`).**
