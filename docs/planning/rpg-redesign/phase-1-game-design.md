---
author: brian
created: "2026-12-25"
document_id: 0bb2ff22-dcae-4db3-a5c5-338a931f7a95
document_type: general
policy_exempt: false
summary: Design direction and open decisions for the first phase of the Space Rocks RPG.
---
# Phase 1 — Game design and scope

Parent index: [RPG Redesign](!INDEX.md)

## Purpose

Describe the experience a player returns to, then use that experience to decide which systems belong in the first playable version.

## Overview

Space Rocks is exploring a multiplayer RPG where a player can bring an established character into a shared universe. The character carries progression across visits. The universe has its own history. Adaptive narrative should accommodate the consequences when a visitor changes events.

## Agreed direction

| Decision | Consequence for play |
| --- | --- |
| Space Rocks is a multiplayer action RPG. | Fighting bosses and pursuing different or better gear are examples of what could bring players back. |
| Space combat and on-foot gameplay have roughly equal importance. | Players should have considerable freedom to choose how much time they spend in each. There is no target split for an individual session. |
| Jump gates connect sectors. | A sector is a space map where players pilot their ships. Gates let pilots cross long distances without crowding destinations together or requiring long stretches of empty travel. |
| Players leave their ships to enter interiors. | An interior is an on-foot map, such as a station or a planetary outpost. |
| Both map types use toroidal geometry. | Pilots can fly across a sector boundary and emerge on the opposite side. Interior layouts conceal the wrap so the space feels bounded. |
| Universe generation combines authored story nodes with procedural variation. | The narrative can rely on key places or connections when a universe begins. Other details can vary between universes. |
| Character data and universe data are independent. | Choosing a character and choosing the universe to play in are separate decisions. |
| A character retains faction membership, rank and standing. | A character who earned a faction's trust keeps that standing when visiting another universe. |
| Faction standing is progression. | The narrative must be able to account for a visitor whose existing relationships change local opportunities or disrupt events. |

## Working example

A pilot who has earned a pirate faction's trust joins a friend's game. That standing travels with the pilot. A contact could offer access to a job that the host could not obtain alone. Whether the crew takes it and how the local authorities respond are matters for play. The specific job remains illustrative.

## Session design

Consider a pilot who spends the evening hunting hostile ships and another who spends it exploring a station on foot. Both are representative players. When evaluating progression, check whether a preferred play style repeatedly forces someone into the other one to obtain essential upgrades. How far a player can specialize remains open.

Direct player trading and basic crafting are possibilities. The need for a broader economy is undecided.

## Exploration and travel

The current preference is to keep exploration in support of the action RPG. A dedicated exploration career would expand the scope. A limited set of maps could give the narrative a defined geography while leaving room for discoveries within each map.

For each story node, identify what the narrative needs to be true when a universe begins. For example, a mission might require a particular station and a way to reach it while allowing the surrounding asteroid field and nearby wrecks to vary. The station and its surroundings are illustrative.

The number of maps, the layout of the gate network and the specific elements to generate remain open. Decide separately how a location can change through play and what persists on return visits.

## Interior boundaries

In [Phase 2](planning-roadmap.md), check how the interior layout hides the wrap from the camera and prevents unintended shortcuts. For example, two characters near opposite edges should not be able to see or shoot through solid exterior walls simply because the simulation places them close together.

## A changing universe

Factions should be able to change an unoccupied sector while the players are elsewhere. For example, a station might come under attack, fall and eventually be rebuilt. This should work without running ship movement, collisions and combat in every sector. Destruction and recovery are desirable, but the rules for permanent losses, protected story nodes and replacement remain open.

One option for [Phase 2](planning-roadmap.md) is to schedule events on a shared universe clock. An off-screen battle could track the forces on each side, station damage and the next decision time. If a player arrives, the local simulation takes over from that state. Test that the scheduled outcome cannot also resolve the same fight and that leaving and returning cannot reset the battle.

## Universe time

An empty sector can keep changing while players are active elsewhere in the universe. Closing the room is a separate decision about time. Support both a complete pause and selective use of real-world time. A complete pause is the preferred default.

| Timing | Effect when the room reopens |
| --- | --- |
| Universe time | Events resume with the same time remaining as when the room closed. |
| Real-world time | Only events explicitly tied to this clock count time spent away. Other events remain paused. |

For example, a repair with two hours remaining could finish overnight if it uses real-world time. A nearby battle using universe time would resume where it stopped. Which events, if any, use real-world time remains open.

In [Phase 2](planning-roadmap.md), consider checking elapsed deadlines when the room reopens. Verify that an overdue event resolves once and that its consequences do not advance paused events through the offline interval.

## Current question — progression

Can a player reach the endgame almost entirely through space combat or almost entirely on foot, or should some major milestones require both?

## Remaining scope

Describe what players can discover in space and on foot, what makes a discovery worthwhile and what carries into their next session. Then address solo and cooperative play, character progression, universe creation, player agency, adaptive narrative and the place of arcade modes.

Keep proposed activities, faction-wide consequences, individual NPC memories, limits on transferring possessions and hosting details open until their effects on the gameplay loop are clear.

## Related docs

- [Seven-phase planning roadmap](planning-roadmap.md)
- [Player experience systems](../domains/gameplay/player-experience-systems.md)
- [Levels, missions and content](../domains/gameplay/levels-missions-and-content-structure.md)
- [Progression and rewards](../domains/gameplay/progression-and-rewards.md)

## Notes

Record one answer at a time. Phase 1 should leave a concrete example of play, the core loop, the first playable scope and a list of features to revisit later.
