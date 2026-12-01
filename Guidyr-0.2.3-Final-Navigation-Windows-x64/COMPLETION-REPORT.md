# Guidyr 0.2.3: Final Navigation Corrections

Release date: 2026-11-26. Preserved baseline: Guidyr 0.2.2. This package makes the requested navigation, visibility, diagnostics and guide-presentation corrections. Accepted build importing, profiles, ordinary routes, milestones, manual controls, independent guide behavior, note management, item colors and official icon remain. No Tier 3, character/profile importing, URL importer, Feature Manager, new per-build feature system, acquisition database or application-wide optimization release was developed.

## Result and limits

The offscreen auto-hide/recovery defect is reproduced and corrected. Single-left navigation, the six-physical-pixel threshold, initial-press displacement, scale and manual recovery remain. The published Windows executable and relocated folder launch successfully. Corrected requirements and all four reported author-note gem examples were visually checked in the published executable.

**Persistent gameplay mouse fighting and the approximately 500-pixel directional discrepancy are not conclusively explained or claimed fully fixed.** Both unchanged 0.2.2 and corrected 0.2.3 pass the same physical canvas replay. That result rules out claiming that this replay establishes canvas expansion as the cause. Actual personal gameplay acceptance remains necessary. A native boundary fixture demonstrates one possible source of divergence, not a discovered PoE clamping model.

## Access, preservation and evidence availability

Effective configuration: unrestricted filesystem, no terminal filesystem sandbox, outbound network enabled, approval policy never. A unique temporary project file was written, read and deleted successfully before source changes. NuGet index and GitHub HTTPS HEAD requests both returned HTTP 200. No relevant remaining restriction was encountered. Restore/build used the existing dependency choices; no replacement framework/dependency was introduced.

Recoverable before-change source: `E:\Codex\2026-11-25\continue-development-of-the-existing-guidyr\outputs\Guidyr-before-0.2.3-Source.zip`. SHA256: `5c39a909f6d8c5cddc2e7e90d19a8df6f4b77187f6135d7b3c0608ce2b6b5faf`.

Before-change database: `E:\Codex\2026-11-25\continue-development-of-the-existing-guidyr\outputs\Guidyr-before-0.2.3.db`. Latest gracefully closed delivery checkpoint: `E:\Codex\2026-11-25\continue-development-of-the-existing-guidyr\outputs\Guidyr-before-0.2.3-delivery.db`. Both have SHA256 `f278b614659ec92a01cff5115877d12000a57cd34fed7810a18370a09816dee8`. Four profile records and the complete saved settings were copied from the latest closed 0.2.2 data, including personal notes, progression, calibration hints, active verified Lightning Arrow profile, Level 21-32 target, and saved Transitions tab. Other builds, including Hollow Palm, Toxic Rain and Ranger test data, remain. Old packages and recovery archives are separate and preserved. Test-only guide-tab changes remain in isolated work folders.

The specified portable `Data/UserData/Diagnostics` directory was empty. None of these five original files could be located in the stated release or workspace evidence locations:

- `navigation-20261126-184141-572.jsonl`
- `navigation-20261126-185843-637.jsonl`
- `navigation-20261126-190704-474.jsonl`
- `navigation-20261126-191342-792.jsonl`
- `navigation-20261126-191844-238.jsonl`

The new attachment directory contained only the specification text, with no before/after gameplay images. Original recordings and screenshots were therefore **not reviewed**. The supplied textual measurements were used as labelled regression inputs. No game screenshot was acquired to replace missing evidence. These limits do not prevent the independent source, owned-window and guide corrections.

## Confirmed navigation and visibility findings

The 0.2.2 route update called `overlay.Hide()` when no annotation intersected the calibrated viewport. Its visibility-change handler stopped following. The normal Show path also rejected an empty intersection. A route moved sufficiently offscreen could therefore remain inaccessible through normal visibility commands even with a valid calibration. The MOVE-handle recentering path changes placement so geometry intersects again, explaining why that recovery can work. This source/fixture finding is confirmed; without original reason events it cannot be assigned conclusively to either historical disappearance.

