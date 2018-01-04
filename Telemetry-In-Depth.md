## What makes a telemetry?

Well, take a look at an [actual telemetry](https://gist.github.com/onethirtyfive/281dd412a90c87ad264a470ba82684c5) in its entirety. If you're able to read JSON, it's nothing magical--just a list of "event" objects with similar contents. Each has:

* `cursor` -- a number indicating the order of events. warhound sorts events using this value during processing.
* `type` -- the type of this event. We'll list these below. The set will change over time as more are added.
* `dataObject` -- this event's properties, which are unique to its type.

Read the [official documentation](https://github.com/gamelocker/battlerite-assets/blob/master/telemetry-data-summary.md) to learn more about each of the event types.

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

The only way to be fully conversant is to learn about the attributes on objects, but here we'll provide the tools to help with that.

After processing a telemetry with warhound, you'll have the `telemetry` containing three objects:

- `matchmaking`
- `match`
- `outcome`

You can access them one by one--`telemetry.matchmaking`, for example--or by deconstruction:

```python
matchmaking, match, outcome = telemetry
```

For any of these objects, you can inspect it using python's builtin `dir` function:

```python
dir(matchmaking)
```

This will produce a list of attributes on the object. Anything that isn't named `__likethis__` is a property of exposed data. Let's look at `match`:

```python
(Pdb) dir(match)
[...snip..., 'dict_finish_raw', 'dict_player_by_id', 'dict_shutdown_raw', 'dict_start_raw', 'dict_team_by_id', 'dict_team_id_by_player_id', 'list_dict_team_by_id', 'list_round']
```

Any attribute containing `raw` is data ripped directly from the telemetry without modification. You might also think names like `dict_team_id_by_player_id` are kind of strange. Admittedly, they are, but they tell you what the contained structure is: it's a dictionary where if you provide a `player_id`, you get a `team_id`.

For vars whose name begins with `list_dict_...`, it's probably a collection of dictionaries organized by "side." Since SLS/madglory expose "side" information as one-indexed (either side "1" or "2"), I've exposed all side-based information as a list with `None` (null) at index 0. You can interact with this list as any other--just be sure to use 1 or 2 as your keys.

Take a look around the `matchmaking`, `match`, and `outcome` objects to learn more about how the data is organized for you. You'll get it quickly by digging in.
