# Guidyr 0.2.0 — Tier 2 implementation and limits

This adds an independent F9 companion to the existing Tier 1 route/alignment/navigation implementation. F10 is independent. Overview, Gems, Transitions and Notes use the same active saved profile. No mandatory character tracking, confirmations, point budgets or game observation is introduced. Tier 3 and later remain deferred.

## Imported source and manual data

The existing PoB XML/code/pobb.in importers are extended, not replaced. Maxroll/Mobalytics retain their existing exposed-PoB-export discovery/fallback; protected pages and website prose are not newly scraped. Source URLs, attribution, original export text and tree specifications remain. Original PoB Notes text, skill sets, socket groups, labels, levels, quality, enabled flags and equipment snapshots are retained. Text is displayed as plain text, including literal markup, never executed. No scripts/HTML rendering or external-content fetching is used in the guide.

Previously saved profiles can recover missing guide metadata from their retained PoB payload. Recovery fills missing collections/notes and preserves edited targets, progression and personal notes. It is not a network refresh and does not silently replace existing structured information. If no payload exists, use the existing explicit import workflow or paste instructions in the separately labeled field. General, milestone, gem-set and transition notes remain separate from immutable imported notes. Emptying a personal field removes its content.

The additive Companion JSON object uses stable profile IDs, passive stage GUIDs, source skill/equipment IDs and personal milestone GUIDs. No database schema/column replacement is needed. A whole portable copy preserves all data. Older releases may drop newer JSON fields if they rewrite them; use their separate original data, not the new database for downgrade testing.

## Milestones and transitions

Passive targets, source skill snapshots and equipment snapshots are separate choices. Only explicit source stage tags or user associations link them; list position/count alone does not. A linked choice changes and locks the existing passive target using its exact dataset. An unlinked choice leaves that target alone. Personal milestones may optionally specify a level range, act/checkpoint, source skill set, equipment snapshot, passive target, instructions and prerequisites. These are visibly personal, never fabricated author stages. Optional per-profile/per-milestone checklists have no gating effect.

Add/Remove/Keep/Changed compare two source skill snapshots, including levels, quality, enabled state, slots and socket-group membership. Replacement intent is not inferred from Add/Remove pairs. Author swap timing and prerequisites remain in original source labels/notes, or explicit personal instructions. The guide does not compute DPS, certify support applicability, validate current equipment/attributes or force automatic skill transitions. Group rows and active/support labels retain all active skills, including movement/aura/defensive/utility setups, without inventing author roles or priority. Missing support priority is labeled unspecified; source gem-list order is never priority.

## Local requirements and provenance

82 gem requirement entries are cached in Data/test-builds/companion-330-reference.json, checksum-verified by companion-reference-manifest.json. They reuse the existing PathOfBuildingCommunity/PathOfBuilding MIT reference pinned at commit 5606cc64fa9f15694e69001a52b90aa968d01a86; no new runtime dependency. The build helper reused already cached gems/skills data. Attribution and source hashes are retained in the reference and licenses.

Requirements are version-gated to the selected 3_30 tree. They show minimum and imported-target gem level/attributes, source base costs/reservation and secondary socket reference. Modifiers, support multipliers, total reservation, current-character feasibility and broad acquisition/vendor/quest databases are not calculated. Existing verified acquisition facts are reused; unknowns remain explicit. The ManifestDancingDervishes item-granted skill has no standalone gem reference and is flagged unavailable. Source 3_29 profiles remain viewable but do not receive incompatible 3_30 requirements. Locally cached gem icons are not available in these sources; mandatory text labels and group connectors work offline.

## Existing builds and mechanics

- Hollow Palm Cyclone Slayer — FastAF: exact 3_30, one authored endgame passive target, one skill set; author Notes are whitespace-only and shown as missing. No author leveling stages invented. 112 supported positions / 103 ordinary edges remain, including ordinary outer jewel socket routes. Generated One With Nothing/Hollow Palm cluster relationships, Timeless, Oshabi/Runegraft remain explicitly unsupported. No fabricated jewel edges.
- Lightning Arrow — MrRonit/Fubgun: existing 11 generated/verified 3_30 passive ports, 12 skill snapshots and 11 equipment snapshots remain. Original 3_26/3_28 source versions and full original notes remain clearly attributed. Skill sets without explicit mapping require a manual choice. Source and generated recommendations remain distinct.
- Toxic Rain — Path of Evening: 10 authored 3_30 passive stages, 7 skill sets, 5 equipment snapshots, original notes and explicit source tags remain. Existing special-jewel limitations remain.
- Older Deadeye and bundled Ranger retain their source 3_29 targets/sets/notes. No replacement or duplicate profile is created on launch.

## Windows, input and acceptance

The guide supports deliberate ordinary interaction, no-activate appearance, monitor selection, pinning, topmost, resizing, tab, text scale and standard WPF DIP geometry persistence. Overlay math remains in physical pixels. A changed monitor/DPI context discards only saved guide placement and centers it near its owner; passive calibration rules remain independent. No simulated input restores game focus. Pin prevents header movement/resizing, not note editing or deliberate monitor selection.

Mouse navigation is opt-in, bounded to the gaming monitor/configured area, and polls only L/R/M state while the calibrated positional route is visible. Cursor sampling is only when needed. Hide/disable/close stops it. It updates Guidyr windows only. The implementation does not read game memory/process/files/logs or capture continuously, intercept/suppress/forward input, install hooks or automate gameplay. User authorization does not establish GGG approval. Native clamping and UI scheduling can diverge/miss a very short press. Fully zoomed-out scale and manual middle/F7 recovery are the current design; synchronized zoom is deferred.

All new development validation uses static public fixtures, synthetic input and Guidyr-owned windows. Live gameplay, real clamped tree motion and subjective in-game usability require personal testing. The release is self-contained win-x64 with local data/runtime and approved icon; a clean machine without installed .NET and actual network disconnection are unverified. The previously rejected altered-environment test was not retried or bypassed.