0.2.3 separates the visibility request, actual HWND state, calibration validity, supported route availability, viewport intersection and render suspension. A valid supported route with an empty intersection keeps its bounded transparent HWND enabled, preserves the request/calibration, and permits an ordinary reverse drag to recover. The main status explicitly reports the offscreen condition and F7 recovery. Initial offscreen geometry uses a minimal bounded surface if none exists, rather than inventing a position or resetting alignment. Explicit F10 hide cancels the gesture, hides the actual window and stops observation. F10 toggles the request predictably. Unsupported routes still clear/hide old content; incompatible exact graph/display contexts still invalidate alignment.

Hidden route-content changes remain current but defer native canvas sizing/positioning until needed for display. Hidden display-message handling no longer repositions the GuideWindow. Pending hidden drawing, own capture cleanup, independent guide behavior and zero hidden polling remain. Duplicate stage/context event subscriptions in the main constructor were removed; the stage transactions still preserve compatible state and pass the existing main/guide, rapid-switch and F10-during-pending-switch regressions. An open owned main settings menu also prevents a following gesture. No unrelated application's contents or foreground state is inspected.

## Canvas expansion and directional findings

The retained pipeline has separate world coordinates, accepted physical scale/translation, native physical HWND bounds, WPF DPI and canvas-local transforms. Its conversion compensates the actual native origin before applying the matrix. A native canvas resize previously ran position/layout callbacks with the preceding stored calibration before the caller applied the new drag transform. The corrected bounds/transform operation publishes the authoritative transform first, then positions and compensates the surface. This removes a stale-transform ordering hazard; its contribution to the gameplay discrepancy remains unproved.

The replay includes the reported bounds `(1748,120,1734,2040)`, `(1301,99,2539,2061)`, `(783,53,3057,2107)`, `(270,31,3570,2129)` and `(717,24,3123,2136)`, scale `0.2165811036493903`, reported left displacement `(-1527,-92)` and right displacement `(1187,24)`. It also exercises changing bounds with no requested movement, multiple left/right/up/down expansions, reversals and negative desktop coordinates. Actual `PointToScreen` landmarks are compared with the authoritative expected physical coordinates after dispatcher/layout work.

Both baseline and corrected application code passed **288 physical landmark comparisons**, maximum error **0.317915 pixels**. The live displays currently expose 3840x2160 at origin (0,0), and 2880x1620 at (5760,0), both 144 DPI. No Windows display setting was changed. Explicit 96/144/192-DPI conversion fixtures supplement those physical checks; this is not a claim that a physical 96-DPI display was available in this run.

No approximately 500-pixel physical rebasing error was reproduced. No universal DPI factor or movement multiplier was added. The supplied successful rightward test remains evidence against universal rescaling. A simulated native clamp limiting left travel to 1026 while cursor-following requests 1527 produces 501 pixels of divergence, then translation-only recovery succeeds. This establishes the architectural limitation: cursor travel cannot reveal whether the native tree clamped, ignored a drag, or moved differently. It does not establish an actual native boundary or direction-dependent model.

Canvas strategies were evaluated within the existing architecture. The retained padded canvas remains bounded by the navigation viewport; it stays stationary until annotations require expansion. A permanent full-monitor surface was not restored: its raw BGRA area on 3840x2160 is about 31.6 MiB per buffer versus 13.5 MiB for the supplied initial 1734x2040 bounds, before multiple framework/compositor buffers. Freezing that small surface until release would clip newly visible route branches. Preallocating an unknown drag's full sweep tends toward full-monitor allocation. Neither has demonstrated a correctness/resource advantage over the smaller current ordering correction. The historical growing canvases approach monitor size and can still carry significant graphics allocation cost; broader resource-lifetime investigation belongs to the deferred optimization release.

## Mouse interference and screenshot selection

Source/import audits and owned native isolation checks show no cursor repositioning/clipping, synthetic input, interception, suppression, forwarding or unwanted mouse capture. Guide HWNDs remain click-through and no-activate. Hidden/disabled observation stays zero; no cancelled/stale callback restarts it. Owned capture, auxiliary windows/popups, activation, native positioning, dispatcher work and render counters were reviewed/tested. Opt-in diagnostics expose those own-window states. These results do not prove gameplay cursor smoothness or rule out composition/CPU/graphics contention. GPU/game frame times and actual physical cursor motion were not measured. The cause of the reported fighting remains unconfirmed.

