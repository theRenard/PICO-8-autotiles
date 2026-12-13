---
title: "One pixel map, three worlds"
date: 2024-12-16
summary: "A dungeon joins the cave and the city, rules get grouped, the README is written and the code gets tidied into something I can explain."
tags: ["project", "pico-8", "lua", "docs"]
status: "published"
period:
  from: 2024-12-06
  to: 2024-12-16
commits:
  from: "df71dd3"
  to: "477a429"
  count: 12
reconstructed: false
generated: true
cover: "assets/flat-map-bitmap-of-the-level.png"
---

Two worlds were not enough, so I added a dungeon, with the tiles from Kenney's micro roguelike pack. The dungeon is where the rules got fun: trees scattered on the inner paths, doors that appear on walls with a ten percent chance, and a trap here and there.

```lua
-- random bottom door
{
  sprites = { 130, 162 },
  chance = 0.1,
  stopOnMatch = true,
  pattern = {
    a, a, a,
    w, w, w,
    a, s, a
  }
},
```

As the rules multiplied, one flat table was no longer enough. I split them into groups of rules (walls and pathways, grass, and so on), so that each group is a separate pass and a match in one group does not silence the others. The matcher now loops over groups, then over rules, and I made it understand 1x1, 3x3 and 5x5 patterns by counting how many entries the pattern has.

```lua
local size = ({[1] = 1, [9] = 3, [25] = 5})[#rule.pattern] or 1
```

Then I added a few image files to the project: the Aseprite source and an exported PNG of the dungeon map, plus a set of screenshots for the README. The map itself is just this: two flat colours in a picture, grey for one layer, light grey for another. It is not much to look at, and that is exactly the point, because the tiles are all decided by the rules.

![The PICO-8 sprite editor with the map bitmap open, grey and white tiles, and a row of tile sprites below.](assets/pico8-editor-map-flags.png)

![The same level with every tile placed by the rules: solid brick walls.](assets/all-blocks.png)

![And again with random tiles allowed: the same layout, but with scattered bricks and gaps instead of clean walls.](assets/random-tiles.png)

![The level as a flat two-colour bitmap, before any rule touches it](assets/flat-map-bitmap-of-the-level.png)

The README got written in a few passes, which my saves call "Update README" three times in a row. I explained `sprites`, `pattern`, `chance` and `block`, and I put a warning that rule order matters, because I had already been bitten by it myself.

Then came the tidying. `createMap` was renamed `setMap` "for clarity" and then, after some more thinking, I made the reader of the pixel map loop with a helper instead of two nested loops. I also fixed the camera bounds, which were wrong for the cave (a level reference that pointed to the wrong place) and commented out a minimap I did not need any more. There was also one change that existed only to make the pixel data format consistent, which I read as "I was staring at it and it looked uneven".

By the end the project was a little library that took a 2D array and a rule set and gave me a map. I just had to decide whether it should stop at the first match or not. Spoiler: I changed my mind.
