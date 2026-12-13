---
title: "Stop means stop (except when it doesn't)"
date: 2025-09-08
summary: "I flip the meaning of the stop flag, teach the matcher about the edge of the world, and shrink everything into one tidy function."
tags: ["project", "pico-8", "lua", "refactor"]
status: "published"
period:
  from: 2024-12-22
  to: 2025-09-08
commits:
  from: "a415bf4"
  to: "a4b61ee"
  count: 11
reconstructed: true
generated: true
cover: "assets/autotiles-cave-and-city-demo.gif"
---

This chapter is mostly me arguing with a boolean.

Remember `stopOnMatch`, the flag that was off unless I asked for it? At some point I reversed my opinion. First I set it to `false` on specific patterns in the cave and the city, and wrote a clearer note in the README. Then I did the same for every pattern in the dungeon. Then I noticed I was writing `false` everywhere, which is the sort of sign a project gives you that the default is wrong. So I renamed the flag to `stop`, made it stop by default, and let rules opt out. It is a shorter word and it says what it does.

```lua
-- stop is false only if it's not defined
local stop = rule.stop == nil or rule.stop
if stop then
  -- if stop is true then it will stop checking the other rules
  break
end
```

The same flavour of bug showed up with `active`. It used to read `rule.active or true`, which is always true, since a `false` falls through to the `or`. That is a fun little Lua lesson I apparently learned the hard way, and the later version checks for `nil` explicitly.

```lua
local active = rule.active == nil or rule.active
```

There was also the question of what the world looks like at its edge. A pattern near the border used to fail to match unless it said "anything" in the out-of-bounds cells. I let a `0` match out-of-bounds cells too, so that "empty" and "outside the map" mean the same thing. That makes walls at the border behave the way you would expect.

```lua
-- if the tile is out of bounds then it will match only if the tile is 'all' or 0
if tile == 'all' or tile == 0 then
```

Then the cleanup. The main file lost its separate cave, city and dungeon creation functions in favour of one that cycles through the three rule sets with the two buttons, and the utility functions got shorter names. The matcher, which used to be a pile of globals, ended up inside a single `make_map(rules, level)` function with a copyright line on top, because by then it felt like something worth signing.

```lua
function make_map(rules, level)
    local w, h = #level, #level[1]
    local ruled_lvl, skip = mk2darr(w, h, 0), mk2darr(w, h, false)
```

The last two changes were small: fixing how PICO-8 is capitalised in the README (I cannot argue with that one), and one more pass over names in the main file. It looks finished-ish. I would not bet on it, though; I said that before.

The result is a tiny, declarative autotiler that I can point at a pixel map and a rule file.

![The autotiler at work, cycling through the cave and the city. Tiles by Adam Saltsman and Kenney.](assets/autotiles-cave-and-city-demo.gif)
