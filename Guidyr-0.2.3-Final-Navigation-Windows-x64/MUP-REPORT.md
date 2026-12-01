# Guidyr 0.1.4 — Minimum Usable Product

## Confirmed visibility blocker

The pre-change saved active profile was Toxic Rain in Milestone Path mode, selected stage index2, but its saved milestone had IsLocked=false (a different prior target). ShowOverlay explicitly returned before rendering when no locked milestone existed. Thus valid geometry/calibration alone was insufficient. Restart also intentionally cleared live calibration acceptance. These are confirmed saved/code blockers; they do not establish every cause of the user's earlier in-session disappearance.

Simple Show and milestone selection now pin the selected supported target automatically. The renderer remains independent from queue, level, point budgets and recorded allocations. Show explains missing exact data, unaccepted alignment, unsupported geometry or a route outside the viewport. Existing partial Hollow Palm rendering remains:112 supported positions/103 real ordinary edges, no invented cluster connections.

## Implemented P0 corrections

- Default simplified interface: build/milestone, previous/next, align, alignment lock/unlock, Show/Hide, settings and separate stale command. The existing tree preview remains. Existing importers and advanced tools remain accessible; progression controls no longer occupy the ordinary screen.
- Small manual alignment panel, one interactive Guidyr-only MOVE handle, arrow nudges/fine movement and a scale slider. It can start from the current profile's saved transform. Class-anchor placement preserves a known scale; scale adjustment holds the anchor fixed. One reference is explicitly not independent scale validation.
- Accept and lock immediately shows the route. All accepted transform mutations reject changes while locked. Ordinary hide/show ignores legacy strict-hide preferences in simple mode and preserves calibration; the separate stale command invalidates it. Compatible milestones and progress/bounds changes preserve the transform. Saved profile hints survive restart, with acceptance requiring manual verification.
- Overlay remains an existing independent topmost, transparent, click-through, non-activating GuideWindow/TreeSurface. No replacement renderer or new runtime dependency.
- F10/F11 are registered on ordinary production startup when available. Conflicts are reported and buttons remain usable. No P binding, input forwarding, game-tree detection or background game observation. Capture bindings remain explicit/optional; locked alignment rejects capture-based changes until deliberate unlock.

The first native run caught a new marker owner being assigned before its panel had a native window; ownership is now assigned on panel load. Automated test-host errors fail directly instead of blocking on message boxes. A compatibility-status wording assertion was preserved. Final actual counts are recorded below when verification completes.

## Upstream source and licenses

Both root licenses and relevant source headers were inspected directly. Both are MIT; full notices and copyright statements are retained in packaged licenses and docs/licenses. No upstream scripts/executables were run.

- **Lailloken/Exile-UI**, commit **535086b120c7f6b8c669903a0660c1a1c341f1e6**, MIT, Copyright(c)2022 Lailloken. Reviewed `modules/leveling tracker.ahk`: `Leveltracker_PobSkilltree` (hide/show, prev/next, classOrigin position compensation, transparent no-activate GUI) and `Leveltracker_PobSkilltreeMove` (pointer minus saved grab offset). Ported the mathematical anchor/translation relationship into `ManualPlacement.Anchor` and the owned-handle workflow; retained Guidyr's own window/renderer implementations. Native `ReferenceMarkerWindow.DragMove` supplies only deliberate owned-window movement. [Pinned source](https://github.com/Lailloken/Exile-UI/blob/535086b120c7f6b8c669903a0660c1a1c341f1e6/modules/leveling%20tracker.ahk), [workflow reference](https://github.com/Lailloken/Exile-UI/wiki/Act%E2%80%90Tracker).
- **Kandro78/poe-tree-overlay**, commit **5e1558ff652bec8091e914644dfb081c762af978**, MIT, Copyright(c)2026 maxbaecher. Reviewed `tracker.py` `Transform.to_screen/to_tree/from_points` and `_zoom_estimate` pivot algebra; `app.py` `place/set_transform` screen/DPI positioning and rendering context; `render.py` sprite rendering. Adapted only pivot-preserving scale/translation algebra into `ManualPlacement.ScaleAt`. Existing Calibration.Fit already implements equivalent constrained least squares, so it was retained. Guidyr's existing physical-pixel/DIP conversion and clipped route bounds remain. [Pinned geometry source](https://github.com/Kandro78/poe-tree-overlay/blob/5e1558ff652bec8091e914644dfb081c762af978/treeoverlay/tracker.py).

