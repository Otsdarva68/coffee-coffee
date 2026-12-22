# New coffee intake

Paste this into the chat: the Pour-over log for a V60 coffee, the Espresso log for an espresso coffee (or use the "New coffee card" form, https://claude.ai/artifact/SqTHLKL3ztdxmnEbjFKaAP, which produces the same text). Leave out anything the bag doesn't say, and fill in whichever recipe block the roaster gives. One coffee file per bag: each session writes only its own section (V60 or Espresso) of `coffees/<file>.md`.

```
New coffee for the log
Advent bag #: (and calendar days, e.g. 3–4)
Roast name:
Roaster: (location)
Origin:
Producer:
Process:
Varietal:
Elevation: (m / ft / unit not stated)
Roast level:
Roast date:
Tasting notes:

Roaster's pour-over recipe
Brewer:
Filter paper:
Dose: g
Output: g of water
Grind: (as written)
Water temp: (°C or °F)
Pours (n):
  1. 0:00: +__ g, style (bloom / circular / center / static / pulse)
  2. ...
Finish by:
Total drawdown:
Water: (type, minerals, ppm)
Other notes:

Roaster's espresso recipe
Dose: g
Yield: g
Time: s
Brew temp: (°F or °C)
Basket:
Grind: (as written)
Pre-infusion / profile:
Other notes:
```
