---
title: "Crosswalks, and other crimes against tiles"
date: 2024-12-05
summary: "Streets with multi-tile crosswalks force the engine to learn about blocks and offsets, then the same rules grow into a city and a cave."
tags: ["project", "pico-8", "lua"]
status: "published"
period:
  from: 2024-11-30
  to: 2024-12-05
commits:
  from: "6777561"
  to: "2c086fb"
  count: 11
reconstructed: true
generated: true
cover: "assets/crosswalk-blocks-between-rooms.png"
---

With platforms working, I got ambitious and decided to draw streets. A street is easy: street tiles, sidewalk tiles, a corner here and there. A crosswalk is where the fun stops, because a crosswalk is three tiles tall and my engine could only place one sprite at a time.

So I invented the `block`: instead of a single sprite, a rule can paint a small grid of them. The first crosswalk rule looked like this, with a 5x5 pattern to make sure there is road in the middle and sidewalk on both ends:

```lua
-- 3x vertical crosswalk
{
  block = {
    { 69 },
    { 85 },
    { 101 },
  },
  chance = 0.4,
  stopOnMatch = true,
  pattern = {
    a, w, w, w, a,
    s, s, s, s, s,
    s, s, s, s, s,
    s, s, s, s, s,
    a, w, w, w, a,
  }
},
```

It drew the block centred on the tile, which turned out to be the wrong place, so the very next change added `offsetX` and `offsetY`. After that I fiddled with the crosswalk patterns and the `chance` values for a while, as you do when your streets look like a zebra with a rash.

![The generated level with the 3-tile blocks painted between the rooms.](assets/crosswalk-blocks-between-rooms.png)

```lua
local offX = rule.offsetX or 0
local offY = rule.offsetY or 0
local startX = x + offX
local startY = y + offY
```

Then came the part where I realised I did not want one world, I wanted several. The platform file became a cave, the streets file became a city, and I wrote `createCave()` and `createCity()` so I could flip between them. The first attempt had the cave in the initialiser, then a change swapped it for the city, then another swapped something back. Two saves in a row are just called "update", which tells you everything about my confidence level.

The tiles are not mine: the cave uses a set by Adam Saltsman and the city one by Kenney, and I added a comment at the top of each rules file to say so. Good manners, and also a reminder to future me of where the sprite numbers come from.

```lua
function createCity()
  local startX, startY = tileNumberToCoords(200)
  local endX, endY = tileNumberToCoords(255)
  initAutotiles(cityRules, 128, 32)
  readPixelMap(startX, startY, endX + 8, endY + 8)
  setTiles()
  createMap()
end
```

Notice the map is read from pixels of the sprite sheet: the level is literally a tiny picture where each colour is a layer. Charming, and also a little bit of a hack, and I kept it.

By the end of this stretch the same engine could draw a city and a cave from two rule files. The engine, though, was mostly a pile of globals, and I could feel it.
