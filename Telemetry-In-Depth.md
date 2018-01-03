## What makes a telemetry?

Well, take a look at an [actual telemetry](https://gist.github.com/onethirtyfive/281dd412a90c87ad264a470ba82684c5) in its entirety. If you're able to read JSON, it's nothing magical--just a list of "event" objects with similar contents. Each has:

* `cursor` -- a number indicating the order of events. warhound sorts events using this value during processing.
* `type` -- the type of this event. We'll list these below. The set will change over time as more are added.
* `dataObject` -- this event's properties, which are unique to its type.

As of 1/2/1028, here are the known event types, in approximate usual order of appearance:

* `com.stunlock.service.matchmaking.avro.QueueEvent` -- info for a team which queued into this match
* `MatchStart` -- record of the very beginning of a match
* `MatchReservedUser` -- record of one user joining the match
* `BattleritePickEvent` -- record of a single battlerite being picked by a single player
* `RoundEvent` -- time-ordered record of something notable in a round (ex/ult use, orb last hit, etc.)
* `DeathEvent` -- time-ordered record of player dying one time in a round
* `RoundFinishedEvent` -- time-ordered record of a single round coming to an end
* `com.stunlock.battlerite.team.TeamUpdateEvent` -- end-of-match MMR/ELO update for each **team**, not players
* `MatchFinishedEvent` -- time-ordered record of entire match (all rounds) ending, with some summary data
* `UserRoundSpell` -- comes after match finish; each is a summary of AGGREGATE spell usage, per-spell (we think)
* `ServerShutdown` -- record of the server shutting down, with some summary data

## How do I make sense of all this?

Forthcoming.