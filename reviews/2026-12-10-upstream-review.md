# Upstream review — issue #3

Date: 2026-12-10
Scope: Win11Debloat `Regfiles` (`0801d254` → `baa060f3`) and
`Config/DefaultSettings.json` (`0eec316e` → `a4549167`), compared against
`payload/Invoke-EfficiencyBaseline.ps1` and `payload/efficiency-config.json`
at manifest v1.0.6. The app removal list and VDOT watches had no new commits.

## Outcome

- Adopted: two machine policies under `telemetryMachine` and three per-user
  values under `consumerFeatures` (section 1). No new toggles, no config
  change: both toggles are already on, so the fleet picks these up on the
  next run after the manifest is re-pinned.
- Two findings about settings already live (section 2). One is fixed by the
  adoption above; the other is a documentation change plus a question for
  the fleet owner.
- Not adopted: everything Copilot, Click to Do and Edge AI related, device
  co-installers, and four minor values (sections 3 and 4).
- `watchlist.json` marked reviewed at the two commits examined.
- Independent review (separate agent, upstream delta re-derived from the
  two commit ranges): no code defects; wording fixes applied.
- Local test, run 2026-12-16 after the push: `testing/Invoke-LocalTest.ps1`
  applied `testing/local-delta-config.json` on one already-baselined
  Windows 11 Business laptop (build 26200) under Windows PowerShell 5.1.
  Payload exit 0, six values changed, 11 of 11 targeted settings match.
- What the test did and did not show:
  - The six changes were the three per-user values going 1 → 0 in a second
    user profile and in the Default template, so the per-user write path
    is confirmed.
  - The two machine policies and the signed-in user's three values already
    held the target values before the run. The payload cannot have set
    them (it would have set every profile), so something else on that
    machine did. Their writes ran without error but were not seen to
    change anything.
  - It confirms the values are written. It does not confirm that promoted
    or OEM app installs stop.
- Before that test the change had only been parse-checked under
  PowerShell 7.

## Summary

- Upstream changed 44 files under `Regfiles`. Twenty-two are encoding only
  (UTF-8 → UTF-16), one is a rename, and the other 21 are the same edits
  repeated across the normal, Sysprep and Undo copies. Six distinct registry
  files gained values (20 in total) and one was deleted.
- Two of the new values are already in the payload.
- Four are adopted, along with one older sibling value. That group exposes
  that `consumerFeatures` has probably been doing nothing on Pro machines.

## 1. Adopted

| # | Change | Registry | Toggle | Why |
|---|---|---|---|---|
| 1a | Feedback notifications off (policy) | `HKLM\SOFTWARE\Policies\Microsoft\Windows\DataCollection → DoNotShowFeedbackNotifications=1` | `telemetryMachine` | Win11Debloat #923. Supported policy for what the payload already does per user with `NumberOfSIUFInPeriod=0`. Microsoft lists it for Pro, Enterprise and Education, device scope |
| 1b | Application telemetry off | `HKLM\SOFTWARE\Policies\Microsoft\Windows\AppCompat → AITEnable=0` | `telemetryMachine` | Win11Debloat #923. Group Policy "Turn off Application Telemetry". Same family as the Compatibility Appraiser tasks the payload already disables |
| 1c | Promoted and OEM app auto-install off (per user) | `HKCU\Software\Microsoft\Windows\CurrentVersion\ContentDeliveryManager → SilentInstalledAppsEnabled=0, PreInstalledAppsEnabled=0, OemPreInstalledAppsEnabled=0` | `consumerFeatures` | Win11Debloat #923 added the last two. See section 2a for why these matter |

Notes:

- 1a makes Settings → Privacy & security → Diagnostics & feedback show
  Feedback frequency as managed by the organisation.
- 1b takes full effect after a reboot, per the policy text. Microsoft Learn
  documents the key, value name and policy name; the mapping of policy
  Enabled to `AITEnable=0` comes from the ADMX definition as shown on a
  third-party mirror, not from a Microsoft-hosted page.