A foreground guard was considered but not implemented or enabled. Comparing an explicitly selected target HWND against foreground state would add an external-window observation outside the current bounded mouse authorization, and requires separate explicit permission before enabling it. No new monitoring/configuration feature was introduced. Without that guard, Guidyr cannot distinguish an unrelated screenshot-selection drag inside its authorized visible area. Hide the route with F10 before selection-based capture or other unrelated drags. This is a remaining limitation, not a claim that selection explains the later controlled full-desktop discrepancy. The external user macro was not inspected or changed.

## Event diagnostics

Main Settings > Record Guidyr diagnostics (temporary) remains opt-in, session-only and OFF after restart. Disabled instrumentation returns before JSON/window/resource work. Significant events now accompany the existing one-second own-state samples:

- Gesture start, drag threshold, end/cancel with cancellation reason and derived displacement.
- Explicit visibility requests/hotkey show/hide, native visibility change, offscreen/intersecting route, unsupported rendering suspension and state invalidation.
- Canvas rebasing with old/new native bounds, expansion/refit reason, authoritative transform, before/after expected/actual physical world-origin position, requested delta and invariant error.
- Manual class-start recovery and navigation preference changes.

Events include accepted versus proposed placement and native visibility; samples distinguish request, calibration, route availability/intersection and suspension. End events follow committed placement. No raw cursor positions, button stream, keystrokes, game images, unrelated windows/content or general input trail are written. Native window snapshots enumerate only Guidyr's current UI thread. No diagnostic timer/file is created by default; an explicitly enabled own-state diagnostic timer can sample hidden Guidyr, while navigation observation remains stopped. I/O and one-second sampling have overhead when deliberately enabled; use short recordings and compare normal behavior with diagnostics off first.

## Gem names and expanded requirements

The old multiword-only matcher omitted Frostblink and Dash, and its partial reference could omit other instruction gems. A separate checksum-verified **836-record** name/classification supplement now covers the pinned reference's full gem catalogue, including gems absent from the selected setup. It uses the existing exact `3_30` reference commit and explicit classification tags, with Support aliases and conservative initialisms. Gem metadata is a presentation supplement and is ignored during saved-profile serialization; the existing 82-gem detailed requirement reference remains unchanged.