Licensing files/hashes: docs/MUP-upstream-provenance.json and docs/licenses/provenance.json. Full applications, Python/AutoHotkey runtimes, automatic recognition/tracking and image-capture loops were not incorporated.

## Linked movement decision

Lailloken's relevant drag path uses a game-window-scoped RButton hotkey, a15ms timer and MouseGetPos outside an owned drag handle. That behavior cannot be copied while honoring Guidyr's prohibition on observing/intercepting game inputs. Kandro's cursor prediction and continuous-frame localization were also excluded. No assertion of GGG approval is made. Only explicit Guidyr-window dragging, manual quick translation and locked positioning are delivered; synchronized game dragging/zoom remains unimplemented. This investigation did not gate P0.

## Testing and remaining limits

Current offline suite:188/188 passed,0 failures/skips. Final focused native results and package/preservation checks are appended after completion. Native MUP mode excludes desktop-capture/recognition cases: no new screen image is captured. Static public fixtures, offscreen WPF rendering and owned simulated targets only.

Hollow Palm has one original endgame tree, no author-provided leveling milestones. Its special generated jewel relationships, transformed Timeless stats, Oshabi and Runegraft effects remain unsupported. The supported ordinary route stays available. Manual in-game acceptance is the user's task. Guidyr cannot know when the game tree opens, moves, zooms or changes without observation it deliberately does not perform. Locked alignment must be rechecked after those changes, character changes, restart or display changes. No live-game acceptance is claimed.


## Final verification and delivery

- Solution build: passed,0 warnings/errors. Windows self-contained publish: passed, version0.1.4.1.
- Offline regression suite:188/188 passed,0 failed/skipped.
- Relevant native/WPF suite:24/24 passed. It includes existing milestone, Hollow Palm, transparency/hit-test/non-activation, physical monitor/DPI, hotkeys/P rejection, clipping and restored-profile checks. Desktop-capture tests were excluded.
- Focused rerun with an added actual-preview-layout assertion:6/6 passed (overlaps the above groups; not30 distinct tests). Software-rendered the owned main interface to verify the simplified layout. No desktop/game screenshot was taken.
- New Hollow Palm case:empty queue,zero available points, automatic selected target;103 supported connections;10 locked hide/show cycles; local level/bounds changes preserve transform; locked mutation rejection; unlock,translation/scale adjustment,accept/relock; explicit stale; invalid/outside-viewport diagnostics; profile/restart persistence. Capture implementation throws if called; calls remained0.
- Ten locked cycles took74.5ms total in the full passing run;88.0ms in the focused rerun. Harness timing only, not game FPS or a long soak.
- Packaged launch: normal Hollow Palm profile selected, one exact3_30 author target, simple controls visible, saved Duelist calibration available but unaccepted, overlay hidden. F10/F11 registered successfully. No game inputs/capture or game-window inspection.
- All three previous profiles retained every original field except explicitly configured overlay preferences. All actual progression,source XML,stages,endpoints and notes remained unchanged. Hollow Palm's previous transform and both reference IDs were preserved. Fresh database/source backups precede changes.

Executable: `E:\Codex\2026-11-25\continue-development-of-the-existing-guidyr\outputs\Guidyr-0.1.4-Minimum-Usable-Product-Windows-x64\Guidyr.exe`.

Personal test: open the game's passive tree → Align overlay → move the MOVE handle / adjust scale only if needed → Accept and lock → F10 hide/show. No restart is needed after alignment. If inaccurate, Unlock / realign. Verify several distant branches; one class reference alone does not validate scale. Check ordinary unchanged-view reuse yourself; no live-game acceptance is claimed.