- 1c: `SilentInstalledAppsEnabled` is not new upstream. It is included
  because it is the main value of the group and the payload never had it.
  None of the three is documented by Microsoft; they are the values most
  debloat tools use. Whether they suppress installs on current Windows 11
  Pro builds is not confirmed.
- `Get-BaselineState.ps1` gains five rows to match: two machine rows and
  three per-user rows, the latter evaluated for every profile and the
  Default template. An already-baselined machine therefore reports
  2 + 3 × (profiles + 1) DIFFs, and the audit exits 1, until its next
  payload run. If the audit runs from RMM on a schedule, roll the payload
  first or expect one round of alerts.

## 2. Findings about the live payload

### 2a. `consumerFeatures` is probably a no-op on Pro

The toggle writes only `DisableWindowsConsumerFeatures=1`. Microsoft's
Policy CSP reference lists that policy (`Experience/AllowWindowsConsumerFeatures`)
for Enterprise, Education and IoT Enterprise, not Pro. On a Pro machine the
value is written and audited as MATCH, but Windows is not documented to act
on it.

The per-user values in 1c are not tied to an edition, but they are
undocumented and their effect on Pro has not been tested here (see the
notes under section 1). Which editions the fleet runs was not checked in
this review. The local test machine reports Windows 11 Business, which as
far as I know is Pro with Microsoft 365 Business activation, so the
question applies to at least that machine.

### 2b. `wpbt` and firmware anti-theft agents

Upstream added `DisableWpbtExecution=1` to its device auto-install feature
with a new warning: anti-theft software built into some laptops stops
working. The payload has applied this value to every machine since June.

WPBT is the mechanism firmware-persistent agents use to reinstall
themselves after a wipe. If any fleet laptop relies on one, `wpbt` should be
off for it. `SETTINGS.md` now records the side effect. No payload change.

## 3. Not adopted

| Upstream change | Source | Reason to skip |
|---|---|---|
| Copilot taskbar pin, taskbar companion, nudges off; "Ask Copilot" context-menu entry blocked | #924 | Copilot is deliberately left enabled |
| Edge `BuiltInAIAPIsEnabled=0`, `AIGenThemesEnabled=0`, `ShareBrowsingHistoryWithCopilotSearchAllowed=0` | #924 | Same stance; the payload applies none of upstream's Edge AI set. The third is the one to revisit first: Microsoft documents that, when the policy is not configured, tenant-approved browsing history is shared with Microsoft 365 Copilot Search by default for Entra-signed-in users with a Microsoft 365 Copilot licence |
| `RecallPin=0` (unpin Recall from taskbar) | #924 | Cosmetic, per-user; Recall is already off by policy |
| `HttpAcceptLanguageOptOut=1` | #923 | Websites stop receiving the user's language list, so some sites fall back to default locale. Visible to users, small privacy gain |
| `EnablePromotionalAppsForShare=0` | #923 | Hides suggested apps in the Share dialog. Marginal, undocumented per-user value |
| `DisableGetStarted=1` | #923 | Enterprise and Education only (upstream's note; Microsoft Learn agrees). `DisableWindowsConsumerFeatures` has the same limit and stays only because it was already there; if part of the fleet is Enterprise, this one is worth adding alongside it |

No action needed for these either:

- `UploadUserActivities=0` and `DisableWpbtExecution=1`: already in the
  payload (`activityHistory`, `wpbt`).
- `Disable_Click_to_Do.reg` deleted and `DisableClickToDo` dropped from
  `DefaultSettings.json`: upstream folded the feature into Recall (#919).
  See section 4a.
- Desktop Spotlight, driver updates, Start WebView2 and Start all-apps
  files: re-encoded only, content identical.

## 4. Judgement calls — not adopted, owner may differ

### 4a. Click to Do

Upstream's Recall option now also sets `DisableClickToDo=1` (machine and
user policy). The payload's `disableRecall` sets only `DisableAIDataAnalysis=1`.

