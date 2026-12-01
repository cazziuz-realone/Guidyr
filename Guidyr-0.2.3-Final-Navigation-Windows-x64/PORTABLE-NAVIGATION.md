# Current 0.1.6 / 0.2.0 navigation

The earlier 0.1.5 gate below is historical. The user has since authorized a limited read-only mouse observer: explicitly opt in, visible aligned overlay and configured gaming area only, L/R/M high bits and cursor as needed. Middle reuses F7; L+R reuses the existing pan controller; R-only requires independent unlock. Hide/disable/close stops all observation. No hooks/input forwarding/game action. Clamping and very short presses remain limitations; no GGG approval is claimed. See TIER1-QUICKSTART.txt and INTERACTIVE-GUIDE.md. Active saved profile is preserved. F9 controls the new independent companion.

---

Historical release notes follow. They describe their named versions; the current behavior above takes precedence.

# Guidyr 0.1.5 — Portable navigation update

This continues the existing 0.1.4.2 code. Importers, all saved builds, target selections, progression, exact datasets, minimal blue routes, gold endpoints and alignment tools remain. No runtime dependency or interface redesign was introduced. The supplied icon is the official **Guidyr** artwork; this is not a claim of GGG endorsement.

## Available now

- **F10:** show/hide at the accepted alignment, independently of points, queues or confirmations.
- **F11 / Align:** existing manual MOVE/scale panel. The owned MOVE handle now also accepts right-drag. Arrows/fine movement remain. It handles its own pointer events only during explicit alignment.
- **F7, configurable under Advanced / Diagnostics:** point at the center of the selected class's starting circle, press once, and the complete supported route translates immediately at its accepted scale. Exactly one cursor-position sample; no image capture, wizard, passive synchronization or game input. The overlay shows without activating the main window. The locked calibration can change through this deliberate command; accidental editor changes remain blocked. A quick-key registration conflict is reported independently of existing registered shortcuts. F12 was avoided because Windows reserves it for debugging.
- **Portable storage:** the default database and all generated caches/settings use `AppContext.BaseDirectory/Data/UserData`. Startup checks writability and explains failure without silently using AppData. Bundled trees, artwork, exports, reference data and runtime remain inside the release folder. An explicit test data-directory override remains available.
- **Official icon:** unchanged full-resolution RGBA PNG, multi-size ICO (16/24/32/48/64/128/256), native executable resources and WPF main-window icon. The existing taskbar/Alt+Tab window uses this WPF icon. There is no tray component or existing project shortcut to update. Shell icon caching/visual display on another PC is not independently tested.

## Scale and calibration

Initially use a fully zoomed-out passive tree. Set or check scale once with F11 and Accept and lock. F7 corrects **translation only**, and cannot measure zoom or independently validate scale. Check distant branches, especially after game zoom. The active version-matched graph supplies the selected class start; Duelist is not hardcoded. No live game position/zoom is inferred.

Current-version accepted-scale hints retain tree/class/monitor identity and display geometry/DPI context. They can support explicit F7 translation after restart on the same configuration. Legacy hints or changed contexts need F11 verification first. Show/hide retains compatible accepted alignment; compatible target changes retain it too. A profile/exact-tree/display change invalidates current acceptance. No automatic detection of the game tree closing exists; hide manually.

All transformation math uses absolute physical desktop pixels. Conversion to WPF DIPs happens at the renderer boundary. Fractional positions and negative monitor origins are retained; native handle placement rounds only at the final pixel boundary.

## Linked-navigation gate

The isolated `OverlayNavigation` controller separates accepted calibration, current translation and temporary gesture state. Displacement is computed from initial pointer and translation. It supports independent right-drag and a left+right chord, either press order, termination on either release order, hide/capture-loss cancellation, scale preservation and no movement from ordinary left selection. The scoped test adapter exists **only in the test executable**, on a Guidyr-owned simulated window. It installs no desktop/game adapter.

