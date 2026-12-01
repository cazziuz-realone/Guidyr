# Guidyr 0.2.3 scope

No foreground-window guard, other-application inspection or expanded game observation was introduced. Existing bounded physical L/R/M state and needed cursor sampling remain restricted to visible/enabled calibrated navigation. Opt-in own-window events contain derived displacement, accepted transforms, bounds, rebase invariants and explicit reasons, without raw cursor-coordinate history or keystrokes. Hidden default navigation and diagnostics are off. No game launch/input/capture/process/memory/files/logs, external macro interaction, security changes or usage purchase/reset occurred. Foreground-target checking would require separate approval before enabling it.

# Guidyr 0.2.2: current correction scope

Single-left navigation uses existing bounded read-only L/R/M and physical cursor observation only when enabled, accepted and visible. No external macro integration, input generation/interception/suppression/forwarding, cursor positioning, game process/memory/files/logs/hooks/screenshots or API/profile/equipment-analysis work. Opt-in diagnostics inspect only this process and current UI-thread-owned HWNDs. No security/network/account settings changed. All live gameplay acceptance remains manual.

# 0.2.1 current boundaries

The user explicitly requested mouse navigation ON by default, with an off switch under main Settings. The limited L/R/M high-bit/needed-cursor observer runs only with a visible aligned positional overlay, scoped to the configured gaming area; own visible interactive windows are excluded. Hide/disable/close stops it. Only own controls release capture. No cursor warping, game/global input hooks, interception, suppression, forwarding or synthetic game inputs. Source window-message hooks apply only to Guidyr's own chrome/hit testing.

Development uses public/static data, isolated databases, owned fixtures and Guidyr-only UI review. No game launch, targeted game screen/process/memory/files/logs/private data or security/firewall/DNS/certificate/Steam/account changes. User gameplay measurements remain user evidence, not new measured game performance. GGG approval is not claimed. Earlier version restrictions below are historical.

---

# 0.1.6 / 0.2.0 current boundaries — 2026-11-26

The user explicitly authorized narrowly scoped, read-only L/R/M physical button state and needed cursor sampling. This supersedes the earlier blanket background-observation ban only for opt-in positional overlay navigation. A 16ms DispatcherTimer reads high bits, scoped to the gaming region; all polling stops with hidden/disabled/closed overlay. No keyboard history, mouse history, hooks, interception, suppression, forwarding or synthetic game inputs. Middle/F7 share the same selected-class exact-tree translation engine and never infer scale.

F9 controls an independent ordinary guide window without activating it on appearance; interaction requires a deliberate click. It only displays local source/personal data. No game window/process/memory/files/logs/private data, live capture or gameplay inputs were used during this pass. Tests use owned windows, public/static data and fake mouse sources. Windows security/firewall/DNS/certificate and Steam/game/account settings remain untouched. GGG approval or guaranteed enforcement safety is not claimed. The user performs live acceptance.

---

Historical release notes follow. They describe their named versions; the current behavior above takes precedence.

# Game-interaction and privacy review — 2026-11-25

Guidyr is independent passive-tree guidance, not a claim of GGG approval. Official policy reference: https://www.pathofexile.com/developer/docs

## Production boundaries

- No game memory/process attachment, installation/config/log access, game networking, DLL/code injection, game hooks or gameplay input synthesis.
- No actual point allocation/refund, equipment/inventory/currency/character operations, input tracking, clipboard monitoring or continuous recognition.
- The only shell launch is the user's explicit View source action for an HTTPS URL. It does not launch the game.
- RegisterHotKey is opt-in; MOD_NOREPEAT prevents held-key repetition. Conflicts/errors are reported and partial registrations cleaned up.
- A screenshot activation makes one selected-region capture, without timer, polling or retry frames. Analysis is local; review is default; explicit opt-in allows applying only geometrically validated proposals. Only explicit diagnostic saving writes a screenshot.
- Overlay/hotkeys start off, and calibration requires acceptance each session. Hide/recalibrate after viewport changes. Exclusive fullscreen has an explained desktop-overlay limitation.
- Public downloads send public source identifiers only. Builds/images are not uploaded. No account, cloud sync, telemetry, paid API or subscription is required.

## Session evidence

Guidyr-directory create/read/delete and atomic cache recovery passed. NuGet/GitHub and real package/data retrieval succeeded. Mobalytics 403 and unavailable guide exports were respected without proxies, private APIs or bypasses.