Verified against the pinned [PoB Gems.lua](https://raw.githubusercontent.com/PathOfBuildingCommunity/PathOfBuilding/5606cc64fa9f15694e69001a52b90aa968d01a86/src/Data/Gems.lua): Frostblink is blue, Dash green, Burning Arrow green, Chance to Bleed red. Source SHA256: `3b2a87118b479af1d4fbfa5e8dc580ee20e414288510b9ed41f8a17296c00c61`. The reproducible generator retains provenance and verifies that digest. No damage-type or skill-function inference is used. Unknown/wrong-version data remains neutral. Ordinary ambiguous words require canonical case and explicit gem/link/instruction context; single-word recognition is conservative and case-sensitive. This is a heuristic presentation safeguard, not full natural-language understanding. Common uppercase initialisms require context. Full multiword aliases remain bounded/longest first. Original text, URLs, regex lines, technical snippets, item rarity colors, source flags and per-link instances remain.

Expanded cards use Target Gem Level, nonzero Quality, separate Requirements for minimum and target gem levels, Character Level and nonzero named attributes. Existing explicitly formatted acquisition metadata supplies Class, Act, Vendor and Quest. Unsupported/unverified acquisition wording and cost/calculation caveats remain in an optional Source and calculation details expander; no missing vendor/quest/stat is invented. Socket-color repetition, zero attributes, zero quality and unavailable cost dumps are absent from the ordinary card. Existing compact rows/transitions and separate link groups remain.

The published Lightning Arrow example shows Target Gem Level 3; minimum Character Level 12/Dexterity 33; target Character Level 19/Dexterity 48; Ranger/Act 1/Nessa/The Siren's Cadence separately. All four reported note examples were visibly colored in the original early-gem instructions. Screenshots below are Guidyr-only captures, not gameplay captures.

## Actual validation

- **286 offline tests passed; zero failures/skips.** Includes imported data/planners, new name/context/version/technical-string checks, structured requirements, unknown fallback, saved-reference serialization, scope cancellation and simulated boundary/manual recovery. One pre-existing xUnit2031 assertion-style analyzer warning remains in the test project; application builds/publish succeeded without application compiler warnings/errors.
- **47/47 combined native/WPF executions passed** (45 distinct checks plus two repeated layout cases), followed by **8/8 final focused executions** after strengthening rebase-event and hidden-position assertions. No live game capture/input occurred. Baseline replay and both comparable benchmark runs also passed their default harness checks.
- Navigation coverage includes all requested directions, thresholds/full initial displacement, release/held-show, repeated/reversed drags, negative coordinates, current physical DPI, pure 96/144/192 conversions, repeated native bounds/rebase screen invariants, offscreen return/F10 request state, hidden layout/position/poll/render inactivity, own UI exclusions, cancellation, class-start/F7, stage races, unavailable/incompatible data, native hit tests and existing independent guide/resize behavior.
- Guide coverage includes enabled-only independent groups, meaningful transitions, four corrected names/aliases and colors, unknown/version fallback, ordinary-prose protection, exact original notes/regex/URLs, nonzero requirements, acquisition separation and minimum-width/maximum-scale owned layout.
- Published normal launch and F9 guide passed; both affected views were inspected and captured. Four build records retained all original data; the UI test's only deliberate saved change was its Notes-tab preference (2 to 3) in the test copy.
- Whole-folder relocation copied **544 files byte-for-byte** into a spaced path and launched the same executable. Four records/settings/notes remained exact against that closed test copy after restart; quick_check=ok. Notes tab restored. Guide capture placement metadata was identical: origin (4160,37), width 706, height 965 logical capture units; native physical bounds/DPI are distinct from those metadata units. Expander open state is not claimed persistent.
- All seven embedded icon sizes (16/24/32/48/64/128/256) match the approved ICO; SHA256 `2fb82bcf43c517ff823e0bdc9ff2cfb59f495881397a214ef86d9aabb2b1eab4`. Self-contained runtime, official cached tree versions 3_25/3_29/3_30, 24 public sprite assets, attribution and relative portable storage remain. No installer/admin/Python/AutoHotkey/separate .NET runtime is required by the package architecture. A clean PC without installed .NET and physically disconnected execution remain unverified environments; no prior policy block was bypassed or retried.

## Comparable resource samples

Fresh, sequential baseline-only and corrected-only processes used identical initial database/cache copies and the same software-rendering owned harness/default startup sequence; no game interaction, benchmark replay or parallel builds ran inside those measured processes. Earlier replay-prefixed measurements are superseded by `023-before-quiet-performance.json` and `023-after-quiet-performance.json`. Static cases are approximately 1.2 seconds; drag is 60 controlled positions; visibility/stage cases each repeat ten times. CPU is summed process milliseconds, not game frame time or machine utilization. JIT/GC/layout/dispatcher/background scheduling are not statistically isolated. A single short run cannot establish a general speed or memory improvement.

| Case | CPU ms before / after | Working set MiB before / after | Private MiB before / after | Elapsed ms before / after | Redraws before / after | Positions before / after | Mouse samples before / after |
|---|---:|---:|---:|---:|---:|---:|---:|
| main-only | 750.0 / 343.8 | 311.8 / 289.2 | 316.2 / 293.4 | 1203.4 / 1188.6 | 0 / 0 | 0 / 0 | 0 / 0 |
| stationary-overlay | 765.6 / 546.9 | 340.0 / 317.6 | 331.8 / 310.8 | 1212.7 / 1208.1 | 0 / 0 | 0 / 0 | 0 / 0 |
| navigation-idle | 0.0 / 15.6 | 340.0 / 317.6 | 331.8 / 310.8 | 1212.7 / 1195.7 | 0 / 0 | 0 / 0 | 45 / 43 |
| left-drag | 1218.8 / 1078.1 | 340.9 / 318.5 | 331.8 / 310.8 | 1662.2 / 1617.4 | 0 / 0 | 0 / 0 | 122 / 120 |
| both-hidden | 343.8 / 375.0 | 342.3 / 319.9 | 333.1 / 311.8 | 1213.7 / 1193.9 | 0 / 0 | 0 / 0 | 0 / 0 |
| guide-open | 1281.2 / 1390.6 | 361.3 / 339.1 | 346.9 / 326.2 | 1213.3 / 1195.0 | 0 / 0 | 0 / 0 | 0 / 0 |
| hide-show-10 | 750.0 / 703.1 | 362.6 / 340.1 | 348.5 / 327.3 | 488.9 / 467.5 | 10 / 10 | 1 / 1 | 6 / 7 |
| stage-switch-10 | 5781.2 / 6437.5 | 373.2 / 367.2 | 355.4 / 350.4 | 5883.0 / 6291.5 | 21 / 21 | 10 / 10 | 3 / 3 |


The ordinary drag retained zero route redraws and zero native positions. Hidden navigation samples/redraws/positions were zero. Guide-open and stage-switch CPU increased in these samples; no universal performance improvement is claimed. The observed corrected guide-open working set was 339.1 MiB and post-stage working set 367.2 MiB. A separate normal published Notes-guide/main sample over 8.037 seconds measured 312.5 process CPU milliseconds, 323.2 MiB working set and 380.9 MiB private memory, with the positional overlay hidden and diagnostics off. These are neither proof of a leak nor gameplay frame-time results. **The approximately 200 MiB target is not achieved.** No working-set trimming or broad optimization was performed. Proposed 0.2.4 resource optimization remains deferred until personal 0.2.3 acceptance.

## Personal acceptance and operation

Run the executable below; F9 opens the preserved independent guide. The positional route starts hidden and saved alignment requires current-view acceptance once. No restart is needed after accepting alignment. Open your tree manually, fully zoom out, accept/verify scale and landmarks (F11 if needed), then use F10 and left-drag. F7/middle at the class starting-circle center restores translation without changing accepted scale. Compatible stages retain alignment/visibility. Hide before closing the game tree or using screenshot-selection interfaces.

Compare, using the same scene/actions and diagnostics OFF first: Guidyr completely exited; main only with both secondary windows hidden; floating guide alone; positional overlay visible with following off; then following on. Check left/right/up/down, reversals, repeated drags, large displacement/offscreen return, F10 and compatible stage changes. If fighting persists, disable following and use manual recovery; record a short own-state diagnostic comparison with the exact case. Native clamp/ignored movement, screenshot selection and game cursor smoothness still require personal testing. Do not allocate/refund passives for testing.

No game launch, process attachment, memory/files/log inspection, capture, hooks, input interception/forwarding/synthesis, cursor repositioning, account/security/network setting changes, external macro inspection or gameplay automation occurred. No official GGG approval is claimed. No additional usage purchase or reset was attempted.

## Deliverables

- Executable: `E:\Codex\2026-11-25\continue-development-of-the-existing-guidyr\outputs\Guidyr-0.2.3-Final-Navigation-Windows-x64\Guidyr.exe`
- Portable folder: `E:\Codex\2026-11-25\continue-development-of-the-existing-guidyr\outputs\Guidyr-0.2.3-Final-Navigation-Windows-x64`
- ZIP: `E:\Codex\2026-11-25\continue-development-of-the-existing-guidyr\outputs\Guidyr-0.2.3-Final-Navigation-Windows-x64.zip`
- Final source checkpoint: `E:\Codex\2026-11-25\continue-development-of-the-existing-guidyr\outputs\Guidyr-0.2.3-Source.zip`
- Evidence folder/ZIP: `E:\Codex\2026-11-25\continue-development-of-the-existing-guidyr\outputs\Guidyr-0.2.3-Evidence` and `E:\Codex\2026-11-25\continue-development-of-the-existing-guidyr\outputs\Guidyr-0.2.3-Evidence.zip`
- Manifest: `E:\Codex\2026-11-25\continue-development-of-the-existing-guidyr\outputs\Guidyr-0.2.3-Manifest.json`
- Full report: `E:\Codex\2026-11-25\continue-development-of-the-existing-guidyr\outputs\Guidyr-0.2.3-Completion-Report.md`
- Quickstart: `E:\Codex\2026-11-25\continue-development-of-the-existing-guidyr\outputs\Guidyr-0.2.3-Final-Navigation-Windows-x64\FINAL-NAVIGATION-0.2.3-QUICKSTART.txt`

Archive CRC, source-byte, executable-hash and archived SQLite preservation results are recorded in the final manifest. Production startup preservation is checked separately after archiving so test-copy changes never enter the delivered database.

## Corrected published views

![Structured gem requirements](Guidyr-0.2.3-Evidence/published-requirements.png)

![Original author instructions with corrected gem colors](Guidyr-0.2.3-Evidence/published-note-colors.png)
