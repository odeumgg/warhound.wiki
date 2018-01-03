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

The short answer is: we've tried to do that for you. That's why warhound exists. But we've done so in a best-effort way. Meaning: if you need to drop down into the literal data rather than using our objects, we've made sure to preserve it for you.

Here's our general sense of things. Telemetry data can be broken into three sections. In order:

1. `matchmaking` -- an object which represents the part of the match that happens before the fight
2. `match` -- the game itself. all rounds, all gameplay in each round, and all spells used in each round
3. `outcome` -- the results of the game (per-player and per-team), as well as the MMR changes

All three together constitute the `telemetry` object.

This is warhound's **opinion** of how to make sense of telemetry data. And this is just the surface. On top of this, we've exposed the data in several ways we think might help you do better analytics.

For example, when looking at an `outcome`, it has a property `list_round_summary` of `RoundSummary` objects. Each `RoundSummary` exposes round results in two ways:

* by side ("1" or "2"), with a `dict` for each side mapping `player_id` to a `PlayerRoundStats`
* just by a `dict` mapping `player_id` to a `PlayerRoundStats`

You'd use the former when writing analytics by "side"; the latter, for when you need to directly access the player regardless of side.

There's a lot of this in warhound--a lot of differently-arranged representations of the same data. The idea is that you will pick the best one for your use case. But it can be a bit to digest at first.

## More on the warhound object model

The only way to be fully conversant is to learn about the attributes on objects, but here we'll provide the tools to help with that. Forthcoming.