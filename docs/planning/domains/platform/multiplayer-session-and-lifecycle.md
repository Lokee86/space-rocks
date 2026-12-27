---
author: brian
created: "2026-07-19"
document_id: 019f7d55-fb2c-7802-aa52-a8e3b25940ce
document_type: general
policy_exempt: false
summary: This document plans the multiplayer session and lifecycle domain for Space Rocks.
---
# Multiplayer Session And Lifecycle

Parent index: [Platform Planning](./!INDEX.md)

## Purpose

This document plans the multiplayer session and lifecycle domain for Space Rocks.

It defines how online players connect, authenticate, create or join rooms, wait in lobbies, start matches, load into synchronized play, join mid-session, disconnect, reconnect, return after match end, and leave or get removed from rooms.

This is a platform-domain planning document. It is not a matchmaking document, not a game simulation document, not a mode-rules document, not a realtime protocol document, and not an abuse-enforcement plan.

## Overview

Multiplayer lifecycle owns the layer from WebSocket session through room participation and match participation.

The planned lifecycle is:

```text
websocket connection
-> authenticated online session
-> room join or room create
-> room membership
-> lobby / queued waiting state
-> countdown
-> Starting synchronized handoff
-> InGame match participation
-> disconnect / reconnect / mid-session join handling
-> GameOver result and next-action state
-> individual return, leave, timeout, kick, ban, or cleanup
```

The game server owns authoritative room instances, room membership, room lifecycle, active game ownership, final join validation, reconnect handling, and room cleanup.

The API server owns matchmaking, room browser, queue, assignment, confirmation, and fallback-room coordination before the player enters the normal game-server room/session path.

All final room joins go through the game server’s normal room/session lifecycle.

## Current status

Active planning.

Current implementation already has:

```text
WebSocket session lifecycle
authenticated-account multiplayer admission
room create / join / leave
ready state
owner-gated start
Lobby -> Starting -> InGame -> GameOver
room snapshots
match result summary in room snapshots
return-to-lobby path
room cleanup after empty rooms
```

Current implementation does not yet fully have:

```text
active in-game reconnect
member-disconnected room state
paused active player reconnect handling
gameplay-transport-loss state
projection pause during transport loss
bounded gameplay transport renegotiation
all-active-player transport-loss simulation pause
mid-session join
queued join during Starting
spectator admission within player-capacity accounting
spectator packet lane
member-local return-to-lobby
kick / ban split
room-lifetime bans
join order tracking
Starting as a real synchronized loading handoff
multiplayer no-action timeout outside queued/waiting states
```

## Ownership boundary

This document owns planning for:

```text
WebSocket session lifecycle
session-to-room handoff
online room admission execution
room membership lifecycle
ready state lifecycle
countdown lifecycle
Starting synchronized handoff
join loading lifecycle
mid-session join structure
disconnect and active reconnect
gameplay transport loss/recovery lifecycle
all-active-player transport availability coordination
member-local return-to-lobby
room owner transfer
kick and room-lifetime ban behavior
room cleanup triggers
room lifecycle state transitions
room capacity and reservation lifecycle
spectator admission lifecycle
multiplayer no-action timeout
lifecycle diagnostics and event facts
```

This document does not own:

```text
matchmaking queue assignment
room browser search and filters
room discovery summaries
OAuth/account implementation
token model details
packet encoding
realtime packet lane design
spectator packet payloads
mode rule definitions
scoring policy
objective policy
match-end result policy
gameplay simulation
pause-seam mechanics
player-data persistence
leaderboard eligibility formulas
abuse sanctions and appeals
UI layout
exact API endpoint shapes
exact packet schemas
deployment infrastructure
```

Matchmaking and room discovery owns browser, queue, assignment, confirmation, fallback-room coordination, and room discovery metadata.

Modes and match rules owns start policy, join policy, mid-session join policy, spectator allowance, result participation policy, and mode-specific lifecycle behavior.

