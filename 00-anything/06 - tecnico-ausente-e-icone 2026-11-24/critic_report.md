# Stage 7 — Critic Review (`FeatureRange: 1..121`)

* **Target:** `tecnico_ausente_e_icone_design.md` (lines 1–121)
* **Reviewers:** `egm-design`, `egm-structural`, `egm-style`

## Design Critic (`egm-design`)
1. **[Blocker] WinForms Modal-Loop Race (`L66–91`):** Batch can finish (`OnBatchCompleted` -> `IsRunning = false`) while the `MessageBox.Show` confirmation dialog is open on the UI thread. Specify post-dialog behavior explicitly (honor confirmed intent even if batch finished during prompt, or show explicit warning).
2. **[Blocker] `ApplicationContext` `HandleDestroyed` / `ShowInTaskbar` Handle-Recreation Race & `MainForm` Teardown Hazards (`L71–86`):** Toggling `ShowInTaskbar` after handle creation triggers `RecreateHandle()`, risking dropped `SafeBeginInvoke` callbacks and premature `ApplicationContext` exit; `MainForm.cs:606–614` uses anonymous delegates that cannot be unsubscribed; `Program.cs:133` `using (MainForm ...)` clashes with `SessionApplicationContext` ownership; `_ownerForm` is `readonly` and stays stale. Keep `ShowInTaskbar = true` from constructor, hook `FormClosed`, refactor anonymous delegates to named/stored fields, and enforce strict teardown order.
3. **[Major] `Icon.ExtractAssociatedIcon` vs DPI & UNC Resilience (`L14, L56, L95–97, L107–110, L120`):** `ExtractAssociatedIcon` extracts only a single `32x32` `HICON` and performs Shell/UNC I/O on first call; calibrate CUJ 3 or load from in-memory PE/resource.
4. **[Major] Unhandled Cross-Thread Crash in `MainForm.OnBackupDriversClick` (`L83, L104–105`):** `MainForm.cs:687–699` calls `BeginInvoke` without `try/catch (ObjectDisposedException/InvalidOperationException)` or inner `if (IsDisposed) return;`. Destroying `MainForm` while a driver backup is running can crash the app.
5. **[Major] Header Truncation & High-DPI Layout Overlap (`L90–91`):** `_lblStep` shrinks to `~386px` at `780px` width (needs `AutoEllipsis = true`), and raw-pixel `MinimumSize = (780, 560)` does not auto-scale at 125%–150% DPI.
6. **[Major] `RestoreFromBackground` & Taskbar-Minimized State (`L48–50, L84`):** Must reset `WindowState = FormWindowState.Normal` if minimized and call `Activate()`; add programmatic force-close on `BackgroundStatusBannerForm`.
7. **[Major] `New-AppIcon.ps1` Binary ICO Encoding (`L95`):** `256x256` must encode `bWidth=0, bHeight=0` as PNG while `16/32/48` use 32-bit DIB BMP (or PNG verified with loader), with `try/finally` GDI `Dispose()`.
8. **[Nit] `Core/UnattendedSessionState.cs` leaks `CloseReason` (`L62–68`).**
9. **[Nit] No persistent audit trail for Unattended Mode activation (`L91`).**

## Structural Reviewer (`egm-structural`)
1. **[Blocker] Headless `Core/UnattendedSessionState.cs` contradicts `CloseReason` parameter (`L62, L68`).**
2. **[Major] Goals (`L25`) & CUJ 1 (`L44`) hedge `"removendo/ocultando"` contradicting `Close() + Dispose()` (`L83, L102–105`).**
3. **[Major] Inverted ownership call in ASCII diagram (`L77`):** `MainForm.Show(ExecutionProgressForm)` should be `ExecutionProgressForm.Show(MainForm)`.
4. **[Major] Missing explicit file location for `SessionApplicationContext` in Technical Plan (`L60, L71, L82`).**
5. **[Major] `Non-Functional Requirements` (`L117–121`) omits Feature 1 NFRs (deterministic disposal, zero leaked callbacks, headless testability).**
6. **[Nit] Missing blank lines after H3 headings in `Alternatives Considered` (`L102, L107, L112`).**
7. **[Nit] Mixed Portuguese/English labels (`Prós:`/`Contras:` vs `Reason for Rejection:`).**
8. **[Nit] Colon placement inconsistency (`**Given**:` vs `**Author:**`).**
9. **[Nit] Diacritic inconsistency in UI strings (`L91`).**

## Style Reviewer (`egm-style`)
1. **[Major] Uncalibrated CUJ 3 claim (`L56`)** vs `ExtractAssociatedIcon` (`L97, L108`); replace `"ícone institucional"`, `"superfícies"`, `"fallback seguro"`.
2. **[Major] Imprecise `"removendo/ocultando"` (`L25, L44`)** and redundant `"(sem chance de retorno)"`.
3. **[Nit] Filler words (`"encerramento completo"`, `"Preservar integralmente"`, `"sem nunca"`, `"Cobertura completa"`).**
4. **[Nit] Vague `"desenho geométrico de alto contraste"` (`L95`)** without naming the motif.
5. **[Nit] Diacritic inconsistency (`L91`).**
6. **[Nit] Subjective `"enxuto/simples"` (`L110`)** — cite concrete rationale.
