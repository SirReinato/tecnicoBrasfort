# Stage 5 — Initial Zoom Out Review

* **Target:** `tecnico_ausente_e_icone_design.md` (lines 1–189)
* **Reviewer:** `egm-zoom-out`

## Findings

1. **[Major] `Core/UnattendedSessionState.cs` is over-abstracted with dead/redundant state and methods** (`L60–69`, `L126–128`, `L172–174`): `ShouldExitApplicationOnProgressClose()` is dead at runtime (WinForms `ApplicationContext` already exits when promoted `MainForm` closes); `IsBackgroundMode` (`EnterBackground`/`LeaveBackground`) wraps a boolean unused by any decision method; `ShouldShowOwnerOnRestore()` is largely redundant once `MainForm` is disposed (`ExecutionProgressForm.cs:467` checks `!_ownerForm.IsDisposed`); signature contradiction between `CloseReason` (L68) and `bool isUserClosing` (L128).
2. **[Major] `Icon.ExtractAssociatedIcon` contradicts the multi-resolution DPI goal in CUJ 3** (`L28`, `L52–56`, `L95–98`, `L107–110`, `L138–140`): `ExtractAssociatedIcon` extracts only a single `32x32` `HICON`, downscaling for `16x16` title bars and `NotifyIcon`. Either calibrate Goal 4 / CUJ 3 to match actual runtime behavior, or reconsider embedded resource loading.
3. **[Nit] YAGNI constructor overloads and optional callbacks on single-caller forms** (`L156`, `L162`): `MainForm` (`Program.cs:133`) and `ExecutionProgressForm` (`MainForm.cs:605`) each have one call site. Update constructors directly.
4. **[Nit] Unnecessary manual `lock` boilerplate in `UI/AppIconProvider.cs`** (`L138–140`): `private static readonly Icon _cachedIcon = LoadIcon();` is already thread-safe via CLR type initialization.
5. **[Nit] Setting `Form.Icon` on `BackgroundStatusBannerForm` has no visible effect** (`L21`, `L98`, `L170`): `ControlBox = false` and `ShowInTaskbar = false`, so only `_notifyIcon.Icon` is visible.
6. **[Nit] Permanent tooling surface for `scripts/New-AppIcon.ps1` and orthogonal feature bundling** (`L9–14`, `L95`, `L130–136`): confirm whether `New-AppIcon.ps1` stays in `scripts/` after generating `app.ico`, and keep the two features in separate atomic commits.
