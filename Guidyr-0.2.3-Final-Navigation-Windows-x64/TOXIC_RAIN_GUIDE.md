# Toxic Rain Pathfinder — 0.1.4 Alpha implementation

Implemented November 25, 2026, in the existing project. Earlier releases/source progress are preserved. A source checkpoint was taken before changes: `Guidyr-before-Toxic-Rain.zip` in this chat's outputs. No game process, memory, installation files or private data were accessed. Tests use public data, isolated databases and owned simulated windows. No Windows security, firewall, DNS or certificate settings changed.

## Verified source

- Guide: https://mobalytics.gg/poe/builds/toxic-rain-pathfinder
- Author: **Path of Evening**.
- Public export found in the guide's normal rendered PoB field: https://pobb.in/gzVTJCkWXFan
- Retrieved with Guidyr's existing production ImportService / PobbImporter. XML is bundled unchanged, SHA256 `7b629e258bce88b19d2fb07499749cd4f81da3f611d4bd0711f73f7b2d8af9bf` (163,033 bytes).
- Class Ranger, ascendancy Pathfinder, every source tree **3_30**. Initial setup overrides only local character progress to level 1 / first tree; source level 100 and the source's final selected tree are retained in original XML.
- This is the self-attacked Toxic Rain progression with Quill Rain in the leveling equipment set. Original alternate skill/gear sets are retained rather than replaced by a ballista-only build.

The shell guide request returned Cloudflare HTTP 403. A normal browser view exposed the actual export without a challenge bypass. An indexed third-party link pointed to an older 3_29 export and was rejected. No stale tree was relabeled. Direct guide-page import can still need the exposed PoB/XML fallback; the bundled build has no runtime dependency on the website.

## Authored passive snapshots

| Original name | Nodes | Version | Validated behavior |
|---|---:|---|---|
| Act 1 {1} | 14 | 3_30 | Ordinary progression / milestone route |
| Act 3 {2} | 44 | 3_30 | Ordinary progression / milestone route |
| Act 5 {3} | 61 | 3_30 | Ordinary progression / milestone route |
| Act 7 {4} | 73 | 3_30 | Ordinary progression / milestone route |
| Act 10 {5} | 96 | 3_30 | Ordinary progression / milestone route |
| Early Maps {6} | 108 | 3_30 | Ordinary progression / milestone route |
| Endgame {7} | 118 | 3_30 | Ordinary progression / milestone route |
| 1 Cluster {8} | 126 | 3_30 | Special-mechanic warning; next-node queue blocked; only validated milestone subset |
| Ultra Endgame {9} | 132 | 3_30 | Unsupported overrides; no silently invented route |
| Ultra Endgame - 7-Links {10} | 133 | 3_30 | Unsupported overrides; no silently invented route |

All names, node IDs, mastery selections, jewel bindings, source item text and original XML survive offline save/restart. There is no authored per-node order or structured character-level requirement for each tree. The within-stage next queue is generated from valid graph connections and clearly described as generated. No author order is inferred from numeric IDs. Ascendancy guidance lists which source snapshot first includes each notable; it does not invent a within-snapshot Lab order. Bandit: None / kill all. Pantheon: Lunaris / Ryslatha (from source XML).

Official public tree: grindinggear/skilltree-export commit `550fb34ae7fca9ec4d760a2ac845bb2ba1032ec3`, data SHA256 `9686b969bbd744a77f13eeadc57bb71be5032b0ed22be1ee4dbf2025649ccab0`. Existing 3_25 and 3_29 releases remain bundled. All ordinary route edges are checked against exact 3_30 topology; mastery associations and class/ascendancy relationships are not drawn as fabricated ordinary links.

## Skill, equipment and level guidance

The imported source contains seven skill sets: Level 1–12; Level 12–33; Level 33–70; Early Endgame; Endgame Basic Gems; Endgame Level 21 Gems; Ultra Endgame 7-Links. Five equipment sets: Leveling; Early Endgame; Endgame; Very High Budget; Ultra Endgame 7-Links. Stage-number associations in braces are retained. Automatic selection follows level and selected tree; an explicit skill/gear set override is saved per profile and can be returned to automatic.