[Participation And Joining](../gameplay/participation-and-joining.md) owns detailed participation-state, joining, leaving, forfeiture, AFK, spectator, reconnect-state, capacity, and result-eligibility planning. Modes select resolved policy; lifecycle executes the resulting admission, reservation, reconnect, transport, and state transitions.

Realtime protocol architecture owns packet lanes, packet payloads, snapshots, deltas, and encoding.

Game simulation owns active ships, pause mechanics, deaths, respawn, scoring, pickups, collision, and authoritative match state.

Match outcomes owns final result locking and result handoff.

Game integrity owns classification of disconnect/reconnect churn, automation lanes, ranked eligibility, and suspicious lifecycle behavior.

## Service ownership

The game server is the room lifecycle authority.

It owns:

```text
authoritative room instances
room membership
room lifecycle state
room capacity
queued room join reservations
final join validation
ready state
countdown
Starting handoff
active reconnect
mid-session join execution
kick and ban execution
room cleanup
game instance ownership
```

The API server is the matchmaking and discovery authority.

It owns:

```text
room browser reads
search/filter execution
matchmaking queue
queue assignment
assignment confirmation
fallback-room coordination
requester-safe discovery views
```

The planned service flow is:

```text
client authenticates online
-> client requests browser / queue / invite / code path
-> API server may assign or reserve a join target
-> client joins through game-server room/session path
-> game server performs final validation
-> game server creates or updates room membership
```

API-server assignment does not replace game-server validation.

## Identity and identifiers

Multiplayer lifecycle uses separate identifiers for separate jobs.

```text
SessionID
-> WebSocket connection identity
-> server-internal
-> new connection gets a new session identity

AccountID
-> authenticated account identity
-> production online multiplayer identity

MemberID
-> internal room-membership identity
-> reconnect seam
-> not exposed in normal room snapshots

PlayerID
-> readable player-facing label
-> active simulation routing label
-> allocated by the existing room/player flow

currentGamePlayerID
-> networking-owned active-game routing field
-> not durable account or room identity
```

`PlayerID` is the room-visible player label and the active simulation routing label.

A separate `RoomSlotID` is not required while room slot identity and `PlayerID` remain equivalent.

`MemberID` remains the internal reconnect spine. Normal clients should not receive `MemberID` in room snapshots.

Only `active` players contribute to live active-play evaluation by default. Queued, pending, loading, disconnected-but-not-active, result-viewing, and spectator room members do not become live participants merely through room presence. Admitted or historical participants may remain result-eligible under mode policy after spectating, disconnect, leave, or removal.

## Connection and authentication lifecycle

A WebSocket connection is session-only.

Connection does not imply room membership.

Authentication does not imply room membership.

The normal online flow is:

```text
websocket upgrade
-> session created
-> session starts unauthenticated or guest-shaped
-> authenticate_request
-> API auth verification
-> authenticate_result
-> authenticated account session
-> room create / join / reconnect / queue handoff
```

Production online multiplayer requires authenticated account identity.

The game server must verify account identity through the API auth boundary. It must not read Rails auth tables directly.

Bearer tokens and OAuth provider identities must not become gameplay identity.

## Room membership lifecycle

Room membership begins when the game server accepts a create, join, late-join, GameOver join, or reconnect claim.

Room membership is separate from active match participation.

Room membership may exist while a player is:

```text
in lobby
ready
unready
in countdown
loading through Starting
active in game
disconnected and reconnectable
queued for mid-session join
spectating
viewing GameOver results
returned to post-match lobby state
leaving
kicked
banned
expired
```

`MemberID` should remain stable while the member remains in the room.

`PlayerID` should remain stable while the member remains in the room.

A member leaves the room when they intentionally leave, are kicked, are banned, expire from a timeout, or the room is cleaned up.

## Join order

V2 should track join order.

Recommended shape:

```text
join_sequence
-> room-local monotonic integer
-> assigned when room membership is created
-> never reused inside the room
```

Join order is useful for:

```text
owner transfer
auditing
debugging
stable room history
diagnostics
snapshot ordering where needed
```

For rooms that transfer ownership, use the connected, non-banned remaining member with the earliest join order. RPG universe rooms skip this selection.