**Live background linked dragging and middle-click alignment are disabled.** Observing those mouse events while the native game receives them would require a background observer not included in Guidyr. The [GGG policy](https://www.pathofexile.com/developer/docs#policy) describes independent applications and input/screen rules, but does not specifically settle this passive-observation use case. Compatibility under the user's stated gate remains unresolved; no GGG rejection or approval is inferred. No game mouse event is intercepted, suppressed, forwarded or synthesized. No low-level/raw-input adapter, polling timer, hook, AHK runtime or game observer was added.

Equal pointer movement also does not guarantee equal native tree movement at clamped boundaries. The simulation deliberately demonstrates divergence under clamping. No perfect synchronized game navigation is claimed. The immediate gameplay fallback is F7 after native panning, plus the existing owned alignment controls.

## Upstream concepts and licensing

Reviewed pinned Lailloken Exile-UI commit `535086b120c7f6b8c669903a0660c1a1c341f1e6`: `Leveltracker_PobSkilltree` drag/reset/class-origin positioning and `Leveltracker_PobSkilltreeMove`. This extends the existing MIT-attributed manual placement adaptation with the initial-position-plus-pointer-displacement concept. No upstream hotkey suppression, MouseGetPos timer, KeyWait, game linkage or executable script was ported. The user's independently supplied C# formulas match the existing `Calibration` conventions. Existing Kandro78 pivot-scale adaptation remains unchanged. Full MIT notices remain in licenses; hashes/functions and exact exclusions are in navigation-provenance.json.

## Data and migration

The delivered portable copy receives a fresh consistent SQLite snapshot and copies of existing Guidyr caches/backups. The original AppData folder remains untouched. As requested by this specification, the portable copy selects **Hollow Palm Cyclone Slayer — FastAF**, exact 3_30, one authored complete target. No invented leveling milestones or actual allocations are added. Lightning Arrow, Toxic Rain, the older Deadeye and the Ranger bundle remain. Other profile progress/calibration values are retained.

Close Guidyr before copying the whole portable folder. For a fresh destination, copy the old data into a **new empty** Data/UserData folder while keeping the source. Existing profile export/import adds profiles without replacing other builds. Database restore is available with the existing backup/confirmation flow. Do not overwrite a populated portable folder to migrate additional data. See README.txt for the short procedure.

## Actual automated checks

**214/214 offline xUnit** passed. **31/31 combined native/WPF checks** passed, using owned simulated targets and no desktop capture. Coverage includes both chord press/release orders, no ordinary-left movement, independent translation, 10,000 fractional updates returning to origin, hidden/stuck-state prevention, native clamp divergence, anchor math at 96/144/192 DPI and negative origins, one sample per accepted quick alignment, scale unchanged, both Duelist and Ranger class starts, profile/milestone switching, restart-compatible hints, changed-DPI rejection, zero capture calls, existing Hollow/Toxic/Lightning regression cases and queue-independent blue route visibility.

The native simulation supplies synthetic coordinates; it is not a real-game test. The WPF main icon loaded. A PE resource parser verified all seven embedded images match the approved ICO payloads. Source PNG SHA256: `cc7932feee9be35201040d0f7f8304f45f87d33741688df2ff29064877ae5ebc`. ICO SHA256: `2fb82bcf43c517ff823e0bdc9ff2cfb59f495881397a214ef86d9aabb2b1eab4`.

Published executable launch/close passed. The complete folder was copied to a new writable path containing spaces and launched normally. All four profiles, original progress/targets and calibration coordinates/reference identities persisted in the relocated Data/UserData. The original AppData database remained unchanged. Runtime paths use AppContext.BaseDirectory; no source-directory path is required. Offline importer/cache fixture tests and bundled resource checks passed. An altered-environment launch test was rejected by automatic approval review with only “blocked by policy”; it was not retried. Execution on a disconnected machine or without an installed .NET runtime was not independently tested. The release is published self-contained with local runtime files.

Final in-game alignment, native tree clamping and subjective usability require the user's testing. Windows x64 desktop is the target; other OSes/configurations are not claimed tested. Existing OpenCV native imports use Windows Media Foundation components, so Windows N installations lacking those OS components are not validated. No Windows settings/components were changed during development.