The guide panel retains group/slot, enabled state, source gem level/quality, R/G/B socket colors and source link groups. It shows minimum character and attribute requirements and an optional level-compatible gem ceiling; actual player attributes, mana and ownership remain unverified. It labels unavailable gems “LATER” rather than recommending them as currently usable. Clarity has a disclosed low-reservation cap. Exceptional Empower is limited to its natural maximum unless the source explicitly targets a higher level.

Supplementary checkpoints cover 1–3 starter, 4 Pierce, 5–7 Quill Rain, 8–11 early supports, 12–17 Toxic Rain, 18–33 campaign links, 34–67 campaign, 68–84 early maps and 85–100 endgame. All these combined level bins are labeled **Supplementary**, even when they refer to an authored transition. The ten passive snapshots themselves remain **Author** targets. Completing a checkpoint records only a local checklist entry.

Verified early facts:

| Item/gem | Minimum character level | Attributes at gem level 1 / item minimum |
|---|---:|---|
| Quill Rain / Short Bow | 5 | 26 Dex |
| Toxic Rain | 12 | 33 Dex |
| Pierce | 4 | No minimum attribute in current 3.30 reference |
| Void Manipulation | 8 | No minimum attribute in current 3.30 reference |
| Vicious Projectiles | 18 | 33 Dex |

Requirements come from PathOfBuildingCommunity/PathOfBuilding commit `5606cc64fa9f15694e69001a52b90aa968d01a86`, with individual source URLs and hashes in `Data/test-builds/poe-3_30-reference.json`. Thirty-two imported gems have level/attribute tables; item base requirements are cached. Gem attributes use the upstream requirement arithmetic and are cross-checked for early key gems. The current support values differ from some older guides. Reference facts introduce no Lua runtime or replacement dependency.

Key acquisition references: https://poedb.tw/us/Toxic_Rain , https://poedb.tw/us/Quill_Rain , https://poedb.tw/us/Pierce_Support , https://poedb.tw/us/The_Caged_Brute . Caustic Arrow begins after the Ranger's arrival in Lioneye's Watch; before that use the game's supplied starter. Normal vendor fallback and exception notes: https://www.poewiki.net/wiki/Lilly_Roth . Vaal gems require drop/corruption/trade; transfigured Toxic Rain of Withering requires Font/trade and is not substituted for the normal level-12 reward. Empower is exceptional drop/trade. Earlier Ranger-specific vendor/quest unlocks for every later utility gem were **not exhaustively verified**; the interface states this instead of treating minimum level as guaranteed acquisition.

Gear guidance covers bow, quiver, helmet, body, gloves, boots, belt, rings, amulet, flasks and jewels. It preserves original modifiers/socket targets and clearly labels supplementary life/resistance/mana/attribute priorities. Source/base requirements are minima: affixes and socketed gems can raise actual item requirements. The source's leveling bucket includes equipment requiring later levels; it is not an all-at-once level-1 outfit. Six sockets in the Quill Rain snapshot are not promised at character level 5. Jewels retain source socket bindings and warnings.

