# Efficiency Baseline — Change Inventory

Every setting changed by `Invoke-EfficiencyBaseline.ps1` with the current
`efficiency-config.json`, and the reason for each. Config toggle names in
parentheses. Derived from WinUtil release 26.05.12 (business-trimmed) plus
researched additions; last reviewed against WinUtil 26.11.13 on 2026-11-24
(`reviews/2026-11-24-upstream-review.md`) and against Win11Debloat on
2026-12-10 (`reviews/2026-12-10-upstream-review.md`). See git history for
change control.

## Safety (runs first)

| Change | Technical detail | Reason |
|---|---|---|
| System restore point (`createRestorePoint`) | `Enable-ComputerRestore` + `Checkpoint-Computer` | Rollback path before any changes; tolerates Windows' one-per-24h limit |

## Machine-wide (HKLM / services / scheduled tasks)

| Change | Technical detail | Reason |
|---|---|---|
| Telemetry to minimum (`telemetryMachine`) | `Policies\DataCollection → AllowTelemetry=0` | Cuts diagnostic uploads (~6MB/day/machine) to required-only |
| Feedback notifications off (`telemetryMachine`) | `Policies\Windows\DataCollection → DoNotShowFeedbackNotifications=1` | Machine-wide policy for the same intent as the per-user feedback setting below; supported on Pro. Side effect: Settings shows Feedback frequency as managed by the organisation |
| Application telemetry off (`telemetryMachine`) | `Policies\Windows\AppCompat → AITEnable=0` | Group Policy "Turn off Application Telemetry": stops the compatibility engine collecting application usage data. Same family as the CEIP tasks below |
| Activity history off (`activityHistory`, `telemetryMachine`) | `Policies\System → UploadUserActivities=0, PublishUserActivities=0, EnableActivityFeed=1` | Stops user activity being published or uploaded. `EnableActivityFeed` is held at 1 because upstream reports that 0 also disables Win+V clipboard history on affected builds (WinUtil PR #5035; not reproduced in our own test); writing 1 resets machines that got 0 from v1.0.5 and earlier |
| Consumer features off (`consumerFeatures`) | `CloudContent → DisableWindowsConsumerFeatures=1` | Stops Windows auto-installing promoted apps — prevents future bloat. Microsoft documents this policy as Enterprise and Education only, so on Pro it is backed by the per-user values below |
| Device companion apps off (`preventDeviceCompanionApps`) | `Policies\Device Metadata → PreventDeviceMetadataFromNetwork=1` | Stops Windows auto-installing vendor apps when a monitor, dock or printer is plugged in. Side effect: wanted vendor utilities no longer arrive on their own either |
| WPBT execution off (`wpbt`) | `Session Manager → DisableWpbtExecution=1` | Blocks vendor firmware from injecting software at boot. Side effect: firmware-persistent agents that rely on WPBT, including some laptop anti-theft products, are no longer reinstalled by the firmware (upstream warning, Win11Debloat #923) |
| PowerShell 7 telemetry off (`powershell7Telemetry`) | Machine env var `POWERSHELL_TELEMETRY_OPTOUT=1` | Stops pwsh usage telemetry |
| Widgets/news feed off (`disableWidgets`) | `Policies\Dsh → AllowNewsAndInterests=0` | Kills the persistent `webexperience` background process and its content pulls |
| DiagTrack service disabled (`disableDiagTrack`) | `Stop-Service` + startup type Disabled | The main telemetry collector/uploader process |
| svchost consolidation (`svchostConsolidation`) | `SvcHostSplitThresholdInKB` = installed RAM | Merges service host processes — fewer processes, ~50–150MB less overhead |
| Storage Sense on, weekly, temp-files-only (`storageSense`) | `Policies\StorageSense → AllowStorageSenseGlobal=1, Cadence=7, TemporaryFilesCleanup=1, CloudContentDehydrationThreshold=0, DownloadsCleanupThreshold=0, RecycleBinCleanupThreshold=30` | Disks self-clean between runs. Dehydration and Downloads thresholds pinned to 0 (never): Storage Sense must not turn OneDrive files online-only or delete from users' Downloads |
| CEIP scheduled tasks off (`disableCEIPTasks`) | Disables: Microsoft Compatibility Appraiser, ProgramDataUpdater, Consolidator, UsbCeip | CompatTelRunner.exe is a documented cause of idle CPU/disk spikes; AllowTelemetry=0 alone does not stop these tasks |
| Recall off (`disableRecall`) | `Policies\WindowsAI → DisableAIDataAnalysis=1` | Stops continuous screen-snapshotting on Copilot+ hardware; privacy |
| Game DVR off (`disableGameDVR`) | `Policies\GameDVR → AllowGameDVR=0` | Disables Xbox background screen-recording — unused on business machines |
| Edge background mode off (`edgeBackgroundOff`) | `Policies\Edge → BackgroundModeEnabled=0` | Edge no longer keeps processes resident after being closed |
| Edge promotions off (`edgePromotionsOff`) | `Policies\Edge → ShowRecommendationsEnabled=0, EdgeShoppingAssistantEnabled=0, ShowMicrosoftRewards=0, DefaultBrowserSettingsCampaignEnabled=0, SpotlightExperiencesAndRecommendationsEnabled=0, UserFeedbackAllowed=0, WalletDonationEnabled=0, ShowAcrobatSubscriptionButton=0` | Removes Edge's promotional prompts and their background content pulls. New-tab layout, first-run and default-browser behaviour are untouched |
| Start menu suggested websites off (`startMenuRecommendationsOff`) | `Policies\Windows\Explorer → HideRecommendedPersonalizedSites=1` | Machine half of the Start recommendations toggle — no website suggestions in Start |
| Fast startup off (`disableFastStartup`) | `Session Manager\Power → HiberbootEnabled=0` | Every shutdown is a true reset — prevents accumulated slow-state; "I restarted it" actually means restarted. Cold boots a few seconds slower |

## Per-user — applied to every existing profile + Default User template

Applied via NTUSER.DAT hive loading so settings reach all current and future
users even when run as SYSTEM through RMM.

| Change | Technical detail | Reason |
|---|---|---|
| Advertising ID off (`telemetryPerUser`) | `AdvertisingInfo → Enabled=0` | No cross-app ad tracking identifier |
| Tailored experiences off (`telemetryPerUser`) | `Privacy → TailoredExperiencesWithDiagnosticDataEnabled=0` | No diagnostic-data-driven suggestions |
| Online speech privacy (`telemetryPerUser`) | `OnlineSpeechPrivacy → HasAccepted=0` | No cloud speech recognition data |
| Typing telemetry off (`telemetryPerUser`) | `Input\TIPC → Enabled=0` | No typing/inking data collection |
| Input personalization off (`telemetryPerUser`) | `RestrictImplicitInkCollection=1, RestrictImplicitTextCollection=1, HarvestContacts=0` | No handwriting/typing/contact harvesting |
| Personalization privacy (`telemetryPerUser`) | `Personalization\Settings → AcceptedPrivacyPolicy=0` | Companion to input personalization opt-out |
| App-launch tracking off (`telemetryPerUser`) | `Explorer\Advanced → Start_TrackProgs=0` | Windows stops recording which apps users launch |
| Feedback prompts off (`telemetryPerUser`) | `Siuf\Rules → NumberOfSIUFInPeriod=0` (+ remove `PeriodInNanoSeconds`) | No "rate your experience" nag popups |
| End Task on taskbar (`endTaskOnTaskbar`) | `TaskbarDeveloperSettings → TaskbarEndTask=1` | Users can kill a hung app themselves — fewer support calls |
| Folder auto-discovery fix (`explorerAutoDiscoveryFix`) | `Bags\AllFolders\Shell → FolderType=NotSpecified` | Kills slow green-bar folder loading — the most literal "slow" complaint |
| Bing in Start menu off (`disableBingSearchSuggestions`) | `Policies\Explorer → DisableSearchBoxSuggestions=1` + `Search → BingSearchEnabled=0` | Start search stops firing web requests per keystroke — instant local search; big win on hotspots |
| Game DVR off per-user (`disableGameDVR`) | `GameConfigStore → GameDVR_Enabled=0` | Companion to machine policy |
| Start menu recommendations off (`startMenuRecommendationsOff`) | `Explorer\Advanced → Start_IrisRecommendations=0` | Stops the suggestion engine churning in the Start menu |
| Promoted-app auto-install off (`consumerFeatures`) | `ContentDeliveryManager → SilentInstalledAppsEnabled=0, PreInstalledAppsEnabled=0, OemPreInstalledAppsEnabled=0` | Per-user half of the consumer features toggle — intended to stop Windows and the PC maker silently installing promoted apps for the user. Undocumented by Microsoft but not edition-gated, unlike the machine policy; effect on Pro not yet confirmed by our own test |

## Removed apps (`removeAppx`) — Appx + provisioned, all users

| Apps | Reason |
|---|---|
| Microsoft.BingNews, Microsoft.BingWeather, Microsoft.BingSearch | Background content prefetch; consumer clutter |
| Microsoft.WindowsFeedbackHub, Microsoft.GetHelp | Telemetry adjunct / unused on managed fleets |
| Microsoft.MicrosoftSolitaireCollection, Microsoft.ZuneMusic, Clipchamp.Clipchamp | Consumer media apps |
| Microsoft.Windows.DevHome, Microsoft.StartExperiencesApp | Unused system apps |

## Cleanup

| Change | Technical detail | Reason |
|---|---|---|
| Temp file purge (`tempCleanup`, `tempFileAgeDays=7`) | Files >7 days old in `C:\Windows\Temp` + every user's `AppData\Local\Temp` | Reclaims disk; complements Storage Sense |

## Deliberately NOT touched

- **Defender / AV** — fleet runs OpenText (Webroot); Defender stays factory-default as the automatic fallback
- **Windows Copilot** — left enabled (`disableCopilot: false`); some users actively use it. Note: Recall is still disabled — separate feature, no workflow depends on it. Microsoft 365 Copilot (Office) was never affected by these policies either way. Click to Do (Copilot+ PCs) is left enabled on the same basis: it runs only when the user invokes it. Upstream's new Copilot taskbar/nudge and Edge AI values are not applied either
- **Device co-installers** — Win11Debloat now sets `DisableCoInstallers=1`; not applied, because it changes how drivers install for docks, printers and other peripherals and has not been piloted
- **Windows Error Reporting** — diagnostic value when investigating user issues; zero idle cost
- **Location services** — uniform desktop/laptop payload; auto-timezone for field laptops
- **Delivery Optimization** — WinUtil's Standard preset now disables it (`DODownloadMode=0`); left at the Windows default so machines on the same LAN keep sharing update downloads instead of each pulling over the WAN
- **Windows Update driver delivery, toast notifications** — offered upstream (Win11Debloat); the fleet relies on both
- **Business apps** — Teams, Outlook, Quick Assist, Sticky Notes, Paint, To Do, Power Automate, Alarms, Sound Recorder, OneDrive
- **Windows Search indexing** — removal creates slow-search complaints
- **Edge startup boost** — helps users whose main browser is Edge
- **SysMain, IPv6, Teredo** — regression risk exceeds measurable gain
- **Hibernation** — only the hybrid-boot piece (fast startup) is disabled; laptop hibernate still works
- **Visual effects / animations / taskbar layout** — visible changes generate "my computer looks different" calls
