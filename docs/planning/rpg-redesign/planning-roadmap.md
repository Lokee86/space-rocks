---
author: brian
created: "2026-12-25"
document_id: 759f1f0d-2f29-4401-8da1-697bbca63c4b
document_type: general
policy_exempt: false
summary: Seven phases for designing a new action RPG in Rust and Bevy, drawing on selected Space Rocks concepts.
---
# Bevy action RPG planning roadmap

Parent index: [RPG Redesign](!INDEX.md)

## Purpose

Build a new multiplayer action RPG from scratch in Rust with Bevy. The [game design](phase-1-game-design.md) and the decisions recorded here carry forward. Continue Phase 4 where it left off.

Use Space Rocks as a design reference. For example, keep the distinction between a room, a match and its simulation, then design how Bevy runs that simulation. Links to the [original development roadmap](../development-roadmap.md), source code and service documentation explain where ideas came from. The new game has no requirement to port that code, reproduce its service layout or support its clients and saves.

## Overview

**Phase 1 complete — [Game design and scope](phase-1-game-design.md).** The [session examples](phase-1-game-design.md#session-design) illustrate the core loop. The [deferrals](phase-1-game-design.md#phase-1-outcome-and-deferrals) identify work for later phases.

**Phase 2 design — [World and simulation architecture](#phase-2--world-and-simulation-architecture).** The [architecture checks](#architecture-checks) cover transitions, recovery and performance assumptions to test.

**Phase 3 complete — [Persistence and data ownership](#phase-3--persistence-and-data-ownership).** See [data ownership](#data-ownership), [save timing](#save-timing-and-recovery) and [interrupted combat](#interrupted-combat).

**Current phase — [4. Gameplay systems](#phase-4--gameplay-systems).** Work through one consequential design question at a time. Keep proposals distinct from agreed rules.

The phases below describe the order of design decisions. Phase 7 turns those decisions into an implementation sequence. Revisit an earlier decision if a later constraint changes its cost or its effect on play.

## Phase 1 — Game design and scope

Use [one authored, node-based campaign](phase-1-game-design.md#campaign-structure) to demonstrate how player choices reshape a central conflict. Keep independent subplots outside the project scope. Unexpected developments may arise during play.

Describe a typical session from the player's perspective. Establish the core activity, the choices that make it interesting and the reason to return. Cover character creation and progression, solo and cooperative play, creating or joining a universe, flight, on-foot play, exploration, combat, trading and resource gathering. Define how adaptive narrative responds to player agency and where standalone arcade modes fit.

Give exploration a dedicated design pass. Describe what motivates a player to leave a known route, what they might discover in space or on foot and why the discovery matters. Check the loop against players who prefer to spend most of their time in either setting.

**Output.** A high-level design for the whole game with an example session, a repeatable gameplay loop and explicit deferrals. Compare the proposed flow with the [Space Rocks player experience plan](../domains/gameplay/player-experience-systems.md).

## Phase 2 — World and simulation architecture

### One room, one match, one simulation

A room runs one match at a time. Each match has one authoritative simulation, even when all eight players are on different maps. This preserves the [room and match lifecycle](../../services/game-server/rooms/room-match-lifecycle.md) as a design rule. Sectors and interiors are locations within that simulation.

| Scope | Responsibility |
| --- | --- |
| Universe save | Preserve the campaign world between sessions. Resolving the central conflict leaves the universe playable. |
| Room | Manage admission, membership, capacity, reconnects and shutdown. An Arcade or mission lobby can start another match after results. |
| Match | Apply the activity's rules to its roster and determine the outcome. A one-shot mission's world lasts for that run. |
| Simulation | Advance characters, ships, combat and events across all sectors and interiors. Vary the detail of updates by area within the same world state. |
| Client | Preload nearby content, show the current map and send input for the entity the player controls. |

Travel changes the player's location and sometimes the entity they control. The player keeps their room membership and match participation. An attack outside a station and an evacuation inside it use the same station health and destruction event.

### Universe session lifetime

Phase 1 separates [starting a private universe session](phase-1-game-design.md#guest-access-at-launch) from [playing in an active session](phase-1-game-design.md#shared-campaign-decisions). At launch, only the owning account can restart a private universe after the session ends. Any active player can make lasting campaign decisions. Independent access to an inactive private universe for selected friends remains a possible future feature.

Private universe sessions default to **Close with owner**. The owner can choose **Keep playing** before admitting guests. The server keeps the selection with the active room so it can apply the rule even if the owner's client disconnects without sending a leave request. The selection can differ between sessions. Public rooms have no player owner to trigger a departure rule.

| Session setting | Effect when the universe owner leaves |
| --- | --- |
| Keep playing | Guests can continue advancing the campaign. Reserve [one slot](#campaign-room-capacity) for the owning account and leave the owner role vacant until it returns. Save and end the session when the last player leaves. |
| Close with owner (default) | Save the shared progress and close the room for everyone. |

The original account keeps the universe in both cases. Limit the number of Private universes a hosted account can save. Choose the limit after measuring representative save sizes and hosting costs. Local Profiles have no game-imposed save count limit.

An owner can run only one Private universe at a time. A room running under **Keep playing** still counts while the owner is away. Check the owning account when starting or resuming a Private universe so that changing characters cannot bypass the limit.

Outside combat, **Leave** applies the selected rule immediately. During combat, follow the [combat exit rules](#disconnects-during-combat) before closing a room because the owner or last player left.

The private universe owner retains **End session for everyone** under either setting. If the owner is in combat, show the usual [combat exit warning](#disconnects-during-combat). On confirmation, stop new admissions. If the owner is fighting other players, defer shutdown until the owner's last active PvP engagement ends. Keep all current players in the session and let combat continue normally. A PvP flag alone or a fight between guests does not delay shutdown.

As soon as the owner has no active PvP engagements, remove guests safely and preserve all damage and deaths already incurred. If the owner is still fighting NPCs, apply the usual combat logout restrictions only to the owner. Their character stays vulnerable until the last engagement ends, the character dies or the normal timeout expires. Record the outcome, including any Hardcore retirement, then save and close the room. If the owner is out of combat, save and close immediately.

On an unexpected disconnect, give the owner the [same reconnect timeout](../domains/platform/multiplayer-session-and-lifecycle.md#later-active-reconnect-upgrade) as every other player. A successful reconnect cancels the pending departure. If the timeout expires, apply the session's departure rule once. Tune the common duration during playtesting. Keep [temporary gameplay transport loss](../domains/platform/multiplayer-session-and-lifecycle.md#gameplay-transport-loss-and-bounded-renegotiation) separate from leaving the room.

Check both settings using the [cooperative session](phase-1-game-design.md#cooperative-session). Leave the default unchanged and verify that an ordinary departure saves the universe and ends the session for everyone. Test a reconnect before expiry and a disconnect that times out. With Keep playing, verify that a guest can complete the handoff after the owner leaves. Repeat with the owner explicitly ending the session first. Reopen the save and verify that only actions completed before closure persist.

### Remote shutdown

The owning account can choose **End session for everyone** from the universe selection menu without rejoining its active private universe. Check ownership and the active session before applying the request. No character spawn or room slot is required. Use the [same shutdown rules](#universe-session-lifetime), including any remaining PvP or PvE restrictions on the owner's character. The room owner role stays vacant while the owner is away.

Test **Keep playing** with the owner absent and a guest still flying after the last station falls. Reject a shutdown request from the guest. Have the owner end the session from the menu. Verify that the guest exits safely, the saved universe still has no spawn point, the reserved slot is released and the owner can start another universe. A delayed repeat request must not close a newer session.

### Universe type and room access

A room takes its **Private** or **Public** designation from the universe running in it. **Open** and **Closed** describe admission independently. All joins still follow the normal capacity, compatibility and ban checks.

| Room type | Open access | Closed access | In-room owner permissions |
| --- | --- | --- | --- |
| Private | Anyone eligible can join the private universe. | A password or invitation is required. | Only the universe owner while present. |
| Public | Anyone eligible can join the public universe. | A password or invitation is required. | Nobody, including the first player to join. |

For example, a player can start a Private, Open room for strangers to join. If the owner leaves under Keep playing, the remaining guests can finish a mission. Nobody inherits the power to end the session, kick players or issue bans. The owning account retains [remote shutdown](#remote-shutdown) and regains in-room moderation when it returns. Public rooms have no player owner.

### Changing access during play

Use one room lifecycle for [online solo and cooperative campaigns](phase-1-game-design.md#guest-access-at-launch). An online solo game starts with one player in a Closed room. The private universe owner can invite a guest while keeping access Closed, open the room to the public or switch it back to Closed at any time. Update [room discovery](../domains/platform/matchmaking-and-room-discovery.md#rpg-room-access) and check current access when admitting a player. Changing access leaves the simulation, connected players and [owner departure rule](#universe-session-lifetime) intact.

Test a solo pilot opening the room during a fight. Admit a second pilot, then switch back to Closed. Verify that both remain in the same fight. A third pilot using an outdated Open listing must now supply a password or invitation. When guests leave, the owner continues solo in the same room.

### Pausing a solo campaign

Allow the [private universe owner](phase-1-game-design.md#guest-access-at-launch) to pause the simulation while alone in a Closed room, including during combat. Keep the room active and suspend guest admission until play resumes. Check occupancy and admission together so that a simultaneous join and pause cannot leave a guest in a paused room.

Only an explicit pause command stops solo play. The [inventory, map and journal](phase-1-game-design.md#session-design) cover part of the screen and leave the simulation running. Test each panel while flying and on foot. Verify that incoming fire still travels and deals damage, and that an invited guest can still join while a panel is open.

Keep movement and combat controls active while a panel is open. Route mouse input over the panel exclusively to the interface. Test each panel in space and on foot. Move while scrolling the journal, drag an inventory item and click the map. Verify that none of those actions fires a weapon or selects a target behind the panel. Aim and fire in the exposed play area without closing the panel.

Pause with an incoming shot in flight. Verify that the shot and combat timers stop, that a valid invitation cannot admit a guest and that resuming continues the same fight. Admit the guest after resuming and verify that the owner can no longer pause. Repeat with the owner alone in an Open room and reject the pause.

If the owner disconnects during paused combat, apply the existing [combat exit rules](#disconnects-during-combat). Verify that the pause cannot shield a disconnected character from damage.

### Local moderation

In an active private room, the universe owner can [kick or ban](../domains/platform/multiplayer-session-and-lifecycle.md#kick-and-ban) a player under either access setting. A kick allows rejoining through normal admission. A ban blocks that account for the lifetime of the room. Neither action affects other games or imposes a platform penalty.

If the owner requests a kick or ban against a guest they are actively fighting, defer the action until the [PvP engagement](phase-1-game-design.md#encounter-participation) between them ends. The server keeps both players in the fight and applies the pending action once when that engagement ends. A PvP flag alone does not delay removal.

Test a kick and a ban in separate duels. Verify that the guest can keep fighting until the engagement ends, then check that only the kicked guest can rejoin the same room. Repeat with both players flagged but out of combat and verify immediate removal.

Test all four combinations through [room discovery](../domains/platform/matchmaking-and-room-discovery.md#rpg-room-access). Check that changing who joins first, disconnecting and reconnecting never promote a guest. Closed access still allows authorized joins while the room is running. The lifecycle state `Closed` means the session has ended.

### Public universe creation

Any player can create a fresh Public universe with Open or Closed access. The creator gets no owner permissions. Apply a cooldown between successful creations and tune its duration during live testing.

The proposed scope is one cooldown per account across all characters. While it runs, the player can still join an active room or resume a dormant Public universe. Neither action creates a fresh universe or restarts the cooldown. A failed creation attempt should leave the timer unchanged.

### Public universe dormancy and expiry

When the last player leaves a Public universe, save its state, end the room and stop the live simulation. Keep the save available for a limited period of inactivity. This applies to both Open and Closed access. A Private universe stays outside this expiry rule even when its room is Open.

Before expiry, the next eligible player can resume the same universe in a new room. Preserve the universe's history, admission rules and mode. The returning player receives no owner permissions. A successful return cancels the pending expiry. Start a fresh inactivity period when the universe next becomes empty.

Measure inactivity in real time, independently of the paused universe clock. Browsing a listing or failing admission does not extend the deadline. When the deadline passes without a return, retire the listing and reclaim the expired universe's storage. Remove every character's [records specific to that universe](#quest-cooldowns-and-public-universe-expiry). Preserve character progression and account storage.

Set a provisional retention period for live testing. Track how long players take to return, how many saves remain dormant and how much space those saves use. Use those observations to tune the period. Expiry limits the accumulation of abandoned saves but does not impose a fixed storage ceiling.

### Universe generation

Generate the entire starting universe before play begins. Combine [authored story locations and procedural variation](phase-1-game-design.md#exploration-and-travel) to establish every initial sector, gate, interior, map layout, population and campaign fact required at the start. Save the result so the order in which players visit locations cannot change what was initially there.

Generate new content when events call for it. For example, a station and its surrounding asteroid field exist from creation. If a freighter is destroyed there later, create the wreck at that point. A pilot visiting for the first time finds the original field with the new wreck.

### Simulation and client loading

Run detailed simulation where needed. Elsewhere, [off-screen events](phase-1-game-design.md#a-changing-universe) can update the saved state without running every ship and projectile. Clients load and render the locations they need. Entering a sector reveals its current state to the player under the [discovery rules](phase-1-game-design.md#discovery-records).

Use proximity to decide what the client prepares and what the server simulates in detail. Keep the [initial universe generation](#universe-generation) rule. Crossing a loading boundary never generates a replacement location.

**Client loading.** Stream nearby terrain, objects and presentation assets in chunks around the player. Where on-demand loading would cause a visible delay, preload beyond the visible area and prepare likely destinations such as the station interior on approach or the exterior near a launch dock. Allow more lead distance at hyperlane speeds. Keep assets ready a little beyond the load boundary to avoid repeatedly unloading them when the player turns around. Preloading alone grants no discoveries, starts no encounters and never counts as occupancy.

**Simulation fidelity.** Run detailed simulation near active characters in space and on foot. Combine overlapping areas on the same map so a shared entity advances once per tick. Use server positions and [wrapped distances](../../systems-design/world/toroidal-wrap.md) to select nearby cells. Allow for fast projectiles, incoming threats and events that can affect occupied locations beyond the nominal radius. Keep vulnerable disconnected characters active under the [combat exit rules](#disconnects-during-combat). When an area falls outside every player's range and no active effect needs it, preserve persistent state and continue scheduled events abstractly.

Evaluate the [spatial query grid](../../services/game-server/simulation/world/spatial-query-index.md) for finding nearby entities. Keep [network interest](../../services/game-server/networking/network-interest.md), client loading and server simulation distances independently tunable. A client dropping an object from view must never delete its persistent world state.

Compare [server tick duration and slow ticks](../domains/technical/runtime-performance-and-scale-budget.md) against full-sector simulation, including the overhead of switching areas. Retain whole-map updates for small maps if cheaper. Test players converging, separating and crossing the wrap boundary at speed. Verify that a projectile crossing between active areas hits once and an approaching convoy retains its losses. Measure client frame stalls and memory with and without preloading before choosing distances and chunk sizes.

The simulation can update an occupied interior in detail while keeping the surrounding sector abstract. If nobody is flying there, increase exterior detail only when an event can directly affect an occupied location. Update the parts needed to resolve its effects. Unrelated activity stays abstract.

For example, an attack on an occupied station might need live attackers, station defenses and incoming fire. Players inside receive the alarm and station health without loading the exterior. Run the attack once for everyone. Suspend any abstract resolution of that fight while live combat controls its outcome.

When a pilot launches into the fight, preserve positions, losses and damage. If the last pilot docks while the attack continues, keep simulating the threat to the occupied station. Once the threat ends, the exterior can return to abstract updates if nobody is flying there.

Check an unvisited station before any player enters its sector. Apply an off-screen change, save, reopen and visit. Verify that the original layout and the change both survive. Measure initial creation time and save size for representative universes.

### Docking and station destruction

Once docking completes, store the ship at the station and remove it from active flight. Players still in the sector cannot target or damage the stored ship. The pilot now controls a character inside the station.

If the station turns hostile while the pilot is inside, the pilot can still launch by reaching their ship before the station falls. Losing docking permission affects [respawning](#returning-to-a-universe) and future docking attempts. It cannot prevent departure. Station defenses can target the ship as soon as it launches.

When the station comes under attack, sound an alarm throughout the station and show everyone inside how much health it has left. Keep that indicator in sync with the station's actual health, including when no pilots are flying in the sector. Players who enter during the attack must receive the current warning and health reading.

Players decide when to head back to their ships. The pilot escapes as soon as the server accepts the launch. Remove the pilot from the interior and the ship from storage at that point. If the station falls before the ship appears in space, finish the launch with the same ship. [Station transfers](#interior-entry-and-station-launch) grant no arrival protection.

If the station is destroyed, everyone still inside dies, including anyone who just docked. Apply each character's [death penalty](phase-1-game-design.md#death-penalties) once. The stored ship survives. The pilot takes no additional penalty for ship loss.

If another accessible station exists, the preferred recovery option is to transfer the same ship there. A retrieval fee is an option. If adopted, preserve a route back to flight for a player with no Orebits. If no destination remains, the character still owns the ship. A fallen Hardcore pilot [retires to Softcore](phase-1-game-design.md#hardcore-retirement) and must be able to recover the ship without re-entering the Hardcore universe.

Test both event orders with the same launch request. Accept the launch, delay placement in space and destroy the station. Verify that the pilot survives the station's destruction and the ship appears once in space, with no stored copy or retrieval fee. Then destroy the station before the server accepts the request. Reject the late launch and apply the usual consequences for a pilot still inside. Repeat the destruction notification and verify that it cannot duplicate a ship or death penalty.

Test an attack with all players inside. Verify that the alarm starts while players can still act and that they see the station losing health. Have one pilot launch to defend it. The battle must continue from the same state, with no reset or duplicate damage. The remaining players should see the effect of the defense on station health.

Repeat with unrelated ships far away and players in other interiors. Verify that launching activates the area around the ship without requiring distant encounters to run in detail. The last pilot docking must leave the attack on the occupied station running.

### Jumping and docking during combat

NPC pursuit ends when the pilot jumps. Pursuers stay in the original sector. If another player is still fighting them there, that fight continues.

Jumping and docking use the same combat check. When the server approves either action, check the pilot's [current engagement](phase-1-game-design.md#encounter-participation). Active combat with another player blocks both actions. Being [flagged for PvP](phase-1-game-design.md#optional-pvp) or fighting NPCs alone blocks neither. Phase 4 will define when engagement starts and ends.

Test each action with a pilot fighting both NPCs and another player. During PvP, reject the request and keep the ship in flight and targetable. After the pilot disengages from PvP, allow the action even if NPCs are still firing. Verify that NPCs stay behind on a jump and that the ship becomes untargetable only once docking completes.

### Disconnects during combat

Apply this rule only to activities that [active Hardcore characters can enter](phase-1-game-design.md#hardcore-retirement). It covers all characters in campaign play and one-shot missions. Arcade keeps its own disconnect rules.

When a player chooses **Leave** during combat, warn them that their character can still take damage and die after they leave. Show the applicable death penalty, including retirement for Hardcore characters. Let the player cancel or leave immediately. Combat continues while the warning is open.

Confirming **Leave**, force closing the game and losing the connection have the same combat consequences. During PvE, PvP or both, the ship or on-foot character stays vulnerable until their last active engagement ends or the [shared reconnect timeout](#universe-session-lifetime) expires, whichever comes first. Leaving alone does not count as disengagement.

Keep the fight running even if the last connected player drops. A player who reconnects mid-fight resumes control with any damage sustained. If the character dies while disconnected, apply the usual [death penalty](phase-1-game-design.md#death-penalties) once, including [Hardcore retirement](phase-1-game-design.md#hardcore-retirement). Reconnecting cannot undo the death.

Test a solo Hardcore pilot disconnecting under NPC fire and a character disconnecting on foot while fighting both NPCs and players. Verify that ending PvP alone leaves the character vulnerable to the remaining NPCs. Check a return before timeout, death before return and timeout during an ongoing fight.

Repeat the solo test with **Leave** and a forced client exit. Verify that cancelling the warning keeps the player in control and that confirming it gives the same outcome as disconnecting at the same moment.

Test **End session for everyone** while the owner fights two guests. Verify that ending the first engagement leaves everyone in play and ending the second triggers shutdown once. Repeat with NPCs still attacking the owner. Verify that guests leave safely when the owner's PvP ends and only the owner remains vulnerable to NPCs.

Test **End session for everyone** with a Hardcore owner and guest both under NPC fire with no active PvP. Verify that only the owner can take further damage after confirmation. If the owner dies, verify that retirement persists on reopening. Repeat with only the guest in combat and verify immediate closure. In a Softcore universe, check that a Mediumcore guest retains earlier damage and that an existing wreck follows [session cleanup](#session-cleanup).

### Session cleanup

Apply [cleanup](phase-1-game-design.md#player-storage-and-dropped-items) when the entire universe empties, including an owner shutdown. Despawn player corpses and wrecks from player deaths along with unclaimed Orebits and Mediumcore items. Verify that leaving one player in a distant interior prevents this cleanup. After everyone leaves, reopen the universe and check that the corpses, wrecks and lost items are all gone.

### Returning to a universe

Each character's respawn point defaults to the starting station in that universe. While docked at an eligible station, the player can select **Set respawn point** to make it their home station. Visiting another station leaves that choice intact.

After a normal departure, return the character to their respawn point. Re-entry offers no choice of destination and carries no death penalty. Preserve existing gear, damage, discoveries and journal entries.

Check the station's current docking permission for the character before spawning them there. A change in faction standing or station ownership can cause a station to deny docking. The [temporary PvP restriction](#jumping-and-docking-during-combat) on a pilot's actions leaves their home assignment intact.

If the home station is destroyed or refuses docking, find the nearest accessible friendly station to the former home. Apply the same rule to the default starting station. Use the replacement for the next spawn and keep it as the character's new home in that universe. If the old station is rebuilt or restores access, the player must dock there and select **Set respawn point** to switch back.

If no valid spawn point remains, new arrivals, returning characters and characters awaiting respawn cannot spawn in that universe. Preserve the loss across saves. Do not create an emergency spawn or force a station to rebuild. Players still active can continue playing.

A reconnect to a character still active in the room resumes control of that character in place. Use the live simulation for this. Reconnecting cannot create a second ship, move a combatant to safety or undo a death.

Test the loss of the last station with a pilot still flying. Verify that the pilot can keep flying and reconnect to the live ship. After a normal departure, reopen the save and verify that neither the returning pilot nor a new character can spawn there. A failed entry must leave the character available for another compatible universe.

Test two characters who share a home station. After a change of ownership, the station refuses docking to only one of them. Verify that only that character gets a new home, that restoring access leaves the new assignment intact and that neither character's home changes merely because they enter PvP.

Test a pilot docked during a hostile takeover. Verify that the stored ship stays safe until launch, the pilot can reach it and launch despite losing docking permission, and the ship becomes a valid target immediately on launch. A request to dock again must fail while the station denies access.

### Sector discovery

Track explored area on each character's sector map in that universe. Reveal terrain as the pilot travels and retain it between visits. Apply this visibility rule only to the map. The live flight view shows the surroundings normally even when the map is blank.

Hyperlanes are visible roads through space. Include them in the shared terrain when generating a sector. A pilot can follow a lane the first time they see it. No character needs a [discovery record](phase-1-game-design.md#discovery-records) for the lane or its segments. Jump gates still connect sectors.

**Travel proposal.** A pilot following a lane gains speed and could get gentle steering assistance. The pilot can steer away at any point. Ships remain in the shared sector. For example, a pilot on the road to a refinery sees freighters repeatedly veer off near a derelict beacon. Following one reveals a hidden depot beyond sensor range of the lane.

Have one pilot chart a stretch of empty space across the sector boundary and return to a second pilot. Check that the first pilot's map shows the explored area wrapping onto the opposite edge and the second pilot's map still leaves it blank. When they fly side by side, both see the same nearby terrain and hyperlanes. Save and reopen the universe to check that each map retains its own coverage.

Compare an ordinary sector with a larger one where the lane keeps the gate-to-refinery trip equally short. Check whether pilots have time to notice a clue, leave the lane and slow down to investigate. Test a lane crossing a [wrap boundary](../../systems-design/world/toroidal-wrap.md) and a direct shortcut across it. Compare [server tick cost](#simulation-and-client-loading) with traffic concentrated on one route and with pilots spread across the sector.

Test a guided visit to the depot. Joining the first pilot leaves the second pilot's map unchanged. Following the guide reveals the route and depot through normal exploration. Confirm that an unrelated site known only to the guide stays off the second pilot's map.

### Station rediscovery

Keep the actual station in the universe state and its [last known location](phase-1-game-design.md#discovery-records) on each character's map. High faction standing can reveal selected sites such as hubs before a character visits them. Resolve their locations from the current universe. Ordinary stations require discovery by that character in that universe.

When a faction rebuilds an ordinary station, send the new coordinates only to characters who already discovered it in this universe and meet the standing threshold. Tune the threshold during playtesting. Rebuilt starting stations and central faction stations bypass the standing check.

Take a trusted pilot who mapped a refinery in one universe into a second universe. Verify that the faction can reveal a designated hub at its local coordinates while the refinery stays unknown, even if it is rebuilt before the pilot finds it. Returning to the first universe should restore the pilot's original map.

Test two pilots who mapped the same refinery before its destruction. Rebuild it elsewhere while both are away. Only the pilot above the threshold receives its new location. Verify that the other pilot can find it in person, that both retain previously explored terrain and that a report reveals no extra terrain. Repeat with the starting station and a central faction station. Both pilots should receive the new coordinates in each case.

### Jump gate network

Each gate has exactly one partner in another sector. Travel works in both directions and the pairing stays fixed for the life of the universe. A sector can have multiple gates in different locations. Start with a small network and leave the exact count open.

At [universe creation](#universe-generation), use the authored story to determine which connections and gate positions must stay consistent across universes. Generate the rest procedurally. If the story only requires a reachable destination, leave the route to the generator. Reserve a specific gate pair only when the story depends on that direct link.

Jump gates are indestructible. Keep inter-sector routes open through combat, station destruction and changes in faction control. A [pilot engaged in PvP](#jumping-and-docking-during-combat) may be unable to jump while the gate remains available to other pilots.

Test a sector with a single connecting gate. Destroy every station there and verify that pilots can still enter and leave through the gate. Save and reopen the universe. Check that the route still works and that no station or respawn point was created to preserve travel.

Test a sector with two gates far apart, accounting for [toroidal wrap](../../systems-design/world/toroidal-wrap.md). Arrive through one gate, fly to the other and jump onward. Verify that each return trip leads to the correct partner before and after reloading the universe.

Generate several universes from the same campaign. Verify that required links and routes hold in every layout, that other connections can vary, and that the generator never pairs a gate twice or leaves a sector unreachable. Reload each save and check that both authored and generated connections remain unchanged.

Connect all initial sectors with ordinary gates. Hidden gate pairs may be omitted entirely. If included, they shorten existing routes. Test each generated layout with all hidden links excluded. Verify that every sector remains reachable from the starting sector and all required campaign routes still work. Reserve sectors accessible only by hidden gates for possible future expansion.

### Unoccupied interiors

Apply the [same simulation rules as empty sectors](#simulation-and-client-loading). When the last player leaves an interior, suspend detailed movement, collisions and combat. A character who remains vulnerable under the [combat exit rules](#disconnects-during-combat) still counts as present. If an interior event directly threatens players elsewhere, simulate only the parts needed to resolve that threat.

Keep the interior's shared state. Scheduled events such as merchant restocks and [dungeon recovery](phase-1-game-design.md#dungeon-recovery) can update it abstractly. Resume from the current state when someone enters. Leaving alone never starts a new dungeon or restarts its timer. When the room closes, apply the usual [clock rules](phase-1-game-design.md#universe-time).

Test a cleared dungeon with everyone back in space. Have one crew return before recovery and another after the deadline. Verify that the first visit preserves the aftermath, recovery occurs once, and both crews see the same result. Repeat with a merchant restock while the station interior is empty.

### NPC travel between sectors

Schedule independent trips along predefined routes through the universe's [gate network](#jump-gate-network). Routine traffic can run without a model or a simulated economy. For example, a schedule can allow a freighter to depart within a time window and randomly select one of several valid routes. The narrative model can also choose among valid options when the story calls for it. A scheduled crossing never extends pursuit of a player through a gate.

Use the [sector simulation rules](#simulation-and-client-loading) for each leg. Track distant progress abstractly and simulate the convoy in flight as it approaches players. Carry the same trip forward when the level of detail changes. Preserve the chosen route, damage and losses. Resolve arrival once and cancel any pending delivery if the entire convoy is destroyed.

Test a convoy crossing three sectors with pilots in the first and last. Have one pilot enter the middle sector during transit, then leave. Verify that the surviving ships reach the final sector once, with no duplicate convoy or rerolled destination. Repeat without a model and with a convoy destroyed before arrival.

### NPC continuity

Preserve a character's [relationship with a named NPC](phase-1-game-design.md#adaptive-narrative) after they interact. If that NPC returns, use their shared history and respect the existing [encounter reset rules](phase-1-game-design.md#death-and-narrative-memory). Routine traffic can use unnamed crews that appear once. Keeping a relationship requires neither a scheduled reunion nor continuous simulation of the NPC.

Test two pilots with the same faction standing. Only one has met a named captain. Save and reopen the universe, then encounter the captain on a different route. Verify that the captain recognizes the pilot they met and has no personal history with the other. A different captain flying the original route inherits no relationship.

Named NPCs can die permanently, including those central to the campaign. Preserve the death across encounter resets, location recovery and later sessions. The [adaptive narrative](phase-1-game-design.md#adaptive-narrative) must respect the loss and what each character knows about it.

Test the convoy investigation with the captain killed before the hearing. Have the crew retreat, then reopen the save. The captain cannot return to testify. If the flight recorder survived, the crew can still submit it as evidence. A replacement captain cannot give eyewitness testimony merely by taking over the ship.

### Off-screen campaign events

An unresolved campaign threat can progress while players explore, trade or fight elsewhere. Use scripted events as the main source of off-screen deaths for named NPCs. Define what makes the threat possible, when it can resolve and what would prevent it. Check the current facts before applying consequences. Record the outcome once for the shared universe, even if nobody is in the affected sector.

Test a planned ambush on the captain's route to the hearing. In one run, the pilots ignore the threat and the captain dies off-screen. In another, the pilots negotiate safe passage before departure. Verify that the ambush cannot kill the captain after that agreement. If a pilot arrives during the attack, let live combat resolve it and prevent a second scripted outcome.

Use the existing [universe clock rules](phase-1-game-design.md#universe-time). Close the room before the ambush and reopen it later. Under the default pause, the crew still has the same time to intervene. Only events explicitly assigned to real-world time advance while the room is closed.

### Campaign pacing

Use events to drive campaign sequences. The author can tie a sequence to a player action, a change in world conditions, a scheduled time or the outcome of another event. Each sequence defines its own triggers. The engine imposes no universal countdown or requirement that a player first accept a mission.

Routine events can resolve through the simulation alone. When a response calls for judgment, the narrator uses [available game tools](phase-1-game-design.md#narrative-authority-in-the-first-version) in light of current facts and author guidance. The game checks each requested action against the current state. Its result can trigger further events. For example, a request to arrange an escort can start a contract. The captain's survival still depends on what happens en route.

### Travel between locations

Show the travelling pilot a loading screen while the destination sector loads. A hyperspace animation is optional. Other players in the room continue playing.

**Proposed handoff.** After the server approves the jump under the [combat rules](#jumping-and-docking-during-combat), remove the ship from the origin sector and keep it in transit. Neither sector can target it in transit. When the destination sector is ready, place the same ship just outside the [paired gate's](#jump-gate-network) activation range with its existing damage, inventory and [arrival protection](#jump-gate-arrival-protection) already active.

If the server rejects a jump before departure, the pilot stays in control at the origin and gains no arrival protection. If the server cannot place the ship at the destination after departure, return the same ship just outside the original gate's activation range. Preserve its damage and inventory and grant full arrival protection on the return tick.

Test with observers at both gates. Force destination initialization to fail, then deliver a late success notification and reconnect the pilot. Verify that only one ship exists at the original gate and that the timer has not restarted. Repeat with a successful arrival and a slow client. Once the ship has arrived, a client delay alone cannot send it back. The server timeout for a stalled transfer remains open.

### Jump gate arrival protection

Start the timer on the simulation tick when the ship appears at either gate after transit, even if the client still shows the loading screen. For roughly 60 seconds, other players and NPCs cannot see or target the ship, and it takes no damage. Rendering the first frame and returning control to the pilot have no effect on the timer. End both protections on expiry or immediately before the pilot's first movement or attack, whichever comes first. Tune the duration during playtesting.

Test a guarded gate with incoming fire on the arrival tick. Delay the first visible frame and player control by ten seconds. With a 60-second timer, verify that the ship was protected throughout the delay and has 50 seconds left. Check that stale input from the origin sector cannot break protection. Test movement and firing separately. Stopping again or reconnecting to the same ship must never restart the timer. Keep [station launches](#docking-and-station-destruction) under their existing rules.

Keep the gap small enough that a brief movement toward the gate brings the ship back into range. That movement ends protection before the return jump. Use the same [shortest wrapped distance](../../systems-design/world/toroidal-wrap.md) for placement and activation. Test a gate beside a sector boundary. Verify that a stationary arrival cannot jump back even after protection expires, and that a short approach allows a return jump under the usual combat rules.

### Interior entry and station launch

Use [chunk preloading](#simulation-and-client-loading) for both directions of station travel. Prepare the interior near the dock on approach and the surrounding space as the pilot heads back to the ship. Docking and launching are seamless. Neither displays a loading screen or grants invisibility or invulnerability. For other interiors, retain [arrival protection](#jump-gate-arrival-protection) only where a loading screen is required. Jump gates keep their own rule.

Test both directions under fire. Verify that the interior and exterior are ready at the handoff and that enemies can target the arriving character or ship immediately. Dock just before destruction and verify that the pilot dies once, the ship stays in the [stored ship recovery flow](#docking-and-station-destruction) and the pilot never reappears in flight. Repeat with a slow client to check that a rendering delay cannot grant protection.

### Off-screen player indicators

Apply the [same-map rule](phase-1-game-design.md#off-screen-player-indicators) on the server when selecting [player locator records](../../services/game-server/networking/network-interest.md) for each recipient. In a non-PvP universe, unflagged players see one another across their current map, even outside the detailed update range. When either player flags for PvP, stop sharing their locations through this universal rule. Suppress locators during arrival invisibility. An indicator alone reveals no terrain or discoveries.

Use unflagged players in a non-PvP universe. Test two pilots far apart in one sector, a player inside each of two stations there and a pilot in another sector. Only the first two see each other's indicators. Have one dock and verify that the old indicator clears and the pilot appears only to players in the same interior once visible. Repeat across different interiors with members of an explicit party and check that preloading a destination never exposes its occupants.

### Late entry into one-shot missions

Lock the [one-shot mission roster](phase-1-game-design.md#standalone-one-shot-missions) when the server starts the run. Reject [new participants](../domains/gameplay/participation-and-joining.md) for the rest of that run, even if the mission started below capacity or a player drops out. Campaign guests can still enter a running universe.

During the shared reconnect window, use the [reconnect flow](../domains/platform/multiplayer-session-and-lifecycle.md#later-active-reconnect-upgrade) to restore control of the same character. After the timeout, keep the original roster for the rest of the run. Allow the original player to return with that character while the mission is still running and the character remains eligible. Apply the [combat disconnect rules](#disconnects-during-combat) as usual. Returning preserves damage, deaths and mission progress.

Start a mission with two players and a spare slot. Disconnect one player while the other advances the objective. Test a return before the timeout and again after it. In both cases, reject a newcomer and a substitute character from the original account. Verify that the eligible character returns once with the current objective state. Reject a return after the mission ends or after [Hardcore retirement](phase-1-game-design.md#hardcore-retirement).

### Ending an empty one-shot mission

If every player disconnects, keep the run open for the remaining reconnect windows. Continue applying the [combat disconnect rules](#disconnects-during-combat) to each character on their own timer. When the last window expires, end the run if nobody has returned. A later reconnect cannot reopen it.

Test two players who disconnect at different times. Let the first window expire. Verify that the first player can still return with an eligible character before the second window closes and that the mission continues with that player connected. Repeat with no return. Verify that the server ends the run once at the second deadline and preserves any deaths that occurred during the wait.

### Full party wipes in one-shot missions

Read the [Softcore wipe rule](phase-1-game-design.md#standalone-one-shot-missions) from the mission definition. By default, a full party wipe resets the unresolved encounter. Respawn the party in the same run with completed objectives intact. If the mission specifies failure on a full wipe, end the run as a failure instead. A retreat can [reset an encounter](phase-1-game-design.md#death-and-narrative-memory) without counting as a wipe.

Test both settings with two players who have completed the first objective. Keep the second player fighting when the first dies and verify that the encounter continues. Then have both players down at once. Check that the default allows a retry from the second objective and the override ends the run once. Apply each character's death penalty once per death in both cases.

### Returning to the mission lobby

After success or failure, reuse the [planned Arcade return-to-lobby flow](../domains/platform/multiplayer-session-and-lifecycle.md#gameover-and-return-to-lobby) so the group can select [another one-shot mission](phase-1-game-design.md#standalone-one-shot-missions) in the same room. Each player can return independently. Keep the finished run's results intact and lock a fresh roster when the next mission starts.

Test a group of three after both success and failure. Have one player return to the lobby, one stay on the results screen and one leave. Verify that the first player's choice leaves the second player's results visible. Have the second player return and start another mission together in the same room. Check that the departing player remains on the completed run's record and has no slot in the new run.

### Character selection at login

Keep the [character selected at login](phase-1-game-design.md#session-design) for the entire login session. Returning to a lobby, leaving a room or reconnecting does not reopen character selection. To switch, log out and select another character at the next login.

Test two missions in the same lobby. Verify that both use the original character and that the server rejects an attempted swap between runs. After a Hardcore death, verify that the retired character cannot enter the next Hardcore mission. Log out and select another active Hardcore character. Check that the new character can join an eligible lobby but cannot take the original character's place in a [locked roster](#late-entry-into-one-shot-missions).

### Separate Arcade and mission lobbies

Keep each [lobby's activity](phase-1-game-design.md#standalone-arcade-modes) fixed from room creation until the room closes. The server rejects changes from Arcade to one-shot missions or vice versa, including between runs. Keep the activity consistent in the [room browser and filters](../domains/platform/matchmaking-and-room-discovery.md#room-browser-and-filters) so players enter the activity they chose.

Test a Softcore group eligible for both activities. Try switching in each direction before the first run and after returning from results. Verify that the room keeps its original listing and that nobody moves into the other activity. Select another mission in the mission lobby and confirm that the room still appears under one-shot missions.

### Mission selection and readiness

When the server accepts a different [one-shot mission](phase-1-game-design.md#standalone-one-shot-missions), clear every player's ready status, including whoever changed the selection. Cancel any [unlocked countdown](../domains/platform/multiplayer-session-and-lifecycle.md#ready-countdown-and-start-lifecycle). Once the start locks, reject mission changes.

Test a change from mission A to mission B during the countdown. Verify that everyone sees B with all players unready and that the old countdown cannot start either mission. A delayed Ready message for A must not count toward B. Switch back to A and verify that the earlier confirmations stay cleared.

### Maps in one-shot missions

Use the campaign's [simulation and chunking rules](#simulation-and-client-loading) and [travel rules](#travel-between-locations) for [standalone missions](phase-1-game-design.md#standalone-one-shot-missions). A run can use one map or link multiple sectors and interiors in the same room. Players can occupy different maps at the same time. All maps share the run's roster, objectives and outcome. Keep the run's world state separate from saved campaigns.

Test a mission set entirely inside an outpost, then a rescue spanning two sectors and a station interior. Have one pilot hold off attackers in space while another docks and frees the crew. Verify that both see the rescue objective advance once, that the space battle continues during docking and that the crew's rescue still counts after the pilots jump to the extraction sector. Check that the saved campaign is unchanged.

Use the campaign's [generation rules](#universe-generation) for each new run. The [mission definition](phase-1-game-design.md#standalone-one-shot-missions) specifies fixed elements and permitted variation. Generate the starting maps once for the whole group. Reconnecting, revisiting a map or retrying an encounter preserves the layout and any lasting changes.

Test a rescue across two runs with different generated layouts. Verify that both contain the required station, captive and a viable rescue route. Within each run, verify that players entering separately see the same layout and that a retry cannot reroll it.

### Concurrent NPC conversations

Players can hold [separate conversations](phase-1-game-design.md#npc-conversations) with the same NPC at the same time. Keep each exchange and its journal entries with the character who took part. Use the same NPC and shared universe facts for both. Check the current world state before applying an action proposed in dialogue.

Test two pilots speaking separately to the same investigator. While one asks about the missing recorder, the other hands it over. Verify that neither pilot has to wait for the other conversation to end, that the handoff resolves the objective once and that subsequent replies reflect receipt of the recorder. Neither journal should acquire the other pilot's transcript.

### Campaign room capacity

Set a configurable limit of eight players per room across all sectors and interiors. Allow a room to use a lower capacity. Keep the limit in one place so it can change without revising each location or mission. See the [Space Rocks room rules](../../services/game-server/rooms/lobby-and-start-rules.md) for the original rationale.

Test eight pilots together, then spread them across sectors and interiors. Verify that docking and jumping preserve each player's room slot and a ninth player cannot join in either case. Repeat with a lower configured capacity. Compare [server tick times](../domains/technical/runtime-performance-and-scale-budget.md) for the grouped and distributed cases.

In a private room with [Keep playing](#universe-session-lifetime), reserve one slot for the owning account while it is absent, even after the normal reconnect timeout. Count that slot once against the room limit, including during the reconnect window. The reservation preserves capacity only. The returning character must still meet the [entry rules](phase-1-game-design.md#universe-entry-rules). Release the reservation when the owner returns to occupy the slot or the session ends.

Test an owner and seven guests in an eight-player room. Have the owner leave deliberately, then repeat with a disconnect that times out. In each case, reject an eighth guest and admit the returning owner without displacing anyone. Repeat with the owner absent until the last guest leaves. Verify that the room saves and closes despite the reservation. Public rooms reserve no owner slot.

With guests still playing in universe A, try to start universe B from the same account after the reconnect timeout. Verify that the server declines the second start, leaves A and the owner's reserved slot intact, and lets the owner return to A. Once A closes, verify that B can start. If two start requests arrive together, allow only one to open a room.

### Local single-player and online solo play

Run the same campaign rules and authoritative simulation on the local or hosted game server. Each saved Local Profile and each online account can own multiple characters and multiple universes independently. Use the same [character selection and progression rules](phase-1-game-design.md#session-design) in both environments.

Run the same authoritative game rules locally and online. The offline package starts a local simulation in a non-joinable room without requiring online login. Test that local campaigns can start, save and resume without a network connection. The [Space Rocks local server](../../domains/technical/local-singleplayer-routing-flow.md) illustrates one way to do this. Phase 6 covers how the local simulation runs in the Bevy package.

Preserve the [identity rules](../domains/platform/account-and-identity-systems.md#migration-transfer-and-merge) in both deployments. Guest and Local Profile are local identities. An authenticated player alone in a Closed online room can [change access](#changing-access-during-play) without restarting. A local room cannot open to online players or transfer progress into an authenticated account.

Test an offline campaign with a saved Local Profile while the account API is unavailable. Verify that it stays out of room discovery. Separately, invite a guest into a Closed online room and verify that neither local characters nor local saves appear in the online session.

Test the same scenario locally and online. Create two compatible characters and two universes under one profile or account. Advance the first universe with one character, then visit it with the other. Verify that both see the changed world, that each retains a separate journal and that the second universe is unchanged. Repeat after a server restart.

### Architecture checks

Use the same scenarios on the local and hosted server. Compare the proposed behavior with [session lifecycle](../domains/platform/multiplayer-session-and-lifecycle.md) and [participation rules](../domains/gameplay/participation-and-joining.md).

Run eight players together, then spread them across sectors and interiors. Compare [whole-map and chunked updates](#simulation-and-client-loading) as players converge across a wrap boundary. Check that a projectile hits once, that identical coordinates on different maps cannot cause a collision and that interior walls hide the wrap and block fire. Measure server tick time, client stalls and memory before choosing chunk sizes and preload distances.

Check [universe entry rules](phase-1-game-design.md#universe-entry-rules) on creation, first entry after a room closes and reconnection. Verify that the saved mode persists with zero occupants and that an incompatible character cannot change it by joining first. Test the same difficulty in both Softcore and Hardcore.

Have one pilot dock while another keeps flying. A rejected docking attempt leaves the pilot in flight. On success, the server stores the ship and gives the pilot control on foot. Verify that the client switches views without a loading screen and that delayed flight inputs cannot move the stored ship. Repeat with [station destruction during launch](#docking-and-station-destruction) and [failed jumps before and after departure](#travel-between-locations). Check that the pilot retains exactly one ship in each case.

Visit an undiscovered station with two pilots arriving at different times. Verify that [discovery](#sector-discovery) updates each pilot's map independently and both see the same station damage. Close and reopen the room with a real-time event overdue. Verify that it resolves once while paused events retain their remaining time.

**Output.** The [ownership table](#one-room-one-match-one-simulation) and the transition rules above define the design. Prototype measurements and playtesting remain open for implementation planning in Phase 7.

## Phase 3 — Persistence and data ownership

### Data ownership

A pilot who changes universes takes their ship, equipment, faction standing and debts with them. The new universe supplies its own history. On return, the pilot sees the original universe as other players have changed it, with their own map and journal intact.

| Record | What it owns |
| --- | --- |
| Online account or saved Local Profile | Independent character roster and Private universe saves. A Public universe has no player owner. |
| Account or profile and mode | Shared items and Orebits. Softcore and Mediumcore share one stash. Hardcore has its own. |
| Character | Mode and penalty tier, progression, faction standing, ships, equipment, inventory, private storage, wallet, repair debt, timed quest cooldowns and Lost and Found claims. |
| Universe | Mode, difficulty, generated geography, gate pairs, station state, NPC histories, world journal, unique objectives and event clocks. |
| Character in one universe | Discovery, respawn selection, personal journal, knowledge, repeatable quest progress and quest items. An NPC's memory of the character remains part of the universe's history. |
| Live room and match | Membership, party membership, control, reconnect windows, combat participation and active positions. A mission's world ends with its run. Persist its earned results. |
| Shared definitions | Stable references for items, recipes, quests and rules. Keep individual item condition, ownership and any rolled properties on the owned item. |

Keep character and universe identities independent of names, sessions and room IDs. Record who did what even if their character is later deleted. Scope [quest completion](#quest-progress-and-inventory) to the appropriate record. A unique objective belongs to one universe even when its rewards go to several characters.

### Authority and storage routes

Carry forward the [separation of local and hosted data](../../domains/platform/player-data-routing-flow.md). The authoritative game server validates the action and its outcome. The player-data layer routes writes by identity. The client requests actions and displays the result. Apply the same game rules on the [local and hosted servers](#local-single-player-and-online-solo-play).

| Identity | Planned RPG save destination |
| --- | --- |
| Guest | Temporary state for this local session only. |
| Saved Local Profile | Embedded SQLite through the local store. |
| Authenticated account | PostgreSQL through the account API. This includes solo play in a Closed online room. |

Never import local progression into hosted accounts. Keep game facts and journal permissions available independently of narrative inference. Evaluate Reliquary for retrieving memories against the [journal rules](phase-1-game-design.md#personal-and-world-journals) in Phase 5.

### Quest progress and inventory

| Quest type | Who can complete it | Example |
| --- | --- | --- |
| Character repeatable | The same character can repeat it. Each quest can have a cooldown or allow immediate repeats. | Deliver another shipment of supplies. |
| Universe repeatable | Each character can complete it once per universe. One character finishing leaves it available to others. | Scout a pirate base for a local patrol. |
| Unique | Anyone can advance it. Once resolved, it stays resolved for everyone in that universe. | Establish who attacked the freighter. |

**Repeatable quests.** Both repeatable types use a dedicated quest inventory for items each character collects personally. Keep it with that character in that universe, separate from ordinary gear and supplies. Allow collection before the character learns of the quest. Death penalties, including Mediumcore drops, leave this inventory intact. Routine jobs generally have no immediate effect on the main story.

**Unique quests.** Most narrative and side quests use persistent universe flags. Retrieving a unique object sets a shared fact. No character carries the object or receives a copy. If a handoff is required, the next character to interact with the quest giver advances the quest, even if the finder disconnected. Record who performed each action so the [world and personal journals](phase-1-game-design.md#personal-and-world-journals) can reflect what happened and what each character learned.

### Quest rewards and parties

**Repeatable quests.** For both character repeatable and universe repeatable quests, each character completes their own quest and receives their own reward. Turning in supplies advances only the character making the delivery.

For a kill objective, count each matching kill once for every character who qualifies for [personal loot](phase-1-game-design.md#encounter-participation) from that encounter and needs the kill. Use eligibility even when the loot roll yields nothing. Party membership and the killing blow have no bearing on this credit. Each character still earns their own completion reward.

**Unique quests.** When the quest resolves, reward the completing character and members of their party in the sector where it resolves. Include players in other interiors or in space within that sector. Keep narrative payouts modest. Currency and crafting materials are the leading options.

| Universe | Party membership |
| --- | --- |
| Non-PvP | All unflagged players automatically form one party. Flagged players can form explicit parties with each other. |
| PvP | Players form parties explicitly. |

A disconnected party member qualifies if the quest resolves within their normal reconnect window and they were in the completion sector when they disconnected. Evaluate eligibility at completion so a later reconnect or payout retry cannot change who earned the reward.

### Quest cooldowns and Public universe expiry

When a character repeatable quest has a cooldown, store its next available time with the character for that quest. Use real-world time across all universes. The timer continues offline and while the universe clock is paused. A second character on the same account has an independent timer.

When a [Public universe expires](#public-universe-dormancy-and-expiry), delete the world and every character's records tied exclusively to it. These include map discoveries, quest inventory, individual quest progress and completion records for that universe, personal journal entries and respawn point selections. Preserve ordinary inventory, character progression, faction standing, character-wide quest cooldowns and shared stashes. Leave all other universes and their character records intact.

### Online account sessions

An online account has one active login and at most one character in play. The limit applies in menus, lobbies and gameplay. A successful sign-in automatically signs the account out everywhere else. No confirmation on the old device is required. A failed attempt leaves the current login alone.

Apply the [account session policy](../domains/platform/account-and-identity-systems.md#tokensession-policy) to all devices. Once the new login succeeds, reject input, inventory changes and reconnect attempts from the old session. A delayed disconnect from that session cannot sign out the new one.

If the previous device was in a match, apply the usual [combat disconnect rules](#disconnects-during-combat). The character remains subject to damage and death under those rules. A [reconnect](#returning-to-a-universe) restores control of the existing character in place. Changing devices cannot put a second character in play or reset the reconnect window.

### Saving and deletion

Resume each universe from its latest saved state. Keep automatic saves and recovery from failed writes or corruption. A general rollback system would have to reconcile shared history with characters who have since played elsewhere. Leave player-created single-player checkpoints (**Save Universe**) as a possible future feature.

An owner can permanently delete an inactive Private universe after confirmation. Apply the [same cleanup as Public universe expiry](#quest-cooldowns-and-public-universe-expiry) to every character who visited it. A room still running under Keep playing counts as active.

Deleting a character removes that character's progression, personal inventory, ships, private storage and personal records across universes. Preserve account-owned universes and shared stashes. Surviving universes retain the character's actions and the memories of NPCs who knew them. A new character using the same name has a separate identity.

### Lost and Found

Players collect personal loot at the scene. When an uncollected drop would disappear, including at room shutdown or the end of a mission, check its recovery eligibility. An explicit item rule can include or exclude the item. Otherwise use the [rarity threshold](#item-rarity-and-recovery). Ordinary ineligible drops disappear. Player discards and items lost through [death penalties](phase-1-game-design.md#death-penalties) never qualify.

Move each eligible drop to the earning character's Lost and Found. The player must collect it before the claim expires. A station or hangar pickup using a real-time deadline is the proposed approach. Leave the exact collection point and duration open.

Keep pending claims with the character across universes and activities. A guest can claim an item without returning to the original Private universe. Deleting or expiring that universe cannot erase the claim. A character who retires from Hardcore retains their pending claims under the [normal retirement rules](phase-1-game-design.md#hardcore-retirement). Keep the original expiry and allow one collection per drop.

### Wallets and death drops

Each character has an individual [Orebits wallet](../domains/gameplay/shop-commerce-and-economy.md#currency-and-wallet-policy). A character can deposit funds into the account's shared stash for that mode and withdraw them into their wallet. Repair debt stays with the character who incurred it. A repair on credit never draws on another character or the shared stash.

In campaigns and one-shot missions, a Softcore or Mediumcore death drops a portion of the character's positive wallet balance. A zero or negative balance produces no drop. Mediumcore also risks carried items. Stored funds and gear stay safe. Arcade retains its [round-end participation penalty](phase-1-game-design.md#softcore-participation-and-death-penalties).

Use ordinary world pickup rules at the [wreck or corpse](phase-1-game-design.md#wreck-recovery) for both PvE and PvP deaths. Another player can collect what the character lost. Each drop exists once, with no reservation for the original owner or the killer. Personal encounter rolls remain separate. Unclaimed death drops disappear at [session cleanup](#session-cleanup) and never enter [Lost and Found](#lost-and-found).

### Storage access

During campaign play, the character must physically reach a station or other location offering storage services to use private storage or the shared stash, including Orebits deposits and withdrawals. Validate access when the transfer is requested. Leaving the facility with a menu open grants no remote access.

The facility provides access to the character's existing storage. Losing the station or leaving the universe does not destroy those deposits. [Location-specific lockers](phase-1-game-design.md#player-storage-and-dropped-items) remain a separate future option.

### Save timing and recovery

Use these proposed save boundaries for persistent profiles and accounts. Use the same outcome rules in a Guest session without writing a permanent save.

| When | What the server must preserve |
| --- | --- |
| A universe becomes playable | Save its identity, generated layout, initial state and clocks before admitting players. |
| A transaction completes | Record both sides of a trade, storage transfer, purchase or craft together. A retry returns the existing result. |
| An irreversible event resolves | Save the outcome and its consequences together before confirming success. Examples include a permanent death, retirement, station destruction, a unique handoff or a boss kill. Record eligible recipients and any pending rewards at that point. |
| A result or claim is delivered | Apply each [award or grant](../domains/gameplay/progression-and-rewards.md#idempotency-model) once. Save the receipt with the balance, item or progression change. Use the original recipients on retries. |
| Ordinary play continues | Batch changes such as exploration and background activity into consistent automatic saves. Save dependent changes together. Measure the interval in Phase 6. |
| A character leaves or the room closes | Finish the applicable combat exit rules, save outstanding changes and complete cleanup. Record the clock state on closure. A live reconnect restores control in place. A later visit uses the character's respawn point. |

**Recovery examples**

- **Boss defeated before pickup.** Preserve the defeat and the original personal rolls. If the room is lost, move each qualifying uncollected drop into [Lost and Found](#lost-and-found) once. A [rolled item](../domains/gameplay/inventory-and-hangar.md#persistent-rare-drops) becomes owned only on collection. Never recreate an already collected drop.
- **Reward interrupted.** If the server saved a unique handoff and paid one of three recipients, finish the two outstanding grants. Do not reopen the quest or evaluate the current party. A character's grant must remain recoverable even if the source universe later expires.
- **Write interrupted.** Read the last consistent state and reconcile any committed work before retrying. An uncommitted trade leaves the original ownership intact. A committed trade with a lost response must return its original result. If the outcome is uncertain, hold the affected transaction until it can be verified.
- **Upgrade fails.** Follow the [migration plan](../domains/technical/compatibility-versioning-and-migrations.md). Back up durable local profiles before upgrading and validate the new version before replacing the old one. For hosted data, plan and test recovery before deployment. Preserve the original if validation fails and report the problem.

### Interrupted combat

A client disconnect, a change of device and an ordinary shutdown follow the existing [combat rules](#disconnects-during-combat). While the server is still running, the character remains subject to the usual combat risks.

If the authoritative simulation itself is lost, treat unresolved campaign fights as full disengagement. Apply the [encounter reset rules](phase-1-game-design.md#death-and-narrative-memory) to surviving NPCs. Living characters return through [normal entry](#returning-to-a-universe). Discard transient combat state such as projectile positions. Preserve committed deaths, Hardcore retirement, consumed items, destroyed stations, completed objectives and earned rewards.

Players may modify their offline game and local saves. Accept that deliberately stopping the local server could end a Hardcore fight before a death is committed. Keep [offline progression separate from online accounts](#local-single-player-and-online-solo-play).

### Persistence checks

Try the same transfers at a storage facility, after walking away from it and while flying. Verify that only the first succeeds. Destroy the facility and retrieve the same deposits at another accessible site.

Stop the server immediately before and after a boss defeat is committed. In the first case, verify full disengagement, normal entry and the surviving boss's restored encounter state. In the second case, retry recovery twice and verify that the boss stays dead, rewards never reroll and each eligible drop can be collected only once. Repeat with a committed Hardcore death during an unresolved fight and verify that retirement persists. Disconnect only the client as a control and verify that the live fight continues.

Deposit Orebits with one character and withdraw them with another in the same mode. Verify that switching modes cannot reach the deposit. Put the first character in repair debt and check that the second character and shared stash retain their balances. Retry an interrupted transfer and verify that the funds move once.

Repeat a death under NPC fire and in PvP. Have another player and the owner try to collect the same drop. Verify that only one pickup succeeds, even after a retry. Leave another drop until the room closes and verify that neither player can recover it afterward.

Close a Private room before a guest collects a rare engine. Delete the universe and let the guest collect the engine elsewhere. Verify that a second character on the same account cannot claim it and that retrying collection after a disconnect cannot duplicate it. Repeat after the deadline and verify that the claim has expired.

Test an included item below the rarity threshold and an excluded item above it. Only the first enters Lost and Found. Pick up the first item before despawn in another run and verify that no claim appears. Repeat with the same item lost from a Mediumcore wreck and confirm it stays lost.

Have a guest recover the flight recorder, then delete that character after the session ends. Verify that the investigator can still receive the evidence and that a new character with the same name inherits neither the guest's journal nor their relationships. Delete the inactive universe separately and verify that the owner's characters and both accounts' shared stashes survive.

Sign in on a second device while the first is in a menu, a lobby and a live match in separate trials. Try a failed sign-in before each successful one. Verify that only the successful sign-in displaces the first session. Send a delayed stash withdrawal and a reconnect request from the old session. Neither may change the account or interrupt the new session.

Repeat during a Hardcore fight. Reconnect on the second device and verify that damage persists and only one device controls the character. If the character dies before reconnecting, apply retirement once. Verify that switching devices again cannot extend the original disconnect deadline.

Have two characters collect supplies independently before meeting the merchant. Turn in one character's supplies twice using two batches on a job without a cooldown. Verify that only the delivering character receives the two payouts and that the other character's supplies survive both turn-ins, a Mediumcore death and a visit to another universe. On a universe repeatable job, verify that a second character can finish after the first and that neither can repeat it in that universe.

Give three pilots the same task to destroy a pirate ship. One attacks and another earns loot eligibility by repairing the attacker in combat. A third party member stays out of the fight. Check that the first two each gain one kill and the third gains none. Repeat with the repair pilot outside the party and verify the same result.

Complete a unique quest inside a station. Include a party member flying outside and another in a different interior of that sector. Exclude a party member in another sector and a pilot in a different party. Repeat with a member disconnected in the completion sector, then in another sector, then with the reconnect window expired. Only the first disconnect qualifies. Retry the payout after a reconnect and verify that each eligible character receives it once.

Check [return visits](#returning-to-a-universe) with a pilot who leaves one universe in flight and another on foot. Verify that each visit uses the pilot's respawn point in the correct universe. Keep the character's map and journal for each universe intact.

Destroy the pilot's home in one universe. Place an inaccessible station closer than the nearest friendly station the pilot can use. Verify that the eligible station becomes home, survives a save and reload, and stays selected after the old station is rebuilt. Dock at the rebuilt station and explicitly set it as home again. Check that the other universe's selection never changes.

When no override exists, check the starting station first under the [same eligibility rules](#returning-to-a-universe). A proposed storage option is a single optional station ID on the character's existing discovery record for that universe. Verify that docking elsewhere leaves the choice unchanged and that explicitly setting the starting station again clears the override. Leaving the game must never write a logout location.

Complete a timed job in universe A and try the same job in universe B. Verify that the character must wait until the original deadline, even if A closes. Try with a second character on the same account, then let the deadline pass while the first character is offline. On return, verify that the first character can take the job again in either universe.

Test [Public universe expiry](#public-universe-dormancy-and-expiry) with two characters who visited both A and B. Let A expire while a quest cooldown is still active. Verify that both characters lose only their A-specific records and the cooldown still applies in B. Check ordinary inventory, progression, faction standing, shared stashes and private saves before and after cleanup. Repeat with a return before expiry and verify that a stale cleanup request skips both an active universe and a newer period of inactivity.

Verify that a [room ban](#local-moderation) cannot be bypassed by switching characters or using a code while that room exists. Confirm that the same account can still enter an unrelated universe.

Test the [cooperative session](phase-1-game-design.md#cooperative-session) with a guest who retrieves the flight recorder before meeting the investigator, then disconnects. Save and reopen with the owner alone. Verify that the recovery flag persists, the investigator still needs the evidence and the owner's first interaction completes the handoff. Repeat with two players talking to the investigator at once. Resolve the objective once, preserve the identities of both finder and speaker, and keep their journal entries private. A fresh universe still has its own investigation.

Apply the same ownership model to [Local Profiles and online accounts](#local-single-player-and-online-solo-play). Keep character progression, universe state and shared definitions separate. Trace a Softcore pilot taking a [cannon with a minimum drop tier](phase-1-game-design.md#difficulty-and-loot) into a lower-tier universe. Verify that a Softcore recipient who has never played at that tier can trade for it and equip it, and that neither trading nor storage can move it into Hardcore. Apply the [single-login rule](#online-account-sessions) to concurrent access. Interrupt a trade during a save. Verify that recovery leaves the cannon with exactly one owner and that retrying the trade cannot duplicate it.

Run the [save and recovery examples](#save-timing-and-recovery) through both persistent routes. Verify that Guest play leaves no save and that an unavailable account API cannot redirect an online write into a Local Profile.

Store the shared gate network separately from [personal discovery records](phase-1-game-design.md#discovery-records). If hidden shortcuts are included, verify that discovering one adds a marker to the pilot's map while the route remains usable by anyone who finds it.

Test [shared progression](phase-1-game-design.md#shared-progression) against the [existing reward plan](../domains/gameplay/progression-and-rewards.md). With a Softcore character, trace an arcade reward into the RPG and an RPG upgrade back into arcade play. Verify that retrying a match result grants the reward only once, that the correct character receives it and that neither activity transfers rewards between Softcore and Hardcore.

Test [Softcore participation penalties](phase-1-game-design.md#softcore-participation-and-death-penalties) with zero, one and several deaths in separate Arcade rounds. Verify that each participant takes persistent damage once at round end, including when the server retries the result. Compare with narrative play and one-shot missions, where the penalty applies per death.

Test [piloted ship destruction](phase-1-game-design.md#death-penalties) in campaign play and one-shot missions. Verify that losing the ship and pilot together triggers the pilot's penalty once. If teammates finish the encounter, check that the pilot retains participation credit.

Test [wreck recovery](phase-1-game-design.md#wreck-recovery) with a Mediumcore pilot carrying a spare weapon and freshly collected materials. Verify that each item assigned to the wreck can be recovered exactly once, equipped gear takes durability damage and stored items remain untouched. Recover one item and leave the rest. After [session cleanup](#session-cleanup), verify that the pilot keeps the recovered item, loses the rest of the drops and can still repair and use the same ship.

Test a Softcore pilot and a Mediumcore pilot in the same Softcore universe. Give both a positive wallet balance. Both take durability damage and drop Orebits. Only the Mediumcore pilot drops carried inventory, regardless of who opened the universe. Verify direct trading, shared stash access for characters on the same account and exclusion from Hardcore universes and storage.

Test [durability and repair credit](phase-1-game-design.md#durability-and-repair-credit) with a solo Softcore pilot away from a station, one ship at zero durability and no Orebits. Verify that the pilot can reach repairs without flying the broken ship, repair it on credit and resume play. Check that the balance persists across reconnects, ordinary purchases cannot add to the debt and earnings reduce it. Repeat while already in debt. For a broken weapon or module, verify that it stays owned and unusable until repaired.

Test the [Hardcore retirement](phase-1-game-design.md#hardcore-retirement) transition with three characters. Retire one voluntarily, let another die in a campaign and let the third die in a one-shot mission. Check that the campaign remembers the death and that voluntary retirement creates no death record. A fallen player cannot rejoin the ongoing Hardcore mission as Softcore.

After reconnecting, verify that all three characters can join Softcore Arcade matches, one-shot missions and a new Softcore campaign. Check that progression and personal items carry over exactly once, the Hardcore shared stash stays intact and the characters have access only to Softcore trading and shared storage. Verify that none can return to a Hardcore universe, even one their account owns. If location storage is added, verify that its contents stay in the original universe through retirement.

Verify independent account ownership with the [shipyard example](phase-1-game-design.md#universe-entry-rules). After the account's only Hardcore character dies, check that the account still owns the universe. Create a new Hardcore character on that account and reopen it. Confirm that the battle outcome persists while the new character starts with their own map and journal.

Check [campaign replay](phase-1-game-design.md#after-the-campaign) with one character and two universes of the same mode. Resolve the conflict in the first, close the room and start a fresh campaign in the second. Return to the first and verify that it remains playable with its original resolution and consequences intact. Reopen the second and verify that its separate progress persists.

Trace one event into the internal world journal and two characters' personal journals. Give both characters the same remark but let only one learn its relevance. Verify that both can find the remark and only the informed character sees the mission link. Check that reconnecting or switching universes reveals neither the world journal nor another character's private knowledge.

**Phase 3 outcome.** The [ownership rules](#data-ownership), [save boundaries](#save-timing-and-recovery) and [recovery checks](#persistence-checks) define the persistence plan. Phase 4 covers storage capacity, item rarity, drop amounts and collection details. Phase 5 covers narrative memory retrieval. Phase 6 covers schema changes, storage performance, save intervals and recovery testing. Keep optional single-player checkpoints and station-specific lockers outside the baseline.

## Phase 4 — Gameplay systems

### Equipment variation

Equipment determines [combat abilities](phase-1-game-design.md#classless-character-builds). An authored base model defines what the equipment does. Each drop can roll multiple compatible affixes independently. Store those rolls on the [individual item](../domains/gameplay/inventory-and-hangar.md#owned-item-identity) so equipping, trading or reloading it preserves the same properties.

Affixes can adjust numbers, introduce tradeoffs or add a secondary benefit such as life steal. Keep the weapon's defining behaviour on its base model. For example, a fragmentation cannon could leech health on a hit. A generic affix that splits projectiles or makes defeated targets explode would give unrelated weapons the same signature attack.

**Rare item names.** The narrative engine can name a rare item with multiple affixes using its base model and rolled effects. The game determines the properties before asking for a name. Keep the base model and actual effects visible so players can compare drops. No separate random name list is needed.

**Proposed fallback.** Show the base model name immediately and keep the item usable without inference. Once a generated name is accepted, save it on that copy so the name follows it through trades and reloads.

### Item rarity and recovery

Equipment tiers overlap. An excellent early roll can beat an ordinary weapon from a later tier for a while. Later models have higher ceilings. Compare actual firing cycles and a useful secondary effect across adjacent tiers. An early model's best roll should still fall short of top endgame gear.

**Finite power.** Set an upper bound on the combat power available from equipment, including affixes and any upgrades. Raising Threat Level indefinitely cannot produce ever-stronger versions of the same equipment. Character level [grants no combat power](phase-1-game-design.md#classless-character-builds).

**Progression curve to test.** During ordinary play, aim for a steep rise toward the ceiling. One interpretation of the bell curve is that the largest gains per hour come in the middle of progression, then taper as the build approaches its maximum. Plot gains per hour separately from total build power. This describes pacing and leaves the distribution of individual affix rolls open.

**Horizontal progression.** Keep drops useful for other builds. For example, a pilot with a nearly complete missile loadout might find a beam weapon worth keeping, then look for a compatible ship and cooling modules. Measure the time to assemble a playable second build separately from the time to perfect the first.

Use [content-specific loot tables](phase-1-game-design.md#difficulty-and-loot). Each eligible participant rolls independently against the same source. A well-equipped friend can help a new pilot earn a late-game drop by tackling the encounter together. Do not require the pilot to grind through every previous equipment tier.

Define item rarity tiers, expected drop rates and how readily players can replace lost gear. Use these to choose the [Lost and Found](#lost-and-found) threshold and identify individual exceptions. Playtesting can then check whether the rule protects important finds while keeping ordinary pickups worthwhile.

### Equipment synergies

Make the main playstyles accessible through ordinary gear. Rare equipment and selected affixes can enable more specialized builds. A build-defining affix can change which items work well together while preserving the [base weapon's behaviour](#equipment-variation). Choose specific effects once the combat mechanics are defined.

Ship and on-foot loadouts are independent. An affix can affect compatible items in the same loadout. A ship module might boost all mounted energy weapons. A suit modifier might improve healing from other personal gear. Neither bonus can cross between the two loadouts. The same restriction applies to passive and triggered effects.

Test a pilot with a ship bonus and a personal bonus that affect the same statistic. Equip and remove each source in turn. Check that only compatible targets in its own loadout change. Dock and launch repeatedly, then reconnect. Verify that each active bonus applies once and that the other loadout stays unchanged.

### Arcade equipment and consumables

Use [mode presets](../domains/gameplay/modes-and-match-rules.md#preset-driven-room-modes) to decide what players can bring into each Arcade round. Deathmatch uses personal loadouts. Other presets can allow full or restricted loadouts or supply all equipment. A character can still [earn persistent rewards](phase-1-game-design.md#shared-progression) in a round that supplies all its equipment.

Apply the [loadout eligibility rules](../domains/gameplay/player-build-and-loadouts.md#buildeligibility) before selection. Show eligible choices and explain restrictions. The server validates the submitted build against the same rules. Include RPG equipment and affixes in the [restriction categories](../domains/gameplay/player-build-and-loadouts.md#mode-rule-restriction-categories).

Keep temporary power-up pickups in Arcade. Where the preset permits it, a [weapon pickup](../domains/gameplay/player-build-and-loadouts.md#pickup-interaction) can fill an empty compatible slot or temporarily replace a weapon for the round. Neither issued gear nor a pickup changes the saved loadout.

In campaigns and one-shot missions, collect weapons into inventory and equip them deliberately. Players choose when to use consumables. For example, picking up a shield booster adds it to inventory. Using it consumes the item and starts the temporary effect.

Test the same character in a restricted round and one with a fully issued kit. Verify that the server rejects a disallowed selection, temporary equipment disappears at round end and the character retains earned rewards. Check that collecting a booster in a mission leaves it available until the player activates it.

**Open question.** Should Deathmatch use the full power of a player's rolled stats and affixes, normalize equipment power while preserving build choices, or support both through match rules?

If a mode supplies every item, decide how its [round-end participation penalty](phase-1-game-design.md#softcore-participation-and-death-penalties) works before including it. Deathmatch uses the personal equipment rule.

### Universe threat levels

Use one numbered **Threat Level** for the whole universe. Start at 1 with no designed maximum. Keep the universe's [Softcore or Hardcore mode](phase-1-game-design.md#universe-entry-rules) independent. The same difficulty applies to every sector and interior. Each encounter retains its own starting strength. Players can outgrow a patrol and still struggle with a fleet in the same universe.

The owner of a Private universe can raise or lower its Threat Level between sessions. A Public universe keeps its creation tier for life. These rules follow universe ownership regardless of whether the room is Open or Closed.

The game uses the selected tier and the encounter definition to set the opposition. Changing gear, joining a fight or leaving it cannot rescale the enemies. Everyone fights the same opponents. A better weapon always gets its full benefit against an unchanged target. Keep a universe's history, including defeated story bosses, independent of difficulty.

#### First balance experiment

These values are illustrative. Let `n = Threat Level − 1`. Give each enemy its authored health multiplied by `1 + 0.08n` and its base damage per hit multiplied by `1 + 0.04n`. Both use the original profile each time. The slower damage increase gives pilots more room to react while learning tougher formations.

Give each encounter a base budget `B` measured in points. Try `B + floor(B × min(n, 10) / 10)` points. The budget doubles by tier 11 and then stops growing. Health and damage continue to rise. Map-specific limits on simultaneous enemies still apply.

| Threat Level | Patrol budget | One possible patrol | Health per enemy | Damage per hit |
| --- | ---: | --- | ---: | ---: |
| 1 | 6 | 3 fighters | 100% | 100% |
| 6 | 9 | 3 fighters and a jammer | 140% | 120% |
| 11 | 12 | 3 fighters and a frigate | 180% | 140% |
| 21 | 12 | 3 fighters and a frigate | 260% | 180% |

**Patrols and groups.** In this example a fighter costs 2, a jammer 3 and a frigate 6. Start with the required roles, then add or substitute units from that encounter's roster within budget. Prefer formations that introduce a tactical choice. Reject combinations that exceed the map's active enemy limit, stack too many disabling effects or require a unit that does not belong at this site. Leave spare points unused when no legal upgrade fits. Save the chosen formation with the encounter so that loading a chunk cannot reroll it.

**Bosses and authored fights.** Preserve the boss, objectives and scripted participants. Spend extra points on permitted escorts or reinforcement waves at existing encounter triggers. Keep a solo duel one-on-one when the author excludes reinforcements. On foot, check available lanes, cover and entrances before adding units. In space, check firing arcs and escape routes.

**Rewards.** Higher tiers improve the odds of existing drops within the [equipment ceiling](#item-rarity-and-recovery). A tougher version of an early patrol still uses its own loot table. Consider minimum drop tiers for the small pool of difficulty-specific items. Leave the exact thresholds and rates open.

Test a Private universe with a defeated story boss and a completed weapon. Raise the tier between sessions, then lower it. Verify that the boss stays dead, the weapon retains its stats and the new tier applies to fresh encounters. Repeat with a Public universe and verify that neither its creator nor a returning player can change the tier.

### Gameplay review

Tune the fraction of [carried Orebits lost on death](#wallets-and-death-drops) alongside repair costs. Compare the value of returning to a corpse or wreck with the risk of another player reaching it first. Check both space and on-foot play.

Review each candidate against the Phase 1 gameplay loop. Identify how the selected systems interact and which rules they share.

| Area | Subjects to evaluate |
| --- | --- |
| Character | Attributes, skills, equipment, health, death, advancement, faction standing and on-foot combat |
| Spacecraft | Ship classes, modules, loadouts, damage, repair, carried inventory, wreck recovery, docking, boarding and space combat |
| Universe | Systems, locations, factions, merchants, NPC populations, encounter generation and environment simulation |
| Activities | Exploration, missions, contracts, gathering during ordinary play, trading, simple crafting, piracy and bounty hunting |

Check [optional PvP](phase-1-game-design.md#optional-pvp) against [match rules](../domains/gameplay/modes-and-match-rules.md), [team relationships](../domains/gameplay/teams-and-team-rules.md#damage-relationships) and [damage eligibility](../domains/gameplay/damage-and-healing-rules.md). Verify that new campaign universes and configurable matches offer two settings, non-PvP (default) and PvP. Each player can opt into combat in a non-PvP universe or match by setting their own flag. Preserve the rules of both Deathmatch modes.

Test two opponents with neither, one or both players flagged. In non-PvP, allow damage only when both opponents are flagged. In PvP, allow damage in all three combinations. Check direct hits and area damage in space and on foot. The existing co-op rules put everyone on one team and block friendly fire. Define how the campaign identifies opponents while preserving protection for teammates.

For exploration, trace one discovery from the first clue through investigation to its payoff. Use that example to evaluate navigation, search tools, hazards and rewards.

Check [mining and salvage](phase-1-game-design.md#gathering-materials) with an ordinary combat loadout. Follow minerals from a broken asteroid and parts from a wreck through collection and crafting. Keep dedicated mining, salvage and merchant professions out of scope.

Test [multiple NPC merchants](phase-1-game-design.md#npc-merchants) against the [shop plan](../domains/gameplay/shop-commerce-and-economy.md#rpg-merchants). Compare two specialists using the same catalog. Have two eligible characters buy the same rare offer in succession. Separately, verify that a visitor with sufficient faction standing can buy a faction item even when the host cannot. Check that merchant offers respect the source and minimum drop tier of restricted gear.

Check that adding a customer does not copy the catalog into their save. If real-world stock rotations are used, reopen the shop within one period and again after a period has elapsed with the universe closed. Verify that reopening alone cannot reroll stock and that unrelated paused events stay paused.

During playtesting, compare the [Softcore recovery options](phase-1-game-design.md#softcore-recovery-in-space) after the same ship loss. Measure time to repair and rejoin the group. Check whether dying creates a travel shortcut and whether a solo pilot can still recover if the intended station is unavailable.

Tune the amount of carried inventory dropped by Mediumcore characters during playtesting. Compare the cost of returning to a wreck with the value of the items left behind. Include deaths on foot when evaluating how much players risk on a trip.

Test [on-foot recovery](phase-1-game-design.md#softcore-recovery-on-foot) at the map entry point in both a small station and a large outpost. Check the return trip to the encounter and verify that a teammate still fighting sees no reset when another player respawns.

Check [shared combat mechanics](phase-1-game-design.md#shared-combat-mechanics) by moving, turning, targeting and firing in a sector and an interior. Compare how the same inputs work in open space and on clear ground. Then add a terrain obstacle and check how it affects movement and projectiles.

Trace [natural progression into endgame](phase-1-game-design.md#natural-progression-into-endgame) for a solo pilot and a campaign player who flies between sites and prefers fighting on foot. If locations or recipes have progression requirements, verify that a character can use a traded item before qualifying to visit its source or craft it.

Separately, check [progression without piloting](phase-1-game-design.md#shared-progression). Identify which on-foot Arcade activities and standalone missions can take a Softcore character from starter gear to endgame. Check the same path using one-shot missions alone for active Hardcore. Flag gaps in activity or reward coverage, including any assumption that players must visit a campaign location to obtain an essential upgrade.

Test [Threat Level](#universe-threat-levels) in space and on foot. Use the same encounter and formation at a fixed tier. Compare a starter build, an endgame build and both together. Have the veteran join, swap equipment and leave. Verify unchanged enemy stats, roster and loot table. Confirm that improving a weapon shortens the fight and that an early patrol can eventually become easy.

Repeat the encounter with [identical builds](phase-1-game-design.md#classless-character-builds) at different character levels. Verify that changing only the level leaves equipment eligibility, combat stats, abilities and enemy stats unchanged.

In a difficult two-player fight, have the newcomer miss a key attack. Repeat with better gear on the other player and check whether the upgrade helps the pair recover. Then keep both loadouts fixed and compare runs where the newcomer contributes throughout with runs where they stand aside. Look for a clear benefit from both the upgrade and the newcomer's participation.

Compare [difficulty and loot](phase-1-game-design.md#difficulty-and-loot) across tiers for the same patrol and boss. Measure time to kill, time to react to a dangerous hit, visible projectiles, server tick cost and useful drops per hour. Test formation changes separately from health and damage, then together. Watch for crowding, unavoidable kills and long fights with no new decisions. Check that trade and use stay unrestricted within the same mode.

Trace two uses of the same unwanted item in separate runs. Sell it to a merchant in one run. In the other, dismantle it and use the [stackable materials](../domains/gameplay/inventory-and-hangar.md) in a [simple recipe](phase-1-game-design.md#crafting-and-equipment-changes). Check that each transaction consumes its inputs and grants its output once. Evaluate whether the same recipe system could support optional gear upgrades and modifications.

Check that crafting requires the ingredients and a crafting station. Under the baseline rules, a new character with both can make any item with a recipe. If a recipe has a progression requirement, check crafting before and after meeting it.

**Output.** Focused system plans for the new game. Use the [Space Rocks gameplay index](../domains/gameplay/!INDEX.md) for examples. For each selected activity, define inputs, consequences, failure cases and a way to verify it in play.

## Phase 5 — Adaptive narrative framework

Work with campaign authors to test [event timing](#campaign-pacing). Compare two versions of the same ambush. In one, the captain already has a departure time and the convoy leaves even if the crew never meets her. In the other, filing her testimony puts her on the next convoy. Once she departs, the attack can happen without the players in either version.

Test whether players can tell when a detour is safe and what action puts the captain at risk. Check whether they feel free to pursue a side mission after the immediate danger passes. In a shared universe, include a pilot who was elsewhere when a teammate filed the testimony. Keep both versions provisional.

Test two routes through the same campaign conflict. Check that later encounters reflect what happened along each route and what each NPC could reasonably know, including when players found an unplanned solution.

Check the [fleet objective](phase-1-game-design.md#shared-missions) against the actual outcome. If players destroy the fleet using station defenses, credit the destruction even if they never launch a ship. If they win a skirmish but the rest of the fleet escapes intact, the objective remains open.

Test [campaign resolution](phase-1-game-design.md#campaign-resolution) in both directions. An unforeseen solution that satisfies the authored conditions should end the conflict. Playing through a suggested finale while the conflict remains unresolved should leave it open. Check that the narrator describes the events that occurred and treats the author's suggested scenes as optional.

Define which authoritative events the narrative system may observe, which changes it may propose and how the game validates them. Cover NPC memory and cognition, faction behavior, dynamic missions, continuity across sessions, local inference budgets and play when inference is unavailable.

Use the [journal example](phase-1-game-design.md#personal-and-world-journals) to test whether the narrator and NPCs can recall relevant events while keeping private discoveries, witness claims and established facts distinct. Compare direct journal lookup with Reliquary or its libraries using the same facts and access rules. A missing or stale memory must never rewrite a committed outcome.

Test [rare item naming](#equipment-variation) with a plasma cannon that rolls life steal and improved cooling. Equip or trade the cannon while the request is pending. Verify that a delayed name applies only to the intended copy, a duplicate reply cannot rename it again and a failed request leaves the item usable with its original stats.

Define how the narrative framework observes confirmed events and submits proposed actions to the authoritative Bevy simulation. Identify which capabilities could belong to Enclave and which depend on this game's rules. Trace a completed contract through a delayed response, a duplicate response and an unavailable model.

**Output.** Narrative framework specification and integration contracts, including fallback behavior and the limits of narrative authority.

## Phase 6 — Technical and platform realignment

Show [universe type and room access](#universe-type-and-room-access) separately in the room browser and join flow. Verify that [local moderation](#local-moderation) is available only to the private universe owner and that access to one game grants no platform-wide privileges.

Design the menus around the [station start](phase-1-game-design.md#starting-at-a-station). Walk through selecting a character, creating or joining a compatible universe, arriving on foot and launching the starter ship. Decide how to provide pregame and docked access to inventory, hangar and shop functions. Check that players can enter Arcade directly. Check that the in-game inventory, map and journal leave the action visible on smaller screens.

Design the Rust and Bevy architecture for the agreed game. Define how the simulation advances independently of rendering, how local and hosted games run the same rules, and how clients stream nearby maps. Trace one pilot docking while another continues fighting outside. Confirm that changing what the first client renders leaves the shared simulation running and advances each entity only once per tick.

Choose the network protocol, replication strategy, save formats, development tools and content workflow. Cover simulation budgets, modding, authentication, hosting, packaging, deployment and verification. Verify the same campaign rules in the local package and the hosted deployment, including the separate identity and storage routes.

Measure [automatic save](#save-timing-and-recovery) costs during a busy eight-player encounter on each storage route. Test migration failures, lost responses and restarts during reward delivery. Choose the save interval for ordinary changes using measured tick times and the amount of progress at risk.

Check that [guests can join an active private universe](phase-1-game-design.md#guest-access-at-launch) at launch without requiring a social system, Discord integration or permission to restart the universe independently.

**Output.** A technical plan for the Bevy game with measurable checks for the selected release scope. Consult the Space Rocks [realtime protocol](../protocol/realtime-protocol-architecture.md), [runtime budgets](../domains/technical/runtime-performance-and-scale-budget.md) and [quality gates](../domains/technical/verification-and-quality-gates.md) for useful scenarios. Measure the new implementation independently.

## Phase 7 — Development roadmap

Set development milestones here once the full design and its dependencies are understood. The preferred sequence is to build a working RPG foundation, then integrate the adaptive narrative framework. Evaluate this order against the earlier design work before committing to a schedule.

For example, the RPG could already support salvaging a recorder, handing it over and saving the outcome. The framework could then use those same events to shape what an investigator says and how other characters respond. Design both parts together so the game records the facts the narrative will need.

Derive the development plan from the agreed gameplay and technical requirements. For each milestone, describe a playable outcome, the systems it depends on and the checks that demonstrate it works. Use examples from Space Rocks when they clarify a requirement. Leave its branch integration and unfinished work on its own roadmap.

Include the four [standalone Arcade modes](phase-1-game-design.md#standalone-arcade-modes). Verify that each can start, reach its own end condition and report results without loading a campaign. Decide their delivery order alongside the campaign and one-shot missions.

**Output.** A dependency-ordered implementation roadmap for the new game with playable milestones, release targets and acceptance tests.

## Related docs

- [Phase 1 design record](phase-1-game-design.md)
- [Maintainer map](../../maintainer-map.md)
- [P4 integration history](../p4-team-contracts-worktree-status.md)
- [Behavioral contracts](../../development/behavioral-contract-matrix.md)

## Notes

Rust and Bevy are settled. Record other technology choices as the relevant design work settles them. Keep historical plans available when a decision changes.
