# Guidyr 0.2.2: design and validation boundaries

Continues the 0.2.1 baseline and Tiers 1/2 only. The user's development addendum
supersedes dual-button acceptance: standard following uses physical left drag.
The external user-controlled macro is outside Guidyr; no integration is added.

## Navigation

MouseNavigationRouter separates a pending press from a drag. At 6 physical pixels
on either axis it applies the complete displacement from the press, without
rounded increments or a guessed movement multiplier. Releasing L stops immediately;
a right button left held cannot take over adjustment. Independent right movement
requires explicit unlock. Scope exit, own interactive-window origin, hide, disable,
stage change and new display/tree context reset the observer. Show waits for all
buttons to release and a fresh press. Existing middle/F7 accepted-scale class-start
alignment stays shared for all seven base classes. Polling is bounded to the
visible accepted positional overlay, enabled preference and configured area.

A stage transaction stops and commits the last observed valid placement before
route replacement. Desired visibility is independent from the selected route.
The retained HWND/DrawingGroup changes content while physical translation, scale,
appearance and lock remain. Intermediate unlock/empty route states no longer
implicitly turn visibility off. Per-request revision protects quick successive
selections. F10 changes the desired state immediately; completion callbacks cannot
re-show a user-hidden route. Incompatible graph context still invalidates alignment.
Startup preserves an already locked target rather than reconstructing it needlessly.

A late framework render after hiding now skips guide drawing. Hidden own capture
cleanup covers main note/selection controls as well as the tree. Marker DPI
callbacks skip hidden markers, and hidden guide geometry timers do not restart.
These are reproducible cleanup gaps and unnecessary work, not proof of the sole
cause of the user's actual cursor fighting. No live game reproduction was done.

## Opt-in diagnostics and audit

The Settings toggle is session-only and off on launch. A one-second background
sample records only Guidyr's own state: WPF windows plus native HWNDs enumerated
on its current UI thread (including auxiliary popups), native visibility/styles,
bounds/capture, activation, navigation preference/timer/counters, route/calibration
state and this process's CPU/memory. It never enumerates the desktop's game windows,
reads game processes/files/logs, captures images or records a raw input trail.
No diagnostic input observation starts when the positional route is hidden.
Diagnostics can remain enabled to compare own hidden state; normal operation has
no diagnostic timer or file. Turn the toggle off to close the log.

Source audit found no cursor repositioning, clipping, global hooks, input synthesis,
suppression or forwarding imports. WPF captures and standard window movement are
limited to intentionally interactive owned controls. The navigation adapter reads
L/R/M high bits and a needed physical cursor position only while permitted. Normal
RegisterHotKey shortcuts remain user-configured; no macro is created or controlled.
The eight controlled isolation states and exact limitations are in the report.
A mouse-disabled manual fallback remains usable. Saved preferences are never changed
silently on an observer error; following pauses for the session with a message.

## Guide presentation

Gameplay comparisons use canonical effect ID + source slot/label/group occurrence +
gem occurrence, keeping multiple gems in different link sets separate. An ambiguous
cross-group match produces independent Add/Remove entries; no replacement intent is
invented. Other gems changing in a link do not mark an unchanged active gem changed.
Only enabled instances participate: newly enabled is Add, newly disabled is Remove,
both disabled is absent. Underlying source disabled data and legacy raw comparison
remain retained. Canonical Support suffixes, Gem Level, Link Set and explicit level/
quality deltas replace database-style descriptions. Zero quality and enabled labels
are omitted from normal rows. Source group order is never a support priority.

Semantic colors are centralized in GuideSemantics. Gem names use the exact-version
verified reference's R/G/B/W classification, including supports. Missing/old-version
classification stays neutral. Items use retained rarity metadata; structured item
names have dedicated colored runs. Prose uses conservative longest multiword names
with word boundaries, protecting URLs, regex lines and backtick snippets. Ordinary
single-word aliases stay neutral to avoid coloring normal prose accidentally.
Author note text and regex remain unchanged. The selectable colored author view is
separate from raw source access. Original source damage is still marked honestly.

Storm Cloud's unique identity was verified against the existing pinned PoB commit's
[unique bow data](https://raw.githubusercontent.com/PathOfBuildingCommunity/PathOfBuilding/5606cc64fa9f15694e69001a52b90aa968d01a86/src/Data/Uniques/bow.lua).
This factual name/rarity entry applies only to 3_30; existing license notices remain.
No new character/equipment analysis or acquisition database is introduced.

The three Notes-tab editors moved to main Settings > Manage guide notes, retaining
build/milestone keys and dirty-binding flush before a context change/exit. Existing
raw source/recovery management is there too. The independent guide's standard
chrome, placement, optional pin/topmost/scaling and checklists remain unchanged.

## Limits

No actual game test, game image capture, native pan-boundary/zoom detection or
character synchronization was performed or added. A sampled observer cannot know
movement that happens between samples or a native tree clamp. Manual recovery
remains necessary in those cases. Controlled success is not gameplay acceptance.
Existing Hollow Palm/generated-jewel, old-version requirement and missing-author-
leveling limits remain. No Tier 3/API/profile-import/theme redesign work was done.
Clean-PC/no-.NET and physically disconnected execution remain unverified; the
previous rejected environment test is not repeated. Final measured performance,
regression results, package checks and personal acceptance steps are in the report.