If implementation temporarily uses lowest `PlayerID`, that is an implementation shortcut, not the intended ownership model.

## Room states

The core room states are:

```text
Lobby
Starting
InGame
GameOver
Closed
```

### Lobby

Lobby is a queued/waiting room state.

Lobby members may wait, ready, unready, select allowed pre-match options, or leave.

Lobby presence does not trigger multiplayer no-action timeout by default.

A player sitting unready in Lobby is a room-management issue, not an automatic timeout issue.

Lobby members may still be removed by:

```text
manual leave
owner kick
room-lifetime ban
disconnect / reconnect expiry where applicable
room cleanup if the room closes
mode-specific lifecycle policy
```

### Starting

`Starting` is a real synchronized handoff state.

It owns:

```text
final locked start segment
match creation
participant loading
loading confirmation
automatic loading confirmation timeout
final synchronization
activation into active play
```

The final visible second of the countdown happens during `Starting`.

Architecturally, `Starting` is the lock boundary.

### InGame

`InGame` is active match state.

It owns:

```text
active play
active reconnect
mid-session join
spectator admission where allowed
mode/match runtime participation rules
```

`InGame` is the only normal lifecycle state for mid-session join.

### GameOver

`GameOver` is the post-match result and next-action state.

GameOver can be joined for result viewing and return-to-lobby / next-game flow.

Return-to-lobby is member-local in V2. One player returning does not force every other player back to lobby.

GameOver players who do nothing may be removed by no-action timeout.

### Closed

This lifecycle state means the session has ended. A running RPG room with Closed access can still admit eligible players by password or invitation.

Closed rooms do not accept normal joins, reconnects, or queued join activation.

Closed rooms exist only for cleanup, diagnostics, or future admin/debug behavior.