Act progress is manually entered, independent from level. Act 5 and Act 10 resistance reminders explicitly cover −30% each / −60% total and rechecking the usual 75% elemental caps (reference: https://www.poewiki.net/wiki/Kitava,_the_Insatiable). Life/resistance/attribute and mana sustain advice remains visible through maps. Later source bow examples add gem levels and chaos damage-over-time scaling; Guidyr does not calculate a numerical DPS upgrade or prescribe a universal replacement level for Quill Rain. Compare actual links, gem levels, attack speed, damage-over-time multiplier and mana in PoB before upgrading.

## Shared UI, persistence and activation

Build Guide is a fifth tab, using the existing build selector, local SQLite store, planner, tree cache, TreeSurface and GuideWindow. Current Route is this new profile's starting mode; recorded/next/upcoming targets are green/gold/blue by default. It has no new game interaction mechanism. Assisted recording is optional; point budgets are advisory. Full supported Milestone Path remains available by choosing and locking a target; no tracking is required in that mode.

Level, campaign act, local checklist, notes, stage, recorded nodes, mastery choices, source data, simulation state and build-specific overlay appearance/calibration hints persist independently. Profile switching deep-copies the scoped settings; monitor selection and hotkeys remain global device preferences. A profile/settings save uses one SQLite transaction. A deletion regression prevents the outgoing preference save from resurrecting a deleted profile. Reopening a bundle uses stable ID/source/XML deduplication and retains custom progress/names rather than resetting to level 1.

Switching profile/character invalidates accepted alignment. Each profile's saved transform and reference identities remain hints; none prove applicability to a different character. Ordinary same-view Hide/Show retains accepted calibration. F10/F11 remain opt-in independent toggle/manual alignment bindings; no screenshot is taken by visibility operations. Restart begins with overlay and hotkeys disabled.

Requested normal-data activation is verified separately in the completion report. A fresh backup is made immediately before activation. Hollow Palm and Lightning Arrow records are preserved, including the user's accepted Hollow Palm calibration values as an unverified per-profile hint on restart.

## Test evidence and limits

Current implemented-source checks: **182/182 offline xUnit**, **7/7 public-source xUnit**, **38/38 native/WPF**, zero build warnings/errors. The production importer fetches the actual current export in the public-source suite. Offline tests cover all ten counts, exact version and source retention, all seven ordinary routes through every generated allocation, special-stage blocking, level/gem gates, source/supplement distinction, checksums, offline persistence and deep-copied preference scope.

Native tests cover 1→5→12, local next-node progression, stage changes without losing recorded nodes, Hollow Palm→Toxic Rain→Hollow Palm settings/progress, saved notes/checkpoints, deduplication/restart, existing Ranger preservation, shared route color rendering, owned-window alignment/visibility reuse and zero capture calls in the new workflow. Existing native transparency/click-through/focus, hotkey conflict, DPI placement, static recognition, wizard and Milestone Path tests remain. Tests use the production PerMonitorV2 apphost, not a dotnet DLL host.

An initial native fixture was obscured; the harness now puts its opaque owned fixture on top and refuses capture unless test points across the rectangle resolve to that owned window. A test-only async deadlock was corrected to pump the WPF dispatcher while awaiting the bundle read. These are harness corrections, not game interaction. Final native rerun passes all 38 groups. No new live-game alignment or capture acceptance is claimed.

Measured harness results from that passing run: offline Toxic Rain bundle selection/planning with the exact 3_30 graph already loaded **66–199 ms across passing runs**; shared overlay rendered **97 green / 94 gold / 2,328 blue pixels** with a transparent corner. Inherited milestone hide/show **6.30 ms/cycle**, explicit next-stage relock/render **209.51 ms including dispatcher wait**, minimal branch software render **0.73 ms**. These are local harness measurements, not a game frame-rate claim. Latest package/UI results and executable path are in the chat completion report.

Remaining limits: stages 8–10 depend on generated cluster nodes and/or tattoo/Thread of Hope/Forbidden effects that are not reconstructed; unsupported queues stay blocked, with only safe ordinary subsets eligible for milestone rendering. No optimized author per-node/Lab order is fabricated. Complete vendor availability beyond checked early rewards, actual item/gem usability, DPS, equipment ownership and game-state synchronization are not established. Manual alignment and actual gameplay acceptance require the user. No automated gameplay, passive allocation, inventory/equipment operation, game hook, packet interception or continuous screen analysis is introduced.


Packaged UI testing found a stale active-selector label caused by mutable record hashes. Build/profile stage hashes now remain stable by ID, with a regression test checking the actual selector against the active model. Switching to a profile without a guide returns to Passive Tree instead of leaving a disabled empty guide selected. Normal and magic PoB item names are parsed separately from their following metadata, and affixed flask bases resolve against the checked reference rather than treating Crafted/Unique ID as a base.


## Initial capture-fixture evidence limitation

One inherited desktop-capture test initially returned an unexpected color in its intended simulated-window rectangle. The actual captured content was not identified; it cannot be verified as exclusively the owned fixture. Only the automated pixel assertion ran, and that image was not viewed or retained. No game window was selected or game state analyzed. This was an avoidable test-isolation error. The fixture is now opaque/topmost and capture is refused unless positions across its rectangle resolve to the owned target. The final guarded native suite passes. Claims elsewhere of no live-game capture refer to deliberate game capture; they must not be read as proof of the unidentified initial rectangle's contents.