Left alone. Recall was disabled because it snapshots the screen
continuously. Click to Do exists only on Copilot+ PCs and captures the
screen when the user invokes it, which puts it closer to Copilot than to
Recall. Microsoft documents the policy, so turning it off later is one
`Set-Reg` line under `disableRecall`.

### 4b. Device co-installers

Upstream now sets `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Device Installer → DisableCoInstallers=1`.

- For: co-installers run vendor code as SYSTEM when a device is plugged in.
  This value is the known mitigation for the 2021 peripheral-installer
  privilege escalations, and it blocks the same vendor utilities
  `preventDeviceCompanionApps` is aimed at.
- Against: it changes driver installation for every device class. Docks,
  printers and scanners whose drivers still ship a co-installer may install
  without their port monitor or control software. I found no Microsoft
  Learn page describing the value.

Left alone. Worth a pilot on a few machines with the fleet's usual docks
and printers before it goes anywhere near the config.

## 5. What the diff actually contained

| File | Real change |
|---|---|
| `Disable_AI_Recall.reg` | `DisableClickToDo` (HKLM + HKCU) and `RecallPin=0` added |
| `Disable_Click_to_Do.reg` | Deleted |
| `Disable_Copilot.reg` | Three taskbar/nudge values and one shell-extension block added |
| `Disable_Device_Auto_App_Download.reg` | `DisableCoInstallers=1`, `DisableWpbtExecution=1` added |
| `Disable_Edge_AI_Features.reg` | Three Edge policies added |
| `Disable_Telemetry.reg` | `UploadUserActivities`, `DoNotShowFeedbackNotifications`, `HttpAcceptLanguageOptOut`, `AITEnable` added |
| `Disable_Windows_Suggestions.reg` | `PreInstalledAppsEnabled`, `OemPreInstalledAppsEnabled`, `EnablePromotionalAppsForShare`, `DisableGetStarted` added |
| 8 other files | UTF-8 → UTF-16 re-encode, no content change |
| `Undo/Show_Onedrive_Folder.reg` | Renamed (capital F) |
| `Config/DefaultSettings.json` | `DisableClickToDo` entry removed |

The Sysprep and Undo copies mirror the same edits.

## 6. Housekeeping

- `watchlist.json`: `Regfiles` → `baa060f3`, `DefaultSettings.json` →
  `a4549167`, set by hand to the commits reviewed. The other two watches
  were already at their upstream heads.
- The checker reported four `Regfiles` commits because it filters by path.
  The compare range holds 14 commits; the other ten touch scripts,
  translations and tests only.
- Pushing this commit triggers `update-manifest.yml`, which re-pins the
  manifest to the new payload. Run the local test before pushing, and
  record the result in the Outcome section (`reviews/` is outside
  `payload/**`, so that edit does not re-pin).
- The commit message closes #3 when it reaches `main` on GitHub.

## Sources

- Microsoft Learn, Policy CSP – Experience (`DoNotShowFeedbackNotifications`,
  `AllowWindowsConsumerFeatures` edition tables):
  https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-experience
- Microsoft Learn, Policy CSP – ADMX_AppCompat (`AITEnable`):
  https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-admx-appcompat
- Microsoft Learn, Edge policy `ShareBrowsingHistoryWithCopilotSearchAllowed`:
  https://learn.microsoft.com/en-us/deployedge/microsoft-edge-policies/sharebrowsinghistorywithcopilotsearchallowed
- Microsoft Learn, Policy CSP – WindowsAI and "Manage Click to Do":
  https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-windowsai
  https://learn.microsoft.com/en-us/windows/client-management/manage-click-to-do
- Win11Debloat PRs #919, #923, #924:
  https://github.com/Raphire/Win11Debloat/compare/0801d25463cf59ebe3da579c7aafa789155a6f0f...baa060f331a9a45920105467944f29ebeeabb8c8
