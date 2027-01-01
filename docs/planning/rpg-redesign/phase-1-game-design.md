---
author: brian
created: "2026-12-25"
document_id: 0bb2ff22-dcae-4db3-a5c5-338a931f7a95
document_type: general
policy_exempt: false
summary: Agreed player experience, gameplay loop, campaign rules and deferred decisions for the Space Rocks RPG.
---
# Phase 1 — Game design and scope

Parent index: [RPG Redesign](!INDEX.md)

## Purpose

Space Rocks already has a playable multiplayer arcade game. Describe the full intended game from the player's perspective, including how the RPG and Arcade fit together. [Phase 7](planning-roadmap.md#phase-7--development-roadmap) sets development milestones.

## Overview

Space Rocks is a multiplayer action RPG with simple arcade combat in space and on foot. Its purpose is to demonstrate how an adaptive narrative engine can support one authored campaign built around a central conflict. Players bring established characters into a shared universe where earlier decisions shape later encounters.

Keep the action RPG systems simple. Focus the project's ambition on how the adaptive narrative responds to what players do.

## Agreed direction

| Decision | Consequence for play |
| --- | --- |
| Space Rocks is a multiplayer action RPG. | Fighting bosses and pursuing different or better gear are examples of what could bring players back. |
| Keep the four existing arcade modes alongside the RPG. | Players can start an Arcade Survival, Score Attack, Free-for-all Deathmatch or Team Deathmatch session without starting a campaign. |
| Campaign universes and configurable matches offer non-PvP (default) and PvP. | In non-PvP, opponents can fight each other if both flag for PvP. |
| Arcade, one-shot missions and narrative play advance the same character progression. | Active Hardcore characters can enter narrative universes and one-shot missions. Retirement unlocks Arcade and preserves access to one-shot missions. |
| Softcore Arcade participation carries a persistent equipment penalty once per round. | At round end, apply damage comparable to one narrative death regardless of the number of deaths in the round. |
| Hardcore characters can retire voluntarily at any time. | Death or voluntary retirement permanently ends that character's Hardcore career. The preferred design moves the character directly to Softcore. |
| The campaign uses authored nodes centred on one conflict. | Players can find different paths through the same story. Separate subplots are outside the scope of Space Rocks. |
| The author defines what resolves the central conflict. | Players choose how to reach that outcome. The narrator tells the ending from what actually happened, using the author's intentions and ideas as optional guidance. |
| Campaign completion leaves the universe playable. | Players can return to the consequences of their choices. Public universes can expire through inactivity. Replaying the campaign starts in a new universe. |
| The narrative engine works in the background. | Players experience what feels like an endlessly branching story through the people they meet, the choices they make and occasional surprises. |
| The narrator can establish new facts when needed, directly or through the game engine. | Established facts stand even if no player has discovered them. The narrator cannot rewrite them or invent a replacement. |
| NPC conversations support suggested replies and freeform text. | Players can choose a response or put it in their own words as the conversation unfolds. |
| Freeform dialogue can open paths beyond the suggested replies. | A new plan can proceed when the game mechanics support it and the NPC has a believable reason to agree. |
| Mission objectives generally describe the outcome players need to achieve. | Players can change tactics or discover an unexpected solution and still satisfy the same objective. |
| Earlier discoveries count toward later objectives. | Recovering evidence can satisfy a prerequisite before anyone learns about the investigation. The next player to speak to the investigator can complete the handoff. |
| Character progression is classless. | Equipment determines combat abilities in the current design. Players can change their build by swapping gear. |
| Character level primarily signals experience. | Two characters with identical builds have equal combat power at any level. Level never restricts item use. |
| Space combat and on-foot gameplay have roughly equal importance. | Players should have considerable freedom to choose how much time they spend in each. There is no target split for an individual session. |
| On-foot combat uses the same mechanics as space combat. | Slight changes to movement physics, different maps and the presence of terrain distinguish fights on foot. |
| Space is the campaign overworld. Each sector is a zone. | Campaign travel assumes players fly between destinations, even when they prefer to fight on foot. |
| Characters can reach endgame without piloting a ship. | Players who never fly advance through on-foot Arcade activities and standalone missions, subject to the usual character mode rules. |
| Endgame develops naturally through play. | Players can pursue rare gear, refine their builds and take on tougher encounters without a separate endgame unlock. |
| Some optional encounters can require a group. | Solo players can reach endgame without completing those encounters. |
| Multiplayer encounters award personal loot. | Each eligible participant rolls independently. Balance drops so players have a reason to trade with one another. |
| Players can sell unwanted gear to NPC merchants or dismantle it for crafting materials. | Simple recipes give players a use for spare equipment even when they have no trading partner. |
| NPC merchants carry different stock. | Players can buy some crafting materials, occasionally find expensive high-value gear and earn access to faction offers through reputation. |
| Mining and salvage are part of ordinary play. | Players can gather materials with their normal loadout. Mining, salvage and trade have no separate profession progression. |
| Crafting uses materials and a crafting station. | Recipes require no blueprints or training. A minimum character level for some recipes remains an option. |
| Any contribution that brings a character into combat in an encounter qualifies them for personal loot and experience from that encounter. | Players can help another crew without joining its party or meeting a minimum damage quota. |
| Death preserves encounter credit. | A participant still gets their personal loot roll and experience if the group wins before they return. |
| Destruction of a piloted ship counts as the pilot's death in campaign play and one-shot missions. | Apply the same character death rules as on foot, including retirement for Hardcore characters. |
| [Docking](planning-roadmap.md#docking-and-station-destruction) stores the ship safely. | If the station is destroyed, characters still inside die and their stored ships survive. |
| A station under attack sounds a station-wide alarm and displays its remaining health. | Pilots [escape the station](planning-roadmap.md#docking-and-station-destruction) when the server accepts their launch. |
| A station that turns hostile while a pilot is inside still allows departure. | A pilot who reaches their ship can launch. Station defenses can target the ship immediately on launch. |
| A Hardcore universe remembers character deaths. | Those deaths remain part of its history across sessions. Softcore deaths generally leave no lasting narrative record. |
| Named NPCs can die permanently in any universe. | Even a central campaign character stays dead. Later events and conversations must respect that death. |
| Characters have three death penalty tiers. | Softcore takes durability damage and drops some carried Orebits. Mediumcore also drops carried items. Hardcore retires to Softcore. |
| Softcore and Mediumcore characters keep their ships and equipped gear. | At zero durability, the player must repair the ship or item before using it again. |
| Universe difficulty applies across all sectors and interiors. | A [Private universe's owner](planning-roadmap.md#universe-threat-levels) can change its Threat Level between sessions. Public universes keep their original level. Both modes support the same range. |
| Higher difficulties improve odds at the relevant loot sources. | Keep a small pool of difficulty-specific drops. Characters in the same mode can trade and equip them freely. |
| Players choose a death penalty tier at character creation. Universes have two permanent modes. | Softcore and Mediumcore characters share Softcore universes. Only active Hardcore characters can enter Hardcore universes, even when empty. |
| Player storage is separate for each mode. | Any future storage tied to a location inherits its universe's mode. |
| Each character has private storage and access to a shared stash for their account and mode. | Players can pass gear between their own characters in the same mode without arranging trades. |
| The narrative should give both settings comparable weight. | Give pilots and characters on foot opportunities to shape major events while leaving the choice of activities to the player. |
| Indestructible jump gates connect sectors in fixed pairs. | A sector is a space map where players pilot their ships. Each gate leads only to its partner in another sector. A sector can contain several gates. |
| Players leave their ships to enter interiors. | An interior is an on-foot map, such as a station or a planetary outpost. |
| Both map types use toroidal geometry. | Pilots can fly across a sector boundary and emerge on the opposite side. Interior layouts conceal the wrap so the space feels bounded. |
| [Generate the full starting universe](planning-roadmap.md#universe-generation) using authored story nodes and procedural variation. | Every initial map exists before the first visit. Players discover it through play, and later events can add new content. |
| A saved Local Profile or online account can own multiple characters and multiple universes independently. | Players select a character at login and choose a compatible universe separately. A character's death or retirement leaves the owner's universes intact. |
| The universe is the shared instance. | Every location has one history within that universe. Players and parties never get private copies of a location. |
| Every active player can make lasting campaign decisions. | A guest can resolve a shared objective or the central conflict without the owner's approval. |
| Each character keeps a separate map for each universe. | Explored areas and last known locations persist between visits. Players can guide each other to sites, but cannot transfer map data or individual discoveries. |
| Keep an automatic personal journal and an internal world journal. | The personal journal links information to a mission once the character knows how it relates. Players cannot browse the world journal. |
| A character retains faction membership, rank and standing. | A character who earned a faction's trust keeps that standing when visiting another universe. |
| Faction standing is progression. | The narrative must be able to account for a visitor whose existing relationships change local opportunities or disrupt events. |

## Working example

A pilot who has earned a pirate faction's trust joins a friend's game. That standing travels with the pilot. A contact could offer access to a job that the host could not obtain alone. Whether the crew takes it and how the local authorities respond are matters for play. The specific job remains illustrative.

## Starting at a station

A new character begins on foot at a station with basic personal equipment. The [starter ship and primary weapon](../domains/gameplay/inventory-and-hangar.md#starter-inventory) are ready at the dock. The player can explore the station, talk to NPCs or head straight to the ship and launch.

On a [return visit](planning-roadmap.md#returning-to-a-universe), the character appears at their personal respawn point. This defaults to the universe's starting station. While docked at an eligible station, the player can explicitly set it as their home station. Docking alone leaves the respawn point unchanged. Recovery after a death in space or on foot remains a separate playtesting decision.

Every station can be destroyed, including the starting station. A station that refuses a character permission to dock cannot serve as their respawn point. If the home station is destroyed or denies docking, the nearest accessible friendly station to the former home becomes the character's new respawn point. If the old station is rebuilt or restores access, the player can dock there and set it as home again.

If a universe loses its last valid spawn point, surviving characters can keep playing. New arrivals and respawns require a valid destination. The game preserves the loss even if it makes the universe unplayable.

The [existing player experience plan](../domains/gameplay/player-experience-systems.md) puts inventory, hangar and shop access in the pregame menu. Review which of those actions should also be available while docked. The pregame and docked menu layouts remain open.

## Session design

Players [select a character at login](planning-roadmap.md#character-selection-at-login) and keep that character across lobbies, missions, Arcade matches and campaign visits. To change characters, log out and choose again at the next login. An online account can have [one active login](planning-roadmap.md#online-account-sessions). Signing in successfully on another device automatically signs out the previous device, even in a menu or lobby.

The recurring loop is to choose a goal, prepare a loadout, pursue the goal in space or on foot, then use what happened to decide what to do next. A new piece of gear can change how a character fights. A discovery or a change in the universe can give that character a new destination even when their equipment stays the same.

During play, the inventory, map and journal open as panels covering part of the screen, such as one half. The action stays visible and continues in solo and multiplayer games. [Pausing a solo campaign](planning-roadmap.md#pausing-a-solo-campaign) requires an explicit pause command. Players can still move and fight with a panel open. Mouse input over the panel controls only the interface. Mouse input in the visible play area works as usual.

### Solo session

[Offline and online play](planning-roadmap.md#local-single-player-and-online-solo-play) use the same game rules. The authoritative server runs locally for offline play and on a host for online play. A saved Local Profile has its own character roster and universe saves, just like an online account. Progress stays separate between the two. Guest play uses temporary storage. To play alone and invite friends later, start an online private universe with Closed access.

A player creates a Softcore character and opens a new Softcore universe. At the starting station, a dockworker mentions a missing freighter. The pilot launches, follows a distress signal through a jump gate and drives off the raiders. Searching the wreck on foot turns up a flight recorder and spare parts. Back at the station, the pilot uses the parts to craft a cooling module. The universe records the recovery of the flight recorder.

On the next visit, an investigator asks for proof of who fired first. The character now knows why the recording matters. The journal links the earlier find to the investigation. Speaking to the investigator delivers the recovered evidence, satisfies the objective and lets the pilot move on to finding out who hired the raiders.

### Cooperative session

A campaign supports [up to eight players at once](planning-roadmap.md#campaign-room-capacity) across the entire universe. Players share the same room capacity even when exploring different sectors or interiors.

In another universe, a Mediumcore friend joins the owner's Softcore game. The owner holds off the raiders in space while the guest boards the wreck and recovers the recorder. The guest disconnects. The owner returns to the station and speaks to the investigator. That conversation delivers the evidence and resolves the objective for everyone.

When the guest returns, the investigator can explain what the owner did. The guest can follow the next lead without access to the owner's private journal.

Consider a pilot who hunts hostile ships and another player who explores stations on foot. Both fly through the campaign overworld. They might pursue different objectives when they arrive or work together on the same rescue.

Players can trade their finds freely within the same mode, sell them to merchants for Orebits or dismantle them for materials.

## Exploration and travel

Hyperlanes look like roads running through open space. They form part of the sector's terrain. Any pilot can see and follow a lane on first sight without discovering or unlocking it.

Players fly across a sector to reach stations, outposts and other sites. Jump gates connect these zones. For example, a player following a lead from one station to another might launch, cross a gate and dock at the destination to interview a witness. The campaign can rely on that journey even when the entire investigation takes place on foot. Passenger shuttles remain optional as a design idea.

The current preference is to keep exploration in support of the action RPG. A dedicated exploration career would expand the scope. A limited set of maps could give the narrative a defined geography while leaving room for discoveries within each map.

For each story node, identify what the narrative needs to be true when a universe begins. For example, a mission might require a particular station and a way to reach it while allowing the surrounding asteroid field and nearby wrecks to vary. The station and its surroundings are illustrative.

Jump gates are ancient technology. Their origins can be developed later. Even if every station in a sector is destroyed, its gates remain operational. Pilots can still fly through a sector where nobody can dock or respawn.

During a [jump](planning-roadmap.md#travel-between-locations), the pilot sees a loading screen while the destination sector loads. A hyperspace animation is one possible treatment. The ship arrives just outside the paired gate's activation range. A short move back toward the gate puts it in range for a return jump.

The moment the ship loads into the destination sector, it becomes invisible to other players and NPCs and immune to damage for about a minute. This protects the pilot while the loading screen clears and the client renders the first frames. Moving or attacking ends both effects immediately.

If the server cannot place the ship at the destination after departure, the same ship returns just outside the original gate's activation range with full arrival protection. It keeps the damage and inventory it had when it left.

[Docking and launching at stations](planning-roadmap.md#interior-entry-and-station-launch) use preloaded chunks and have no loading screens or arrival protection. If the station falls immediately after docking, the pilot dies like anyone else inside. Other interior transfers grant protection only when they require a loading screen.

[Preload nearby areas](planning-roadmap.md#simulation-and-client-loading) before the player needs them. Prepare the station interior on approach and nearby space as the pilot returns to the dock. Preloading leaves undiscovered locations off the character's map.

Start with a small [gate network](planning-roadmap.md#jump-gate-network). Keep only the geography the story depends on consistent across universes. Generate the remaining connections and gate locations when creating each universe. Every pairing then stays fixed for that universe.

Every sector in the initial design can be reached through ordinary gates. Hidden gates are optional and, if included, provide shortcuts. Later expansions could also use a hidden gate as the sole entrance to an optional sector.

For example, if a story depends on a convoy passing through a particular sector, preserve that route. If the story only needs the convoy to reach a refinery, the generator can choose which sectors it crosses. Within a sector, gates can be far enough apart that a pilot follows a hyperlane from one to the next. The exact number of maps and gates remains open.

## Discoveries and return visits

Detours in sectors and interiors can lead to hidden bosses, optional dungeons, abandoned ships and installations, rare equipment and crafting materials, secret missions and NPCs, lore and historical records, or hidden jump gates and shortcuts.

Exploration should stay rewarding after players have mapped the universe. One option is to keep known routes useful and introduce fresh discoveries in familiar places. Some encounters could return periodically. Others could arise from events in the universe. Which discoveries recur, what to generate and how often to refresh them remain open.

For example, if hidden gates are included, a player might find a shortcut to a mining sector that normally takes three jumps to reach. Later, a convoy loses a freighter there. The shortcut still works, but now a distress signal leads to a wreck. Players might find survivors inside or catch the raiders returning for the cargo. The wreck gives players a new reason to use the route they discovered.

## Shared combat mechanics

Players move, turn, target and fire on foot using the same rules they learned in a ship. Use the existing [input and targeting](../../services/client/input-and-targeting.md) and [weapon mechanics](../../systems-design/combat/weapons.md) in both settings.

For example, a character might come to a stop sooner than a ship when the player releases the movement control. A corridor wall can block a shot that would have a clear path in open space. The exact physics values and terrain interactions remain open.

## Interior boundaries

Use the [architecture checks](planning-roadmap.md#architecture-checks) to verify how the interior layout hides the wrap from the camera and prevents unintended shortcuts. For example, two characters near opposite edges should not be able to see or shoot through solid exterior walls simply because the simulation places them close together.

## A changing universe

Merchant convoys, patrols and invasion fleets can [travel between sectors](planning-roadmap.md#npc-travel-between-sectors) on scheduled trips along predefined routes. A convoy can depart without simulating production, prices or demand. Random choices can vary the traffic. The narrator can also choose a trip that fits events in the story.

Factions should be able to change an unoccupied sector while the players are elsewhere. For example, a station might come under attack, fall and eventually be rebuilt. This should work without running ship movement, collisions and combat in every sector. Destruction and recovery are desirable, but the rules for permanent losses, protected story nodes and replacement remain open.

An off-screen battle could track the forces on each side, station damage and the next decision time. When a pilot approaches or the fight threatens an occupied station, simulate the threat from that state. The rest of the sector can stay abstract. Test that the scheduled outcome cannot also resolve the same fight and that leaving and returning cannot reset the battle.

## Universe time

Empty sectors and [unoccupied interiors](planning-roadmap.md#unoccupied-interiors) can keep changing while players are active elsewhere in the universe. Scheduled events can update a merchant's stock or repopulate a dungeon without simulating every NPC's movements. Closing the room is a separate decision about time. Support both a complete pause and selective use of real-world time. A complete pause is the preferred default.

| Timing | Effect when the room reopens |
| --- | --- |
| Universe time | Events resume with the same time remaining as when the room closed. |
| Real-world time | Only events explicitly tied to this clock count time spent away. Other events remain paused. |

For example, a repair with two hours remaining could finish overnight if it uses real-world time. A nearby battle using universe time would resume where it stopped. Which events, if any, use real-world time remains open.

Check elapsed real-time deadlines when the room reopens as part of the [architecture checks](planning-roadmap.md#architecture-checks). Verify that an overdue event resolves once and that its consequences do not advance paused events through the offline interval.

## Ship-based dungeons to explore

One possibility is a raid on an orbital shipyard. Pilots could disable a reinforcement beacon or a repair dock before engaging the flagship. The surviving installation would change the final fight. This could give an open sector the route choices and escalating encounters of a dungeon. The format remains open.

## Shared missions

Let the objective, the situation and the tools players have determine where they go and whether they fight. Require a particular method only when the objective itself depends on it. Offer both ship and on-foot routes where they make sense. Individual missions can stay specialized.

For “Retrieve the facility’s research,” the only copy might be on an isolated terminal inside. Someone has to reach the terminal, but getting past the guards could involve fighting, sneaking or talking. For “Destroy the enemy fleet,” a rifle is little use against warships. If players can take control of a station’s defenses and destroy the fleet from there, the objective is just as complete as if they had flown the attack themselves.

For example, players could disable a jammer by shooting out its antenna from space or shutting down the transmitter inside a station. In a rescue operation, players on foot could free the trapped crew while pilots could break the blockade. Either mission could advance the evacuation independently.

## Story bosses and repeatable dungeons

Once players kill a story boss, that boss stays dead in that universe. Players should still be able to farm the dungeon for gear. Returning to the location preserves the outcome of the story.

One option is to give the dungeon a recurring loot table. For example, a pirate captain dies during a raid on a shipyard. A rival crew later moves in because the yard can still produce military engines. Its commander can drop the same engines, while the captain's personal log remains part of the original story. A player who joins after the raid can still hunt for the engines.

Decide whether successors inherit drops directly or draw from a shared dungeon table, which rewards remain unique, and whether some locations serve only a single story event. For repeatable sites, consider what draws new occupants, how long that takes and how players learn the site is active again.

## Dungeon recovery

Clearing a repeatable dungeon starts a recovery period. Players can pursue other activities before the next run. Recovery brings back a playable encounter while preserving the story boss's death.

Dungeon recovery is a candidate for real-world time. If enough time passes overnight, a new crew could occupy the shipyard by the next session while a battle elsewhere remains paused. The room could check the recovery deadline when it reopens. The clock choice and recovery duration remain open.

## Shared dungeon state

Each dungeon has one encounter state and one recovery timer per universe. If a second crew arrives during the shipyard raid, it finds the fight in progress. If it arrives after the first crew clears the yard, it finds the aftermath and shares the remaining recovery time. Both crews live with the same outcome.

Every sector and interior in the active universe belongs to [one simulation](planning-roadmap.md#one-room-one-match-one-simulation). The server can vary the level of detail by area. Crews visiting the same location share its state and story.

## Discovery records

As a pilot travels, the sector map fills in the surrounding area, including stretches of open space with no landmarks. Unexplored areas remain blank on the map. Discovery never darkens the flight view or hides objects the pilot could otherwise see.

Track map knowledge by both character and universe because procedural generation can change the geography. A pilot who finds a hidden gate in one universe remembers it on returning there. The same pilot starts a separate map in another universe. A second character on the same account also has an independent map.

A pilot who knows the way can lead another pilot to the hidden gate. The second pilot charts the route as they fly and discovers the gate when they reach it. The rest of the guide's map stays private. Both pilots encounter the same physical gate.

Faction standing travels with the character. A faction can tell trusted pilots about selected stations they have yet to discover, such as major hubs. Each character still has to discover ordinary stations separately in each universe.

If a known station falls while a pilot is elsewhere, their map retains the last known information until they learn of the loss. If the faction rebuilds, the pilot normally has to find the station again. Above a standing threshold, the faction sends updated coordinates for stations the character already knew in that universe. The starting station and central faction stations always get updated markers when rebuilt, regardless of standing.

A reported location leaves the surrounding terrain unexplored. Knowing a station's location grants no docking rights and does not change the character's home station.

## Optional multiplayer encounters

Give groups challenges that call for cooperation. If a threat appears in shared space, a solo player should still be able to pursue essential objectives without having to defeat it.

Possible formats include encounters that players activate, dangerous locations, roaming threats and incursions. Robotic companions could help with some of these encounters. Decide later which formats to use and whether companions can fill any roles that would otherwise require another player.

## Personal loot and trading

Players share the outcome of a fight. Each eligible participant gets an independent loot roll, so one player's reward leaves everyone else's chances intact. A pilot who favours missiles can trade a cannon to a friend in the same mode. Decide later how often gear for other builds drops.

## Encounter participation

For example, if repairing a ship under fire brings a pilot into the boss fight, that pilot qualifies even without firing a shot. Fighting unrelated enemies elsewhere in the same sector gives no credit for the boss. The same eligibility determines [repeatable quest kill credit](planning-roadmap.md#quest-rewards-and-parties). A pilot who qualified before dying retains credit if the group finishes the fight.

A character can leave combat before the encounter ends. Track active engagements separately from the record of participation so that the [combat exit rules](planning-roadmap.md#disconnects-during-combat) can apply without erasing prior contributions. In Phase 4, define what counts as engagement and disengagement in space and on foot and whether voluntary withdrawal affects reward eligibility.

## Death penalties

Apply the character's chosen penalty once per death in campaign play and one-shot missions. Destruction of a piloted ship counts as one death. Arcade keeps its own respawn rules and round-end penalty.

| Character tier | Universe mode | Death penalty |
| --- | --- | --- |
| Softcore | Softcore | Equipment takes durability damage. The character drops some carried Orebits and keeps their items. |
| Mediumcore | Softcore | The same durability and currency penalties apply. The character also drops items from carried inventory. |
| Hardcore | Hardcore | Death permanently retires the character to ordinary Softcore, even if teammates win the encounter. |

Mediumcore shares Softcore recovery, trading, storage and narrative rules. Only the inventory drop differs. The host's choice of character never changes another player's penalty.

An escape pod could become an optional ship module in the future. The current design has no escape step.

The amount of durability damage remains open. Preserve credit for the encounter in either setting.

## Durability and repair credit

In Softcore, ships, modules, weapons and personal equipment become unusable at zero durability. The character retains ownership. Repairing the same ship or item restores its use. Ship destruction counts as a death, but the pilot keeps the ship even if they never return to the wreck.

Where repairs are available, a solo player with a broken ship and no spare must be able to get flying again even without money. The preferred way to cover the cost is the [existing ship repair credit proposal](../domains/gameplay/shop-commerce-and-economy.md#stack-caps-and-repair-credit). A ship repair can take the Orebits balance below zero. Ordinary purchases still require sufficient funds, and future earnings pay down the debt automatically.

## Softcore recovery in space

One option is to return the pilot and damaged ship to a station with repairs. During playtesting, compare the last station where the pilot docked, the nearest friendly repair station and the pilot's [home station](#starting-at-a-station).

If the intended station has been destroyed or become hostile, use another eligible repair station if one exists. A universe can lose all its repair stations.

## Wreck recovery

Softcore and Mediumcore characters drop a portion of their carried Orebits at the ship's wreck in space or the character's corpse on foot. Mediumcore characters also drop items from carried inventory. Anyone who can loot the site can take the drops under the [same world pickup rules](planning-roadmap.md#wallets-and-death-drops) whether an NPC or a player caused the death. Unclaimed drops are lost when the [universe empties](#player-storage-and-dropped-items).

For now, “cargo” describes items carried aboard. This rule can work with a single carried inventory and does not require a separate cargo hold.

The [inventory and hangar plan](../domains/gameplay/inventory-and-hangar.md#hangarinventory-model) tracks everything a player owns, including spare ships. Wreck recovery concerns what the character was carrying on that trip. Keep the durability rules for equipped gear and the existing storage rules intact.

Decide during playtesting which carried items are eligible and how much inventory drops. In every case the pilot keeps the ship, even if the wreck is abandoned.

## Softcore recovery on foot

For a death on foot, try respawning the character at the current map's entry point if that location still exists. For example, a character who falls inside an outpost could return at the entrance and make their way back to the group. If the station itself was destroyed, one option to test is respawning at the station receiving the stored ship. If no valid destination survives, the character cannot respawn there. Recovery locations need playtesting.

Respawn location is separate from [encounter reset rules](#death-and-narrative-memory). Returning to the entrance does not reset a fight while teammates remain engaged.

## Death and narrative memory

A Softcore encounter continues as long as at least one player remains engaged, regardless of party membership. If the group wins, preserve the encounter's outcome and have NPCs remember fallen characters as incapacitated. Those characters retain their personal loot rolls and experience.

Reset an unresolved encounter only when every participating player has died or disengaged. This includes a retreat by the entire group and a mix of deaths and withdrawals. Restore the health and memories of surviving NPCs who participated in the encounter. Use the same point in time for both, either the start of combat or just before the encounter began. Preserve earlier memories and any injuries the NPCs already had at that point.

A named NPC's death remains part of that universe's history even if the players later retreat or die. Record it in the [world journal](#personal-and-world-journals). Encounter resets and dungeon recovery cannot bring the NPC back. A successor can fill a vacant role, but has their own identity, knowledge and relationships.

For example, a wounded guard who already knows the pilot still recognizes them on a retry. The guard returns to the health they had at the chosen point and forgets what happened during the failed attempt.

The exact reset point remains open. Keep narrative memory separate from the rules for death penalties and contribution credit.

## Universe entry rules

Softcore and Mediumcore characters can play together, trade directly and use the same Softcore stash on their own account. Hardcore retains separate universes, trading and storage. These two universe modes determine compatibility throughout the game.

Set the universe's mode when it is created. Every sector and interior uses that mode for the lifetime of the universe. Closing the room or changing hosts leaves the mode intact. Both Hardcore and Softcore universes support the same difficulty range.

For example, a Hardcore pilot dies defending a shipyard. The universe retains the death and the outcome of the battle. After conversion to Softcore, that pilot can visit Softcore universes only. The account owner can reopen the same Hardcore universe with another Hardcore character, even one created after the battle. The new pilot has their own map and journal.

## Player storage and dropped items

Players must reach a [storage facility](planning-roadmap.md#storage-access) to use private storage or the shared stash during campaign play. A pilot can leave a spare loadout in private storage, deposit Orebits or put a cannon in the shared stash for another character on the same account and mode. Each character keeps an individual wallet and repair debt. Start with generous storage and allow expansions. Decide capacity and unlocks in Phase 4.

Stored items persist when the universe empties. If players can leave equipment in a station locker in the future, the locker and its contents stay in that universe. A character retiring to Softcore takes their personal inventory with them and leaves any such deposits behind.

When the last player leaves the entire universe, remove remaining player drops, player corpses and wrecks from player deaths. This includes unclaimed Orebits and Mediumcore inventory, even when the owner ends the session for everyone. Players keep their ships and equipped gear under the usual [death penalties](#death-penalties).

If a pilot logs out while another player is still in a station elsewhere, that departure alone does not trigger cleanup. Important uncollected encounter drops qualify for [time-limited recovery](planning-roadmap.md#lost-and-found) when they would otherwise disappear. Players must claim them on the character who earned them. Naturally occurring resources and wrecks created by world events have separate lifecycles.

## Classless character builds

Keep the [existing progression plan](../domains/gameplay/progression-and-rewards.md#progression-state) for XP, character level, rank and insignia. These show how much experience a character has earned. Character level grants no stat bonuses or abilities and places no restrictions on equipment. Faction rank and standing remain separate.

Use the [ship loadout plan](../domains/gameplay/player-build-and-loadouts.md) as a starting point for on-foot equipment. The ship plan uses active modules to provide actions and passive modules to modify the build. Applying the same distinction on foot would give players one set of rules to learn.

Keep [ship and on-foot loadouts](planning-roadmap.md#equipment-synergies) independent. Each can support bonuses across compatible items within that loadout. Equipping personal gear never changes ship performance, and fitting a ship never changes the pilot's abilities on foot.

For example, a jump pack could grant a powered leap and a passive upgrade could shorten its cooldown. Two characters with the same equipment would have the same combat abilities. Keep the arcade controls easy to learn and leave separate combat skill trees and proficiency ranks out of the initial design.

## Adaptive narrative

Give NPCs enough context to respond according to what they know and what they want. Use narration when the player needs context that the scene and the characters cannot readily convey. A choice can matter even if nobody immediately acknowledges it.

Once a character interacts with a named NPC, preserve their relationship across encounters and sessions. A passing freighter captain can remain unnamed and appear only once. Even a named captain may never cross the pilot's path again.

For example, a pilot rescues a merchant convoy and speaks with its captain. Weeks later, the pilot needs a witness to a pirate attack. If they meet again, the captain remembers the pilot who helped her. Whether she will testify could still depend on who else she saw there.

The player should be able to look back and understand how an unexpected turn grew out of earlier events. The engine can leave the connection for the player to make.

## Narrative authority in the first version

The conventional simulation handles routine NPC behaviour and resolves gameplay actions. Limit individual NPC reasoning to chat interactions. Outside conversations, the narrator makes any necessary decisions that the simulation cannot resolve. This lets the world respond to events without running a separate thought process for every NPC.

Campaign sequences are [event driven](planning-roadmap.md#campaign-pacing). The author decides what can set each sequence in motion. When an event calls for a narrative response, the narrator considers the established facts and chooses among the tools the game makes available. The game validates actions and records what actually happens.

For example, if the convoy carried medicine, that fact stands even if nobody scanned it. If the recipient has never been established and the story needs one, the narrator can name a clinic. If the clinic needs another shipment, the narrator can use the game engine to create a delivery contract. Future conversations and events must respect the same facts.

## NPC conversations

Each player can talk to the same NPC [independently and at the same time](planning-roadmap.md#concurrent-npc-conversations). The NPC draws on its relationship with each character and the current facts of the shared universe.

Get separate conversations working first. Shared conversations and exclusive NPC attention, where the NPC speaks to one player at a time, are optional. Consider either only if it is feasible and easy to add.

One approach is to give the NPC a concrete concern and interpret what the player means across several replies. A suggested response and a typed reply that communicate the same intent should have the same effect. If the player's meaning is unclear, the NPC can ask a natural follow-up.

For example, the freighter captain fears an ambush on the way to testify. The player could select “I'll escort you to the hearing” or type “I'll fly with you.” If the captain asks “How far?” and the player replies “All the way to the tribunal,” the offer is clear. “I can't escort you” mentions the same topic but makes no promise. Whether the captain trusts the offer is a separate decision.

## Player proposals

Recognizing a familiar intent is only one use of freeform dialogue. When a player proposes an unexpected solution, consider whether the game can carry it out and whether the NPC would agree given their knowledge, motives and circumstances. Evaluate those questions separately.

For example, the player might suggest staging the captain's death. If the game can represent the pirates believing a false report while the captain remains alive, the plan is possible. She might still refuse because the deception would put her crew at risk. Even if she agrees, the player can still change course.

## Mission objectives and player plans

Suppose the tribunal needs to establish who fired first. The captain is a potential witness, the pirates threaten her safety and staging her death is one possible way to protect her. The objective could read “Get proof of who fired first to the investigator.” The player might arrange for the captain to testify or hand over an authenticated flight recorder. Fooling the pirates alone leaves the question unanswered.

Use the [objective runtime plan](../domains/gameplay/objectives-and-objective-runtime.md) to check the outcome against established game facts. Keep proposed steps optional unless the method itself matters to the goal. The consequences of actions already taken still belong to the story.

## Prior discoveries and the 3/3/3 rule

If anyone salvaged the flight recorder before hearing about the investigation, the [universe records the recovery](planning-roadmap.md#quest-progress-and-inventory). The next pilot to speak to the investigator completes the handoff, even if they never visited the wreck. The investigator can credit the pilot who found it.

Use the 3/3/3 rule to provide hints toward possible solutions. For an investigation, prepare three principal discoveries. Give each discovery at least three clues, any one of which can establish it. Give each clue at least three independent leads, any one of which can take a player to that clue. Players can enter at any point, follow the threads they care about or find another solution.

One branch of the convoy investigation illustrates the structure.

| Design element | Example |
| --- | --- |
| Three discoveries | Who fired first, who hired the attackers and where the missing crew went. |
| Three clues for who fired first | The captain's eyewitness account, the freighter's flight recording or the station's time-stamped sensor log. Each identifies the first shooter. |
| Three leads to the flight recorder | A salvage bulletin lists the wreck's coordinates, a tug pilot can guide the player to it, or a scanner can home in on the recorder's beacon. |

## Asking for leads

Players who want a lead can ask NPCs through suggested replies or freeform dialogue. NPCs respond according to what they know and are willing to share. The narrator does not try to infer that a player is stuck or arrange hints based on a lack of progress.

For example, a player might ask the dockmaster who worked the salvage shift. The dockmaster could name the tug pilot who towed wreckage from the attack. A player exploring independently could still find the salvage bulletin or pick up the recorder's beacon.

## Personal and world journals

The personal journal follows the character's knowledge in each universe. Players can review active and completed objectives, automatically recorded discoveries, known contacts and locations, search conversations and add their own notes.

Show an entry under a mission only when the character has learned why it matters to that mission. Until then, keep it available in the journal without a mission link or a clue label. If the character learns the connection later, link the earlier entry then. Preserve who said what so players can weigh the evidence themselves.

The world journal is an internal record of significant events across sessions in that universe. A future news feed could draw on selected events to produce in-world reports while keeping the journal itself private.

For example, the dockmaster mentions a tug pilot who worked the night shift. The conversation stays searchable. Later, the investigator identifies that tug as the only vessel with a view of the first shot. The earlier remark now appears under the convoy investigation. The player still has to find out what the pilot actually saw.

## Campaign structure

Author the situations, people, locations and discoveries that matter to the central conflict. Give players room to change how those nodes connect through their decisions. Unexpected developments can emerge from play without requiring a system for generating independent storylines.

Ignoring the campaign can change its outcome. [Scripted events](planning-roadmap.md#off-screen-campaign-events) are the primary way named NPCs can die while players are elsewhere. For example, pirates may kill a witness on the way to a hearing if nobody intervenes. If players already secured safe passage, the event must respect that outcome.

One way to test the adaptive narrative is to play through the same conflict twice. In the convoy example, one crew brings the captain to the hearing. Another submits the flight recording and keeps the captain's identity secret. At the next node, check whether the pirates know who testified and whether their response fits what they could have learned. The convoy remains an example, with the actual campaign premise still open.

## Campaign resolution

Apply the same principle to the campaign as to individual objectives. State what must be true for the conflict to be over. Keep suggested routes, scenes and endings separate from those conditions. An unforeseen solution counts when it meets the conditions. The narrator draws on established events to explain how the players resolved the conflict and what their choices meant for the people involved.

For example, suppose the conflict ends when civilian ships can once again travel safely between two settlements. The author might suggest a final battle against a blockading fleet. If players instead broker safe passage and civilian traffic resumes safely, the narrator can describe the first convoy crossing under the agreement. The fleet can still be intact.

## After the campaign

The resolution belongs to the universe. A later visitor arrives in a world where the conflict has already ended. Players can keep exploring and revisiting repeatable encounters while the universe retains its history. The usual rules for pausing and resuming still apply.

Finishing the story never starts a deletion timer. [Public universe expiry](planning-roadmap.md#public-universe-dormancy-and-expiry) depends on how long the universe sits unused, regardless of campaign progress. A private save remains available indefinitely under this policy.

To play the campaign again, create a new universe with a fresh campaign. An existing character can move between two universes that match their current mode without resetting either campaign.

## Natural progression into endgame

For now, players set their own endgame goals as they progress. A pilot might hunt a particular engine at a recovering shipyard while a player on foot seeks a tougher dungeon. Resolving the campaign changes the universe. It does not mark a required transition into endgame.

[Equipment power has a ceiling](planning-roadmap.md#item-rarity-and-recovery). As upgrades to a favourite loadout become smaller, collecting weapons, modules and gear for different builds gives players other goals. A pilot can keep pushing the same build against higher Threat Levels to see how far it can go.

Some locations and gear recipes could require a character level or another form of progress. Which requirements to use, if any, remains open. For example, a pilot could equip a traded engine before qualifying to enter the shipyard where it drops or to craft it personally.

## Universe difficulty

Use a [numbered universe difficulty](planning-roadmap.md#universe-threat-levels) with no planned upper limit. Private owners can change it between sessions. Public universes keep their original setting. Tier, location and encounter design determine enemy composition, health and damage. The goal is to keep familiar locations challenging at higher tiers while letting characters outgrow some fights at their current tier.

All participants face the same encounter. Better equipment lets a veteran carry more of the fight and recover from a teammate's mistakes. Look for ways a less equipped player can contribute through piloting, support and objectives. Keep the existing rules for participation credit and personal loot.

For example, upgrading a cannon should make the same patrol quicker to defeat. At a higher universe tier that route might bring a jammer escort and tougher fighters. The pilot can choose a tougher challenge without replacing their build.

## Difficulty and loot

[Equipment drops](planning-roadmap.md#equipment-variation) combine authored base models with individually rolled affixes. Two copies of a cannon can have different bonuses while keeping the same firing behaviour.

[Equipment tiers overlap](planning-roadmap.md#item-rarity-and-recovery). Enemies, bosses and locations have their own loot tables. Most equipment remains available at its source throughout the difficulty range. Higher difficulty improves drop rates. The proposed replacement for Hard-only drops is a minimum universe tier for selected items. Exact thresholds and odds remain open.

For example, a Softcore pilot finds a cannon at a high-tier shipyard and trades it to a friend in a lower-tier universe. The friend can equip it immediately, even if they have never visited that shipyard. Both characters remain subject to the same mode restrictions.

## Gathering materials

Use the combat, exploration and loot mechanics players already know. A pilot clearing asteroids on the way to a distress signal might collect minerals. Searching the wreck could yield spare parts and a flight recorder. The parts could go into a new cooling module, while the recording could later become evidence in an investigation.

Keep gathering accessible without specialized equipment or training. Players can deliberately seek out resources, but mining and salvage require no separate career system. The same applies to buying, selling and trading.

## NPC merchants

Give each merchant a selection of [shop offers](../domains/gameplay/shop-commerce-and-economy.md#rpg-merchants). Alongside everyday equipment and supplies, merchants can sell some crafting materials. A few merchants have a small chance to stock a high-value item at an exceptionally high Orebits price.

Faction merchants offer distinctive gear at specific levels of faction standing. Check the buyer's standing with that faction. For example, a visiting pilot trusted by pirates could buy a special engine from their quartermaster even if the host lacks the required reputation. The usual trading and equipment rules apply after purchase.

If two pilots qualify for the same rare offer, the first purchase leaves the second pilot's offer intact. Merchants generally carry different selections from the central catalog. General merchants could share a consistent list of basic supplies across stations.

Restocks and stock rotations are candidates for [real-world time](#universe-time). A merchant could have a fresh selection when players return the next day while the rest of the universe stays paused. Leave the item lists, prices, reputation thresholds, odds and timing for later balancing.

## Crafting and equipment changes

The baseline gives players every recipe from the start. A player could dismantle a spare cannon and take the recovered parts and some alloy to a crafting station to build a cooling module.

If the cooling module recipe has a [progression requirement](#natural-progression-into-endgame), it applies only to crafting the module. Anyone who obtains one through trade or loot can equip and use it regardless of level.

One option is to reuse recipes for upgrades and modifications by including an existing item as an ingredient. An upgrade might improve a cannon's cooling. A modification might trade sustained fire for a stronger burst. Both uses remain open.

## Standalone arcade modes

Keep all four modes playable as the RPG develops. The [original development roadmap](../development-roadmap.md) remains a source of planned work for both parts of the game. Its ship loadouts, equipment and encounter systems are candidates for reuse. Additional arcade modes and completing more of that roadmap are options for later releases. Their scope and timing remain open.

Arcade and one-shot missions use [separate lobbies](planning-roadmap.md#separate-arcade-and-mission-lobbies). Each room keeps the activity advertised in the browser for its entire lifetime. To switch between Arcade and missions, leave the current lobby and join or create another one.

## Standalone one-shot missions

One-shot missions use the [same map and travel systems as the campaign](planning-roadmap.md#maps-in-one-shot-missions). A mission can take place on a single map or span multiple linked sectors and interiors. Players can split up across maps and work toward the same [objectives](#shared-missions).

Mission authors define what stays fixed and what the game can [generate for each run](planning-roadmap.md#maps-in-one-shot-missions). A rescue mission might always feature the same station and captive while varying the station layout and guard positions.

The [roster locks when the mission starts](planning-roadmap.md#late-entry-into-one-shot-missions). A disconnected player can return with their original character even after the reconnect timeout, as long as the mission is still running and the character remains eligible. No new players or substitute characters can join that run, even if there are empty slots.

If everyone disconnects and nobody returns before the [last reconnect window expires](planning-roadmap.md#ending-an-empty-one-shot-mission), the server ends the run. Combat continues under the usual disconnect rules while players are away.

By default, when the whole party dies in a Softcore one-shot mission, players respawn and retry the [unresolved encounter](#death-and-narrative-memory) in the same run. A mission can instead specify that a full party wipe ends the run in failure. Both settings preserve [per-death penalties](#death-penalties). [Hardcore retirement](#hardcore-retirement) still applies on death in Hardcore missions.

After success or failure, players can [return to the same lobby](planning-roadmap.md#returning-to-the-mission-lobby) and pick another mission together. Each player decides when to leave the results screen. If the [mission selection changes](planning-roadmap.md#mission-selection-and-readiness), everyone must mark themselves ready again.

## Shared progression

Players who want to reach endgame entirely on foot can choose standalone activities that start them at the action. Softcore and Mediumcore characters can use Arcade and one-shot missions. Active Hardcore characters rely on one-shot missions for this route because Arcade is unavailable to them. Progress earned this way leaves the campaign in each universe where its players left it.

All four Arcade modes, one-shot missions and campaign play contribute to the same progression. A Softcore pilot could earn currency in Score Attack, spend it on a ship module in the RPG and bring it into any Arcade mode whose [match rules](planning-roadmap.md#arcade-equipment-and-consumables) allow it.

Keep campaign events and objectives with their universe. An arcade victory can advance the pilot without changing the outcome of a conflict in a saved universe. Compare reward rates across activities when tuning difficulty and match rules.

## Softcore participation and death penalties

In narrative play and one-shot missions, Softcore and Mediumcore penalties apply per death. In Arcade, endurance and repeated respawns are part of play. Apply persistent equipment damage once when the round ends. A pilot who survives the round and a pilot who dies five times each take roughly one death's worth of damage. This keeps farming costly without multiplying the penalty for repeated deaths.

## Hardcore retirement

Hardcore characters can play in narrative universes and standalone one-shot missions with other Hardcore characters. Arcade is unavailable until retirement. Death in either activity triggers retirement, even if teammates finish the mission. A character who dies cannot rejoin that Hardcore group as a Softcore participant.

Players can retire a living Hardcore character at any time, including before the first campaign objective. They never need to finish a campaign or deliberately die to unlock retirement. The universe remembers a death as a death. Voluntary retirement leaves the character alive in the story.

Voluntary retirement and death both move a Hardcore character permanently to ordinary Softcore. The character keeps their progression and personal inventory. The Hardcore shared stash stays in Hardcore.

After the transition, ordinary Softcore rules cover matchmaking, penalties, trading and shared storage. The character can join Softcore players in Arcade, one-shot missions and narrative play. Whether they died or retired voluntarily, their new mode prevents them from returning to any Hardcore universe, including those their account owns.

## Guest access at launch

At launch, the owner starts a saved private universe. An online solo game is a [Closed room with one player](planning-roadmap.md#changing-access-during-play). The owner can invite friends directly or switch between Open and Closed access during play. Switching back to Closed requires a password or invitation for new arrivals. Players already in the room can stay.

When the owner is alone in a Closed private room, they can [pause the simulation](planning-roadmap.md#pausing-a-solo-campaign) even in combat. Guests must wait until play resumes to join.

Private sessions default to [Close with owner](planning-roadmap.md#universe-session-lifetime). When the owner leaves, the game saves the universe and ends the session for everyone. An unexpected disconnect allows time to reconnect, and the usual combat exit rules still apply. Owners can choose **Keep playing** to let guests continue after they leave. In that case, [one slot stays reserved](planning-roadmap.md#campaign-room-capacity) for the owning account until it returns or the session ends, even after the reconnect timeout.

Hosted accounts have a limit on saved Private universes. Local Profiles can save as many as their storage permits. An owner can have [one private universe running at a time](planning-roadmap.md#universe-session-lifetime). If guests keep playing, the owner can [end the active session from the universe selection menu](planning-roadmap.md#remote-shutdown) without rejoining, even if every spawn point is gone. Once the session closes, the owner can start another private universe.

If the owner chooses [End session for everyone](planning-roadmap.md#universe-session-lifetime) while fighting other players, everyone stays in play until the owner's last PvP engagement ends. Guests then leave safely. If the owner is still fighting NPCs, only the owner faces the usual combat logout risk.

Letting selected friends restart an inactive private universe remains a possible future feature. A solo-only Iron Man universe that never admits guests is another possibility. Ordinary Closed rooms can always admit invited guests under the usual entry rules.

## Optional PvP

Choose one setting when creating a campaign universe or a match that supports optional PvP. Free-for-all Deathmatch and Team Deathmatch retain their competitive rules.

| Setting | When players can damage each other |
| --- | --- |
| Non-PvP (default) | Opponents can damage each other only when both have individually flagged for PvP. |
| PvP | Opponents can damage each other regardless of their flags. |

In a non-PvP universe, unflagged players automatically share a party. Flagged players can form their own parties with other flagged players. In a PvP universe, all parties form explicitly. [Unique quest rewards](planning-roadmap.md#quest-rewards-and-parties) use party membership and sector location at completion.

If a private universe owner [kicks or bans](planning-roadmap.md#local-moderation) a guest they are fighting, the action takes effect when their fight ends. This applies in both PvP and opt-in combat.

## Off-screen player indicators

Universal indicators apply only when both players are unflagged in a non-PvP universe and share the same map. Distance and party membership do not matter. Pilots in space see other pilots in that sector. Players inside a station see only players in that same interior. Each other interior is a separate map, even within the same sector.

[Player indicators](planning-roadmap.md#off-screen-player-indicators) never cross map boundaries, even for party members. Arrival invisibility also hides the indicator.

## Conflicting faction objectives

Cooperation is the usual course of play. Different loyalties may occasionally put players at odds. If that happens, let the existing objective rules and narrator respond to what the players actually do. Keep the universe's PvP setting in force. There is no need for a system that assigns opposing missions to players.

## Shared campaign decisions

Once admitted to an active game, any player can take actions that permanently change the universe. The same game rules and objective conditions apply to the owner and guests. No vote, owner confirmation or proximity to the owner is required. A guest can even resolve the central conflict if their actions satisfy its conditions.

The outcome belongs to the universe. Characters and NPCs still learn about it according to what they witnessed or were told. Participating in the campaign grants neither ownership of the save nor permission to reopen it independently.

## Phase 1 outcome and deferrals

The high-level game design is complete. The sessions above illustrate the intended experience. The campaign premise remains open.

- **World and persistence.** [Phase 2](planning-roadmap.md#phase-2--world-and-simulation-architecture) covers room lifetimes, travel between maps and off-screen events. Phase 3 covers save boundaries and recovery.
- **Gameplay and playtesting.** Refine world generation, encounter scaling, loot, respawn locations, Mediumcore drops and merchant rotations. Compare these choices against the solo and cooperative sessions.
- **Narrative and platform.** Define the narrative framework, its integration with the simulation and any menu changes in Phases 5 and 6.
- **Possible later features.** Revisit guest access to inactive private universes, escape pods, robotic companions and additional Arcade modes separately.

## Related docs

- [Seven-phase planning roadmap](planning-roadmap.md)
- [Player experience systems](../domains/gameplay/player-experience-systems.md)
- [Levels, missions and content](../domains/gameplay/levels-missions-and-content-structure.md)
- [Progression and rewards](../domains/gameplay/progression-and-rewards.md)

## Notes

See [Phase 2 — World and simulation architecture](planning-roadmap.md#phase-2--world-and-simulation-architecture) and [Phase 3 — Persistence and data ownership](planning-roadmap.md#phase-3--persistence-and-data-ownership). Continue with [Phase 4 — Gameplay systems](planning-roadmap.md#phase-4--gameplay-systems). Development milestones belong in Phase 7.
