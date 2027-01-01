---
author: codex
created: "2026-12-31"
document_id: 4bc9a8f5-0baa-411c-9242-7d908de19f7f
document_type: general
policy_exempt: false
summary: Archived functional audit of feature/p4-modes-match-rules at 4316250 with 23 findings, evidence and regression probes.
---
# P4 modes and match rules functional audit

Parent index: [Development](./!INDEX.md)

> **Historical branch report · 31 December 2026.** The audit covered `feature/p4-modes-match-rules` at [`431625042dbdb1a884954cab6ec726413aa36e2b`](https://github.com/Lokee86/space-rocks/commit/431625042dbdb1a884954cab6ec726413aa36e2b). **It did not audit `main`.** Applicability to `main`, packaged builds and hosted deployments remains unverified.

## Purpose

Preserve the functional architecture and correctness review of this exact P4 revision. All observations, symbols and line numbers below refer to the audited commit. The recommendations describe proposed work. Archiving the report changes no gameplay behavior.

## Overview

The recommendation at the time of the audit was to hold the competitive modes for five fixes. Both Deathmatch presets could finish a ten-kill game with zero ship deaths. In Score Attack the same ordered impacts could produce different winners, a final-life award could be lost, and the room could report a winner after both players failed. A delayed pilot lookup also sent a completed game’s 90 points to Guest, where restarting the server cleared them.

| Priority | Findings | Impact |
| --- | ---: | --- |
| [P1](#p1-match-outcomes-and-saved-progress) | 5 | Incorrect outcomes or progress attributed to the wrong pilot during ordinary play. |
| [P2](#p2-gameplay-synchronization-and-reporting) | 12 | Conditional result loss, blocked actions, stale state and growing event queues. |
| [P3](#p3-measurement-repeatability-and-presentation) | 6 | Performance measurement, reproducibility, HUD and coordinate consistency. |

### Revision comparison

When this report was archived, GitHub’s [comparison of main to the audited commit](https://github.com/Lokee86/space-rocks/compare/9682a416ee7ef65a4528405f76ad9307686e4836...431625042dbdb1a884954cab6ec726413aa36e2b) and local Git agreed that the audited revision was **11 commits ahead and one behind** [`main` at `9682a416ee7ef65a4528405f76ad9307686e4836`](https://github.com/Lokee86/space-rocks/commit/9682a416ee7ef65a4528405f76ad9307686e4836). The [reverse comparison](https://github.com/Lokee86/space-rocks/compare/431625042dbdb1a884954cab6ec726413aa36e2b...9682a416ee7ef65a4528405f76ad9307686e4836) identified only `README.md` and `docs/developer.md` in the one main-only commit. The common ancestor was [`08f48728`](https://github.com/Lokee86/space-rocks/commit/08f487287a832855c905f93e077407b64e29f895).

The feature revision includes eleven commits absent from that main revision. The comparison establishes ancestry and changed paths. Verify the corresponding code and tests on any target branch before applying a finding there. The archive is based on main and brings across no feature commits.

### Reading guide

- [Finding index](#finding-index) and [recommended repair order](#recommended-repair-order)
- [Scope and method](#scope-and-method), [menu-to-result runs](#menu-to-result-runs) and [architecture](#architecture)
- [Policy questions and documentation drift](#policy-questions-and-documentation-drift)
- [Verification results](#verification-results), [performance measurements](#performance-measurements) and [limitations](#limitations)
- [Reproduction appendix](#reproduction-appendix) and [embedded source files](#embedded-source-files)

## Finding index

The 23 entries below are prioritized by observed player impact. The known architecture debt and open policy decisions are separate. Each entry includes the behavior, cause, proposed repair, regression test and links pinned to the audited source.

| Priority | Finding | Area | Evidence |
| --- | --- | --- | --- |
| P1 | [01. Both Deathmatch modes count asteroid points as kills](#01-both-deathmatch-modes-count-asteroid-points-as-kills) | Match rules | Live game + Go |
| P1 | [02. A slow saved-pilot reply sends points to Guest](#02-a-slow-saved-pilot-reply-sends-points-to-guest) | Local state | Live game + delayed fixture |
| P1 | [03. Identical ordered hits can produce different winners](#03-identical-ordered-hits-can-produce-different-winners) | Scoring | Seeded Go |
| P1 | [04. A final-life winning shot can be discarded](#04-a-final-life-winning-shot-can-be-discarded) | Scoring | Seeded Go |
| P1 | [05. A failed Score Attack becomes a reported win](#05-a-failed-score-attack-becomes-a-reported-win) | Results | Go through snapshot and report |
| P2 | [06. One missed update leaves a ship facing the wrong way](#06-one-missed-update-leaves-a-ship-facing-the-wrong-way) | Realtime | Go packets → Godot |
| P2 | [07. A temporary report failure can lose the previous match](#07-a-temporary-report-failure-can-lose-the-previous-match) | Persistence | Room lifecycle + fake reporter |
| P2 | [08. Replay loses the chosen rules](#08-replay-loses-the-chosen-rules) | Menu and match state | Live game + UI fixture |
| P2 | [09. The simulation can move and respawn players after the finish](#09-the-simulation-can-move-and-respawn-players-after-the-finish) | Simulation | Seeded Go |
| P2 | [10. Spectate waits for detail it must first request](#10-spectate-waits-for-detail-it-must-first-request) | Spectating | Go packets → real Godot HUD |
| P2 | [11. A late death event restarts a finished respawn timer](#11-a-late-death-event-restarts-a-finished-respawn-timer) | Lifecycle | Go packets → real Godot HUD |
| P2 | [12. Removing a member leaves stale team assignments](#12-removing-a-member-leaves-stale-team-assignments) | Lobby | Public room operations |
| P2 | [13. Player-selected teams can strand a ready bot without a team](#13-player-selected-teams-can-strand-a-ready-bot-without-a-team) | Lobby | Godot controls + Go room |
| P2 | [14. Two quick Add Bot clicks can overfill a small room](#14-two-quick-add-bot-clicks-can-overfill-a-small-room) | Lobby | Godot mouse input + Go room |
| P2 | [15. Target selection misses across either world edge](#15-target-selection-misses-across-either-world-edge) | World geometry | Go hit tests |
| P2 | [16. Removed targets survive destruction and respawn](#16-removed-targets-survive-destruction-and-respawn) | Target lifecycle | Seeded Go |
| P2 | [17. Bots retain presentation events nobody reads](#17-bots-retain-presentation-events-nobody-reads) | Memory | Measured Go simulation |
| P3 | [18. Every connected player repeats the same room-end check](#18-every-connected-player-repeats-the-same-room-end-check) | CPU and allocation | Microbenchmark |
| P3 | [19. The contention benchmark drops the entities it is measuring](#19-the-contention-benchmark-drops-the-entities-it-is-measuring) | Regression coverage | Benchmark control |
| P3 | [20. A second camera makes seeded asteroid placement vary](#20-a-second-camera-makes-seeded-asteroid-placement-vary) | Reproducibility | Seeded Go |
| P3 | [21. Previewing a Deathmatch respawn changes the actual spawn](#21-previewing-a-deathmatch-respawn-changes-the-actual-spawn) | Simulation tools | Paired Go runs |
| P3 | [22. The HUD shows three lives in unlimited modes](#22-the-hud-shows-three-lives-in-unlimited-modes) | HUD | Live game + seeded Go |
| P3 | [23. Respawn coordinates disagree at the world boundary](#23-respawn-coordinates-disagree-at-the-world-boundary) | State consistency | Seeded Go |

## Recommended repair order

1. **Make the selected mode govern scoring.** Apply the encounter list, count qualifying kills, order collision consequences and finalize the result once per tick. Carry that decision to the result command. Cover 01, 03–05 and 09 together.
2. **Preserve pilot selection and match settings.** Reject superseded default replies, capture the accepted setup and retain unacknowledged results across rounds. Work on 02 independently of scoring, then 07 and 08 before extending progression.
3. **Address multiplayer state.** Test recovery after one missed movement update, allow a distant survivor to be selected for spectating and make the authoritative cooldown govern respawn. Update capacity, teams and readiness together. Cover 06 and 10–14.
4. **Correct targeting and improve performance evidence.** Test equivalent points across world edges, clear permanently missing targets, stop queuing presentation events for bots and verify the benchmark retains its entities before optimizing room polling. Complete the repeatability and presentation checks in 15–23.

## Scope and method

### Implemented systems at the audited revision

The Godot client handles input, rendering, interpolation, HUD and other presentation. The Go game server owns the simulation, rooms, rules and realtime projections. The Go player-data runtime supplies transient Guest stats and durable local SQLite stats. Rails owns platform and remote data functions. Shared TOML contracts and generated outputs connect these components.

The audited branch implements Arcade Survival, Score Attack, Deathmatch and Team Deathmatch. The last two share one combat mode with different presets and team scoring. No Rust sources or Cargo manifests were tracked at the reviewed commit. A proposed Rust redesign and future inventory, unlocks, achievements, live progression grants, expanded awards, dedicated kill labels and time-limit rules were outside the audit.

- [`README.md:3-19`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/README.md#L3-L19) — Current runtime
- [`AGENTS.md:23,145-162,168-169`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/AGENTS.md#L23-L169) — Ownership and gameplay math
- [`client/project.godot:18-19`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/client/project.godot#L18-L19) — Main scene
- [`docs/planning/domains/gameplay/modes-and-match-rules.md:22-44`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/docs/planning/domains/gameplay/modes-and-match-rules.md#L22-L44) — Current implementation and later slices
- [`docs/limits/current-system-limits.md:72-81`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/docs/limits/current-system-limits.md#L72-L81) — Current player data

### How the review was conducted

Three parallel reviews covered simulation and performance, rules and progression, and synchronization and persistence. The audit consolidated overlapping reports and checked observations against the source, actual menu path and bounded tests. The review followed the root agent instructions, system design, service guides, test harness and generated-data guidance. All records were synthetic.

- The game tests used the repository’s shared scenario harness, seeded inputs and simulation steps before inspecting published state. Go overlays provided the temporary test files without changing the checkout.
- Godot 4.6.3 imported an isolated copy of 1,451 tracked client files. Three presentation probes replayed compact frames generated by the Go server and compared controls to one missed update, different event orders or changes in view interest.
- A Windows x64 loopback harness used a fresh store per run and a real Go server built with `localpackage`. The client loaded `res://scenes/game.tscn` through the configured main-scene setting. The driver activated visible menu controls through their ordinary signals, waited for gameplay baselines and sent normal input.
- The local persistence checks compared pilot and Guest stats, restarted the store, and verified the selected default. A recording reporter isolated retry behavior. The benchmark measured serial polling without network I/O.

## Menu-to-result runs

Single Player → Create → preset and options → Start. The driver held primary fire after synchronization, used right turn as well in Score Attack, and activated the visible Replay control after Game Over. The server used seed 1.

| Configuration | Match | Replay and persistence |
| --- | --- | --- |
| Deathmatch, two combatants, target 10 | Six visible rocks. The local player scored 0 and the bot 40. Neither ship died. The unlimited HUD showed `3 x`. | Replay started one-seat Arcade Survival without a kill target. The pilot retained one game and zero points. |
| Team Deathmatch, two teams, target 10 | Six visible rocks. The bot’s side won 40–0 with zero deaths. | Replay opened one-seat Arcade Survival. The pilot retained the game after restart. |
| Score Attack, target 40, prompt reply | The saved pilot earned 90 with no deaths using the real lookup and again with a zero-delay fixture. | The pilot kept one game and 90 points after restart. Guest stayed at zero in the timed control. Replay opened Arcade Survival. |
| Score Attack, target 40, reply delayed 1.5 seconds | Create was enabled at about 0.4 seconds and Start about 0.3 seconds later. Guest was selected. The same input earned 90. | Guest had 90, the pilot zero. Both had zero after restart. The default still pointed to the correct pilot. |

Only the saved-default GET used the delay fixture, serving the same synthetic pilot data. The Go service handled gameplay, results, queries and persistence. A separate two-pilot UI check returned an earlier default after the later selection. The selected row and outbound requests disagreed. A preliminary straight-fire Score Attack run was still active at the 31-second limit. Turning and firing provided the completed comparison. Timing and exact scores can vary.

## Architecture

### Resolved rules and runtime decisions

The room resolves the selected preset and calls `ConfigureMatchRules` before starting. In the game-server’s production internals the following four fields were only defined, assigned or copied. Independent gameplay paths implemented parts of the intended policy. Testing the resolver alone did not exercise those decisions.

| Field | Observed runtime path | Proposed test boundary |
| --- | --- | --- |
| `EncounterSpawnProfileIDs` | Timed rock generation follows cameras and the freeze option. | Exercise timed batches under every preset (01). |
| `MatchEndPrecedence` | A score update can evaluate failure before the last award. | Apply ordered awards, then evaluate terminal conditions (03–04). |
| `ResultPolicy` | The generic winner policy runs first. Team scoring gets a special case. | Compare the objective outcome with the summary, snapshot and command. Keep Arcade rules explicit (05). |
| `FreezeGameplayOnEnd` | Movement and respawn can continue after the finish. | Preserve delayed despawn while blocking new gameplay (09). |

Keep configuration resolution at room start. Have the game publish one finalized end-of-step decision that the room can capture once. Exercise a configured room through a real terminal step and compare the decision, snapshot and report.

- [`services/game-server/internal/rooms/room_mode.go:17-26`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/internal/rooms/room_mode.go#L17-L26) — `roomMode.resolve`
- [`services/game-server/internal/rooms/room_lifecycle.go:67-90`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/internal/rooms/room_lifecycle.go#L67-L90) — Resolve, configure and start
- [`services/game-server/internal/game/modes/types.go:75-92,127-130`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/internal/game/modes/types.go#L75-L130) — `ResolvedMatchRules` / `CloneResolvedMatchRules`
- [`services/game-server/internal/game/modes/resolve.go:88-125`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/internal/game/modes/resolve.go#L88-L125) — `Resolve`
- [`services/game-server/internal/game/match_rules.go:11-52`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/internal/game/match_rules.go#L11-L52) — `ConfigureMatchRules`
- [`services/game-server/internal/game/modes/evaluate.go:9-19`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/internal/game/modes/evaluate.go#L9-L19) — `EvaluateMatch`

### Existing result-reporting dependency

The composition root constructs the player-data runtime and gives its sink to the reporter. The reporter encodes a command per player. The sink directly invokes `Runtime.Handle` and the mapper imports the concrete player-data package. The reporting design acknowledges this dependency. The local test traversed the path successfully, including duplicate handling after SQLite reopened. Pitlord did not flag this documented exception.

Keep `rooms.MatchResultReporter`, stable match/player result IDs and bot exclusion. Introduce a service client behind a composition-root adapter. Move shared packet constants to the contract layer. Verify parity for accepted, duplicate and failed writes before adding a narrow Pitlord import rule for reporting internals. This work can be scheduled independently of the correctness fixes.

- [`docs/agent/architecture-rules.md:36-38`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/docs/agent/architecture-rules.md#L36-L38) — Service ownership
- [`docs/services/game-server/integrations/match-result-reporting.md:34-45,116`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/docs/services/game-server/integrations/match-result-reporting.md#L34-L116) — Current and intended reporting boundary
- [`services/game-server/cmd/game-server/main.go:148-159`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/cmd/game-server/main.go#L148-L159) — Runtime and reporter construction
- [`services/game-server/cmd/game-server/player_data_http.go:22-24`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/cmd/game-server/player_data_http.go#L22-L24) — `newPlayerDataSink`
- [`services/game-server/internal/matchreporting/runtime_reporter.go:31-48`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/internal/matchreporting/runtime_reporter.go#L31-L48) — `ReportMatchResult`
- [`services/player-data/playerdata/runtime_sink.go:13-17`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/player-data/playerdata/runtime_sink.go#L13-L17) — `HandlePlayerDataCommand`
- [`services/game-server/internal/matchreporting/mapper.go:4-23`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/internal/matchreporting/mapper.go#L4-L23) — `BuildRecordMatchResultCommands`
- [`services/game-server/internal/matchreporting/runtime_reporter_test.go:140,167`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/internal/matchreporting/runtime_reporter_test.go#L140-L167) — Duplicate and failure tests

## P1. Match outcomes and saved progress

### 01. Both Deathmatch modes count asteroid points as kills

**Observed.** With two combatants, seed 1 and a 10-kill target, both Deathmatch and Team Deathmatch ended with the bot ahead 40–0 and zero deaths. The local player saw six asteroids. In two-human simulations the first batch appeared at tick 181 and the kill target fired at tick 425 with 30 points and no deaths.

**Cause.** The mode resolver selects no asteroid encounters. Timed spawning consults only the global freeze flag and camera presence. Regular rock awards then flow into the same score counter used by the kill objective. The stock mode test checks the resolved list. The bot test runs one AI decision.

**Proposed fix.** Honor the resolved encounter list at the spawn boundary. Make only qualifying opponent deaths advance the kill objective, including accepted radial kills. Cover both modes and keep ordinary asteroid points in Arcade and Score Attack.

**Regression test.** Run at least two spawn intervals with two opponents and with one bot. Assert zero timed rocks and zero kill credit without a ship death. Then make an opposing ship die and assert one kill.

**Evidence.** Live game + Go. `TestRulesAuditDeathmatch` · `TestRulesAuditCombatSolo`

- [`services/game-server/internal/game/modes/resolve.go:73,111-125`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/internal/game/modes/resolve.go#L73-L125) — `Resolve`
- [`services/game-server/internal/game/simulation_asteroids.go:9-16`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/internal/game/simulation_asteroids.go#L9-L16) — `stepAsteroidSpawning`
- [`services/game-server/internal/game/world_simulation_options.go:32-34`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/internal/game/world_simulation_options.go#L32-L34) — `CanSpawnAsteroids`
- [`services/game-server/internal/game/asteroid_destruction.go:9-18`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/internal/game/asteroid_destruction.go#L9-L18) — `applyProjectileAsteroidDestruction`
- [`services/game-server/internal/game/match_rules.go:71-112`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/internal/game/match_rules.go#L71-L112) — `recordModeScoreSuccessLocked`
- [`services/game-server/internal/game/modes/resolve_test.go:35-50`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/internal/game/modes/resolve_test.go#L35-L50) — `TestResolveDeathmatchOwnsFFAInfiniteRespawnsAndKillTarget`
- [`services/game-server/internal/game/deathmatch_combat_test.go:97-125`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/internal/game/deathmatch_combat_test.go#L97-L125) — `TestDeathmatchBotTargetsOpposingPlayerWithoutAsteroids`
- [`docs/planning/domains/gameplay/modes-and-match-rules.md:35-37,44`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/docs/planning/domains/gameplay/modes-and-match-rules.md#L35-L44) — Current combat behavior

[Back to findings](#finding-index)

### 02. A slow saved-pilot reply sends points to Guest

**Observed.** With a saved pilot and seed 1, turning and firing earned 90 points against a Score Attack target of 40. With an immediate default reply the pilot kept 90 after restart. With a 1.5-second reply, Create and Start were visible and enabled at about 0.4 and 0.7 seconds. The selection at Start was Guest. Guest received 90, the pilot stayed at zero and restart cleared Guest. The saved default was still correct.

**Cause.** The menu appears before the default lookup finishes. Start reads the current selection immediately. A separate two-pilot UI test loaded and saved Beta, then returned an older Alpha default. The selected row still showed Beta while the outbound match and Replay packets named Alpha.

**Proposed fix.** Track both menu instance and pilot selection revisions. Discard superseded replies and gate final confirmation until the latest selection resolves, with an explicit Guest option. Capture the resolved pilot with the accepted match settings.

**Regression test.** Delay the initial reply, choose a second pilot, return the first reply last and inspect the outbound pilot field. Finish a match and restart the store. Only the selected pilot should gain one game and the earned points.

**Evidence.** Live game + delayed fixture. Real menu, local Go server and SQLite · controlled default reply

- [`client/scripts/ui/menu_flow/menu_flow_controller.gd:83-86`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/client/scripts/ui/menu_flow/menu_flow_controller.gd#L83-L86) — `show_single_player_pregame`
- [`client/scripts/ui/menu_flow/pregame_menu_flow.gd:63-71,95-116`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/client/scripts/ui/menu_flow/pregame_menu_flow.gd#L63-L116) — `show_single_player` / `_on_room_setup_create_requested`
- [`client/scripts/ui/menu_flow/local_pilot_flow.gd:50-110`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/client/scripts/ui/menu_flow/local_pilot_flow.gd#L50-L110) — `apply_saved_default` / `_on_load_requested`
- [`client/scripts/shell/app_entry.gd:410-419`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/client/scripts/shell/app_entry.gd#L410-L419) — `_start_single_player_from_pregame`
- [`docs/services/client/pregame-menu-flow/local-pilot-flow.md:56-57,88`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/docs/services/client/pregame-menu-flow/local-pilot-flow.md#L56-L88) — Selection before play

[Back to findings](#finding-index)

### 03. Identical ordered hits can produce different winners

**Observed.** Two players reached the 120-point Score Attack target on tick seven. All 80 trials emitted the first blast at x=1000 and the second at x=1600. One run of the included test awarded 68 wins to player 1 and 12 to player 2. The test extracted from this report produced 73 wins for player 1 and seven for player 2.

**Cause.** Collision detection walks sorted projectile IDs, then applies destruction consequences by ranging over a Go map. Whichever award happens first records success and prevents later score mutations. That makes the map iteration order decide the winner.

**Proposed fix.** Keep the membership map for deduplication and an ordered destruction list for scoring and side effects. Use the documented tie policy if simultaneous hits are intended to tie. Ensure every downstream consumer sees one stable result.

**Regression test.** Start seed 4316250 with ships at (1000,1000) and (1600,1000). Send primary fire on ticks one and two toward size-one rocks at y=786 and y=806, each moving down at 120. Repeat and assert the same decision and event order.

**Evidence.** Seeded Go. `TestAuditScoreAttackConcurrentHits`

- [`services/game-server/internal/game/combat.go:76-82,128-142,165-178`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/internal/game/combat.go#L76-L178) — `handleBulletAsteroidCollisions` / `applyProjectileAsteroidHitConsequences`
- [`services/game-server/internal/game/player_counters.go:57-73`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/internal/game/player_counters.go#L57-L73) — `setPlayerScoreLocked`
- [`services/game-server/internal/game/match_rules.go:71,83-94`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/internal/game/match_rules.go#L71-L94) — `recordModeScoreSuccessLocked`
- [`services/game-server/internal/game/modes/evaluate.go:40-53`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/internal/game/modes/evaluate.go#L40-L53) — `evaluateScoreAttack`

[Back to findings](#finding-index)

### 04. A final-life winning shot can be discarded

**Observed.** One life, 120-point target. On tick seven the shooter crashed and the shot destroyed its rock. Playing alone gave zero points and no_active_participants. Adding an idle second player let the same eliminated shooter win with 120 points. A separate 40-point fixture reproduced the difference.

**Cause.** Ship collisions run before projectile awards. The score setter asks whether the match is already over during the tick. With nobody left active, terminal failure is computed before the projectile award, despite the resolved target-first precedence.

**Proposed fix.** Collect qualifying awards in stable order, resolve the winning condition before the no-active fallback at the end of the collision phase and freeze only the finalized decision. Keep prior-tick terminal matches immutable.

**Regression test.** Run the same two impacts with and without a second active ship. Assert both destructions, the same 120 points and target_score_reached in both cases. Also keep the no-winning-shot loss case.

**Evidence.** Seeded Go. `TestAuditScoreAttackFinalTick`

- [`services/game-server/internal/game/modes/resolve.go:105-110`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/internal/game/modes/resolve.go#L105-L110) — `MatchEndPrecedence`
- [`services/game-server/internal/game/simulation.go:81-89`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/internal/game/simulation.go#L81-L89) — `stepCollisions`
- [`services/game-server/internal/game/player_counters.go:57-64`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/internal/game/player_counters.go#L57-L64) — `setPlayerScoreLocked`
- [`services/game-server/internal/game/modes/evaluate.go:40-56,75-93`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/internal/game/modes/evaluate.go#L40-L93) — `evaluateScoreAttack`
- [`docs/planning/domains/gameplay/modes-and-match-rules.md:29-36`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/docs/planning/domains/gameplay/modes-and-match-rules.md#L29-L36) — Implemented behavior on this branch

[Back to findings](#finding-index)

### 05. A failed Score Attack becomes a reported win

**Observed.** In a two-player Score Attack with one life and a target of 25,000, both pilots died at 40–0. MatchDecision marked both failed with no winners. The room summary, outgoing room snapshot and generated record command all marked the 40-point pilot as won. The test ended at the generated command.

**Cause.** The room recalculates multiplayer wins from highest score. Only team scoring replaces those flags from the decision. This matches the older generic room policy and contradicts the implemented failed objective. The discrepancy arises before the mapper copies the flag into the storage command.

**Proposed fix.** Use the finalized competitive decision to populate winners, including an empty winning set. Keep the legacy Arcade rule explicit. Record the chosen policy in the room and mode docs. Treat solo win accounting as a separate product decision.

**Regression test.** Check the decision, resolved rows, BuildRoomSnapshot and BuildRecordMatchResultCommands together for target failure, success, a tie in Arcade and a team win.

**Evidence.** Go through snapshot and report. `TestRulesAuditWinner`

- [`services/game-server/internal/game/modes/evaluate.go:40,85-92`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/internal/game/modes/evaluate.go#L40-L92) — `evaluateScoreAttack`
- [`services/game-server/internal/rooms/room_match_summary.go:8,23-32`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/internal/rooms/room_match_summary.go#L8-L32) — `buildMatchResultSummary`
- [`services/game-server/internal/playerdata/resolve.go:4-42`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/internal/playerdata/resolve.go#L4-L42) — `ResolveWinners`
- [`services/game-server/internal/networking/room_snapshot.go:54-80`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/internal/networking/room_snapshot.go#L54-L80) — `buildRoomMatchResultSummary`
- [`services/game-server/internal/matchreporting/mapper.go:9-23`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/internal/matchreporting/mapper.go#L9-L23) — `BuildRecordMatchResultCommands`
- [`docs/services/game-server/rooms/room-match-lifecycle.md:262-268`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/docs/services/game-server/rooms/room-match-lifecycle.md#L262-L268) — Legacy winner policy

[Back to findings](#finding-index)

## P2. Gameplay, synchronization and reporting

### 06. One missed update leaves a ship facing the wrong way

**Observed.** In the control, sequence 64 showed x=164, rotation 1.0 and thrust off. Dropping only sequence 2 yielded the same x but rotation 0.75 and thrust still on after 62 later updates. Both clients considered gameplay ready. A later change of those fields or a new full state can repair them.

**Cause.** The ship channel is unordered and unreliable. The sender uses its most recent successful write as the baseline without knowing which fields reached the client. Each later packet updates only the changed position and the client retains the missed orientation and thrust.

**Proposed fix.** Make each changed ship transform independently usable, including the final stop, and refresh stationary state at a bounded interval. Keep reliable lifecycle facts separate. Test payload budgets on the actual compact format.

**Regression test.** Replay the same Go-generated frames through the Godot pipeline with and without sequence 2. Assert convergence for position, angle and thrust, including a ship that stops moving immediately after the lost update.

**Evidence.** Go packets → Godot. `TestAuditMovementRecovery` · `sync.gd`

- [`services/game-server/internal/protocol/realtime/hot_lane_projection.go:15-26,54-59`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/internal/protocol/realtime/hot_lane_projection.go#L15-L59) — `projectShipHotLane` / `shipHotLaneUpdates`
- [`services/game-server/internal/protocol/realtime/delta.go:76,107-125`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/internal/protocol/realtime/delta.go#L76-L125) — `CompareLaneRecordFields`
- [`services/game-server/internal/protocol/realtime/baseline.go:197-222`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/internal/protocol/realtime/baseline.go#L197-L222) — `CommitSuccessfulCandidate`
- [`client/scripts/protocol/realtime/world_lane_applier.gd:58-65`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/client/scripts/protocol/realtime/world_lane_applier.gd#L58-L65) — `apply_ship_delta`
- [`client/scripts/protocol/realtime/world_lane_state.gd:424-435`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/client/scripts/protocol/realtime/world_lane_state.gd#L424-L435) — `_merge_record_update`
- [`docs/protocol/realtime-webrtc-gameplay-transport.md:103-109`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/docs/protocol/realtime-webrtc-gameplay-transport.md#L103-L109) — Delivery and sequence semantics
- [`services/game-server/internal/protocol/realtime/ship_lanes_test.go:12,91,158`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/internal/protocol/realtime/ship_lanes_test.go#L12-L158) — Movement, lifecycle and packet-size tests
- [`client/tests/unit/protocol/realtime/test_ship_hot_lanes.gd:8,31,79`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/client/tests/unit/protocol/realtime/test_ship_hot_lanes.gd#L8-L79) — Existing client movement tests

[Back to findings](#finding-index)

### 07. A temporary report failure can lose the previous match

**Observed.** The first of two multiplayer results hit one synthetic store error. After 120 further lifecycle polls the attempt count was still one. Return to Lobby followed by Start replaced the summary. Only the second result persisted in the recording reporter. Manually retrying before the restart saved both.

**Cause.** The normal tick invokes reporting only on the transition into GameOver. The failure path correctly releases the claim, but later ticks no longer transition. Leaving the room can retry. Returning to the lobby and starting another round take a different path that clears the previous result.

**Proposed fix.** Retain an immutable pending result until acknowledgement, keyed by match and player. Schedule bounded retries outside the room lock, independent of the next match. Preserve accepted duplicate semantics. Decide explicitly whether pending results must survive a process restart.

**Regression test.** Fail one report, stay connected, return to lobby and complete a second match. Verify exactly one successful record per player per match. Keep the existing concurrent-claim and stale-completion tests.

**Evidence.** Room lifecycle + fake reporter. `TestAuditRetryThroughLobby`

- [`services/game-server/internal/networking/websocket_gameplay_tick.go:10-26`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/internal/networking/websocket_gameplay_tick.go#L10-L26) — `tickSessionGameplayLifecycle`
- [`services/game-server/internal/rooms/lifecycle_tick.go:9-24,30-84`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/internal/rooms/lifecycle_tick.go#L9-L84) — `TickRoomGameOverLifecycle` / `ReportResolvedMatchResultOnceForReason`
- [`services/game-server/internal/networking/websocket_room_exit.go:27,47-51`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/internal/networking/websocket_room_exit.go#L27-L51) — `leaveRoom`
- [`services/game-server/internal/networking/room_handlers.go:207-222`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/internal/networking/room_handlers.go#L207-L222) — `handleReturnToLobbyRequest`
- [`services/game-server/internal/rooms/room_match.go:87-99`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/internal/rooms/room_match.go#L87-L99) — `BeginNextMatch`
- [`services/game-server/internal/rooms/room_lifecycle_concurrency_test.go:315-331`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/internal/rooms/room_lifecycle_concurrency_test.go#L315-L331) — `TestReportFailureReleasesClaim`

[Back to findings](#finding-index)

### 08. Replay loses the chosen rules

**Observed.** Replay after Deathmatch, Team Deathmatch and Score Attack started default Arcade Survival with one player and no objective. Real Create and Replay controls with captured packets also lost customized Arcade lives. All four customized presets dropped their options.

**Cause.** Replay clears the boot state, then starts single-player with an empty configuration. The sender supplies defaults. The active routing guide promises a fresh local game. The same-settings requirement appears in the planning document, so this is a verified difference from the proposed behavior.

**Proposed fix.** Keep a value copy of the last accepted single-player setup outside the transient boot request. Carry it across Replay, clear it on a fresh menu route and start a new match with new runtime state. If restarting defaults is intentional, label the button accordingly.

**Regression test.** Compare the two outbound packets and the accepted room snapshots for each preset, including lives, targets, team count, seat count and pilot. Signal-only tests cannot detect this failure.

**Evidence.** Live game + UI fixture. Real Replay button · custom settings in all four presets

- [`client/scripts/session/gameplay_session_controller.gd:242-250`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/client/scripts/session/gameplay_session_controller.gd#L242-L250) — `_on_gameplay_replay_requested`
- [`client/scripts/shell/app_entry.gd:406-419`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/client/scripts/shell/app_entry.gd#L406-L419) — `_on_gameplay_replay_requested` / `_start_single_player_from_pregame`
- [`client/scripts/networking/client_connection_service.gd:226-240`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/client/scripts/networking/client_connection_service.gd#L226-L240) — `send_configured_start_single_player_request`
- [`client/tests/unit/test_gameplay_session_controller.gd:185-206`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/client/tests/unit/test_gameplay_session_controller.gd#L185-L206) — Graceful close before replay
- [`docs/domains/technical/local-singleplayer-routing-flow.md:334-359`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/docs/domains/technical/local-singleplayer-routing-flow.md#L334-L359) — Current routing
- [`docs/planning/domains/gameplay/player-experience-systems.md:273`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/docs/planning/domains/gameplay/player-experience-systems.md#L273) — Same-configuration intent

[Back to findings](#finding-index)

### 09. The simulation can move and respawn players after the finish

**Observed.** After a Score Attack win with forward input held, the survivor moved from y=992.675 to 582.719 over 60 more steps. In a second run, a normal respawn packet recreated the losing ship after 185 steps. The match was still over and FreezeGameplayOnEnd was true. This was a server simulation check. The normal end screen may hide the movement.

**Cause.** The room deliberately keeps the game running for cleanup. The terminal branch still calls normal ship advancement after consuming input. The respawn handler checks the session and avatar without checking terminal freeze.

**Proposed fix.** Use a cleanup-only path for pending despawns, expired effects and publication. Once the mode is frozen, stop accepting new movement and respawns. Preserve the existing cleanup regression.

**Regression test.** Win with one moving survivor and one pending respawn. Advance through the cooldown, request respawn, and assert no new avatar or simulation movement while delayed despawns still finish.

**Evidence.** Seeded Go. `TestAuditAfterEnd` · `TestAuditPostEndRespawn`

- [`services/game-server/internal/game/simulation.go:26-52`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/internal/game/simulation.go#L26-L52) — `Game.Step`
- [`services/game-server/internal/game/simulation_players.go:22-36`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/internal/game/simulation_players.go#L22-L36) — `stepPlayers`
- [`services/game-server/internal/game/input.go:5-17`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/internal/game/input.go#L5-L17) — `HandlePacket`
- [`services/game-server/internal/game/session.go:74-128`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/internal/game/session.go#L74-L128) — `respawnPlayer`
- [`services/game-server/internal/game/simulation_match_over_test.go:32-46`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/internal/game/simulation_match_over_test.go#L32-L46) — `TestStepFinishesPendingPlayerDespawnAfterMatchOver`
- [`docs/services/game-server/rooms/room-match-lifecycle.md:45-47`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/docs/services/game-server/rooms/room-match-lifecycle.md#L45-L47) — Room lifetime

[Back to findings](#finding-index)

### 10. Spectate waits for detail it must first request

**Observed.** After elimination at (300,200), the client showed an active survivor’s locator at (4800,3200) with no detailed ship. The action stayed on Waiting, disabled, and sent no view request. Delivering the target-interest create enabled the button, sent the view request and moved the render anchor to the survivor.

**Cause.** The server filters distant detailed ships until the view target changes. The client enumerates only detailed ships. Its lifecycle data and fresh locator were already sufficient to identify the available survivor.

**Proposed fix.** Offer active, non-local lifecycle entries with a current visual locator or a detailed ship. Request target interest immediately. Wait for the detailed node before focusing the camera and keep cycling deterministic.

**Regression test.** Extend the case that already supplies ship detail. Begin with an active locator alone, assert one request, add the detailed ship and assert focus. Exclude stale locators, eliminated players and absent lifecycle entries.

**Evidence.** Go packets → real Godot HUD. `TestAuditSpectateInterest` · `sync.gd` · `follow.gd`

- [`services/game-server/internal/protocol/realtime/network_interest.go:11-22,84-94`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/internal/protocol/realtime/network_interest.go#L11-L94) — `applyNetworkInterest` / `interestedShips`
- [`services/game-server/internal/protocol/realtime/projection_session.go:45-63`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/internal/protocol/realtime/projection_session.go#L45-L63) — `PlayerLifecycle`
- [`client/scripts/gameplay/spectate/spectate_menu_state.gd:44-57,89-90`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/client/scripts/gameplay/spectate/spectate_menu_state.gd#L44-L90) — `spectate_target_ids` / `has_spectate_targets`
- [`client/tests/unit/gameplay/spectate/test_gameplay_spectate_flow.gd:63-83`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/client/tests/unit/gameplay/spectate/test_gameplay_spectate_flow.gd#L63-L83) — Existing focus-retry test
- [`docs/services/client/spectate-flow/spectate-session-and-camera-flow.md:67-75,110-112`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/docs/services/client/spectate-flow/spectate-session-and-camera-flow.md#L67-L112) — Target selection and focus
- [`AGENTS.md:161`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/AGENTS.md#L161) — Lifecycle and visual availability

[Back to findings](#finding-index)

### 11. A late death event restarts a finished respawn timer

**Observed.** At 181 steps of 1/60 second the server accepted respawn. Normal packet order produced one request. Coalescing the death and ready updates into one presentation frame, or delivering the death event late, reset the HUD to three seconds with authoritative cooldown zero. At 200 ms it still showed 2.8 seconds and no request.

**Cause.** The adapter applies the current session before draining event effects. The death event replays its original delay. Pending lifecycle reconciliation sees an unchanged zero and leaves the restarted timer alone.

**Proposed fix.** Let authoritative pending state own cooldown and availability. Play one-shot effects from the event, and accept its timer only when there is no newer lifecycle state. Keep elimination distinct from pending respawn.

**Regression test.** Run normal, same-frame and late-event orders through the presentation bridge and HUD. At zero cooldown the same input should produce exactly one request in all three.

**Evidence.** Go packets → real Godot HUD. `TestAuditRespawnTimeline` · `TestAuditReadyAt181` · `respawn.gd`

- [`client/scripts/protocol/realtime/presentation_adapter.gd:23-36`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/client/scripts/protocol/realtime/presentation_adapter.gd#L23-L36) — Presentation order
- [`client/scripts/gameplay/events/gameplay_death_flow.gd:21-37`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/client/scripts/gameplay/events/gameplay_death_flow.gd#L21-L37) — `apply_self_death_event`
- [`client/scripts/gameplay/lifecycle/gameplay_local_lifecycle_flow.gd:84-99`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/client/scripts/gameplay/lifecycle/gameplay_local_lifecycle_flow.gd#L84-L99) — `_apply_pending_respawn`
- [`client/scripts/shell/gameplay_hud_flow.gd:110-111,144-153`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/client/scripts/shell/gameplay_hud_flow.gd#L110-L153) — `can_request_respawn` / `set_dead`
- [`client/scripts/gameplay/respawn/gameplay_respawn_flow.gd:20-31`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/client/scripts/gameplay/respawn/gameplay_respawn_flow.gd#L20-L31) — Respawn request
- [`docs/services/client/hud-and-gameplay-ui.md:188,317`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/docs/services/client/hud-and-gameplay-ui.md#L188-L317) — Authority at zero cooldown
- [`client/tests/unit/protocol/realtime/test_lane_native_presentation_adapters.gd:82,96,208`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/client/tests/unit/protocol/realtime/test_lane_native_presentation_adapters.gd#L82-L208) — Session and event presentation tests

[Back to findings](#finding-index)

### 12. Removing a member leaves stale team assignments

**Observed.** Two opposing humans in a custom team room started normally. Adding, assigning and removing a bot left two members with three assignments. Start returned invalid_team_assignment. In an auto-balanced room, a ready survivor silently moved from team 1 to team 2 at Start while remaining ready.

**Cause.** The lobby’s Remove control drops membership without deleting the assignment or running the lobby rebalance used by normal departures. Custom resolution requires exactly one assignment per participant. Auto-balance changes the roster at lock time, after readiness was checked.

**Proposed fix.** Share the team-cleanup part of the removal operation. Delete by member ID, rebalance immediately, invalidate changed human readiness and publish the new roster. Preserve historical facts for actual match departures.

**Regression test.** Exercise Add → Assign → Remove → Ready → Start and verify two current entries. For auto-balance, verify the next lobby snapshot already reflects team changes and clears affected readiness.

**Evidence.** Public room operations. `TestRulesAuditRoster` · `TestRulesAuditAutoBalanceAfterRemoval`

- [`services/game-server/internal/rooms/room_member_control.go:25-50`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/internal/rooms/room_member_control.go#L25-L50) — `RemoveMemberForOwnerSession`
- [`services/game-server/internal/rooms/room_membership_mutations.go:76-89`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/internal/rooms/room_membership_mutations.go#L76-L89) — `RemoveMemberForSession`
- [`services/game-server/internal/rooms/room_team.go:120-159`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/internal/rooms/room_team.go#L120-L159) — `rebalanceAutoBalancedLocked` / `lockTeamAssignmentsLocked`
- [`services/game-server/internal/game/teams/custom_assignments.go:5-19`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/internal/game/teams/custom_assignments.go#L5-L19) — `ResolveCustom`
- [`docs/services/game-server/simulation/teams-and-team-membership.md:43-57`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/docs/services/game-server/simulation/teams-and-team-membership.md#L43-L57) — Membership and readiness

[Back to findings](#finding-index)

### 13. Player-selected teams can strand a ready bot without a team

**Observed.** A custom Team Deathmatch with two assigned opponents offered Add Bot. The new bot was ready with an empty team. The staged lobby disabled its selector, and the Go start operation failed with invalid_team_assignment.

**Cause.** The player-selected UI exposes a selector for the current human only. The bot has no UI to choose a team. Start requires a complete team assignment for the roster.

**Proposed fix.** Give bots a deterministic initial assignment owned by the team policy, or disable Add Bot for this combination until a selection path exists. Show the reason before the lobby reaches Start.

**Regression test.** Mount a player-selected custom lobby, add one bot and confirm that every member has a team before Start. Verify the owner-assigned and auto-balanced paths still work.

**Evidence.** Godot controls + Go room. `TestRulesAuditBotSelected` · staged player list

- [`services/game-server/internal/rooms/room_member_control.go:3,17-22`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/internal/rooms/room_member_control.go#L3-L22) — `AddBotForOwnerSession`
- [`services/game-server/internal/rooms/room_team.go:74,95-103,142-154`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/internal/rooms/room_team.go#L74-L154) — `SetTeamAssignment` / `lockTeamAssignmentsLocked`
- [`services/game-server/internal/game/teams/custom_assignments.go:5,14-25`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/internal/game/teams/custom_assignments.go#L5-L25) — `ResolveCustom`
- [`client/scripts/ui/lobby/multiplayer_lobby.gd:67-69`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/client/scripts/ui/lobby/multiplayer_lobby.gd#L67-L69) — Add Bot state
- [`client/scripts/ui/lobby/lobby_player_list_view.gd:72-79`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/client/scripts/ui/lobby/lobby_player_list_view.gd#L72-L79) — `_can_edit_team`

[Back to findings](#finding-index)

### 14. Two quick Add Bot clicks can overfill a small room

**Observed.** A visible two-player Deathmatch setup sent max_players=2. Two clicks 120 ms apart produced one request when the full roster arrived promptly and two when the roster update came later. Applying those two actions through RoomManager created three members in a two-seat room. The UI and Go controls ran separately.

**Cause.** The button waits for the next roster to disable itself. The authoritative bot-add operation compares against the global maximum even when the selected room has a lower capacity.

**Proposed fix.** Compare the current member count with room.MaxPlayers under the existing lock. Keep the client button pending until the response arrives. Avoid calling the separate IsFull method from inside that lock.

**Regression test.** With one of two seats filled, run both the immediate and delayed snapshot cases. Final membership must be two in both cases, and an unsuccessful second add must leave assignments unchanged.

**Evidence.** Godot mouse input + Go room. `TestRulesAuditLobbyClicks` · immediate and deferred UI snapshots

- [`client/scripts/ui/transmission_displays/multiplayer_room_setup_readout.gd:63-66,118,168`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/client/scripts/ui/transmission_displays/multiplayer_room_setup_readout.gd#L63-L168) — Capacity selection
- [`client/scripts/ui/lobby/multiplayer_lobby.gd:67-69,111-112`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/client/scripts/ui/lobby/multiplayer_lobby.gd#L67-L112) — `_on_add_bot_pressed`
- [`services/game-server/internal/rooms/manager_member_control.go:3-17`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/internal/rooms/manager_member_control.go#L3-L17) — `RoomManager.AddBot`
- [`services/game-server/internal/rooms/room_member_control.go:3,17-22`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/internal/rooms/room_member_control.go#L3-L22) — `AddBotForOwnerSession`
- [`services/game-server/internal/rooms/room_members.go:101-104`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/internal/rooms/room_members.go#L101-L104) — `IsFull`

[Back to findings](#finding-index)

### 15. Target selection misses across either world edge

**Observed.** A size-one rock at (102,1000) accepted a click at (98,1000). Across the wrap, a rock at (2,1000) rejected (17198,1000), also four units away. The same action failed at the vertical edge and corner. Translating the same point into the body’s local world image made all three hit.

**Cause.** The client sends wrapped coordinates. SelectTargetAtPosition passes the absolute click to flat shape containment, so the two points can be a world width apart in that calculation.

**Proposed fix.** Use the gameplay space package to put the click in the closest image relative to the body center before precise shape containment. Keep candidate selection and hull checks unchanged.

**Regression test.** Use the same real collision shape at an interior point, both edges and the corner. Assert the same result for each equivalent position and retain a nearby miss control.

**Evidence.** Go hit tests. `TestAuditSeamPicking`

- [`client/scripts/gameplay/targeting/target_request_flow.gd:37-49`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/client/scripts/gameplay/targeting/target_request_flow.gd#L37-L49) — `select_target`
- [`client/scripts/world/player_render/view_anchor_sync.gd:35-36`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/client/scripts/world/player_render/view_anchor_sync.gd#L35-L36) — Coordinate conversion
- [`services/game-server/internal/networking/inbound/gameplay.go:40-42`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/internal/networking/inbound/gameplay.go#L40-L42) — Selection route
- [`services/game-server/internal/game/targeting.go:9-44`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/internal/game/targeting.go#L9-L44) — `SelectTargetAtPosition`

[Back to findings](#finding-index)

### 16. Removed targets survive destruction and respawn

**Observed.** Thirty ticks after a cannon destroyed the selected rock, the snapshot had zero asteroids. The ship and session still targeted asteroid-1. In another run, player 2 left while player 1 had no ship. Respawning player 1 restored player 2 as the target.

**Cause.** Missing-player cleanup walks current avatars. The target belongs to the session, including while its ship is absent. Asteroid deletion has no corresponding cleanup call. A newly constructed ship inherits the stale target.

**Proposed fix.** Reconcile session targets on permanent removal and mirror changes to any live avatar. Clear only missing entities. Retain inactive targets while they are pending respawn or despawn.

**Regression test.** Destroy the selected asteroid, then separately remove a player while the requester waits for respawn. Assert the session and next avatar clear the reference, with an inactive-but-present target as the control.

**Evidence.** Seeded Go. `TestAuditMissingTargets`

- [`services/game-server/internal/game/targeting.go:124-164,187-230`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/internal/game/targeting.go#L124-L230) — `clearTargetsForMissingPlayersLocked` / `targetLookupStatusLocked`
- [`services/game-server/internal/game/players.go:101-111`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/internal/game/players.go#L101-L111) — `removeActivePlayerLocked`
- [`services/game-server/internal/game/simulation_asteroids.go:23-35`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/internal/game/simulation_asteroids.go#L23-L35) — `stepAsteroids`
- [`services/game-server/internal/game/session.go:57-71`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/internal/game/session.go#L57-L71) — `NewShip`
- [`docs/systems-design/combat/targeting.md:193-199,322-326`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/docs/systems-design/combat/targeting.md#L193-L326) — Missing versus inactive

[Back to findings](#finding-index)

### 17. Bots retain presentation events nobody reads

**Observed.** One human and seven server bots played 1,200 ticks of infinite-lives Arcade. Draining the human queue every six ticks delivered 147 events and left it empty. Bots retained 1,029 entries, exactly seven copies per event. Each entry occupied 192 bytes on this build, about 193 KiB total before string data and spare capacity. An independent run delivered 166 events and retained 1,162 across the bots.

**Cause.** Bots share the player-session registry. broadcastEvent appends to every session. Successful delivery drains the queue of a connected receiver, which server-only bots never have. Queues grow during the match until the corresponding session is removed.

**Proposed fix.** Send presentation events only to actual presentation recipients. Exclude bot controllers but retain human recipients who currently have no ship. Keep simulation event handling independent of delivery.

**Regression test.** Run the same fixture and assert zero retained bot entries at 5, 10, 15 and 20 seconds. Verify a human waiting to respawn still receives events and a successful write drains exactly those sent.

**Evidence.** Measured Go simulation. `TestAuditBotEvents`

- [`services/game-server/internal/game/bot_players.go:21-42`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/internal/game/bot_players.go#L21-L42) — `addPlayerLocked` / `enableBotPlayerLocked`
- [`services/game-server/internal/game/events.go:109-116`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/internal/game/events.go#L109-L116) — `broadcastEvent`
- [`services/game-server/internal/networking/websocket_write.go:192-194,337-342`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/internal/networking/websocket_write.go#L192-L342) — `drainActiveEventBatchAfterWrite`
- [`services/game-server/internal/game/players.go:104-111`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/internal/game/players.go#L104-L111) — Session cleanup

[Back to findings](#finding-index)

## P3. Measurement, repeatability and presentation

### 18. Every connected player repeats the same room-end check

**Observed.** For eight active humans, a serial model of one polling interval measured 38,208 bytes and 128 allocations over eight checks. One check on the same room needed 4,776 bytes and 16 allocations. Three 500-iteration runs agreed on allocation counts. Another three runs from the extracted report gave identical allocation counts. The single check is an experimental control. A replacement design still needs a benchmark.

**Cause.** Each connected session starts a 60 Hz ticker. For an active game, each poll copies member and participant maps and builds a sorted decision input before determining that play continues. The members copy is unused by the result builder.

**Proposed fix.** Move the ordinary completion check to one owner per active room or consume a completion transition from the game. Capture result data once when needed, retaining the existing match-ID guard and out-of-lock reporting.

**Regression test.** Benchmark one, four and eight participants. Include an actual end transition and concurrent observers to ensure a single snapshot and report. Measure production frame times separately before making latency claims.

**Evidence.** Microbenchmark. `BenchmarkAuditRoomPollPerFrame`

- [`services/game-server/internal/networking/websocket.go:93`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/internal/networking/websocket.go#L93) — Session ticker launch
- [`services/game-server/internal/networking/websocket_gameplay_tick.go:10-26`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/internal/networking/websocket_gameplay_tick.go#L10-L26) — `tickSessionGameplayLifecycle`
- [`services/game-server/internal/constants/constants.go:5`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/internal/constants/constants.go#L5) — `ServerTickRate`
- [`services/game-server/internal/rooms/room_lifecycle.go:168-191,205-231`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/internal/rooms/room_lifecycle.go#L168-L231) — `MarkGameOverIfComplete` / `captureGameOverLocked`
- [`services/game-server/internal/game/match_mode_evaluation.go:11-33`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/internal/game/match_mode_evaluation.go#L11-L33) — `modeMatchFactsLocked`

[Back to findings](#finding-index)

### 19. The contention benchmark drops the entities it is measuring

**Observed.** An equivalent frozen 100-rock, 100-bullet setup retained zero of each after the first step and averaged 21 allocations per step. With a camera it retained 100 of each and averaged 27. The stock zero-reader benchmark also reported 21 allocations. The intended entities/step metric was missing from the stock output.

**Cause.** The fixture inserts ships directly and creates no cameras. Removal still runs with movement frozen, and the visibility checks classify entities as far from all cameras. ResetTimer also clears the custom metric registered before it.

**Proposed fix.** Create representative cameras, keep fixtures near them and assert live counts before and after the timed loop. Publish measured entity counts after ResetTimer. Separate the cost of cleanup from steady-state snapshot contention.

**Regression test.** Run the zero-reader control first, then the existing reader matrix. Require the declared entity mix to survive for the entire measurement, accounting separately for any intentional expirations.

**Evidence.** Benchmark control. `TestAuditFrozenBenchmarkFixture` · `TestAuditBenchmarkPositiveControl`

- [`services/game-server/internal/game/presentation_snapshot_benchmark_test.go:55-84,90-109`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/internal/game/presentation_snapshot_benchmark_test.go#L55-L109) — `BenchmarkGameStepWithPresentationSnapshotContention` / `newPresentationBenchmarkGame`
- [`services/game-server/internal/game/visibility.go:60-85`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/internal/game/visibility.go#L60-L85) — `isAsteroidFarFromAllCameras` / `isBulletFarFromAllCameras`
- [`services/game-server/internal/game/simulation_asteroids.go:23-35`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/internal/game/simulation_asteroids.go#L23-L35) — `stepAsteroids`
- [`services/game-server/internal/game/simulation_bullets.go:8-21`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/internal/game/simulation_bullets.go#L8-L21) — `stepBullets`

[Back to findings](#finding-index)

### 20. A second camera makes seeded asteroid placement vary

**Observed.** Across 64 Arcade runs with seed 1, one camera produced the same first asteroid every time. With two cameras at (1500,1500) and (8500,5500), the first rock landed near camera one in 51 runs and camera two in 13. Another 64-run sample split 49 and 15. The first positions were (2297.77,1815.80) and (9297.77,5815.80).

**Cause.** Timed spawning iterates a camera map while consuming the shared sequence of random draws. The same draws attach to different views. The existing seeded asteroid test adds one player. The RNG guide explicitly limits broader determinism claims.

**Proposed fix.** Visit cameras in stable player-ID order before drawing batch positions. Reuse ordered IDs if available. This addresses repeatable scenario setup without promising full replay determinism.

**Regression test.** Extend the one-camera determinism test to two widely separated views and compare the complete ID-to-position and variant map after tick 181. Keep the different-seed control.

**Evidence.** Seeded Go. `TestAuditCamerasRepeat`

- [`services/game-server/internal/game/simulation_asteroids.go:9-17`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/internal/game/simulation_asteroids.go#L9-L17) — `stepAsteroidSpawning`
- [`services/game-server/internal/game/spawning.go:33-47`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/internal/game/spawning.go#L33-L47) — `spawnAsteroidBatch` / `spawnAsteroid`
- [`services/game-server/tests/game/determinism_test.go:11-36`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/tests/game/determinism_test.go#L11-L36) — `seededAsteroidSnapshot`
- [`docs/services/game-server/simulation/runtime/deterministic-gameplay-rng.md:204-231`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/docs/services/game-server/simulation/runtime/deterministic-gameplay-rng.md#L204-L231) — Evidence and limits

[Back to findings](#finding-index)

### 21. Previewing a Deathmatch respawn changes the actual spawn

**Observed.** Under seed 42, the next ordinary combat respawn moved from (11445.123,4232.859) to (10837.704,3555.103) when the placement preview ran once first. The Arcade control stayed at (256,0). This affects tests or tools that query the preview.

**Cause.** The documented read-only control calls the normal spawn planner, which consumes the match random stream while sampling candidate positions.

**Proposed fix.** Separate sampling from evaluation. Use a non-consuming preview of the same sample set, or a deterministic sample keyed by player and respawn number, and consume once when committing a spawn.

**Regression test.** Compare equivalent seeded worlds with zero, one and repeated previews. Require matching committed spawn positions and subsequent random choices.

**Evidence.** Paired Go runs. `TestRulesAuditRespawnPreview`

- [`services/game-server/internal/game/control_respawn.go:8-15`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/internal/game/control_respawn.go#L8-L15) — `Control.SafeRespawnPosition`
- [`services/game-server/internal/game/player_spawn_profiles.go:56-64,81-106,145-149`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/internal/game/player_spawn_profiles.go#L56-L149) — `preferredDeathmatchSpawnPosition` / `randomWorldPosition`
- [`docs/services/game-server/simulation/players/player-respawn.md:240`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/docs/services/game-server/simulation/players/player-respawn.md#L240) — Read-only placement query

[Back to findings](#finding-index)

### 22. The HUD shows three lives in unlimited modes

**Observed.** The live Deathmatch setup sent infinite_lives=true, but the HUD displayed “3 x”. In four unlimited preset fixtures the session and overlay continued to say three after four successful respawns. Gameplay correctly remained active.

**Cause.** Unlimited sessions keep the starting counter while the real life policy is separate. The room snapshot exposes the policy. The lobby state drops it and both HUD inputs display only the numeric counter.

**Proposed fix.** Carry the accepted life policy into the HUD and show an infinity marker or omit the counter. Apply the same rule to overlay, session and death-event updates. Keep numbered lives for finite modes.

**Regression test.** Run four deaths in an unlimited preset. Verify the label never suggests finite lives, then start a finite match and verify the numeric counter returns.

**Evidence.** Live game + seeded Go. `TestRulesAuditInfiniteProjection` · real LivesCount label

- [`services/game-server/internal/game/match_rules.go:58-69`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/internal/game/match_rules.go#L58-L69) — `applyResolvedMatchRulesToSessionLocked`
- [`services/game-server/internal/networking/room_snapshot.go:13,39-46`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/internal/networking/room_snapshot.go#L13-L46) — `BuildRoomSnapshot`
- [`client/scripts/lobby/lobby_session_state.gd:31-53`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/client/scripts/lobby/lobby_session_state.gd#L31-L53) — `apply_snapshot`
- [`client/scripts/shell/gameplay_hud_flow.gd:44-52,72-77,215-220`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/client/scripts/shell/gameplay_hud_flow.gd#L44-L220) — `apply_lives`

[Back to findings](#finding-index)

### 23. Respawn coordinates disagree at the world boundary

**Observed.** The fourth Arcade player spawned at (496,0). With a small rock at (496,40), a placement check and ordinary respawn returned (336,−160). After one step the ship was at (336,9040) while the published session spawn remained (336,−160). These are the same toroidal point. I found no visible rendering failure.

**Cause.** The safe-position ring search can return a negative offset. The session stores it directly, the ship wraps on advancement and the session projection transmits the unnormalized value.

**Proposed fix.** Normalize the selected safe point once when producing the spawn plan. Keep the existing toroidal distance checks. Treat this as consistency work if unbounded spawn coordinates are intentional.

**Regression test.** Use a blocked origin at each border and check that the control, session coordinates and newly published ship agree after one no-input step.

**Evidence.** Seeded Go. `TestAuditRespawnAtBoundary`

- [`services/game-server/internal/game/session.go:74,123-162`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/internal/game/session.go#L74-L162) — `respawnPlayer` / `safePlayerSpawnPosition`
- [`services/game-server/internal/game/player_spawn_profiles.go:46-53`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/internal/game/player_spawn_profiles.go#L46-L53) — `planPlayerSpawn`
- [`services/game-server/internal/protocol/realtime/projection_session.go:38-42`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/internal/protocol/realtime/projection_session.go#L38-L42) — `SpawnX` / `SpawnY`

[Back to findings](#finding-index)

## Policy questions and documentation drift

These three observations were kept separate from the 23 findings. Each needs a product decision or an update to the relevant guide.

### Solo objective wins

With a one-kill Team Deathmatch target the human defeated the only bot. The game named the human in `WinningPlayerIDs`. The room cleared every `Won` flag. The live 90-point Score Attack success also returned `won=false`. That matches the documented room policy and existing single-player winner tests. The P4 plan says every winning teammate receives a win. The local SQLite schema intentionally omits wins.

Decide separately whether the results screen shows a solo objective win and whether durable stats count one. Test a human and a bot victory in applicable presets. The multiplayer failure reported as a win in finding 05 is a separate discrepancy.

- [`docs/services/game-server/rooms/room-match-lifecycle.md:262-268`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/docs/services/game-server/rooms/room-match-lifecycle.md#L262-L268) — Room winner policy
- [`docs/planning/domains/gameplay/modes-and-match-rules.md:44`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/docs/planning/domains/gameplay/modes-and-match-rules.md#L44) — Winning teammates
- [`docs/services/player-data/profile-stats-flow.md:335-358`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/docs/services/player-data/profile-stats-flow.md#L335-L358) — Local stats fields
- [`services/game-server/internal/rooms/room_match_summary.go:8-12,23-32`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/internal/rooms/room_match_summary.go#L8-L32) — Single-player mapping

### Competitive starts with no opponent

A two-seat free-for-all with one human and a custom Team Deathmatch with both humans on Team 1 each reached `InGame` through Go room operations. The participants were ready. The probe did not establish every menu route to these states.

When resolving finding 01, decide whether to require opposing sides before locking the roster or define a practice mode with an exit condition. A kill-only objective needs an opponent. Cover a lone participant, a one-sided team roster and a valid opposing pair.

- [`services/game-server/internal/rooms/room_lobby.go:40-54`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/internal/rooms/room_lobby.go#L40-L54) — `validateStartPreconditionsLocked`
- [`services/game-server/internal/rooms/roomrules/start.go:38-50`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/internal/rooms/roomrules/start.go#L38-L50) — Readiness check
- [`services/game-server/internal/rooms/room_team.go:142-159`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/internal/rooms/room_team.go#L142-L159) — `lockTeamAssignmentsLocked`
- [`services/game-server/internal/game/teams/custom_assignments.go:5-25`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/internal/game/teams/custom_assignments.go#L5-L25) — `ResolveCustom`

### Backpressure documentation

The limits page described one blocked lane as suppressing every gameplay packet for that session tick. The actual sender grouped the reliable world and lifecycle lanes together and treated other lanes independently. The focused test for blocking only the affected group passed. Reconcile the limits page with the transport guide and keep the passing test. This is separate from the missed movement update in finding 06.

- [`docs/limits/current-system-limits.md:31`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/docs/limits/current-system-limits.md#L31) — Older send description
- [`docs/protocol/realtime-webrtc-gameplay-transport.md:150-152`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/docs/protocol/realtime-webrtc-gameplay-transport.md#L150-L152) — Independent groups
- [`services/game-server/internal/networking/websocket_write.go:122-130,176-193,203-225`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/internal/networking/websocket_write.go#L122-L225) — `groupEncodedRealtimeLanePackets` / `realtimeSendGroupKey`
- [`services/game-server/internal/networking/websocket_write_test.go:133`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/internal/networking/websocket_write_test.go#L133) — `TestWriteGameplayLaneProtocolMessageBackpressureBlocksOnlyAffectedLaneGroup`

## Verification results

These are the results from the original feature-branch review. The archive did not rerun gameplay tests on main.

| Check | Coverage | Result |
| --- | --- | --- |
| Pitlord 0.8.0 | 18 of the 20 repository policy rules and all six included documentation rules | Zero violations across the 24 selected rules. |
| Go gameplay matrix | Simulation, game harness, physics, space, scoring, realtime protocol. Default, `nodevtools` and `localpackage` builds | 1,089 passing named records per build, counting subtests. One intentional client-only decode fixture skipped in each build. These are repeated runs of the same checks. |
| Go persistence and reporting | Guest memory, embedded SQLite, rooms, lifecycle, winner mapping, reporting and transport | 23 and 32 passing named records respectively. Concurrent claims, duplicate acceptance, error propagation, bot exclusion and team winner tests passed. |
| Godot 4.6.3 and GUT | 52 selected scripts plus a separate client decoder test over 18 shared fixtures | 309 + 1 passing tests with 1,037 and 1,024 assertions. The decoder included the case skipped by Go. |
| Python and generated outputs | Selected tooling tests, constants, packets, realtime wire and drop tables | 93 passed, eight deselected. Four read-only checks succeeded. |
| Temporary probes | 21 game and room tests plus five protocol and store tests. Three Godot scripts replayed generated packets. | 19 expected top-level failures and seven passes. All three Godot scripts completed and printed the differences in findings 06, 10 and 11. |

The Go runs used 1.26.10 and 1.26.5, with 1.26.5 for the final reproduction pack. The audit assertions deliberately tested desired behavior in additional scenarios. The existing selected suites passed. Several probes exercise the same finding, and some observations required UI tests, so the count of failed assertions differs from the finding count.

- [`docs/agent/testing.md:30-44,176,286-299`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/docs/agent/testing.md#L30-L299) — Verification matrix and harness
- [`services/game-server/internal/protocol/realtime/realtime_wire_fixture_test.go:26-32`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/internal/protocol/realtime/realtime_wire_fixture_test.go#L26-L32) — Client-only case
- [`client/tests/unit/protocol/realtime/test_realtime_wire_fixtures.gd:4-15`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/client/tests/unit/protocol/realtime/test_realtime_wire_fixtures.gd#L4-L15) — `test_shared_realtime_wire_fixtures_match_current_decoder`

### What the policy check covered

The review flattened the included documentation rules into a temporary functional policy alongside the selected project rules. The 24 checks were 12 forbidden-content, two forbidden-path, one required-content and nine required-path rules. No semantic graph was loaded. A count of zero source nodes and relationships was expected. The diagnostic host import was traced to the permitted composition-root adapter. Source review and the service specification established the separate direct reporting dependency.

- [`tools/pitlord/README.md:1-19`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/tools/pitlord/README.md#L1-L19) — Repository policy and included documentation rules
- [`docs/agent/architecture-rules.md:36-38`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/docs/agent/architecture-rules.md#L36-L38) — Diagnostic service boundary
- [`services/game-server/cmd/game-server/diagnostic_aggregator_host.go:6`](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/services/game-server/cmd/game-server/diagnostic_aggregator_host.go#L6) — Composition root import

### What worked in local persistence

`TestAuditLocalResults` exercised the command mapper, runtime reporter, Guest memory store and a temporary SQLite database. The stores applied three unique results and suppressed five duplicates, including a replay after reopening SQLite. One pilot started with a Guest seed of 100 and earned 70 for a total of 170. The other remained at 150. Renaming, default selection, reset after deleting the synthetic default and bot exclusion worked. Guest stats reset on restart by design. Finding 02 occurs before the store receives the pilot selection.

## Performance measurements

The polling benchmark models an active room over one serial interval without network I/O. The control calls the same existing code once per interval. Each of the first three runs used 500 iterations. A second set of three runs from the extracted report repeated the allocation counts.

| Humans | One call per session | Single-call control | Allocations per interval |
| ---: | ---: | ---: | ---: |
| 1 | 1,632 B | 1,632 B | 6 versus 6 |
| 4 | 10,112 B | 2,528 B | 44 versus 11 |
| 8 | 38,208 B | 4,776 B | 128 versus 16 |

At eight players, the first set took 18.948–20.654 μs per interval compared with 2.078–2.127 μs for the control. The second took 22.218–25.680 μs compared with 2.564–4.663 μs. This is a Windows microbenchmark of the existing implementation. A replacement design needs separate measurement under contention, with actual result transitions and end-to-end frame times.

## Limitations

- The menu runs used a headless client and real local server. Multiplayer evidence came from room operations, compact packet replay, staged controls and controlled frame timing. A live remote two-client session, packaged export and visual or audio playthrough remain unverified.
- The win discrepancy in 05 was traced through the generated command. The transient error in 07 used a recording reporter. Remote persistence, Rails and PostgreSQL, hosted deployments, sustained load and full CI were outside the original executed checks.
- The selected Godot runs emitted two numeric comparison warnings, a presentation warning and an ObjectDB warning at exit. The tracked staging copy lacked an optional local EngineForge editor add-on. The warnings alone do not establish a gameplay leak.
- The review used synthetic records and isolated stores. No pre-existing player data was used. The reviewed checkout had no tracked changes. Two pre-existing untracked entries, a HUD test UID and the game-server data directory, were left untouched.
- The archived findings are historical evidence for `4316250`. They establish no release status for other revisions. No implementation change or issue closure is implied by this document.

## Reproduction appendix

These examples preserve the original audit’s test material for future verification. The eight source files are stored as fenced examples below. They are outside the repository test suites. The extraction step has been adapted from the original HTML report to read this Markdown file. Rerunning is optional.

1. Save the raw Markdown file outside the target checkout. Use a **separate clean checkout at `431625042dbdb1a884954cab6ec726413aa36e2b`** for the probes. The P4 tests rely on interfaces at that exact revision. Leave any active worktree in place.
2. Open a fresh PowerShell 7 session at that checkout’s root with a compatible local Go 1.26 toolchain and dependencies already cached. The extraction block asks for the saved Markdown file’s path, exports the examples to a unique temporary directory, and passes Go a file overlay. Module downloads are disabled.
3. For packet playback, use the Windows Godot 4.6.3 console and full tracked assets. For local menu exercises, also have the non-console engine and Python 3 available. Adjust the executable lookup to the local installation if needed. The original review used isolated data and caches.
4. Run the sections in order in the same session. The temporary directory is printed by the first block. Keep it for diagnosis if needed. Closing the shell discards the process-local environment settings.

**Expected outcome on the recorded revision.** The game package returns a failure status. The final run and a rerun from the exported sources both had 19 failing assertions at the top test level and seven passes across the two packages. Two game tests passed, checking the life projection and the camera control. All five protocol and persistence tests passed. Two tests sample order-dependent results, so the splits can vary.

<details>
<summary>1. Extract the sources, run the Go probes and benchmark polling</summary>

```powershell
# PowerShell 7 from the Space Rocks repository root. Use a fresh shell.
$ErrorActionPreference = 'Stop'
$root = (Get-Location).Path
if ((git rev-parse HEAD) -ne '431625042dbdb1a884954cab6ec726413aa36e2b') {
    throw 'This audit targets a different revision.'
}
$archive = (Resolve-Path -LiteralPath (Read-Host 'Path to the saved Markdown audit')).ProviderPath
$text = [IO.File]::ReadAllText($archive).Replace([string][char]13, '')
$run = Join-Path ([IO.Path]::GetTempPath()) ('space-rocks-review-' + [guid]::NewGuid().ToString('N'))
New-Item -ItemType Directory -Path $run | Out-Null
function Export-AuditSource([string]$id, [string]$name) {
    $pattern = '(?ms)^<!-- audit-source ' + [regex]::Escape($id) + ' -->\n```\w+\n(.*?)^\x60{3}$'
    $m = [regex]::Match($text, $pattern)
    if (-not $m.Success) { throw "Missing source $id" }
    [IO.File]::WriteAllText((Join-Path $run $name), $m.Groups[1].Value)
}
Export-AuditSource 'go-tests' 'functional_audit_test.go'
Export-AuditSource 'go-sync' 'sync_audit_test.go'
Export-AuditSource 'go-store' 'store_audit_test.go'
Export-AuditSource 'gd-sync' 'sync.gd'
Export-AuditSource 'gd-follow' 'follow.gd'
Export-AuditSource 'gd-respawn' 'respawn.gd'
Export-AuditSource 'py-live' 'play.py'
Export-AuditSource 'gd-live' 'audit_play.gd'
$env:AUDIT_PROBE_DIR = $run
$env:GOMAXPROCS = '3'
$env:GOPROXY = 'off'
$env:GOTOOLCHAIN = 'local'
$service = Join-Path $root 'services\game-server'
$map = @{}
foreach ($file in @('game\functional_audit_test.go','protocol\sync_audit_test.go','protocol\store_audit_test.go')) {
    $virtual = Join-Path $service "tests\$file"
    if (Test-Path -LiteralPath $virtual) { throw "File already exists at $virtual" }
    $map[$virtual] = Join-Path $run (Split-Path -Leaf $file)
}
$overlay = Join-Path $run 'overlay.json'
@{Replace=$map} | ConvertTo-Json | Set-Content -LiteralPath $overlay -Encoding utf8NoBOM
"Temporary test directory $run"
Push-Location -LiteralPath $service
try {
    # The game tests intentionally report failures on this commit.
    go test -mod=readonly -buildvcs=false -overlay "$overlay" -run '^Test(Rules)?Audit' -count=1 -timeout 90s -v ./tests/game ./tests/protocol
    "Audit test exit $LASTEXITCODE"
    go test -mod=readonly -buildvcs=false -overlay "$overlay" -run '^$' -bench '^BenchmarkAuditRoomPollPerFrame$' -benchtime=500x -benchmem -count=3 -timeout 90s ./tests/game
} finally { Pop-Location }
```

</details>

### Packet replay observations

- **06** — Compare `movement loss=false` and `loss=true` at sequence 64. Check rotation and thrust as well as position.
- **10** — Compare the remote indicator with the initially empty target list, then inspect the anchor and request after the detailed ship arrives.
- **11** — Compare `stage=later` across all three orders. The control sends one request. Both reordered runs send zero while the authoritative cooldown reads zero.

<details>
<summary>2. Stage a client copy and replay the packets in Godot</summary>

```powershell
# Same PowerShell session. Adjust only the path to your local Godot 4.6.3 console.
$engine = (Get-Command 'Godot_v4.6.3-stable_win64_console.exe' -ErrorAction Stop).Source
$client = Join-Path $run 'client'
foreach ($file in (git -c core.quotepath=false ls-files -- client shared/collisions/collision_shapes.json shared/packets/fixtures/realtime_wire)) {
    $to = Join-Path $run $file
    [IO.Directory]::CreateDirectory((Split-Path -Parent $to)) | Out-Null
    [IO.File]::Copy((Join-Path $root $file), $to)
}
$env:APPDATA = Join-Path $run 'roaming'
$env:LOCALAPPDATA = Join-Path $run 'local'
[IO.Directory]::CreateDirectory($env:APPDATA) | Out-Null
[IO.Directory]::CreateDirectory($env:LOCALAPPDATA) | Out-Null
$env:SPACE_ROCKS_SINGLE_PLAYER_WS_URL = 'ws://127.0.0.1:49942/ws'
$env:SPACE_ROCKS_MULTIPLAYER_WS_URL = $env:SPACE_ROCKS_SINGLE_PLAYER_WS_URL
$env:SPACE_ROCKS_PLAYER_DATA_API_BASE_URL = 'http://127.0.0.1:49942'
$env:SPACE_ROCKS_RAILS_API_BASE_URL = $env:SPACE_ROCKS_PLAYER_DATA_API_BASE_URL
& $engine --headless --editor --path $client --quit-after 1200 --log-file "$run\editor.log"
& $engine --headless --path $client --import --log-file "$run\import.log"
foreach ($test in @('sync','follow','respawn')) {
    & $engine --headless --path $client --quit-after 300 --log-file "$run\$test.log" -s "$run\$test.gd"
    if ($LASTEXITCODE -ne 0) { throw "Check $test.log in $run" }
}
```

</details>

### Local match and persistence observations

The driver creates one new synthetic pilot, times the saved-default reply, launches the client and game server on loopback, reads the temporary stats, restarts its own server and checks persistence. Each run has its own directory, port and `results.txt`. Compare the immediate and 1.5-second replies. The main scene driver allows 31 seconds for Game Over and eight seconds for Replay. A timeout is inconclusive.

<details>
<summary>3. Exercise the real menu and local store on Windows</summary>

```powershell
# Same session. The Windows runner launches the non-console Godot executable.
$exe = Join-Path (Split-Path -Parent $engine) 'Godot_v4.6.3-stable_win64.exe'
if (-not (Test-Path -LiteralPath $exe)) { throw "Missing engine at $exe" }
New-Item -ItemType Directory -Path "$run\engine" | Out-Null
Copy-Item -LiteralPath $exe -Destination "$run\engine\Godot_v4.6.3-stable_win64.exe"
Copy-Item -LiteralPath "$run\audit_play.gd" -Destination "$client\audit_play.gd"
Push-Location -LiteralPath $service
try {
    go build -buildvcs=false -mod=readonly -tags localpackage -o "$run\game-server.exe" ./cmd/game-server
    if ($LASTEXITCODE -ne 0) { throw 'Local game build failed.' }
} finally { Pop-Location }
python -B "$run\play.py" score_attack 1 0
python -B "$run\play.py" score_attack 1 1.5
python -B "$run\play.py" deathmatch 1 0
python -B "$run\play.py" team_deathmatch 1 0
```

</details>

### Baseline checks

The following commands reproduce the principal Go matrix and generated-data checks. The additional selected client and persistence suites are described in [Verification results](#verification-results). The Pitlord example uses the 24 unmodified rules from the original selection and a temporary policy file. The original policy run left tightening disabled.

<details>
<summary>4. Run the stock gameplay matrix and data checks</summary>

```powershell
Push-Location services/game-server
try {
    $packages = @('./internal/game/...','./tests/game','./tests/physics','./tests/space','./tests/scoring','./internal/protocol/realtime')
    go test -buildvcs=false -mod=readonly -count=1 -timeout 90s @packages
    go test -buildvcs=false -mod=readonly -count=1 -timeout 90s -tags nodevtools @packages
    go test -buildvcs=false -mod=readonly -count=1 -timeout 90s -tags localpackage @packages
} finally { Pop-Location }
python -B tools/data_sync/main.py -check -constants -go -gds
python -B tools/data_sync/main.py -check -packets -go -gds
python -B tools/data_sync/main.py -check -realtime-wire -go -gds -json -docs
python -B tools/data_sync/main.py -check -drop-tables -go
```

</details>

<details>
<summary>5. Rebuild the exact functional policy selection for Pitlord 0.8.0</summary>

```powershell
# Same PowerShell session as step 1, at the repository root, with Pitlord 0.8.0.
$repoPolicy = Get-Content -LiteralPath 'tools/pitlord/policy.json' -Raw | ConvertFrom-Json
$documentation = Get-Content -LiteralPath '.standards/policies/documentation-core.json' -Raw | ConvertFrom-Json
$include = @(
    'client-no-server-owned-constants'
    'client-no-server-owned-constants-respawn'
    'client-no-server-owned-constants-asteroid'
    'no-runtime-context-world-sync-reach-through'
    'game-server-no-process-global-math-rand'
    'player-data-no-game-server-internal-imports'
    'player-data-no-api-server-source-reach-through'
    'game-no-debug-prefixed-files'
    'game-no-devtools-imports'
    'game-no-devtools-stream-state'
    'game-control-anchor-required'
    'game-focused-control-files-required'
    'game-no-legacy-export-devtools-files'
    'game-no-devtools-methods'
    'devtools-no-root-game-import'
    'devtools-controller-required'
    'game-runtime-no-diagnostic-aggregator-dependency'
    'devtools-target-required'
    'documentation-readme-required'
    'documentation-agent-rules-required'
    'documentation-standard-config-required'
    'documentation-policy-required'
    'documentation-procedure-required'
    'documentation-agent-language-required'
)
$all = @($repoPolicy.rules) + @($documentation.rules)
$chosen = @($all | Where-Object { $_.id -in $include })
if ($chosen.Count -ne 24) { throw 'Expected 24 current rules.' }
$policyPath = Join-Path $run 'functional-policy.json'
@{version=$repoPolicy.version; rules=$chosen} | ConvertTo-Json -Depth 50 | Set-Content -LiteralPath $policyPath -Encoding utf8NoBOM
pitlord check --repo . --policy "$policyPath" --no-tighten
```

</details>

## Embedded source files

These files cover the gameplay and room probes, generated packet playback, local persistence and real menu path. Additional observations about pilot selection, lobby controls, solo winner policy and opponent eligibility are documented in the relevant findings and policy sections. They are outside this set of eight files.

<details>
<summary>functional_audit_test.go — 21 game and room tests plus the polling benchmark</summary>

<!-- audit-source go-tests -->
```go
package gametests

import (
	"errors"
	"fmt"
	"reflect"
	"sort"
	"testing"

	"github.com/Lokee86/space-rocks/services/game-server/internal/constants"
	"github.com/Lokee86/space-rocks/services/game-server/internal/game"
	"github.com/Lokee86/space-rocks/services/game-server/internal/game/modes"
	"github.com/Lokee86/space-rocks/services/game-server/internal/game/physics"
	"github.com/Lokee86/space-rocks/services/game-server/internal/game/rules"
	"github.com/Lokee86/space-rocks/services/game-server/internal/game/runtime"
	"github.com/Lokee86/space-rocks/services/game-server/internal/game/space"
	"github.com/Lokee86/space-rocks/services/game-server/internal/game/spawning"
	"github.com/Lokee86/space-rocks/services/game-server/internal/game/targeting"
	"github.com/Lokee86/space-rocks/services/game-server/internal/game/teams"
	"github.com/Lokee86/space-rocks/services/game-server/internal/matchreporting"
	"github.com/Lokee86/space-rocks/services/game-server/internal/networking"
	"github.com/Lokee86/space-rocks/services/game-server/internal/playerdata"
	"github.com/Lokee86/space-rocks/services/game-server/internal/rooms"
)

const auditTick = 1.0 / constants.ServerTickRate

func TestRulesAuditDeathmatch(t *testing.T) {
	for _, preset := range []modes.PresetID{modes.PresetDeathmatch, modes.PresetTeamDeathmatch} {
		tc := teams.Config{Structure: teams.StructureFFA}
		tid, rid := teams.NoTeam, teams.NoTeam
		if preset == modes.PresetTeamDeathmatch {
			tc = teams.Config{Structure: teams.StructureAutoBalanced, AutoTeamCount: 2}
			tid, rid = teams.Team1, teams.Team2
		}
		r, err := modes.Resolve(modes.RoomModeConfig{PresetID: preset, TargetKills: 10}, tc)
		if err != nil {
			t.Fatal(err)
		}
		for seed := int64(1); seed <= 8; seed++ {
			s := newScenarioWithSeed(t, seed)
			if err := s.game.ConfigureMatchRules(r); err != nil {
				t.Fatal(err)
			}
			p1, p2 := s.game.AddPlayerWithTeam(tid), s.game.AddPlayerWithTeam(rid)
			for _, p := range []string{p1, p2} {
				s.send(p, game.ClientPacket{Type: game.PacketTypeInput, Input: runtime.InputState{PrimaryFire: true}})
			}
			first, spawned := 0, 0
			tick := 0
			for tick = 1; tick <= 900; tick++ {
				s.step(1.0 / float64(constants.ServerTickRate))
				if first == 0 && s.asteroids().Len() > 0 {
					first = tick
					spawned = s.asteroids().Len()
				}
				if s.game.IsGameOver() {
					break
				}
			}
			d := s.game.MatchDecision()
			f := s.game.PlayerMatchFacts()
			t.Logf("mode=%s seed=%d configured encounters=%v first asteroid tick=%d count=%d finish=%d reason=%s winners=%v facts=%+v", preset, seed, r.EncounterSpawnProfileIDs, first, spawned, tick, d.EndReason, d.WinningPlayerIDs, f)
			if d.IsOver && d.EndReason == string(modes.EndTargetKillsReached) && f[0].ShipDeaths+f[1].ShipDeaths == 0 {
				t.Errorf("%s declared 10 kills without a single death at tick %d", preset, tick)
				break
			}
			if first != 0 {
				t.Errorf("%s should have no asteroid encounters", preset)
			}
		}
	}
}

func auditRoom(t *testing.T, config rooms.RoomCreationConfig, n int) (*rooms.Room, []*rooms.RoomMember) {
	t.Helper()
	r, err := rooms.NewRoomWithConfig("TEST01", rooms.RoomStateLobby, nil, config)
	if err != nil {
		t.Fatal(err)
	}
	sessions := []string{"s1", "s2", "s3"}
	var members []*rooms.RoomMember
	for _, s := range sessions[:n] {
		members = append(members, r.AddMemberSessionID(s))
	}
	t.Cleanup(func() { r.StopGameIfPresent() })
	return r, members
}

func auditStart(t *testing.T, r *rooms.Room, ms []*rooms.RoomMember) *rooms.RoomDomainError {
	t.Helper()
	for _, m := range ms {
		if e := r.SetReadyForSessionInLobby(m.SessionID, true); e != nil {
			t.Fatal(e)
		}
	}
	return r.StartGameForSession(ms[0].SessionID, func() *game.Game { return game.NewWithSeed(42) })
}

func TestRulesAuditWinner(t *testing.T) {
	cfg := rooms.RoomCreationConfig{ModeConfig: modes.RoomModeConfig{PresetID: modes.PresetScoreAttack, TargetScore: 25000, StartingLives: 1}, TeamConfig: teams.Config{Structure: teams.StructureFFA}, MaxPlayers: 2}
	r, ms := auditRoom(t, cfg, 2)
	if e := auditStart(t, r, ms); e != nil {
		t.Fatal(e)
	}
	g := r.GameInstance()
	g.Stop()
	ctrl := game.NewControl(g)
	ids := []string{g.AddPlayer(), g.AddPlayer()}
	for i, m := range ms {
		if !r.ActivateMemberPlayer(r.GameplayContext(), m.SessionID, ids[i]) {
			t.Fatal("activate")
		}
	}
	pos := physics.Vector2{X: 500, Y: 120}
	ctrl.ApplyAsteroidSpawnPlan(spawning.AsteroidSpawnPlan{Size: 3, Position: pos})
	ctrl.AddBullet(runtime.NewBullet("shot", ids[0], pos, 0, physics.Vector2{}, 1))
	g.Step(1.0 / 60)
	for _, id := range ids {
		s := g.GameplayPresentationSnapshot(id).Players[id]
		ctrl.ApplyAsteroidSpawnPlan(spawning.AsteroidSpawnPlan{Size: 1, Position: physics.Vector2{X: s.X, Y: s.Y}})
	}
	g.Step(1.0 / 60)
	d := g.MatchDecision()
	if !d.IsOver || d.TerminalStatus != rules.TerminalFailed || len(d.WinningPlayerIDs) != 0 {
		t.Fatalf("setup: %+v", d)
	}
	if !r.MarkGameOverIfComplete() {
		t.Fatal("room did not complete")
	}
	result, ok := r.ResolvedMatchSummary()
	if !ok {
		t.Fatal("no summary")
	}
	t.Logf("mode=%s target=%d status=%s winners=%v decisions=%+v", cfg.ModeConfig.PresetID, cfg.ModeConfig.TargetScore, d.TerminalStatus, d.WinningPlayerIDs, d.Players)
	for _, p := range result.Players {
		t.Logf("room result %s score=%d deaths=%d won=%v", p.GamePlayerID, p.Score, p.ShipDeaths, p.Won)
		if p.Won {
			t.Errorf("failed match declared a winner")
		}
	}
	snapshot := networking.BuildRoomSnapshot(r, "s1")
	commands := matchreporting.BuildRecordMatchResultCommands(result)
	for _, p := range snapshot.MatchResult.Players {
		if p.Won {
			t.Errorf("room snapshot marked a winner at score %d", p.Score)
		}
	}
	for _, c := range commands {
		if c.Won {
			t.Errorf("report command marked a win at score %d", c.Score)
		}
	}
}

func TestRulesAuditRoster(t *testing.T) {
	cfg := rooms.RoomCreationConfig{ModeConfig: modes.RoomModeConfig{PresetID: modes.PresetTeamDeathmatch, TargetKills: 10}, TeamConfig: teams.Config{Structure: teams.StructureCustom, AssignmentMode: teams.AssignmentOwnerAssigned}, MaxPlayers: 4}
	for _, remove := range []bool{false, true} {
		r, ms := auditRoom(t, cfg, 2)
		for i, m := range ms {
			if e := r.SetTeamAssignment("s1", m.PlayerID, []teams.ID{teams.Team1, teams.Team2}[i]); e != nil {
				t.Fatal(e)
			}
		}
		if remove {
			bot, e := r.AddBotForOwnerSession("s1")
			if e != nil {
				t.Fatal(e)
			}
			if e := r.SetTeamAssignment("s1", bot.PlayerID, teams.Team1); e != nil {
				t.Fatal(e)
			}
			if _, e := r.RemoveMemberForOwnerSession("s1", bot.PlayerID); e != nil {
				t.Fatal(e)
			}
		}
		e := auditStart(t, r, ms)
		t.Logf("removed bot=%v members=%d team assignments=%d state=%s", remove, r.MemberCount(), len(r.TeamAssignmentsSnapshot()), r.State)
		if e != nil {
			t.Errorf("removed bot=%v start code=%s error=%s", remove, e.Code, e.Message)
		}
	}
}

func TestRulesAuditBotSelected(t *testing.T) {
	cfg := rooms.RoomCreationConfig{ModeConfig: modes.RoomModeConfig{PresetID: modes.PresetTeamDeathmatch, TargetKills: 10}, TeamConfig: teams.Config{Structure: teams.StructureCustom, AssignmentMode: teams.AssignmentPlayerSelected}, MaxPlayers: 4}
	r, ms := auditRoom(t, cfg, 2)
	for i, m := range ms {
		if e := r.SetTeamAssignment(m.SessionID, m.PlayerID, []teams.ID{teams.Team1, teams.Team2}[i]); e != nil {
			t.Fatal(e)
		}
	}
	bot, e := r.AddBotForOwnerSession("s1")
	if e != nil {
		t.Fatal(e)
	}
	e = auditStart(t, r, ms)
	t.Logf("members=%d team assignments=%d bot ready=%t bot team=%q state=%s", r.MemberCount(), len(r.TeamAssignmentsSnapshot()), bot.Ready, r.TeamAssignmentsSnapshot()[bot.MemberID], r.State)
	if e != nil {
		t.Errorf("player-selected with bot fails start, code=%s", e.Code)
	}
}

func TestRulesAuditCombatSolo(t *testing.T) {
	for _, preset := range []modes.PresetID{modes.PresetDeathmatch, modes.PresetTeamDeathmatch} {
		tc := teams.Config{Structure: teams.StructureFFA}
		tid, rid := teams.NoTeam, teams.NoTeam
		if preset == modes.PresetTeamDeathmatch {
			tc = teams.Config{Structure: teams.StructureAutoBalanced, AutoTeamCount: 2}
			tid, rid = teams.Team1, teams.Team2
		}
		r, err := modes.Resolve(modes.RoomModeConfig{PresetID: preset, TargetKills: 10}, tc)
		if err != nil {
			t.Fatal(err)
		}
		for seed := int64(1); seed <= 5; seed++ {
			s := newScenarioWithSeed(t, seed)
			if err := s.game.ConfigureMatchRules(r); err != nil {
				t.Fatal(err)
			}
			p := s.game.AddPlayerWithTeam(tid)
			s.game.AddBotWithTeam(rid)
			s.send(p, game.ClientPacket{Type: game.PacketTypeInput, Input: runtime.InputState{PrimaryFire: true}})
			tick := 0
			for tick = 1; tick <= 900; tick++ {
				s.step(1.0 / 60)
				if s.game.IsGameOver() {
					break
				}
			}
			d := s.game.MatchDecision()
			f := s.game.PlayerMatchFacts()
			if d.IsOver && d.EndReason == string(modes.EndTargetKillsReached) && f[0].ShipDeaths+f[1].ShipDeaths == 0 {
				t.Errorf("solo mode=%s seed=%d finish=%d reason=%s winners=%v facts=%+v", preset, seed, tick, d.EndReason, d.WinningPlayerIDs, f)
				break
			}
		}
	}
}

func TestRulesAuditInfiniteProjection(t *testing.T) {
	for _, preset := range []modes.PresetID{modes.PresetArcadeSurvival, modes.PresetScoreAttack, modes.PresetDeathmatch, modes.PresetTeamDeathmatch} {
		cfg := modes.RoomModeConfig{PresetID: preset, InfiniteLives: true}
		tc := teams.Config{Structure: teams.StructureFFA}
		tid, rid := teams.NoTeam, teams.NoTeam
		if preset == modes.PresetTeamDeathmatch {
			tc = teams.Config{Structure: teams.StructureAutoBalanced, AutoTeamCount: 2}
			tid, rid = teams.Team1, teams.Team2
		}
		if preset == modes.PresetScoreAttack {
			cfg.TargetScore = 25000
		}
		if preset == modes.PresetDeathmatch || preset == modes.PresetTeamDeathmatch {
			cfg.TargetKills = 10
		}
		r, e := modes.Resolve(cfg, tc)
		if e != nil {
			t.Fatal(e)
		}
		s := newScenarioWithSeed(t, 42)
		if e := s.game.ConfigureMatchRules(r); e != nil {
			t.Fatal(e)
		}
		p := s.game.AddPlayerWithTeam(tid)
		s.game.AddPlayerWithTeam(rid)
		initial := s.playerSessionState(p, p)
		for _, name := range []string{"a", "b", "c", "d"} {
			ship := s.playerState(p, p)
			s.placeAsteroid(name, physics.Vector2{X: ship.X, Y: ship.Y}, 1)
			s.step(1.0 / 60)
			s.step(constants.CollisionDespawnDelay)
			if s.playerExists(p, p) {
				t.Fatal("expected pending respawn")
			}
			s.advanceRespawnTimer(p, constants.PlayerRespawnDelay)
			s.send(p, game.ClientPacket{Type: game.PacketTypeRespawn})
			s.step(0)
			if !s.playerExists(p, p) {
				t.Fatal("expected a new ship")
			}
		}
		t.Logf("preset=%s infinite=%t lives before=%d after4respawns=%d overlay=%d gameover=%t", preset, s.playerInfiniteLives(p), initial.Lives, s.playerSessionState(p, p).Lives, s.presentationSnapshot(p).Lives, s.game.IsGameOver())
	}
}

func TestRulesAuditRespawnPreview(t *testing.T) {
	for _, preset := range []modes.PresetID{modes.PresetArcadeSurvival, modes.PresetDeathmatch} {
		cfg := modes.RoomModeConfig{PresetID: preset}
		if preset == modes.PresetDeathmatch {
			cfg.TargetKills = 10
		}
		r, e := modes.Resolve(cfg, teams.Config{Structure: teams.StructureFFA})
		if e != nil {
			t.Fatal(e)
		}
		positions := []physics.Vector2{}
		for _, preview := range []bool{false, true} {
			s := newScenarioWithSeed(t, 42)
			if e := s.game.ConfigureMatchRules(r); e != nil {
				t.Fatal(e)
			}
			p := s.addPlayer()
			s.addPlayer()
			ship := s.playerState(p, p)
			s.placeAsteroid("rock", physics.Vector2{X: ship.X, Y: ship.Y}, 1)
			s.step(1.0 / 60)
			s.step(constants.CollisionDespawnDelay)
			s.advanceRespawnTimer(p, constants.PlayerRespawnDelay)
			if preview {
				spot, ok := game.NewControl(s.game).SafeRespawnPosition(p)
				if !ok {
					t.Fatal("no preview")
				}
				t.Logf("preset=%s preview=%+v", preset, spot)
			}
			s.send(p, game.ClientPacket{Type: game.PacketTypeRespawn})
			s.step(0)
			ship = s.playerState(p, p)
			positions = append(positions, physics.Vector2{X: ship.X, Y: ship.Y})
		}
		t.Logf("preset=%s actual normal=%+v actual following preview=%+v", preset, positions[0], positions[1])
		if positions[0] != positions[1] {
			t.Errorf("read-only control changed respawn")
		}
	}
}

func auditScoreAttack(t *testing.T) *scenario {
	s := newScenarioWithSeed(t, 4316250)
	resolved, err := modes.Resolve(modes.RoomModeConfig{PresetID: modes.PresetScoreAttack, StartingLives: 3, TargetScore: 120}, teams.Config{Structure: teams.StructureFFA})
	if err != nil {
		t.Fatal(err)
	}
	if err = s.game.ConfigureMatchRules(resolved); err != nil {
		t.Fatal(err)
	}
	return s
}

func TestAuditScoreAttackConcurrentHits(t *testing.T) {
	winners := map[string]int{}
	for i := 0; i < 80; i++ {
		s := auditScoreAttack(t)
		p := s.addPlayer()
		q := s.addPlayer()
		s.setPlayerPosition(p, physics.Vector2{X: 1000, Y: 1000})
		s.setPlayerPosition(q, physics.Vector2{X: 1600, Y: 1000})
		s.placeMovingAsteroid("asteroid-1", physics.Vector2{X: 1000, Y: 786}, physics.Vector2{Y: 120}, 1)
		s.placeMovingAsteroid("asteroid-2", physics.Vector2{X: 1600, Y: 806}, physics.Vector2{Y: 120}, 1)
		s.send(p, game.ClientPacket{Type: game.PacketTypeInput, Input: runtime.InputState{PrimaryFire: true}})
		s.step(auditTick)
		s.send(q, game.ClientPacket{Type: game.PacketTypeInput, Input: runtime.InputState{PrimaryFire: true}})
		for step := 0; step < 5; step++ {
			s.step(auditTick)
		}
		if s.game.IsGameOver() {
			t.Fatal("setup: early hit")
		}
		s.step(auditTick)
		dec := s.game.MatchDecision()
		if !dec.IsOver || len(dec.WinningPlayerIDs) != 1 {
			t.Fatalf("setup %+v", dec)
		}
		ev := s.events("player-1")
		if len(ev) < 4 || ev[0].X != 1000 || ev[2].X != 1600 {
			t.Fatalf("unexpected event order %+v", ev)
		}
		winners[dec.WinningPlayerIDs[0]]++
	}
	t.Logf("80 identical seeded double hits, event X in order 1000 then 1600; winners=%v", winners)
	if len(winners) != 1 {
		t.Error("winner not stable for identical ordered hits")
	}
}

func TestAuditAfterEnd(t *testing.T) {
	s := auditScoreAttack(t)
	p := s.addPlayer()
	s.setPlayerPosition(p, physics.Vector2{X: 1000, Y: 1000})
	s.placeAsteroid("asteroid-1", physics.Vector2{X: 1000, Y: 800}, 1)
	s.send(p, game.ClientPacket{Type: game.PacketTypeInput, Input: runtime.InputState{Forward: true, PrimaryFire: true}})
	for i := 0; i < 12 && !s.game.IsGameOver(); i++ {
		s.step(auditTick)
	}
	if !s.game.IsGameOver() {
		t.Fatal("did not reach target")
	}
	atEnd := s.playerState(p, p)
	for i := 0; i < 60; i++ {
		s.step(auditTick)
	}
	after := s.playerState(p, p)
	t.Logf("freeze=%v target=120 score=%d Y at end=%.3f after one second=%.3f post-end cooldown=%.3f", s.game.ResolvedMatchRules().FreezeGameplayOnEnd, s.playerSessionState(p, p).Score, atEnd.Y, after.Y, after.PrimaryCooldownRemaining)
	if atEnd.Y != after.Y {
		t.Error("active ship kept moving after target reached")
	}
}

func TestAuditBotEvents(t *testing.T) {
	s := newScenarioWithSeed(t, 4316250)
	rules, err := modes.Resolve(modes.RoomModeConfig{PresetID: modes.PresetArcadeSurvival, InfiniteLives: true}, teams.Config{Structure: teams.StructureFFA})
	if err != nil {
		t.Fatal(err)
	}
	if err = s.game.ConfigureMatchRules(rules); err != nil {
		t.Fatal(err)
	}
	human := s.addPlayer()
	bots := []string{}
	for i := 0; i < 7; i++ {
		bots = append(bots, s.game.AddBot())
	}
	events := 0
	for tick := 1; tick <= 1200; tick++ {
		s.step(auditTick)
		if tick%6 == 0 {
			ids := pendingEventIDs(s.pendingPresentationEvents(human))
			events += len(s.game.DrainPendingPresentationEvents(human, ids...))
		}
		if tick%300 == 0 {
			queued := 0
			for _, id := range bots {
				queued += s.pendingEventCount(id)
			}
			t.Logf("t=%d sec, delivered=%d human queued=%d retained across 7 bots=%d x %d bytes/event (excluding strings and slice slack)", tick/60, events, s.pendingEventCount(human), queued, reflect.TypeOf(game.PendingPresentationEvent{}).Size())
		}
	}
	if s.pendingEventCount(bots[0]) > 0 {
		t.Error("presentation events accumulating for bots without transport receivers")
	}
}

func TestAuditSeamPicking(t *testing.T) {
	for _, c := range []struct {
		name          string
		center, point physics.Vector2
	}{
		{"control", physics.Vector2{X: 102, Y: 1000}, physics.Vector2{X: 98, Y: 1000}},
		{"x", physics.Vector2{X: 2, Y: 1000}, physics.Vector2{X: constants.WorldWidth - 2, Y: 1000}},
		{"y", physics.Vector2{X: 1000, Y: 2}, physics.Vector2{X: 1000, Y: constants.WorldHeight - 2}},
		{"xy", physics.Vector2{X: 2, Y: 2}, physics.Vector2{X: constants.WorldWidth - 2, Y: constants.WorldHeight - 2}},
	} {
		s := newScenarioWithSeed(t, 4316250)
		id := s.addPlayer()
		s.setPlayerPosition(id, c.center.Add(physics.Vector2{X: 100, Y: 100}))
		s.placeAsteroid("asteroid-1", c.center, 1)
		s.step(auditTick)
		ref := targeting.TargetRef{Kind: targeting.TargetKindAsteroid, ID: "asteroid-1"}
		picked := s.game.SelectTargetAtPosition(id, c.point.X, c.point.Y, ref)
		local := c.center.Add(space.Delta(c.center, c.point))
		normal := s.game.SelectTargetAtPosition(id, local.X, local.Y, ref)
		t.Logf("%s center=%v click=%v wrapped_delta=%v picked=%t local_equivalent=%t", c.name, c.center, c.point, space.Delta(c.center, c.point), picked, normal)
		if !picked || !normal {
			t.Errorf("%s selection differed from exact overlap", c.name)
		}
	}
}

func TestAuditMissingTargets(t *testing.T) {
	t.Run("destroyed asteroid", func(t *testing.T) {
		s := newScenarioWithSeed(t, 4316250)
		p := s.addPlayer()
		s.setPlayerPosition(p, physics.Vector2{X: 1000, Y: 1000})
		center := physics.Vector2{X: 1000, Y: 800}
		s.placeAsteroid("asteroid-1", center, 1)
		ref := targeting.TargetRef{Kind: targeting.TargetKindAsteroid, ID: "asteroid-1"}
		if !s.game.SelectTargetAtPosition(p, center.X, center.Y, ref) {
			t.Fatal("target not selected")
		}
		s.send(p, game.ClientPacket{Type: game.PacketTypeInput, Input: runtime.InputState{PrimaryFire: true}})
		for i := 0; i < 30; i++ {
			s.step(auditTick)
		}
		snapshot := s.presentationSnapshot(p)
		if _, exists := snapshot.Asteroids[ref.ID]; exists {
			t.Fatal("test setup, asteroid not removed")
		}
		t.Logf("after destruction: remaining asteroids=%d session=%+v ship=%s:%s", len(snapshot.Asteroids), s.game.Target(p), snapshot.Players[p].TargetKind, snapshot.Players[p].TargetID)
		if !s.game.Target(p).IsEmpty() || snapshot.Players[p].TargetID != "" {
			t.Error("vanished asteroid still selected")
		}
	})
	t.Run("player left during respawn", func(t *testing.T) {
		s := newScenarioWithSeed(t, 4316250)
		p := s.addPlayer()
		other := s.addPlayer()
		if !s.game.SetPlayerTarget(p, other) {
			t.Fatal("target not selected")
		}
		s.placeAsteroid("asteroid-1", s.player(p).Position(), 1)
		for i := 0; i < 6; i++ {
			s.step(auditTick)
		}
		if s.playerEntityExists(p) {
			t.Fatal("test setup, requester not dead")
		}
		s.game.RemovePlayer(other)
		for i := 0; i < 183; i++ {
			s.step(auditTick)
		}
		s.send(p, game.ClientPacket{Type: game.PacketTypeRespawn})
		s.step(auditTick)
		ship := s.playerState(p, p)
		t.Logf("after respawn: sessions=%d session=%+v ship=%s:%s", len(s.presentationSnapshot(p).PlayerSessions), s.game.Target(p), ship.TargetKind, ship.TargetID)
		if !s.game.Target(p).IsEmpty() || ship.TargetID != "" {
			t.Error("absent player remains selected")
		}
	})
}

func TestAuditRespawnAtBoundary(t *testing.T) {
	s := newScenarioWithSeed(t, 4316250)
	var requester string
	for i := 0; i < 4; i++ {
		requester = s.addPlayer()
	}
	start := s.player(requester).Position()
	s.placeAsteroid("asteroid-1", start.Add(physics.Vector2{Y: 40}), 1)
	for i := 0; i < 185; i++ {
		s.step(auditTick)
	}
	if s.playerEntityExists(requester) {
		t.Fatal("test setup, requester not dead")
	}
	pos, ok := s.control.SafeRespawnPosition(requester)
	if !ok {
		t.Fatal("no position")
	}
	s.send(requester, game.ClientPacket{Type: game.PacketTypeRespawn})
	s.step(auditTick)
	ship := s.playerState(requester, requester)
	session := s.playerSessionState(requester, requester)
	t.Logf("fourth player at %v, safe=%v, after respawn ship=(%v,%v) session spawn=(%v,%v)", start, pos, ship.X, ship.Y, session.SpawnX, session.SpawnY)
	if pos != space.NormalizePosition(pos) || ship.X != session.SpawnX || ship.Y != session.SpawnY {
		t.Error("authoritative respawn coordinates differ")
	}
}

func TestAuditPostEndRespawn(t *testing.T) {
	s := auditScoreAttack(t)
	winner := s.addPlayer()
	pending := s.addPlayer()
	s.setPlayerPosition(winner, physics.Vector2{X: 1000, Y: 1000})
	s.setPlayerPosition(pending, physics.Vector2{X: 1600, Y: 1000})
	s.placeAsteroid("asteroid-1", physics.Vector2{X: 1000, Y: 800}, 1)
	s.placeAsteroid("asteroid-2", physics.Vector2{X: 1600, Y: 1000}, 1)
	s.send(winner, game.ClientPacket{Type: game.PacketTypeInput, Input: runtime.InputState{PrimaryFire: true}})
	for i := 0; i < 185; i++ {
		s.step(auditTick)
	}
	if !s.game.IsGameOver() || s.playerEntityExists(pending) {
		t.Fatal("test setup, not in post-end cleanup")
	}
	s.send(pending, game.ClientPacket{Type: game.PacketTypeRespawn})
	s.step(auditTick)
	t.Logf("freeze=%t over=%t post-end respawned=%t", s.game.ResolvedMatchRules().FreezeGameplayOnEnd, s.game.IsGameOver(), s.playerEntityExists(pending))
	if s.playerEntityExists(pending) {
		t.Error("respawn accepted after match end")
	}
}

func TestAuditScoreAttackFinalTick(t *testing.T) {
	for _, secondAlive := range []bool{false, true} {
		s := newScenarioWithSeed(t, 4316250)
		rules, err := modes.Resolve(modes.RoomModeConfig{PresetID: modes.PresetScoreAttack, StartingLives: 1, TargetScore: 120}, teams.Config{Structure: teams.StructureFFA})
		if err != nil {
			t.Fatal(err)
		}
		if err = s.game.ConfigureMatchRules(rules); err != nil {
			t.Fatal(err)
		}
		p := s.addPlayer()
		s.setPlayerPosition(p, physics.Vector2{X: 1000, Y: 1000})
		if secondAlive {
			other := s.addPlayer()
			s.setPlayerPosition(other, physics.Vector2{X: 1600, Y: 1000})
		}
		s.placeMovingAsteroid("asteroid-1", physics.Vector2{X: 1000, Y: 786}, physics.Vector2{Y: 120}, 1)
		s.placeMovingAsteroid("asteroid-2", physics.Vector2{X: 1100, Y: 1000}, physics.Vector2{X: -180}, 1)
		s.send(p, game.ClientPacket{Type: game.PacketTypeInput, Input: runtime.InputState{PrimaryFire: true}})
		for i := 0; i < 6; i++ {
			s.step(auditTick)
		}
		if s.game.IsGameOver() {
			t.Fatal("shot hit early")
		}
		s.step(auditTick)
		decision := s.game.MatchDecision()
		scored := s.playerSessionState(p, p).Score
		t.Logf("otherAlive=%v lives=%d shot destroyed target=%v score=%d decision=%+v", secondAlive, s.playerSessionState(p, p).Lives, s.asteroidPendingDespawn("asteroid-1"), scored, decision)
		if !s.asteroidPendingDespawn("asteroid-1") || !s.playerPendingDespawn(p) {
			t.Fatal("events did not coincide")
		}
		if scored != 120 || decision.EndReason != string(modes.EndTargetScoreReached) {
			t.Error("last participant's same-tick award lost")
		}
	}
}

func TestRulesAuditLobbyClicks(t *testing.T) {
	for _, clicks := range []int{1, 2} {
		mgr := rooms.NewRoomManager()
		defer mgr.StopAll()
		cfg := rooms.RoomCreationConfig{ModeConfig: modes.RoomModeConfig{PresetID: modes.PresetDeathmatch, TargetKills: 10, InfiniteLives: true}, TeamConfig: teams.Config{Structure: teams.StructureFFA}, MaxPlayers: 2}
		room, e := mgr.CreateLobbyRoomWithConfig(cfg)
		if e != nil {
			t.Fatal(e)
		}
		if _, err := mgr.JoinRoom("solo", room.ID); err != nil {
			t.Fatal(err)
		}
		before := room.SnapshotForSession("solo")
		if before.OwnerID != before.LocalPlayerID || len(before.Members) != 1 || before.MaxPlayers != 2 {
			t.Fatal("bad setup")
		}
		for click := 1; click <= clicks; click++ {
			wasFull := room.IsFull()
			_, _, err := mgr.AddBot(room.ID, "solo")
			view := room.SnapshotForSession("solo")
			t.Logf("ui_clicks=%d click=%d full_before=%t members=%d max=%d err=%v", clicks, click, wasFull, len(view.Members), view.MaxPlayers, err)
			if click == 1 && err != nil {
				t.Fatal(err)
			}
			if len(view.Members) > view.MaxPlayers {
				t.Error("room membership exceeded selected capacity")
			}
		}
	}
}

func TestAuditCamerasRepeat(t *testing.T) {
	for _, count := range []int{1, 2} {
		digests := map[string]int{}
		for i := 0; i < 64; i++ {
			s := newScenarioWithSeed(t, 1)
			id := s.addPlayer()
			s.setPlayerPosition(id, physics.Vector2{X: 1500, Y: 1500})
			if count == 2 {
				id2 := s.addPlayer()
				s.setPlayerPosition(id2, physics.Vector2{X: 8500, Y: 5500})
			}
			for tick := 0; tick < 181; tick++ {
				s.step(1.0 / 60)
			}
			items := s.presentationSnapshot(id).Asteroids
			if len(items) != count*3 {
				t.Fatalf("expected 3 per camera, got %d", len(items))
			}
			keys := make([]string, 0, len(items))
			for key := range items {
				keys = append(keys, key)
			}
			sort.Strings(keys)
			a := items[keys[0]]
			signature := fmt.Sprintf("%s=(%.2f,%.2f) size=%v", keys[0], a.X, a.Y, a.Size)
			digests[signature]++
		}
		t.Logf("seed 1 %d cameras over 64 simulations: %v", count, digests)
		if len(digests) != 1 {
			t.Error("first spawned asteroid moved to a different camera")
		}
	}
}

func BenchmarkAuditRoomPollPerFrame(b *testing.B) {
	for _, count := range []int{1, 4, 8} {
		if count > rooms.MaxPlayersPerRoom {
			b.Fatal("invalid test roster")
		}
		room := rooms.NewRoom("ABCDEF", rooms.RoomStateLobby, nil)
		for i := 0; i < count; i++ {
			session := fmt.Sprintf("sample-%d", i)
			room.AddMemberSessionID(session)
			if err := room.SetReadyForSessionInLobby(session, true); err != nil {
				b.Fatal(err)
			}
		}
		if e := room.StartGameForSession("sample-0", func() *game.Game { return game.NewWithSeed(42) }); e != nil {
			b.Fatal(e)
		}
		g := room.GameInstance()
		g.Stop()
		for i := 0; i < count; i++ {
			if !room.ActivateMemberPlayer(room.GameplayContext(), fmt.Sprintf("sample-%d", i), g.AddPlayer()) {
				b.Fatal("activate")
			}
		}
		g.Step(1.0 / 60)
		if g.MatchDecision().IsOver || len(g.PlayerMatchFacts()) != count {
			b.Fatal("unexpected state")
		}
		for _, path := range []string{"perSession", "perRoomControl"} {
			calls := count
			if path == "perRoomControl" {
				calls = 1
			}
			b.Run(fmt.Sprintf("N%d/%s", count, path), func(b *testing.B) {
				b.ReportAllocs()
				b.ResetTimer()
				for i := 0; i < b.N; i++ {
					for j := 0; j < calls; j++ {
						if rooms.TickRoomGameOverLifecycle(room, func(*rooms.Room) {}) {
							b.Fatal("unexpected end")
						}
					}
				}
			})
		}
	}
}

type auditReporter struct{ attempts, persisted []string }

func (r *auditReporter) ReportMatchResult(s playerdata.MatchResultSummary) error {
	r.attempts = append(r.attempts, s.MatchID)
	if len(r.attempts) == 1 {
		return errors.New("temporary store unavailable")
	}
	r.persisted = append(r.persisted, s.MatchID)
	return nil
}
func TestAuditRetryThroughLobby(t *testing.T) {
	for _, retry := range []bool{false, true} {
		cfg := rooms.RoomCreationConfig{ModeConfig: modes.RoomModeConfig{PresetID: modes.PresetScoreAttack, TargetScore: 40, StartingLives: 1}, TeamConfig: teams.Config{Structure: teams.StructureFFA}, MaxPlayers: 2}
		mgr := rooms.NewRoomManagerWithGameFactory(func() *game.Game { return game.NewWithSeed(3) })
		room, err := mgr.CreateLobbyRoomWithConfig(cfg)
		if err != nil {
			t.Fatal(err)
		}
		for _, name := range []string{"one", "two"} {
			room.AddMemberSessionID(name)
		}
		t.Cleanup(room.StopGameIfPresent)
		reporter := &auditReporter{}
		tick := func() {
			if rooms.TickRoomGameOverLifecycle(room, func(*rooms.Room) {}) {
				rooms.ReportResolvedMatchResultOnce(room, reporter)
			}
		}
		finish := func() string {
			for _, name := range []string{"one", "two"} {
				if e := room.SetReadyForSessionInLobby(name, true); e != nil {
					t.Fatal(e)
				}
			}
			if _, e := mgr.StartRoomGame(room.ID, "one"); e != nil {
				t.Fatal(e)
			}
			g := room.GameInstance()
			g.Stop()
			a, b := g.AddPlayer(), g.AddPlayer()
			for i, n := range []string{"one", "two"} {
				if !room.ActivateMemberPlayer(room.GameplayContext(), n, []string{a, b}[i]) {
					t.Fatal("activate", i)
				}
			}
			change := g.AddPlayerScore(a, 40)
			if !change.Found || change.After != 40 {
				t.Fatal(change)
			}
			g.Step(0)
			if !g.MatchDecision().IsOver {
				t.Fatal("expected complete")
			}
			tick()
			if _, ok := room.ResolvedMatchSummary(); !ok {
				t.Fatal("missing result")
			}
			return room.CurrentMatchID()
		}
		first := finish()
		for i := 0; i < 120; i++ {
			tick()
		}
		t.Logf("manual control=%t after 120 ticks: attempts=%d reported=%v", retry, len(reporter.attempts), room.MatchResultReported())
		if retry {
			rooms.ReportResolvedMatchResultOnce(room, reporter)
		}
		if _, e := mgr.ReturnRoomToLobby(room.ID, "one"); e != nil {
			t.Fatal(e)
		}
		second := finish()
		if second == first {
			t.Fatal("new match ID expected")
		}
		t.Logf("manual control=%t retried first=%v attempts=%d persisted=%d reported(current)=%v", retry, len(reporter.persisted) > 0 && reporter.persisted[0] == first, len(reporter.attempts), len(reporter.persisted), room.MatchResultReported())
		if len(reporter.persisted) != 2 {
			t.Errorf("first result lost: saved %d of 2", len(reporter.persisted))
		}
	}
}

func TestRulesAuditAutoBalanceAfterRemoval(t *testing.T) {
	cfg := rooms.RoomCreationConfig{ModeConfig: modes.RoomModeConfig{PresetID: modes.PresetTeamDeathmatch, TargetKills: 10}, TeamConfig: teams.Config{Structure: teams.StructureAutoBalanced, AutoTeamCount: 2}, MaxPlayers: 4}
	r, ms := auditRoom(t, cfg, 3)
	for _, m := range ms {
		if e := r.SetReadyForSessionInLobby(m.SessionID, true); e != nil {
			t.Fatal(e)
		}
	}
	a, b := ms[1], ms[2]
	if a.MemberID > b.MemberID {
		a, b = b, a
	}
	if _, e := r.RemoveMemberForOwnerSession("s1", a.PlayerID); e != nil {
		t.Fatal(e)
	}
	before := r.TeamAssignmentsSnapshot()
	rdy := b.Ready
	if e := r.StartGameForSession("s1", game.New); e != nil {
		t.Fatal(e)
	}
	after := r.TeamAssignmentsSnapshot()
	t.Logf("survivor before=%s ready=%t after=%s ready=%t assignments=%d members=%d", before[b.MemberID], rdy, after[b.MemberID], b.Ready, len(after), r.MemberCount())
	if before[b.MemberID] != after[b.MemberID] && rdy {
		t.Errorf("ready participant changed team at start")
	}
}

func TestAuditFrozenBenchmarkFixture(t *testing.T) {
	s := newScenarioWithSeed(t, 4316250)
	p := s.addPlayer()
	s.gameField("cameraViews").Clear()
	for i := 0; i < 100; i++ {
		pos := physics.Vector2{X: float64(i), Y: float64(i * 2)}
		s.placeMovingAsteroid(fmt.Sprintf("asteroid-%d", i), pos, physics.Vector2{X: 1, Y: -1}, 2)
		s.placeBullet(fmt.Sprintf("bullet-%d", i), p, pos, physics.Vector2{X: 2})
	}
	s.control.SetWorldFrozen(true)
	before := s.game.RuntimeEntityCounts()
	s.step(auditTick)
	after := s.game.RuntimeEntityCounts()
	t.Logf("camera-free benchmark fixture, frozen tick: %d asteroids and %d projectiles -> %d asteroids and %d projectiles", before.Asteroids, before.Projectiles, after.Asteroids, after.Projectiles)
	if after.Asteroids != 100 || after.Projectiles != 100 {
		t.Error("benchmark does not retain configured entities")
	}
}

func TestAuditBenchmarkPositiveControl(t *testing.T) {
	for _, withCamera := range []bool{false, true} {
		s := newScenarioWithSeed(t, 4316250)
		p := s.addPlayer()
		s.setPlayerPosition(p, physics.Vector2{})
		if !withCamera {
			s.gameField("cameraViews").Clear()
		}
		for i := 0; i < 100; i++ {
			pos := physics.Vector2{X: float64(i), Y: float64(i * 2)}
			s.placeMovingAsteroid(fmt.Sprintf("asteroid-%d", i), pos, physics.Vector2{X: 1, Y: -1}, 2)
			s.placeBullet(fmt.Sprintf("bullet-%d", i), p, pos, physics.Vector2{X: 2})
		}
		s.control.SetWorldFrozen(true)
		s.step(auditTick)
		allocs := testing.AllocsPerRun(100, func() { s.step(auditTick) })
		counts := s.game.RuntimeEntityCounts()
		t.Logf("camera=%t counts=(%d,%d) mean allocations/tick=%.0f", withCamera, counts.Asteroids, counts.Projectiles, allocs)
		if withCamera && (counts.Asteroids != 100 || counts.Projectiles != 100) {
			t.Fatal("positive control invalid")
		}
	}
}
```

</details>

<details>
<summary>sync_audit_test.go — 4 server and packet generation tests</summary>

<!-- audit-source go-sync -->
```go
package protocoltests

import (
	"encoding/json"
	"github.com/Lokee86/space-rocks/services/game-server/internal/game"
	"github.com/Lokee86/space-rocks/services/game-server/internal/game/physics"
	"github.com/Lokee86/space-rocks/services/game-server/internal/game/runtime"
	rt "github.com/Lokee86/space-rocks/services/game-server/internal/protocol/realtime"
	"os"
	"path/filepath"
	"testing"
)

func TestAuditMovementRecovery(t *testing.T) {
	var frames []json.RawMessage
	const p = "player-2"
	const self = "player-1"
	s := rt.NewRealtimeSessionState(self, "match-1")
	snap := game.GameplayPresentationSnapshot{
		SelfID: self, Lives: 3, ServerSentMsec: 10000,
		Players:         map[string]runtime.ShipState{self: {ID: self, ShipType: "v_wing", X: 120, Y: 200, Health: 5}},
		PlayerSessions:  map[string]game.PlayerSessionState{self: {ID: self, ShipType: "v_wing", Lives: 3, PrimaryWeaponID: "basic_cannon", PrimaryAmmoPolicy: "infinite"}, p: {ID: p, ShipType: "v_wing", Lives: 3, PrimaryWeaponID: "basic_cannon", PrimaryAmmoPolicy: "infinite"}},
		PlayerLifecycle: map[string]string{p: "active", self: "active"},
	}
	received := map[string]any{}
	shipPackets, subsequent, repairs := 0, 0, 0
	for i := 0; i < 65; i++ {
		snap.ServerSentMsec += 16
		sh := runtime.ShipState{ID: p, ShipType: "v_wing", X: 100 + float64(i), Y: 100, Health: 5}
		if i == 1 {
			sh.Thrusting = true
			sh.Rotation = 0.75
		}
		if i >= 2 {
			sh.Rotation = 1.0
		}
		snap.Players[p] = sh
		result, err := rt.BuildActiveRealtimeResult(snap, s)
		if err != nil {
			t.Fatal(err)
		}
		s = result.SessionState
		for _, e := range result.EncodedLanePackets {
			frames = append(frames, json.RawMessage(e.Encoded))
			rt.CommitSuccessfulCandidate(&s, e.Candidate)
			if e.Candidate.PacketFamily() != rt.PacketFamilyShipDelta {
				if i > 0 {
					t.Logf("other packet tick=%d %s", i, e.Encoded)
				}
				continue
			}
			shipPackets++
			pkt := e.Candidate.Payload.(rt.ShipWireDeltaPacket)
			if i < 4 || i == 64 {
				t.Logf("tick=%d delivered=%t %s", i, i != 2, e.Encoded)
			}
			if i == 2 {
				continue
			}
			for _, u := range pkt.ShipUpdates {
				if i > 2 {
					subsequent++
					if _, ok := u["rotation"]; ok {
						repairs++
					}
				}
				for k, v := range u {
					received[k] = v
				}
			}
		}
	}
	saveAuditFrames(t, "movement.json", frames)
	t.Logf("ship packets=%d subsequent=%d subsequentRotationFields=%d receiver=%v serverRotation=1.0 serverThrust=false", shipPackets, subsequent, repairs, received)
	if shipPackets != 64 || subsequent != 62 {
		t.Fatalf("simulation setup differs: packets=%d subsequent=%d", shipPackets, subsequent)
	}
	if received["thrusting"] != false {
		t.Logf("newer ship updates left stale thrusting; latest received state %v", received)
	}
}

func TestAuditSpectateInterest(t *testing.T) {
	var frames, targetFrames []json.RawMessage
	g := game.NewWithSeed(314)
	control := game.NewControl(g)
	first, second := g.AddPlayer(), g.AddPlayer()
	config := runtime.DefaultCameraConfig()
	if !control.SpawnPlayerShip(first, physics.Vector2{X: 300, Y: 200}, config) || !control.SpawnPlayerShip(second, physics.Vector2{X: 4800, Y: 3200}, config) {
		t.Fatal("setup")
	}
	control.SetPlayerLives(first, 1)
	control.ApplyPlayerDefeat(second, first)
	for i := 0; i < 35; i++ {
		g.Step(1.0 / 60.0)
	}
	state := rt.NewRealtimeSessionState(first, "match-2")
	normal, err := rt.BuildActiveRealtimeResultForGameView(g, first, "", state)
	if err != nil {
		t.Fatal(err)
	}
	t.Logf("no target: detailed ships=%v lifecycle=%v locators=%v", normal.Snapshot.Players, normal.Snapshot.PlayerLifecycle, normal.Snapshot.PlayerLocators)
	state = normal.SessionState
	for _, e := range normal.EncodedLanePackets {
		frames = append(frames, json.RawMessage(e.Encoded))
		rt.CommitSuccessfulCandidate(&state, e.Candidate)
		if e.Candidate.PacketFamily() == rt.PacketFamilySessionFull || e.Candidate.PacketFamily() == rt.PacketFamilyPlayerLocator {
			t.Logf("packet=%s", e.Encoded)
		}
	}
	if normal.Snapshot.PlayerLifecycle[first] != "eliminated" || normal.Snapshot.PlayerLifecycle[second] != "active" || len(normal.Snapshot.Players) != 0 {
		t.Fatal("setup: expected remote active, local eliminated, no nearby ship")
	}
	for i := 0; i < 12; i++ {
		normal, err = rt.BuildActiveRealtimeResultForGameView(g, first, "", state)
		if err != nil {
			t.Fatal(err)
		}
		state = normal.SessionState
		for _, e := range normal.EncodedLanePackets {
			rt.CommitSuccessfulCandidate(&state, e.Candidate)
			if e.Candidate.PacketFamily() == rt.PacketFamilyPlayerLocator {
				t.Logf("locator=%s", e.Encoded)
				frames = append(frames, json.RawMessage(e.Encoded))
			}
		}
	}
	saveAuditFrames(t, "spectate.json", frames)
	targeted, err := rt.BuildActiveRealtimeResultForGameView(g, first, second, state)
	if err != nil {
		t.Fatal(err)
	}
	if _, ok := targeted.Snapshot.Players[second]; !ok {
		t.Fatal("selected remote never added")
	}
	t.Logf("selected %s: detailed ships=%v", second, targeted.Snapshot.Players)
	for _, e := range targeted.EncodedLanePackets {
		targetFrames = append(targetFrames, json.RawMessage(e.Encoded))
		if e.Candidate.Lane() == rt.LaneShipsLifecycle {
			t.Logf("packet=%s", e.Encoded)
		}
	}

	saveAuditFrames(t, "spectate_target.json", targetFrames)
}

func saveAuditFrames(t *testing.T, name string, frames []json.RawMessage) {
	t.Helper()
	data, err := json.Marshal(frames)
	if err != nil {
		t.Fatal(err)
	}
	dir := os.Getenv("AUDIT_PROBE_DIR")
	if dir == "" {
		t.Fatal("no scratch")
	}
	if err := os.WriteFile(filepath.Join(dir, name), data, 0600); err != nil {
		t.Fatal(err)
	}
}

func TestAuditRespawnTimeline(t *testing.T) {
	g := game.NewWithSeed(314)
	control := game.NewControl(g)
	first, second := g.AddPlayer(), g.AddPlayer()
	state := rt.NewRealtimeSessionState(first, "match-3")
	record := func(name string) {
		result, err := rt.BuildActiveRealtimeResultForGameView(g, first, "", state)
		if err != nil {
			t.Fatal(err)
		}
		state = result.SessionState
		var frames []json.RawMessage
		for _, e := range result.EncodedLanePackets {
			rt.CommitSuccessfulCandidate(&state, e.Candidate)
			frames = append(frames, json.RawMessage(e.Encoded))
			if e.Candidate.Lane() == rt.LaneSession || e.Candidate.Lane() == rt.LaneEvent {
				t.Logf("%s payload=%s", name, e.Encoded)
			}
			if e.Candidate.Lane() == rt.LaneEvent {
				g.DrainPendingPresentationEvents(first, result.EventBatchEventIDs...)
			}
		}
		t.Logf("stage=%s state=%s lives=%d cooldown=%g packets=%d", name, result.Snapshot.PlayerLifecycle[first], result.Snapshot.Lives, result.Snapshot.PlayerSessions[first].RespawnCooldown, len(frames))
		saveAuditFrames(t, "d"+name+".json", frames)
	}
	record("before")
	control.ApplyPlayerDefeat(second, first)
	record("death")
	for i := 0; i < 181; i++ {
		g.Step(1.0 / 60.0)
	}
	record("ready")
	g.Step(1.0 / 60.0)
	for i := 0; i < 11; i++ {
		g.Step(1.0 / 60.0)
	}
	record("later")
	snap := g.GameplayPresentationSnapshot(first)
	if snap.PlayerSessions[first].RespawnCooldown != 0 || snap.PlayerLifecycle[first] != "pending_respawn" {
		t.Fatal("expected live respawn window")
	}
	g.HandlePacket(first, game.ClientPacket{Type: game.PacketTypeRespawn})
	g.Step(1.0 / 60.0)
	if g.GameplayPresentationSnapshot(first).PlayerLifecycle[first] != "active" {
		t.Fatal("expected server to accept respawn now")
	}
	t.Log("ordinary respawn command accepted on server")
}

func TestAuditReadyAt181(t *testing.T) {
	g := game.NewWithSeed(314)
	control := game.NewControl(g)
	first, second := g.AddPlayer(), g.AddPlayer()
	control.ApplyPlayerDefeat(second, first)
	for i := 0; i < 181; i++ {
		g.Step(1.0 / 60.0)
	}
	snap := g.GameplayPresentationSnapshot(first)
	if snap.PlayerSessions[first].RespawnCooldown != 0 || snap.PlayerLifecycle[first] != "pending_respawn" {
		t.Fatal("expected live respawn window")
	}
	g.HandlePacket(first, game.ClientPacket{Type: game.PacketTypeRespawn})
	g.Step(1.0 / 60.0)
	if g.GameplayPresentationSnapshot(first).PlayerLifecycle[first] != "active" {
		t.Fatal("expected server to accept respawn")
	}
	t.Log("ordinary respawn issued immediately after step 181 accepted")
}
```

</details>

<details>
<summary>store_audit_test.go — 1 isolated SQLite and guest test</summary>

<!-- audit-source go-store -->
```go
package protocoltests

import (
	pd "github.com/Lokee86/space-rocks/player-data/playerdata"
	db "github.com/Lokee86/space-rocks/player-data/playerdata/embeddedsqlite"
	p "github.com/Lokee86/space-rocks/player-data/protocol"
	mr "github.com/Lokee86/space-rocks/services/game-server/internal/matchreporting"
	gamepd "github.com/Lokee86/space-rocks/services/game-server/internal/playerdata"
	"path/filepath"
	"testing"
)

type localAuditSink struct{ *pd.Runtime }

func (s localAuditSink) HandlePlayerDataCommand(payload []byte) ([]byte, error) {
	return s.Handle(payload)
}

func TestAuditLocalResults(t *testing.T) {
	file := filepath.Join(t.TempDir(), "synthetic-test.db")
	must := func(err error) {
		t.Helper()
		if err != nil {
			t.Fatal(err)
		}
	}
	var store *db.Store
	var r *pd.Runtime
	var reporter *mr.RuntimeReporter
	open := func() {
		var err error
		store, err = db.New(db.Config{Path: file})
		must(err)
		must(store.InitSchema())
		r, err = pd.NewRuntime(pd.Config{Store: pd.NewStoreRouter(nil, store, pd.NewGuestMemoryStore())})
		must(err)
		reporter, err = mr.NewRuntimeReporter(localAuditSink{r})
		must(err)
	}
	open()
	g := p.PlayerDataIdentity{IdentityKind: pd.IdentityKindGuest}
	a := p.PlayerDataIdentity{IdentityKind: pd.IdentityKindLocalProfile, LocalProfileID: "00000000-0000-4000-8000-000000000005"}
	b := p.PlayerDataIdentity{IdentityKind: pd.IdentityKindLocalProfile, LocalProfileID: "00000000-0000-4000-8000-000000000006"}
	check := func(pilot p.PlayerDataIdentity, want p.PlayerDataStats) {
		t.Helper()
		got, ok, err := r.LoadStats(pilot)
		must(err)
		if !ok || got != want {
			t.Fatalf("got %+v want %+v", got, want)
		}
		t.Logf("%s/%s %+v", pilot.IdentityKind, pilot.LocalProfileID, got)
	}
	report := func(matchID string, pilot p.PlayerDataIdentity, score, deaths int) {
		s := gamepd.BuildMatchResultSummary(matchID, gamepd.MatchModeSinglePlayer, []gamepd.PlayerMatchSummary{
			{GamePlayerID: "p1", LocalProfileID: pilot.LocalProfileID, Score: score, ShipDeaths: deaths},
			{GamePlayerID: "p2", IsBot: true, Score: 900, ShipDeaths: 7},
		})
		s.TraceID = "00000000-0000-4000-8000-000000000001"
		if got := mr.BuildRecordMatchResultCommands(s); len(got) != 1 || got[0].Identity != pilot || got[0].Won {
			t.Fatal("unexpected command map")
		}
		must(reporter.ReportMatchResult(s))
		must(reporter.ReportMatchResult(s))
	}
	report("00000000-0000-4000-8000-000000000002", g, 100, 3)
	guest := p.PlayerDataStats{GamesPlayed: 1, TotalScore: 100, HighScore: 100, ShipDeaths: 3}
	check(g, guest)
	seed, err := r.LocalProfileSeedStats(true)
	must(err)
	if seed != guest {
		t.Fatal("guest seed mismatch")
	}
	_, err = r.CreateLocalProfile(a.LocalProfileID, "Alpha", seed)
	must(err)
	blank, err := r.LocalProfileSeedStats(false)
	must(err)
	if blank != (p.PlayerDataStats{}) {
		t.Fatal("unexpected seed")
	}
	_, err = r.CreateLocalProfile(b.LocalProfileID, "Beta", blank)
	must(err)
	_, err = r.SetDefaultLocalProfile(a.IdentityKind, a.LocalProfileID)
	must(err)
	report("00000000-0000-4000-8000-000000000003", a, 70, 2)
	report("00000000-0000-4000-8000-000000000004", b, 150, 1)
	_, err = r.UpdateLocalProfileDisplayName(a.LocalProfileID, "Gamma")
	must(err)
	aStats := p.PlayerDataStats{GamesPlayed: 2, TotalScore: 170, HighScore: 100, ShipDeaths: 5}
	bStats := p.PlayerDataStats{GamesPlayed: 1, TotalScore: 150, HighScore: 150, ShipDeaths: 1}
	check(a, aStats)
	check(b, bStats)
	check(g, guest)
	must(store.Close())
	open()
	defer store.Close()
	report("00000000-0000-4000-8000-000000000003", a, 70, 2)
	curr, err := r.GetDefaultLocalProfile()
	must(err)
	if curr.LocalProfileID != a.LocalProfileID || curr.DisplayName != "Gamma" {
		t.Fatalf("default lost %+v", curr)
	}
	check(a, aStats)
	check(b, bStats)
	check(g, p.PlayerDataStats{})
	must(r.DeleteLocalProfile(a.LocalProfileID))
	curr, err = r.GetDefaultLocalProfile()
	must(err)
	if curr.IdentityKind != g.IdentityKind || curr.LocalProfileID != "" {
		t.Fatalf("default stale %+v", curr)
	}
	check(b, bStats)
}
```

</details>

<details>
<summary>sync.gd — Ship deltas and the spectate menu</summary>

<!-- audit-source gd-sync -->
```gdscript
extends SceneTree

const Pipeline = preload("res://scripts/networking/realtime/realtime_packet_pipeline.gd")
const MenuScene = preload("res://scenes/ui/dialogs/game_menu.tscn")
const Constants = preload("res://scripts/generated/constants/constants.gd")
const PacketCodec = preload("res://scripts/networking/packets/packet_codec.gd")
var ProbeRoot = OS.get_environment("AUDIT_PROBE_DIR").replace("\\", "/") + "/"

class ProbeView:
    extends RefCounted
    var focused: Array = []
    func set_view_target_player(_id: String) -> void:
        pass
    func focus_camera_on_player(id: String) -> bool:
        focused.append(id)
        return false

class ProbeConnection:
    extends RefCounted
    var packets: Array = []
    func send_packet(packet: Dictionary, _trace := "") -> void:
        packets.append(packet)

func _initialize():
    call_deferred("_probe")

func read_packets(filename: String) -> Array:
    var result: Array = JSON.parse_string(FileAccess.get_file_as_string(ProbeRoot+filename))
    return result

func _probe() -> void:
    var packets := read_packets("movement.json")
    for loss in [false,true]:
        var p = Pipeline.new()
        p.begin_match("match-1")
        for packet in packets:
            if loss and packet.t=="spd" and packet.q==2:
                continue
            p.apply_packet(packet)
        var presented = p.get_presentation_state()
        var records = presented.world_lane_state.ships
        print("AUDIT movement loss=",loss," ready=",p.is_gameplay_ready()," last_seq=",presented.world_lane_state.latest_ship_delta_sequence," ship=",records.get("player-2",{}))
    var pipe = Pipeline.new()
    pipe.begin_match("match-2")
    var state = SpectateMenuState.new()
    var sf = SpectateSessionFlow.new()
    sf.configure(null,null,state)
    var composition = GameplayComposition.new()
    composition.spectate_session_flow = sf
    var bridge = PresentationBridge.new()
    var adapter = PresentationAdapter.new()
    bridge.configure(pipe,adapter,composition,Callable())
    bridge.activate()
    pipe.gameplay_packet_applied.connect(bridge.handle_gameplay_packet)
    var game_menu = MenuScene.instantiate()
    root.add_child(game_menu)
    await process_frame
    var spec = GameplaySpectateFlow.new()
    var view := ProbeView.new()
    var con := ProbeConnection.new()
    spec.configure(null, state, view, con)
    for filename in ["spectate.json","spectate_target.json"]:
        for packet in read_packets(filename):
            pipe.apply_packet(packet)
        var flushed = bridge.flush_pending()
        var locators = pipe.get_presentation_state().player_locator_state.player_locators
        game_menu.configure_for_state(Constants.SESSION_MODE_MULTIPLAYER,true,"InGame",state.has_spectate_targets())
        spec.begin_spectating()
        print("AUDIT spectate ",filename," ready=",pipe.is_gameplay_ready()," flushed=",flushed," self=",state.self_id," detail=",state.world_ships.keys()," lifecycle=",state.player_lifecycle," locators=",locators.keys()," targets=",state.spectate_target_ids()," action=",game_menu.primary_action," disabled=",game_menu.primary_action_button.disabled," sent=",con.packets)
    game_menu.queue_free()
    await process_frame
    print("AUDIT completed")
    quit()
```

</details>

<details>
<summary>follow.gd — Spectate with HUD, indicators and camera</summary>

<!-- audit-source gd-follow -->
```gdscript
extends SceneTree

const Pipeline = preload("res://scripts/networking/realtime/realtime_packet_pipeline.gd")
const PlayerScene = preload("res://scenes/player.tscn")
const HudScene = preload("res://scenes/ui/hud.tscn")
const Constants = preload("res://scripts/generated/constants/constants.gd")
var ProbeRoot = OS.get_environment("AUDIT_PROBE_DIR").replace("\\", "/") + "/"

class ProbeConnection:
    extends RefCounted
    var packets: Array = []
    func send_packet(packet: Dictionary, _trace := "") -> void:
        packets.append(packet)

func _initialize():
    call_deferred("_probe")

func read_packets(filename: String) -> Array:
    return JSON.parse_string(FileAccess.get_file_as_string(ProbeRoot+filename))

func _probe() -> void:
    var owner = Node2D.new()
    root.add_child(owner)
    var player = PlayerScene.instantiate()
    var hud = HudScene.instantiate()
    var anchor = Node2D.new()
    var bullets = Node2D.new()
    var asteroids = Node2D.new()
    var pickups = Node2D.new()
    for child in [player,hud,anchor,bullets,asteroids,pickups]:
        owner.add_child(child)
    await process_frame
    var world = WorldSync.new()
    world.configure(owner,player,anchor,bullets,asteroids,pickups)
    var away = ProbeConnection.new()
    var ctx = ClientSessionContext.new()
    ctx.active_mode = Constants.SESSION_MODE_MULTIPLAYER
    var menuflow = GameplayMenuFlow.new()
    menuflow.configure(hud,away,player,ctx)
    menuflow.configure_room_state_provider(func(): return "InGame")
    var hudflow = GameplayHudFlow.new()
    hudflow.configure(hud)
    var matchend = MatchEndFlow.new()
    matchend.configure(hudflow,menuflow,ctx)
    var local = GameplayLocalLifecycleFlow.new()
    local.configure(world,null,hudflow,matchend,player)
    var pipe = Pipeline.new()
    pipe.begin_match("match-2")
    var state = SpectateMenuState.new()
    var sf = SpectateSessionFlow.new()
    sf.configure(menuflow,null,state)
    var composition = GameplayComposition.new()
    composition.spectate_session_flow = sf
    composition.world_sync = world
    composition.gameplay_hud_flow = hudflow
    composition.gameplay_menu_flow = menuflow
    var bridge = PresentationBridge.new()
    var adapter = PresentationAdapter.new()
    bridge.configure(pipe,adapter,composition,Callable())
    bridge.activate()
    pipe.gameplay_packet_applied.connect(bridge.handle_gameplay_packet)
    var spec = GameplaySpectateContext.new()
    spec.configure(menuflow,state,world,away)
    var inputflow = GameplayInputContext.new()
    inputflow.configure_spectate_routes(Callable(spec, "request_open_spectate_menu"),Callable(spec, "request_cycle_target"))
    for filename in ["spectate.json","spectate_target.json"]:
        for packet in read_packets(filename):
            pipe.apply_packet(packet)
        var flushed = bridge.flush_pending()
        var present = pipe.get_presentation_state()
        local.apply_lane_state(present.world_lane_state,present.session_lane_state,present.overlay_lane_state.self_id)
        var button = menuflow.game_menu.primary_action_button
        if not button.disabled:
            button.pressed.emit()
        else:
            Input.action_press("SwitchCamera")
            inputflow.process(true)
            Input.action_release("SwitchCamera")
        spec.process()
        world.apply_world_lane_state(present.world_lane_state)
        world.interpolate(1.0/60.0)
        print("AUDIT in-game ",filename," flushed=",flushed," active remote indicators=",world.get_remote_player_indicator_positions()," eliminated=",hudflow.is_game_over," action=",menuflow.game_menu.primary_action," disabled=",button.disabled," sent=",away.packets," rendered=",world.remote_player_nodes().keys()," anchor_target=",world.get_view_target_player_id()," anchor_server=",world.player_render_api.server_position())
    world.reset()
    owner.queue_free()
    await process_frame
    print("AUDIT completed")
    quit()
```

</details>

<details>
<summary>respawn.gd — Normal, same-frame and delayed death presentation</summary>

<!-- audit-source gd-respawn -->
```gdscript
extends SceneTree

const Pipeline = preload("res://scripts/networking/realtime/realtime_packet_pipeline.gd")
const HudScene = preload("res://scenes/ui/hud.tscn")
var ProbeRoot = OS.get_environment("AUDIT_PROBE_DIR").replace("\\", "/") + "/"

class ProbeConnection:
    extends RefCounted
    var sent := 0
    func send_respawn_request() -> void:
        sent += 1

class Composition extends GameplayComposition:
    var local_ref
    var event_ref
    func get_event_lifecycle_flow():
        return event_ref
    func get_local_lifecycle_flow():
        return local_ref

func _initialize():
    call_deferred("_probe")

func read_packets(filename: String) -> Array:
    return JSON.parse_string(FileAccess.get_file_as_string(ProbeRoot+filename))

func _probe():
    for mode in ["normal", "same_frame", "delayed_event"]:
        var owner = Node2D.new()
        root.add_child(owner)
        var hud = HudScene.instantiate()
        owner.add_child(hud)
        await process_frame
        var con = ProbeConnection.new()
        var flow = GameplayHudFlow.new()
        flow.configure(hud)
        var respawn = GameplayRespawnFlow.new()
        respawn.configure(con,flow)
        var local = GameplayLocalLifecycleFlow.new()
        local.configure(null,respawn,flow,null,null)
        var events = GameplayEventLifecycleFlow.new()
        events.configure(owner, hud, flow, null, null, func(pos): return pos)
        var pipe = Pipeline.new()
        pipe.begin_match("match-3")
        var composition = Composition.new()
        composition.gameplay_hud_flow = flow
        composition.local_ref = local
        composition.event_ref = events
        var bridge = PresentationBridge.new()
        bridge.configure(pipe,PresentationAdapter.new(),composition,Callable())
        bridge.activate()
        pipe.gameplay_packet_applied.connect(bridge.handle_gameplay_packet)
        var saved_event = null
        for stage in ["before","death","ready","later"]:
            for packet in read_packets("d"+stage+".json"):
                if packet.t=="eb" and mode=="delayed_event":
                    saved_event = packet
                else:
                    pipe.apply_packet(packet)
            if stage=="death" and mode=="same_frame":
                continue
            var flushed = bridge.flush_pending()
            if stage=="ready" and mode=="delayed_event":
                print("AUDIT before late event can_request=",flow.can_request_respawn())
                pipe.apply_packet(saved_event)
                bridge.flush_pending()
            if stage=="later":
                flow.update(0.20)
                respawn.request_respawn(pipe.is_gameplay_ready())
            var lane = pipe.get_presentation_state().session_lane_state
            print("AUDIT ",mode," stage=",stage," flush=",flushed," status=",lane.player_lifecycle["player-1"].status," authoritative_ms=",lane.player_sessions["player-1"].respawn_cooldown," hud_sec=",flow.respawn_countdown_remaining," can_request=",flow.can_request_respawn()," requests_sent=",con.sent)
        owner.queue_free()
        await process_frame
    print("AUDIT completed")
    quit()
```

</details>

<details>
<summary>play.py — Windows loopback runner with a timed local default reply</summary>

<!-- audit-source py-live -->
```python
import json, os, socket, subprocess, sys, time, pathlib, urllib.request, threading
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
root=pathlib.Path(__file__).resolve().parent
preset=sys.argv[1]
seed=sys.argv[2]
assert preset in ['deathmatch','team_deathmatch','score_attack','arcade_survival'] and seed.isdecimal()
base=root/('local-'+preset+'-'+seed+'-'+str(time.time_ns()))
base.mkdir()
app=base/'app'
app.mkdir()
with socket.socket() as sock:
    sock.bind(('127.0.0.1',0))
    port=str(sock.getsockname()[1])
addr='127.0.0.1:'+port
http='http://'+addr
ws='ws://'+addr+'/ws'
env={k:v for k,v in os.environ.items() if k.upper() in ('SYSTEMROOT','WINDIR','PATH','COMSPEC','TEMP','TMP','PATHEXT','PROGRAMFILES','PROGRAMDATA','NUMBER_OF_PROCESSORS')}
env.update(APPDATA=str(app),LOCALAPPDATA=str(app),USERPROFILE=str(app),SPACE_ROCKS_LOCAL_SERVER_PORT=port,SPACE_ROCKS_RUNTIME_SCENARIO_SEED=seed,SPACE_ROCKS_SINGLE_PLAYER_WS_URL=ws,SPACE_ROCKS_PLAYER_DATA_API_BASE_URL=http,SPACE_ROCKS_RAILS_API_BASE_URL=http,SPACE_ROCKS_MULTIPLAYER_WS_URL=ws,AUDIT_PRESET=preset)
opener=urllib.request.build_opener(urllib.request.ProxyHandler({}))
def request(path,method="GET",data=None):
    req=urllib.request.Request(http+path,data=json.dumps(data).encode() if data!=None else None,method=method,headers={'Content-Type':'application/json'})
    with opener.open(req,timeout=2) as resp:
        raw=resp.read()
        return json.loads(raw) if path!='/health' else True
def run_server(phase):
    with (base/(phase+'.log')).open('wb') as logs:
        p=subprocess.Popen([str(root/'game-server.exe')],cwd=base,env=env,stdout=logs,stderr=logs,creationflags=subprocess.CREATE_NO_WINDOW)
    for _ in range(65):
        if p.poll()!=None: raise RuntimeError(('server exit',p.returncode))
        try:
            if request('/health'): return p
        except OSError: time.sleep(0.1)
    p.terminate()
    p.wait(5)
    raise TimeoutError('server startup')
def shutdown(p):
    if p.poll()==None: p.terminate()
    p.wait(10)
def stats():
    return request('/api/player-data/profile','POST',dict(play_mode='single_player',identity_kind='local_profile',local_profile_id=pid))['profile']['stats']
def output(s):
    print(s,flush=True)
    with (base/'results.txt').open('a',encoding='utf8') as f:print(s,file=f)
output('Scenario '+base.name)
server=run_server('game')
try:
    path='/api/player-data/local-profiles'
    pid=request(path,'POST',dict(display_name='TestPilot',seed_from_guest_stats=False))['profile']['local_profile_id']
    request(path+'/default','PUT',dict(identity_kind='local_profile',local_profile_id=pid))
    output('Before '+str(stats()))
    delay=float(sys.argv[3]) if len(sys.argv)>3 else 1.5
    saved=request(path+'/default')
    class LocalPilotFixture(BaseHTTPRequestHandler):
        def log_message(self,*a): pass
        def do_GET(self):
            if self.path!=path+'/default': self.send_error(404);return
            body=json.dumps(saved).encode()
            time.sleep(delay)
            self.send_response(200)
            self.send_header("Content-Type","application/json")
            self.send_header("Content-Length",str(len(body)))
            self.end_headers()
            try: self.wfile.write(body)
            except OSError:pass
    stub=ThreadingHTTPServer(('127.0.0.1',0),LocalPilotFixture)
    threading.Thread(target=stub.serve_forever,daemon=True).start()
    env['SPACE_ROCKS_PLAYER_DATA_API_BASE_URL']='http://127.0.0.1:'+str(stub.server_port)
    output('Saved local pilot reply delay '+str(delay))
    params=[str(root/'engine'/'Godot_v4.6.3-stable_win64.exe'),'--path',str(root/'client'),'--headless','--max-fps','60','--quit-after','3200','--log-file',str(base/'client.log'),'-s','res://audit_play.gd']
    with (base/'console.log').open('wb') as console:
        run=subprocess.run(params,cwd=base,env=env,stdout=console,stderr=console,timeout=65,creationflags=subprocess.CREATE_NO_WINDOW)
    output('Client exit '+str(run.returncode))
    for line in (base/'client.log').read_text(encoding='utf8',errors='replace').splitlines():
        if line.startswith(('AUDIT','SCRIPT ERROR','ERROR: Failed to load')):output(line[:310])
    time.sleep(.25)
    after=stats()
    output('After '+str(after))
    output('Guest after '+str(request('/api/player-data/profile','POST',dict(play_mode='single_player',identity_kind='guest',local_profile_id=''))['profile']['stats']))
    stub.shutdown();stub.server_close()
finally:shutdown(server)
server=run_server('restart')
try:
    restarted=stats()
    output('Restart '+str(restarted)+' same default '+str(request(path+'/default')['default_profile']['local_profile_id']==pid))
    output('Guest after restart '+str(request('/api/player-data/profile','POST',dict(play_mode='single_player',identity_kind='guest',local_profile_id=''))['profile']['stats']))
    assert after==restarted
finally:shutdown(server)
sys.exit(run.returncode)

```

</details>

<details>
<summary>audit_play.gd — Godot main scene and menu automation</summary>

<!-- audit-source gd-live -->
```gdscript
extends SceneTree
var snapshots := []
var last_key := ""
var ready_seen := false
var local_player := ""
var max_asteroids := 0
var max_bullets := 0

func _initialize():
    call_deferred("_run")

func _snapshot(p):
    local_player = str(p.get("local_player_id",""))
    var state = p.get("room_state","")
    var key = str(state) + str(p.get("current_match_id",""))
    if key == last_key:
        return
    last_key = key
    var slim = [state, p.get("preset_id",""), p.get("max_players",0),p.get("target_kills",0),p.get("members",[]).size()]
    snapshots.append(slim)
    print("AUDIT SNAPSHOT state/preset/capacity/target/roster ", slim)

func _run():
    var main_scene = ProjectSettings.get_setting("application/run/main_scene")
    print("AUDIT LOADING ",main_scene)
    var load_status = change_scene_to_file(main_scene)
    if load_status != OK:
        print("AUDIT SCENE ERROR ",load_status)
        quit(1)
        return
    await scene_changed
    await process_frame
    var app = current_scene
    var link = app.session_boot_controller.get_connection_service()
    link.room_snapshot_received.connect(_snapshot)
    var solo = app.get_node("%MainMenu").get_node("%SinglePlayerButton")
    print("AUDIT MENU visible=",solo.is_visible_in_tree()," enabled=",not solo.disabled)
    solo.pressed.emit()
    await create_timer(0.4).timeout
    var pre = app.get_node("UserInterface/PregameMenu")
    print("AUDIT PREGAME ", pre.get_node("%ModeLabel").text, " profile=",app.menu_flow_controller.get_single_player_context().get("identity_kind",""))
    var menu_button = pre.get_node("%EndlessCreateButton")
    print("AUDIT NEW enabled=",not menu_button.disabled, " visible=",menu_button.is_visible_in_tree())
    if menu_button.disabled or not menu_button.is_visible_in_tree():
        quit(6)
        return
    menu_button.pressed.emit()
    await process_frame
    var setup = pre.find_child("MultiplayerRoomSetupReadout", true, false)
    var mode = setup.get_node("%GameModeSelect")
    var preset = OS.get_environment("AUDIT_PRESET")
    mode.select_value(preset)
    mode.item_selected.emit(mode.selected)
    if preset == "team_deathmatch":
        setup.get_node("%TeamCountSelect").select_value(2)
    if preset in ["deathmatch", "team_deathmatch"]:
        setup.get_node("%MaxPlayersSelect").select_value(2)
        setup.get_node("%TargetScoreSelect").select_value(10)
    if preset == "score_attack":
        var target = setup.get_node("%TargetScoreSelect")
        target.select_value("custom")
        target.item_selected.emit(target.selected)
        var textfield = setup.get_node("%CustomTargetScoreInput")
        textfield.text="40"
        textfield.text_changed.emit(textfield.text)
    print("AUDIT SETUP ",JSON.stringify(setup.current_config()))
    if setup.get_node("%CreateButton").disabled:
        print("AUDIT DISABLED")
        quit(2)
        return
    await create_timer(0.3).timeout
    print("AUDIT START enabled=",not setup.get_node("%CreateButton").disabled," visible=",setup.get_node("%CreateButton").is_visible_in_tree(), " selected=",app.menu_flow_controller.get_single_player_context().get("identity_kind",""))
    if setup.get_node("%CreateButton").disabled or not setup.get_node("%CreateButton").is_visible_in_tree():
        quit(7)
        return
    setup.get_node("%CreateButton").pressed.emit()
    var room = app.room_session_controller
    var comp = app.gameplay_session_controller.gameplay_composition
    var runtime = comp.gameplay_shell_flow
    var limit = Time.get_ticks_msec()+31000
    while Time.get_ticks_msec()<limit and room.current_room_state()!="GameOver":
        await create_timer(0.07).timeout
        if runtime.has_received_lane_baselines_synced and not ready_seen:
            ready_seen = true
            print("AUDIT BASELINES SYNCED")
            var life_text = app.find_child("LivesCount",true,false)
            if life_text != null:
                print("AUDIT HUD lives=",life_text.text, " visible=",life_text.is_visible_in_tree())
            Input.action_press("PrimaryFire")
            if preset == "score_attack":
                Input.action_press("turn_right")
        var world = comp.world_sync.world_lane_state
        var count = world.asteroids.size() if world != null else 0
        max_asteroids = max(max_asteroids, count)
        if world != null:
            max_bullets = max(max_bullets,world.bullets.size())
    Input.action_release("PrimaryFire")
    Input.action_release("turn_right")
    print("AUDIT PEAK BULLETS ",max_bullets)
    print("AUDIT GAMEPLAY ready=",ready_seen, " peak visible asteroids=",max_asteroids, " state=",room.current_room_state())
    if room.current_room_state()!="GameOver":
        quit(3)
        return
    var result = room.current_match_result()
    for p in result.get("players",[]):
        print("AUDIT RESULT local=",p.get("game_player_id","")==local_player," score=",p.get("score",0)," deaths=",p.get("ship_deaths",0)," won=",p.get("won",false))
    var first_match = room.current_match_id()
    await create_timer(0.6).timeout
    var replay = app.find_child("LobbyReplayButton",true,false)
    if replay==null or not replay.is_visible_in_tree() or replay.disabled:
        print("AUDIT REPLAY UNAVAILABLE")
        quit(4)
        return
    replay.pressed.emit()
    var until = Time.get_ticks_msec()+8000
    while Time.get_ticks_msec()<until:
        await create_timer(0.1).timeout
        if room.current_match_id()!=first_match and room.current_room_state()=="InGame":
            print("AUDIT REPLAY ", snapshots.back())
            await create_timer(0.4).timeout
            quit(0)
            return
    print("AUDIT REPLAY TIMED OUT")
    quit(5)

```

</details>

## Related docs

- [Development index](./!INDEX.md)
- [Earlier documentation audit](./documentation-audit.md)
- [Behavioral contract matrix](./behavioral-contract-matrix.md)
- [Documentation coverage](./documentation-coverage.md)
- [Repository verification guidance](../agent/testing.md)
- [P4 implementation status at the audited commit](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/docs/planning/domains/gameplay/modes-and-match-rules.md#current-implementation-status)
- [Room lifecycle at the audited commit](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/docs/services/game-server/rooms/room-match-lifecycle.md)
- [Result reporting at the audited commit](https://github.com/Lokee86/space-rocks/blob/431625042dbdb1a884954cab6ec726413aa36e2b/docs/services/game-server/integrations/match-result-reporting.md)

## Notes

Preserve this document as a snapshot of the reviewed branch. Record any later verification with its own revision and evidence. The live implementation guides and test suites remain the authorities for current behavior.
