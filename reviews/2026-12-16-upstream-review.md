# Upstream review — issue #4 and the 2026-12-16 comment on issue #3

Date: 2026-12-16
Scope: WinUtil 26.11.13 → 26.12.13 (issue #4) and Win11Debloat `Regfiles`
`baa060f3` → `4e9da4c9` (the two commits added to issue #3 after the
2026-12-10 review), compared against the payload as of that review.

## Outcome

- No payload change. Nothing upstream touches a setting the payload applies.
- `baseline.json` re-approved against WinUtil 26.12.13 with
  `Check-WinutilDrift.ps1 -UpdateBaseline`. The approved preset list is
  unchanged; only the two hashes below moved.
- `watchlist.json`: `Regfiles` → `4e9da4c9`. The other three watches were
  already at their upstream heads.
- Both checkers re-run afterwards: no drift, no new upstream changes.

## 1. WinUtil 26.12.13 (issue #4)

The Standard preset has the same members as at 26.11.13. Two approved
tweaks changed definition:

| Tweak | Real change | Payload impact |
|---|---|---|
| `WPFTweaksTelemetry` | The `PeriodInNanoSeconds` remove-entry is typed `QWord` instead of `DWord` | None. The payload deletes that value with `Remove-ItemProperty`; the type is not used |
| `WPFTweaksDisableExplorerAutoDiscovery` | Before flushing `Bags` and `BagMRU`, WinUtil now exports them to `%LocalAppData%\winutil\FolderViews` so undo can restore them, and skips keys that do not exist | None. The payload never flushes those keys; it only sets `Bags\AllFolders\Shell → FolderType=NotSpecified`, which is unchanged upstream |

The FYI list in the issue (six Essential Tweaks outside the approved
preset) is informational and was not reviewed here.

## 2. Win11Debloat `baa060f3` → `4e9da4c9`

| Upstream change | Source | Reason to skip |
|---|---|---|
| New optional feature: skip the lock screen (`HKLM\SOFTWARE\Policies\Microsoft\Windows\Personalization → NoLockScreen=1`) | #927 | Visible change; the payload does not touch the lock screen |
| Auto-reboot prevention now also sets `HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate\AU → AUOptions=4` next to `NoAutoRebootWithLoggedOnUsers=1` | #928 | The payload does not touch Windows Update settings |

`Config/DefaultSettings.json` and `Config/Apps.json` have no commits since
the 2026-12-10 review.

## 3. Closing the issues

- #4 closes with this commit.
- #3 closes with the 2026-12-10 review commit. The watcher re-reported its
  four commits on 2026-12-16 only because that commit had not been pushed.