Native tests, physical click-through input and one native capture targeted Guidyr-owned simulated windows. Computer-use snapshots targeted Guidyr's UI. No Steam/Path of Exile launch, character selection, gameplay input, game screenshot, game process/memory or installation-file access occurred. The user's later permission for a Steam launch was unnecessary.

No Windows security/firewall/DNS/certificate, Steam/account or game settings changed. No unrelated projects/personal files were modified. Builds used one worker and project-scoped state. Original implementation and multiple checkpoints were preserved.

Public game data/art remains upstream-owned. This is the user's private package, not a blanket redistribution license. See THIRD_PARTY_NOTICES.md.

## Alpha 0.1.1 correction

The current request supersedes the earlier optional Steam-launch permission: no game launch or process inspection was performed. Test overlays/capture remained on Guidyr-owned targets. Visual markers/region selectors activate only through explicit user actions; ordinary guidance remains no-activate/click-through. One screenshot per deliberate activation; candidate computations reuse it. No automatic recapture. Personal game acceptance remains pending.

## Alpha 0.1.2 correction

Current restrictions remain authoritative even if earlier instructions allowed a Steam launch. No game or Steam interaction was necessary. User-reported 0.1.1 game visibility/transparency/manual alignment is recorded as user evidence, without claiming automated game acceptance. Development used public atlas fixtures, synthetic non-tree UI, owned opaque calibration/capture targets and isolated profiles. Hints do not authorize extra captures. Hide is explicit, and no game-open detection or mouse/scroll/input monitoring was added. Actual allocations remain entirely manual.

## Alpha 0.1.3 Milestone Path

The session evidence above describes the earlier development passes. A separate, explicitly authorized controlled live research phase is documented in docs/CONTROLLED-LIVE-RESEARCH-2026-11-25.md, including its one physically user-activated capture. That temporary authorization ended before 0.1.3 development. Historical findings are not new acceptance evidence.

This pass used public data, isolated databases, static fixtures and owned simulated windows only. No new game launch, targeted game-window observation, game capture, gameplay input, memory/file/log access, hooks or input monitoring occurred. Native capture tests target owned synthetic windows; packaged UI review never activated the production capture command. Only known Guidyr process IDs were sampled for performance. All review instances/overlays were closed afterward.

Milestone hide/show and compatible stage changes invoke no capture or recognition. Accepted alignment remains conditional on the user's unchanged view; explicit stale/known context/display changes invalidate it, and restart requires verification. P registration is rejected; F10 toggle and optional distinct controls use normal opt-in RegisterHotKey. No Razer macro or automatic game-tree visibility detection was added. Windows security/firewall/DNS/certificates and Steam/account/game settings remain untouched. New actual-game acceptance is pending.


## 0.1.4 Toxic Rain guide

The new guide is local informational data and manual progress entry. It reuses the existing overlay, public-data importer/cache and local planner. No game process/window was selected for automation or inspection. No memory/files/logs/account/network packets were read. No game inputs, allocations, equipment actions, hooks or continuous capture were introduced. New workflow visibility/profile-switch tests use a capture implementation that throws if called. Inherited desktop capture tests are restricted to an opaque Guidyr-owned public fixture and now check that sampled positions resolve to that owned target before capture; an obscured target is refused. No live-game capture was requested or performed. Source profile/settings backups preserve user progress during activation.


## Initial capture-fixture evidence limitation

One inherited desktop-capture test initially returned an unexpected color in its intended simulated-window rectangle. The actual captured content was not identified; it cannot be verified as exclusively the owned fixture. Only the automated pixel assertion ran, and that image was not viewed or retained. No game window was selected or game state analyzed. This was an avoidable test-isolation error. The fixture is now opaque/topmost and capture is refused unless positions across its rectangle resolve to the owned target. The final guarded native suite passes. Claims elsewhere of no live-game capture refer to deliberate game capture; they must not be read as proof of the unidentified initial rectangle's contents.


## MUP pass

All development/testing uses public/static data and owned simulated windows. Native desktop-capture cases were explicitly excluded. The main-interface image was generated from the owned WPF visual tree, not a screen capture. Quick alignment receives only explicit events on its own MOVE handle and secondary-monitor controls. The guide stays click-through/non-activating. No background pointer/game-input observation, linked dragging,continuous capture,game-window/process/file/log access or simulated game input. P remains rejected. No Razer/Windows security/network configuration modified. User must manually verify actual in-game alignment.
