---
title: "A maze generator walks into an autotiler"
date: 2024-11-27
summary: "The project starts life as a dungeon generator, and quickly gets gutted to become a rule engine that picks sprites from neighbours."
tags: ["project", "pico-8", "lua"]
status: "published"
period:
  from: 2024-11-20
  to: 2024-11-27
commits:
  from: "fdf30db"
  to: "57cb473"
  count: 6
reconstructed: true
generated: true
---

I sat down to make an autotiler for PICO-8 and, apparently, the first thing I wrote was a dungeon generator. Rooms, a growing-tree maze, doors that open with some probability, dead ends, "exits". The header even credits two articles about rooms and mazes. It is a very reasonable piece of code for a project that is not the project I was about to make.

```lua
-- Tiles
local rockTile = 4
local wallTile = 5
local floorTile = 7
local openDoorTile = 12
local closedDoorTile = 8
local exitTile = 9

local dungeon = create2DArr(dungeonWidth, dungeonHeight, rockTile)
```

Then I seem to have noticed that the interesting part was not carving the dungeon, it was *drawing* it. So the next save deleted several hundred lines of maze and kept the small idea underneath: a grid of numbers in, sprites out. I like to think of it as the world's most expensive way of finding out what I actually wanted to build.

The core idea is a rule that looks at a tile and its neighbours. `a` means "anything goes", a positive number means "must be exactly this", a negative number means "anything but this". The rules live in a table, the first one that matches wins, and the pattern reads like a tiny picture:

```lua
-- top left corner
{
  sprites = { 20 },
  stopOnMatch = true,
  pattern = {
    a, -w, a,
    -w, w, a,
    a, a, a
  }
},
```

That `stopOnMatch` flag showed up a little later, once I realised that "first match wins" was not always what I wanted: sometimes a rule should just sprinkle some grass and let the others carry on. Opt-in stopping, hmm. Remember this one, because I will change my mind about it later.

The directions were another small embarrassment. At first I typed the nine neighbour offsets by hand, with a comment saying "do this programmatically". Then I did, and the comment got to stay as a monument to good intentions.

```lua
-- do this programmatically
directions = {}
directions[1] = { { 0, 0 } }
directions[3] = { { -1, -1 }, { 0, -1 }, { 1, -1 }, { -1, 0 }, { 0, 0 }, { 1, 0 }, { -1, 1 }, { 0, 1 }, { 1, 1 } }
```

The rules also moved around: from the main file to their own file, and then renamed into a "platform" file, which suggests the first test world was a side-scrolling platformer with plants, dirt and little jumps. I am guessing from the sprite comments here, so take it with a pinch of salt.

By the end of this stretch the thing worked, in the sense that I could describe a corner with nine symbols and get a corner. The ugly parts (everything in globals, one rules table, the matcher living next to the drawing code) were all still there, waiting for me.
