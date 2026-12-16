# Stage 8 — Intermediate Zoom Out Review

* **Target:** `tecnico_ausente_e_icone_design.md` (lines 1–189)
* **Reviewer:** `egm-zoom-out`

## Findings

1. **[Blocker] Unresolved contradiction: Multi-res DPI goal vs. `Icon.ExtractAssociatedIcon`** (`L14`, `L28`, `L52–56`, `L97`, `L107–110`, `L140`): `ExtractAssociatedIcon` returns a single `32x32` icon and performs runtime disk/UNC I/O. Either adopt `/resource:` embedded stream (`new Icon(stream)`) to satisfy CUJ 3, or downgrade CUJ 3 / Goals to state multi-res applies to Explorer/Shell while runtime forms reuse the extracted `32x32` `HICON`.
2. **[Major] `UnattendedSessionState` still carries dead/redundant members** (`L62–69`, `L126–128`, `L172–174`): trim `ShouldExitApplicationOnProgressClose()`, `IsBackgroundMode` (`EnterBackground`/`LeaveBackground`), and `ShouldMinimizeInsteadOfClose`; keep `IsRunning`, `IsUnattendedMode`, `Start()`, `Complete()`, `TryActivateUnattended()`, and `ShouldShowOwnerOnRestore()`.
3. **[Major] Constrain two Stage 7 Critic mitigations to avoid speculative bloat**:
   * `ShowInTaskbar` is already `true` by default on `ExecutionProgressForm`—do not toggle it or add handle-recreation replay logic; just clear `Owner = null`.
   * Do not add custom `Graphics.DpiX` scaling helpers; either keep `MinimumSize = new Size(780, 560)` or set `MinimumSize = Size` once in `OnLoad`.
4. **[Major] YAGNI overloads, manual lock, and inaccurate `BackgroundStatusBannerForm` icon claim** (`L21`, `L97–98`, `L140`, `L156`, `L162`, `L170`): drop backwards-compatibility constructor overloads on single-caller forms (`MainForm`, `ExecutionProgressForm`), use `private static readonly Icon _cachedIcon = LoadAppIcon();` instead of manual `lock`, and clarify icon coverage as 6 visible WinForms windows + `NotifyIcon`.
5. **[Nit] Keep the 4 minimal Stage 7 mitigations (~20–25 LOC):** `if (!_sessionState.TryActivateUnattended()) return;` after `MessageBox.Show`, named delegates + unsubscription in `MainForm.Dispose(bool)`, `SafeBeginInvoke` guard in `OnBackupDriversClick`, and `RestoreFromBackground` un-minimize + clean `_bannerForm` close + `_lblStep.AutoEllipsis = true`.
