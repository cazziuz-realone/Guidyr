# Guidyr 0.2.3: Final Navigation Corrections

Read docs/FINAL-NAVIGATION-0.2.3-QUICKSTART.txt for the current controls, offscreen recovery, diagnostic events and personal acceptance steps. This is a focused continuation of 0.2.2; no Tier 3 or application-wide optimization pass. Previous version notes below are historical.

# Guidyr 0.2.2: Navigation Stability and Guide Refinement

Single-left dragging with click protection, compatible stage visibility preservation, per-link enabled gem changes/colors and main-window note management. See docs/REFINEMENT-0.2.2-QUICKSTART.txt and docs/REFINEMENT-0.2.2.md. Prior releases and user data are preserved; gameplay acceptance remains personal. No Tier 3 work.

# Guidyr 0.2.1: Gameplay Stability and Guide Usability

Stable-canvas cached route translation, left-before-chord origin correction, strict hidden-input cleanup and an independent standard-chrome guide. Mouse navigation defaults ON; disable under the main Settings drop-down. F7/middle/F9/F10/F11 remain. Compact Overview/Gems/Transitions/Notes retain source and personal data, with raw/source tools under guide Settings. See docs/STABILITY-0.2.1-QUICKSTART.txt and docs/STABILITY-0.2.1.md. Gameplay acceptance remains the user's test. Older releases and notes below are historical.

---

# Guidyr 0.2.0 — Interactive Leveling Guide

F9 opens the independent four-tab build guide; F10 controls the existing minimal passive route. Notes, linked skill groups, source snapshots, mechanical transitions, manual associations, personal milestones and optional checklists work from portable local data. Read docs/TIER2-QUICKSTART.txt and docs/INTERACTIVE-GUIDE.md. Tier 1 opt-in bounded L/R/M navigation reuses the working F7/class-start and pan engines; it is active only while the aligned route is visible. No game input is synthesized and no game state is inspected.

All prior source/build/progression/icon/license data is retained. The separate 0.1.6 Tier 1 package precedes Tier 2. The latest active profile is preserved, not forcibly replaced. Gameplay acceptance is the user's test; no GGG approval is claimed. Tier 3+ is deferred.

---

Historical release notes follow. They describe their named versions; the current behavior above takes precedence.

# Guidyr 0.1.5 Portable

Keep the complete portable folder. Data/UserData travels with it. F11 verifies scale, F7 quickly aligns the class start, F10 shows/hides. Live linked mouse input is disabled; see README.txt and PORTABLE-NAVIGATION.md. Previous release notes below are historical.

# Guidyr 0.1.4 — Minimum Usable Product

One job: a selected build's supported passive route as thin blue lines over the game's passive tree. Open MUP-QUICKSTART.md. Simple controls,explicit alignment lock,owned drag handle/scale control and same-view F10 hide/show are the default. Hollow Palm is the configured normal profile. Advanced features and other builds are preserved.

Sources,tests,limits and the confirmed unlocked-target blocker: docs/MUP-REPORT.md. No game observation/input automation. Personal alignment acceptance is still required. The prior guided-leveling documentation is historical below.

---

# Guidyr 0.1.4 Alpha — Guided Leveling

Adds the requested Toxic Rain Pathfinder – Quill Rain (3.30) profile with ten original exact-version trees and an offline Build Guide tab for level, gems/links/requirements, gear, campaign, bandit/Pantheon and ascendancy snapshots. The original guide/PoB data and author attribution are retained; supplementary checkpoints and generated within-stage ordering are labeled. Each build retains independent progress and overlay appearance/calibration hints. The shared passive tree/overlay remains the same implementation.

Start with ALPHA-0.1.4-QUICKSTART.md. Source facts, advanced-mechanic limits and evidence: docs/TOXIC_RAIN_GUIDE.md. Stages 1–7 provide validated ordinary progression; advanced special-jewel/tattoo variants remain warned. No game state is read and no game action is automated. The prior Milestone Path workflow and both existing bundles remain available.

---

# Guidyr 0.1.3 Alpha — Milestone Path Mode

Your build. Your path. Your guide. · Argotz Creations · Private Windows x64 portable application.

Import a build, select and lock a milestone, align manually, then toggle its complete supported route. Milestone Path is the default: thin blue official graph connections, optional explicit gold endpoints, no ordinary rings, names, artwork or background. It needs no allocation confirmation, character level, budget or next-node queue. Advanced progression remains available separately.

Hollow Palm Cyclone Slayer — FastAF and the Ranger leveling sample are available in Builds → Bundled test builds → Open bundled test build, without network access. Reopening selects an existing saved copy and preserves its progress. Hollow Palm has one 131-node 3_30 endgame specification and no author leveling stages; its ordinary subset is supported with explicit jewel/Bloodline/Runegraft limitations. See docs/HOLLOW_PALM_TEST_BUILD.md.

Read ALPHA-0.1.3-QUICKSTART.md for setup and personal acceptance. Run Guidyr.exe from the intact self-contained package; no installer or administrator rights are required. Existing source, older packages and user data remain preserved. Normal data is in %LOCALAPPDATA%\Argotz Creations\Guidyr. Existing databases receive an automatic guidyr-before-0.1.3.db backup before the first additive milestone-settings migration; cached public data remains separate.

Accepted calibration persists across ordinary Milestone Path hide/show and compatible milestone changes. It assumes an unchanged game view. Explicit stale/reset, exact tree data/version, build/character context or gaming display configuration changes invalidate acceptance. On restart saved values require visual verification and acceptance. Overlay/hotkeys start disabled. No game-tree detection or universal once-per-login guarantee is claimed.

The application never sends game inputs, reads game memory/files, installs game hooks or monitors game input. Optional single-capture alignment is physically user-triggered; analysis may reuse the same image, never recapture automatically. Native development tests use only Guidyr-owned simulated targets. Actual new live acceptance is pending.

Public PoB/pobb.in imports, exact GGG 3_25/3_29/3_30 trees, artwork in the main renderer, local SQLite persistence, snapshots, stages, Assisted/Strict planning, mastery/ascendancy and respec tools remain. Guide websites without an exposed supported PoB export use an explained fallback; unsupported mechanics are never guessed. See KNOWN_ISSUES.md, TEST_RESULTS.md, ARCHITECTURE.md and THIRD_PARTY_NOTICES.md.

Development: .NET SDK 10.0.401, WPF / .NET 10. build.ps1 -Tests -LiveSources restores/builds with one worker and executes real xUnit suites. Run tests/Guidyr.UiChecks/bin/Debug/net10.0-windows/Guidyr.UiChecks.exe --native for native simulations. publish.ps1 -OutputDirectory <new absolute folder> builds a self-contained win-x64 folder. Use --data-directory <new absolute directory> for isolated application testing.
