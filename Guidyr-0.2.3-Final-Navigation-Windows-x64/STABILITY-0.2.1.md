# Guidyr 0.2.1: correction scope and acceptance

This continues Tiers 1 and 2 from 0.2.0. No Tier 3 functionality was introduced.
The user confirmed initial route rendering, initial calibration, middle alignment,
F7 and floating guide usability in game. The reported drag divergence, cursor
jerking, spikes and guide-window problems are treated as real pending defects;
earlier synthetic successes did not establish gameplay acceptance.

**Confirmed implementation faults and corrections**

Each old drag update reconfigured route state, recomputed visibility and resized/
moved a cropped native window, causing extra layout/calibration passes. A measured
60-update owned fixture made 60 HWND positions and 180 redraws. The corrected route
uses a stable padded canvas inside the gaming viewport and a cached retained DrawingGroup; translation changes
the existing matrix. The canvas keeps padded space around the visible route and grows in coarse chunks only when a pan exceeds that space; it stays within the configured gaming viewport. Hide/show can restore compact bounds. Native position is written only for genuine placement changes.
Style/scale/target changes rebuild relevant geometry. Stationary updates are skipped.
Retained compositor movement is distinct from FrameworkElement.OnRender counters.

The old chord origin discarded native-left motion observed before R joined L. The
controller retains that left-press origin and catches up when the chord starts.
R-first independent adjustment retains its separate baseline. No DPI multiplier,
rounded incremental accumulation or alternate calibration engine was introduced.
F7/middle still share the original accepted-scale/class-start alignment implementation.
All coordinates remain physical desktop pixels until the WPF rendering boundary.

Reference marker writes now skip identical physical coordinates; this removes a
window-under-pointer feedback contributor. Hidden markers/main-tree/guide controls
release their own capture and cancel temporary drag state. F10 cancels active
alignment/selection handles, hides diagnostic/positional windows and stops polling.
Only Guidyr-owned capture is released; no game capture or cursor position is changed.
Visible ordinary main/guide rectangles are excluded from observer gestures. Tooltips
are assigned only when the hovered node changes. These are reproducible interference
contributors. The sole cause of the user's physical cursor jerking remains unconfirmed
without live-game reproduction; no complete in-game resolution is claimed yet.

The Lailloken initial-pointer-displacement concept was compared with the existing
pinned source and current public source. It uses a fixed initial cursor-to-overlay
offset. Guidyr keeps its own physical-coordinate controller and does not port the
upstream game's hotkeys, suppression, forwarding, polling scripts or runtime.
See [upstream functions](https://github.com/Lailloken/Exile-UI/blob/main/modules/leveling%20tracker.ahk)
and navigation-provenance.json / preserved MIT notices for attribution.

**Independent guide and presentation**

The guide is an unowned top-level window, explicitly closed with application exit.
Standard Windows chrome provides title movement, minimize/maximize/close and all
resize edges/corners. Pin uses own-window move/size command handling; unpinned
movement is normal. F9 show does not re-center. Saved placement is corrected only
when inaccessible, rather than on every display-context string change. F9 appearance
remains no-activate where supported; no input returns focus to the game.

The compact header and four horizontal tabs replace the large options bar.
Settings contains secondary controls and technical/source tools. Overview uses existing
milestone advice, explicit timing and concise origin labels. Gems retain actual source
groups; actives appear first in the visual list, supports are indented. This is a display
order, never an author support-priority claim. Disabled gems and requirements collapse.
Transitions default only through explicit/manual stage associations; unknown next sets
remain manual. Identical comparisons are concise, unchanged entries collapse, and
source enabled flags have dedicated Enable/Disable actions. Add/Remove pairs never
invent author replacement intent. Current character stats and reservation feasibility
are not calculated.

Original notes remain untouched. Recognized PoB color codes are removed only from the
reading representation; sections/headings/paragraphs/bullets/numbered instructions are
selectable. Explicit regex payloads retain exact punctuation, escaping and whitespace,
with a copy control. Recoverable UTF-8/CP1252 mojibake is decoded conservatively. The
fresh public Lightning Arrow export has the same six question-mark runs as the retained
XML; those missing characters are not guessed. Raw notes remain in Settings. All personal
note categories and optional checklists remain. Editor saves are debounced and dirty
edits flush before profile/milestone/skill changes and exit to preserve the old context.

Public atlas decoding now goes directly into the existing WPF bitmap pipeline, removing
the redundant OpenCV decode/re-encode and second decode. Crops/frame stamps are shared
by atlas/key. The existing OpenCV recognition dependency and functionality remain.
Source groups/notes/overview presentation are cached, and allocation/selection events no
longer rebuild the entire guide unnecessarily.

**Preservation and limits**

User data receives a consistent copied database and caches in a separate portable
release. Existing profile IDs, raw payloads, attribution, milestones, notes, progress,
calibration and appearance preferences are retained. New navigation defaults ON, per
the latest explicit request, with an off switch in main Settings. Existing explicit
saved opt-outs remain supported. No mandatory tracking or synchronization is added.

Hollow Palm's ordinary routes remain supported with existing generated jewel/Timeless/
Runegraft limits. Exact original tree versions and existing verified 3.30 ports remain
unchanged. No disconnected edge is removed for appearance or invented by proximity.
An isolated-line component audit is included in the completion report. The reported
before/after game images were not included in the latest attachment directory, so a
specific screenshot pixel cannot be conclusively assigned to a component.

Native pan clamping and motion before a sampled press can still cause divergence.
Use fully zoomed-out accepted scale and middle/F7 recovery. No zoom detection or game
state observation exists. The user's recorded PoE frame-time table is not an isolated
Guidyr benchmark; the native tree contributes workload. New measurements use owned
fixtures/application processes only. Gameplay acceptance remains personal. Self-contained
Windows x64 runtime/assets are shipped; actual clean-PC/no-.NET and disconnected-machine
execution remain unverified. No rejected environment test was retried.