For a [dormant Public universe](../../rpg-redesign/planning-roadmap.md#public-universe-dormancy-and-expiry), the next eligible join before expiry starts a new room from the saved universe. The old room remains closed. Concurrent arrivals must resume the same universe in a single room.

## Ready, countdown, and start lifecycle

The normal start flow is:

```text
Lobby
-> mode/match start policy passes
-> owner or allowed start actor requests start
-> visible countdown begins
-> unlocked countdown may be cancelled
-> Starting begins for final locked segment
-> match is created and synchronized
-> active players are activated
-> InGame
```

Any player disconnecting or unreadying during the unlocked countdown cancels the countdown.

The countdown represents the countdown to match start.

The final visible second of the countdown happens during `Starting`, not before it.

Start policy is decided by match/mode rules.

Lifecycle owns the countdown and state transition machinery. Mode/match rules decide whether starting is allowed.

## Starting and loading

Starting has two timing concepts:

```text
countdown to Starting
-> pre-lock countdown from Lobby

Starting timer
-> synchronized loading and final timer to active match start
```

Loading confirmation timeout is automatic confirmation.

If loading confirmation times out, the default behavior is to treat the participant as confirmed unless activation fails.

Casual default behavior for failed loading is to remove the failed participant and continue.

Mode/match rules may define stricter behavior, including cancelling back to Lobby, removing failed participants, or marking failed participants disconnected.

Starting should expose enough lifecycle state for the client to show a loading screen or dialog.

## Join and loading lifecycle

Joining should expose enough lifecycle state for the client to show a joining/loading dialog.

Useful conceptual states:

```text
join_requested
join_validating
join_queued
join_loading
join_waiting_for_activation
join_failed
joined_lobby
joined_ingame
joined_gameover
```

The exact packet names belong to realtime protocol planning.

A joining player must load before becoming visible or active in the match.

If the player cancels or disconnects before activation, the pending join or reservation should be released unless the member has already entered a reconnectable state.

## Queued joins and capacity reservations

Queued join requests reserve capacity regardless of source.

This includes:

```text
matchmaking assignment joins
direct code joins that are queued
Starting joins queued until InGame
spectator joins within player capacity
```

Queued joins during `Starting` reserve capacity and wait for `InGame` admission resolution.

A queued join should expire or release its reservation if the requester disconnects, cancels, fails admission, or exceeds the join queue timeout.

## Mid-session join

V2 must structurally support mid-session join.

This is longer-term lifecycle work. Initial P4 joining remains lobby-only; V2 owns in-game joining execution, while the P4 policy seam defines the allowed participation transitions.

Rules:

```text
InGame is the only normal lifecycle state for mid-session join.
Join requests during Starting are queued for when the game enters InGame.
Joiners must load before becoming visible or active.
Mid-session join consumes room capacity the same way lobby join does.
Only `active` players contribute to live active-play evaluation by default; room presence alone does not create participation.
```

Every permitted in-game joiner enters as a spectator first. The joiner becomes active only when the selected mode permits activation and the mode-appropriate spawn/entry condition is satisfied. Lifecycle owns execution; mode/match rules own the admission decision and activation policy.

Mode/match rules decide:

```text
whether mid-session join is allowed
whether and when the spectator may become active
mode-appropriate spawn/entry condition
late-join cutoff rules
result eligibility
ranked or competitive restrictions
```

## Spectators

Spectators are structurally supported by V2.

Spectators consume `player_capacity` like other applicable room members; no separate spectator-capacity pool is current policy. A future mode-specific spectator limit may be enforced within `player_capacity`.

Spectators should use a separate packet lane from active players.

Spectators likely need less game-state than active players, but the exact payload belongs to realtime protocol implementation.

Lifecycle owns:

```text
spectator admission state
spectator admission within player-capacity accounting
spectator join and leave lifecycle
```

Realtime protocol owns:

```text
spectator packet lane
spectator state payload
spectator delivery cadence
```

Mode/match rules own:

```text
whether spectators are allowed
whether spectators can join mid-session
what spectators can see
whether any spectator state affects results
```

Spectators do not contribute to live active-play evaluation by default. Their admitted or historical participation may remain result-eligible under mode policy.

## P4 Interim Disconnect Policy

The initial P4 match-rules implementation uses a safe removal policy before active in-game reconnect exists:

```text
disconnect
-> remove active ship
-> remove player from active match participation
-> remove player from live team/rule evaluation
-> preserve historical participant facts
-> preserve room membership only where current room lifecycle requires it
```

This policy separates active match participation from both room membership and historical result participation. A removed player cannot block player/team elimination or match completion, while `MatchSummary` may still include facts accumulated before disconnect. Teams and team rules consumes normalized connected-player facts and applies the P4 requirement that a team with no remaining connected players forfeits.

Lifecycle executes the ship/participant removal and any room-membership transition. Match rules consume normalized active-participation facts and determine whether a participant is eligible to enter or re-enter active play. Mode rules eventually control in-game join and re-entry restrictions; in-game joining itself is not part of the initial P4 implementation.

Disconnect still does not automatically mean an intentional room leave. The interim policy may preserve room membership where current lifecycle behavior requires it, but it does not preserve active match participation.

## Later Active Reconnect Upgrade

Active in-game reconnect remains required in the longer-term V2 lifecycle plan. It is a later lifecycle upgrade, not part of the initial P4 match-rules implementation.

Once reconnect semantics are designed against resolved match rules, active participation facts, team elimination, join policy, and the match-lock boundary, this upgrade replaces the P4 interim removal behavior for modes that allow re-entry. It may also supply the grace-period timing that team rules can use instead of immediate forfeiture.

The planned reconnect flow is:

```text
active player disconnects
-> room member is marked disconnected
-> active game player is paused through the existing pause seam
-> reconnect claim is accepted for the same member
-> new session attaches to the existing member
-> active ship control is restored
```

Reconnect should be built around `MemberID`, not exposed through normal room snapshots.

The exact paused-player mechanics belong to the pause/gameplay seam. This document owns the lifecycle relationship, not pause behavior.

Reconnect timeout is a multiplayer no-action timeout because a disconnected active player is holding room and match resources.

Mode/match rules may define the final result of reconnect expiry.

## Gameplay transport loss and bounded renegotiation

Gameplay transport loss is distinct from WebSocket disconnect, room leave, and member expiry.

A member may retain an authenticated WebSocket session and room membership while the WebRTC gameplay transport is unavailable.

The planned transport-loss flow is:

```text
gameplay transport becomes unavailable
-> keep SessionID, MemberID, PlayerID, room membership, and active-player ownership intact
-> pause realtime projection for the affected member
-> enter bounded gameplay transport renegotiation
-> on successful renegotiation, attach the replacement transport
-> force the normal realtime baseline/resync handoff before projection resumes
-> if renegotiation expires, transition into the normal disconnect/reconnect or lifecycle-expiry policy
```

Renegotiation must be bounded by attempts and/or elapsed time. It must not leave a member indefinitely attached to a match without a usable gameplay transport.

If every active player in the match lacks a usable gameplay transport, lifecycle must pause the authoritative simulation through the existing pause seam while renegotiation and lifecycle processing continue.

Simulation resumes when gameplay transport participation is restored according to lifecycle and mode policy. Transport recovery must not rebuild or mutate locked results.

Lifecycle owns transport-loss state, bounded recovery coordination, projection eligibility, and the all-active-player pause/resume decision. Networking/WebRTC owns signaling and transport mechanics. Realtime protocol owns baseline/resync payload behavior. Game simulation owns the pause mechanics.

## GameOver and return-to-lobby

Return-to-lobby is an individual decision.

Any player can trigger return-to-lobby for themselves.

Only the player who clicks the button returns to lobby or next-game waiting state.

Other players remain in GameOver until they take action, leave, or time out and are automatically removed.

GameOver join is allowed for result viewing and return-to-lobby / next-game flow where capacity and mode policy allow it.

A GameOver joiner is not a match participant for the completed match.

V2 should avoid treating return-to-lobby as a whole-room reset triggered by one player.

The room may remain in `GameOver` while individual members enter a post-match lobby-ready state.

A later whole-room transition can occur when remaining members have returned, left, timed out, or when lifecycle policy says it is safe.

## No-action timeout

V2 should add multiplayer no-action timeout, but not for lobby or queue waiting.

Excluded from no-action timeout:

```text
matchmaking queue
room lobby
queued join request
queued Starting join reservation
normal ready / waiting lobby state
```

Included in no-action timeout:

```text
Starting / loading state where activation resources are held
pending mid-session join activation
disconnected active-player reconnect state
GameOver result-viewing / next-action state
optional spectator idle state if a future mode-specific spectator limit requires it
```

Recommended timeout categories:

```text
starting_loading_timeout
mid_session_join_activation_timeout
in_game_disconnected_reconnect_timeout
game_over_no_action_timeout
optional spectator_idle_timeout for a future mode-specific spectator limit
```

Loading confirmation timeout is separate from no-action timeout.

Loading confirmation timeout is automatic confirmation. No-action timeout is removal, expiry, or lifecycle cleanup.

## Owner behavior

For ordinary match rooms, ownership transfers immediately when the owner drops or disconnects.

Reserved ownership can be scaffolded for a future policy, but it is not V2 behavior.

Default owner transfer should use join order.

Room owners should have tools to remove players, especially for start-blocking reasons.

Owner authority is room lifecycle authority, not abuse enforcement authority.

### RPG universe rooms

Use the [RPG ownership rules](../../rpg-redesign/planning-roadmap.md#universe-type-and-room-access) instead of join-order transfer. Only the owning account of a private universe can hold room owner permissions. During an absence, no guest acquires them. If the session continues, restore the role when the owner returns. A public universe never assigns the role to a player. Open and Closed access have no bearing on these permissions.

Apply the [owner departure rule](../../rpg-redesign/planning-roadmap.md#universe-session-lifetime) after the normal reconnect timeout or an intentional departure. An explicit owner shutdown ends the session under either setting.

## Kick and ban

Player removal is split into kick and ban.

```text
kick
-> simple room removal
-> player can rejoin

ban
-> room-lifetime permanent removal
-> player cannot rejoin that room
```

Kick is a room-management action.

Ban is a room-lifetime room-management restriction.

Production online room bans should target `AccountID`.

The room may also keep `MemberID`, `PlayerID`, display name, and join order context for audit and diagnostics, but the durable room-lifetime block should be account-based.

Likely default scope:

```text
Lobby
-> owner can kick or ban

Unlocked countdown
-> owner can kick or ban
-> removal cancels countdown

Starting
-> failed participants are removed by lifecycle or mode policy
-> owner kick/ban is not default behavior

InGame
-> owner kick/ban of active players is not default behavior

GameOver
-> owner kick/ban may be allowed for post-match room management
```

Mode-specific or admin-specific removal behavior belongs to the relevant mode, integrity, or admin systems.

In a private RPG room the universe owner can kick or ban during active play. Apply the same room-lifetime limits described above. A player who joins an Open private room gains no moderation privileges.

## Capacity model

V2 uses one room `player_capacity` model with applicable reservations:

```text
player_capacity
queued_player_reservations
reconnect_reservations
```

Lobby players, active players, spectators, relevant pending/queued player joins, reconnect reservations, and GameOver members consume or reserve the room's `player_capacity` model as applicable. A future mode-specific spectator limit, if needed, is enforced within that model rather than through a separate spectator pool.

Queued and reconnect reservations reserve capacity while held.

Capacity reservations must be released on cancellation, disconnect before activation, failed admission, timeout, kick, ban, or room cleanup.

## Match participants and results

Only `active` players contribute to live active-play evaluation by default. Room presence alone does not make the following members participants:

```text
queued joiners
pending joiners
loading joiners
spectators
GameOver result viewers
members waiting for next game
```

Admitted or historical participants may remain result-eligible under mode policy after spectating, disconnect, leave, or removal. Modes may define stricter result participation and late-join rules.

A participant removed from active play by the P4 interim disconnect policy no longer contributes to live team/rule evaluation and cannot block elimination or completion. Facts accumulated while that player participated remain historical match facts and may be included in the final summary.

Match result finalization belongs to match outcomes.

Lifecycle must preserve these result invariants:

```text
final results lock once
disconnect does not rebuild results
reconnect does not rebuild results
GameOver joins do not alter completed match results
member-local return-to-lobby does not alter completed match results
cleanup must not discard unreported resolved results
```

## Mode and match rule relationship

Lifecycle provides state transition machinery.

Mode/match rules decide whether transitions are allowed and how mode-specific cases behave.

Lifecycle should provide facts such as:

```text
room_state
member_count
connected_member_count
player_capacity
queued_reservations
reconnect_reservations
ready_state
countdown_state
starting_state
disconnect_state
match_elapsed_time
active_player_count
spectator_count
result_locked
```

Mode/match rules decide:

```text
start allowed
join allowed
mid-session join allowed
spectator allowed
late-join initial state
failed loading behavior
disconnect expiry behavior
result participation behavior
ranked or competitive restrictions
return / next-game policy where mode-specific
```

Lifecycle owns execution of join, activation, removal, and re-entry operations. Mode/match rules own policy and determine whether a participant is eligible to enter or re-enter active play.

## Matchmaking handoff

Matchmaking and room discovery own the pre-room path.

The lifecycle entry point is the normal game-server join path:

```text
client receives or selects join target
-> client joins through game-server session path
-> game server validates account/session/room/capacity/reservation
-> room membership or queued reservation is created
-> lifecycle state is sent to client
```

Matchmaking assignments may reserve capacity, but game-server final validation remains authoritative.

## Diagnostics and lifecycle events

V2 should expose useful lifecycle facts for debugging, audits, integrity review, and future support tooling.

Useful event concepts:

```text
session_connected
session_authenticated
room_join_requested
room_join_queued
room_join_accepted
room_join_rejected
member_joined
member_left
member_kicked
member_banned
member_disconnected
member_reconnect_started
member_reconnected
member_reconnect_expired
owner_transferred
countdown_started
countdown_cancelled
starting_entered
loading_confirmation_received
loading_confirmation_auto_confirmed
loading_failed_participant_removed
match_started
mid_session_join_requested
mid_session_join_accepted
mid_session_join_rejected
spectator_joined
spectator_left
active_player_paused_for_disconnect
active_player_restored_after_reconnect
gameplay_transport_lost
gameplay_transport_renegotiation_started
gameplay_transport_restored
gameplay_transport_renegotiation_expired
member_projection_paused
member_projection_resumed
simulation_paused_all_transports_lost
simulation_resumed_transport_restored
return_to_lobby_requested
member_returned_to_lobby
game_over_no_action_timeout
room_cleanup_scheduled
room_closed
```

Not every event needs durable event infrastructure in the first implementation. Some can begin as room or network logs.

## Implementation sequence

Immediate P4 lifecycle work:

```text
1. Remove a disconnected player's active ship and active match participation.
2. Update normalized player/team facts so removal cannot block match completion.
3. Preserve accumulated historical participant facts for MatchSummary.
4. Preserve room membership only where current room lifecycle requires it.
```

Later V2 lifecycle upgrade sequence:

1. Update related links to point at the canonical platform lifecycle plan.
2. Clarify identifier roles around `SessionID`, `AccountID`, `MemberID`, `PlayerID`, and active match participants.
3. Add join order tracking to room membership.
4. Add disconnected member state without treating disconnect as leave.
5. Route active disconnect through the pause seam.
6. Add reconnect claim handling that restores active ship control.
7. Add gameplay-transport-loss state without treating it as leave; pause affected-member projection and perform bounded renegotiation.
8. Pause simulation through the pause seam when all active players lack gameplay transport.
9. Restore projection only after transport recovery plus realtime baseline/resync.
10. Make `Starting` a real synchronized handoff state.
11. Add countdown-to-Starting and Starting-to-InGame timing.
12. Add loading confirmation and automatic confirmation timeout.
13. Add casual failed-loading removal-and-continue behavior.
14. Add queued join reservations, including queued joins during `Starting`.
15. Add mid-session join structure for `InGame`.
16. Add spectator admission and player-capacity accounting.
17. Add member-local return-to-lobby behavior.
18. Add GameOver join/result-viewing behavior.
19. Add multiplayer no-action timeout for non-queue, non-lobby lifecycle states.
20. Split owner removal into kick and room-lifetime ban.
21. Add immediate owner transfer on disconnect/drop using join order for modes that transfer ownership.
22. Add lifecycle diagnostics/log events.
23. Preserve result finalization and reporting during disconnect, reconnect, return, and cleanup.

## Open decisions

Implementation-shape decisions remain:

```text
exact timeout durations
exact reconnect expiry result per mode
exact gameplay transport renegotiation attempt/time bounds
exact fallback into disconnect/reconnect expiry
exact mode-specific simulation resume threshold
exact kick/ban allowed states
exact ban identity fallback for dev/no-auth multiplayer
exact GameOver member/result-viewer capacity treatment
exact queued join expiry duration
exact future mode-specific spectator limit within player_capacity, if needed
exact spectator packet payload
exact lifecycle failure codes
exact room snapshot fields for Starting/loading/queued/reconnect states
exact implementation path for member-local return-to-lobby over current whole-room reset
```

These are not open policy questions:

```text
whether V2 is the completed domain plan
whether active reconnect belongs in V2
whether disconnect is distinct from leave
whether gameplay transport loss is distinct from leave
whether active players pause through the pause seam on disconnect
whether affected-member projection pauses during gameplay transport loss
whether gameplay transport renegotiation is bounded
whether all-active-player gameplay transport loss pauses authoritative simulation
whether mid-session join is structurally supported
whether Starting is a real synchronized handoff state
whether queued joins reserve capacity
whether lobby is excluded from no-action timeout
whether return-to-lobby is member-local
whether kick and ban are separate
whether bans are room-lifetime permanent
whether join order should be tracked
whether a future mode needs a spectator limit within player_capacity
whether active players alone contribute to live active-play evaluation while admitted/historical participants may remain result-eligible under mode policy
whether start and join policy are mode/match-rule decisions
```

## Core invariants

```text
Connection does not imply room membership.

Authentication does not imply room membership.

Room membership does not imply active match participation.

SessionID is connection-scoped.

AccountID is authenticated account identity.

MemberID is internal room-membership identity and reconnect seam.

MemberID is not exposed in normal room snapshots.

PlayerID is the readable room/player label and active simulation routing label.

Only `active` players contribute to live active-play evaluation by default.

Room presence alone does not make queued, pending, loading, or GameOver result viewers participants. Admitted or historical participants may remain result-eligible under mode policy after spectating, disconnect, leave, or removal.

The game server owns authoritative room lifecycle and final join validation.

The API server owns matchmaking, discovery, assignment, and confirmation before room/session handoff.

All final joins go through the normal game-server room/session path.

Queued join requests reserve capacity regardless of source.

Lobby is a queued/waiting state and does not trigger no-action timeout by default.

Starting is the locked synchronized handoff state.

The final visible countdown segment happens during Starting.

Loading confirmation timeout is automatic confirmation.

Casual failed-loading default removes the failed participant and continues.

InGame is the normal mid-session join state.

Join requests during Starting queue for InGame.

Joiners must load before becoming visible or active.

Spectators consume player_capacity and use a separate packet lane.

Disconnect is not necessarily an intentional room leave.

For initial P4, disconnect removes the active ship and active match participation while preserving historical participant facts.

P4-removed players do not remain in live team/rule evaluation and cannot block match completion.

Active in-game reconnect is a later V2 lifecycle upgrade that replaces interim removal where mode policy allows re-entry.

Under the later reconnect architecture, disconnected active players are paused through the pause seam.

Under the later reconnect architecture, reconnect restores active ship control only when match rules allow re-entry.

Gameplay transport loss is distinct from leave.

Affected-member projection pauses during gameplay transport loss.

Gameplay transport renegotiation is bounded.

All-active-player gameplay transport loss pauses authoritative simulation.

Projection resumes only after successful transport recovery and realtime baseline/resync.

Ordinary match rooms transfer ownership on owner departure. RPG universe rooms never promote another player.

Kick and ban are separate.

Kick allows rejoin.

Ban is room-lifetime permanent.

Return-to-lobby is member-local.

One player returning to lobby does not force all GameOver members back to lobby.

GameOver can be joined for result viewing and next-game flow.

Lifecycle must not mutate locked match results during disconnect, reconnect, return-to-lobby, or cleanup.

Mode/match rules decide start, join, re-entry eligibility, mid-session join, spectator, result participation, and mode-specific lifecycle policy.

Participation And Joining owns detailed participation and joining semantics; modes select that policy. Lifecycle owns join/remove/re-entry execution machinery, reservations, reconnect, and transport state, not mode policy.
```

## Related docs

* [Platform Planning](./!INDEX.md)
* [Account And Identity Systems](account-and-identity-systems.md)
* [Matchmaking And Room Discovery](matchmaking-and-room-discovery.md)
* [Social And Community Systems](social-and-community-systems.md)
* [Leaderboards And Rankings](leaderboards-and-rankings.md)
* [Game Integrity Policy](security-and-admin/game-integrity-policy.md)
* [Modes And Match Rules](../gameplay/modes-and-match-rules.md)
* [Participation And Joining](../gameplay/participation-and-joining.md)
* [Teams And Team Rules](../gameplay/teams-and-team-rules.md)
* [Match Outcomes And Results](../gameplay/match-outcomes-and-results.md)
* [Player Experience Systems](../gameplay/player-experience-systems.md)
* [Realtime Protocol Architecture](../../protocol/realtime-protocol-architecture.md)

## Notes

This document replaces the earlier stub-level multiplayer lifecycle plan.

The most important V2 behavior is active in-game reconnect. Lobby and GameOver reconnect may exist, but they are not the central reconnect goal.

The most important lifecycle split is that disconnect, leave, kick, ban, timeout, and cleanup are different lifecycle outcomes.

The most important cross-domain boundary is that lifecycle owns state transitions and execution, while mode/match rules decide whether a transition is allowed for the selected mode.
