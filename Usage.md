## How can I use warhound?

There are different answers to this question. It's simple to **invoke** the library:

```python
import simplejson as json
import warhound

with open('mytelemetry.json', 'rb') as telemetry:
    parsed = json.loads(telemetry.read())
    telemetry = warhound.process(parsed)

    matchmaking, match, outcome = telemetry # deconstruct into components

    # ... do whatever you want with the data in the 3 objects
```

What is not as simple is using the contents of the library to do meaningful things. Telemetry files expose tons of data about a somewhat complex game. What you do with this data is arbitrary--warhound merely tries to expose it to you in helpful ways.

Head over to the Telemetry Object Model to learn about:

1. what is in a telemetry
2. how warhound exposes this data

This should help you get going.