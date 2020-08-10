## TOC
- [simple redraw](#simple-redraw)
- [momentary keys](#momentary-keys)
- [toggles](#toggles)
- [machine states](#machine-states)
- [switches](#switches)
- [range](#range)
- [sliders](#sliders)


***


### simple redraw

classic, all keys are basically switches. press a new one, it lights up as the previous selection goes out.

#### core concepts:
- `clock`-centric grid redraw
- `grid_dirty` flag to prompt grid redraw
- introduce methods (`show.x` and `show.y` instead of variables)

```lua
g = grid.connect()

function init()
  brightness = 15
  show = {x = 1, y = 1}
  grid_dirty = true
  clock.run(grid_redraw_clock)
end

function grid_redraw_clock()
  while true do
    clock.sleep(1/30)
    if grid_dirty then
      grid_redraw()
      grid_dirty = false
    end
  end
end

function grid_redraw()
  g:all(0)
  g:led(show.x,show.y,brightness)
  g:refresh()
end

function g.key(x,y,z)
  if z==1 then
    show.x = x
    show.y = y
    grid_dirty = true
  end
end

function enc(n,d)
  if n==3 then
    brightness = util.clamp(brightness + d,0,15)
    grid_dirty = true
  end
end
```

### momentary keys

press a key and it lights up as it's held. release to extinguish.

#### core concepts:
- establish a table that holds booleans for each grid key
- extended state flags

```lua
g = grid.connect()

function init()
  grid_dirty = false

  momentary = {}
  for x = 1,16 do
    momentary[x] = {}
    for y = 1,8 do
      momentary[x][y] = false
    end
  end
  
  clock.run(grid_redraw_clock)
end

function grid_redraw_clock()
  while true do
    clock.sleep(1/30)
    if grid_dirty then
      grid_redraw()
      grid_dirty = false
    end
  end
end

function grid_redraw()
  g:all(0)
  for x = 1,16 do
    for y = 1,8 do
      if momentary[x][y] then
        g:led(x,y,15)
      end
    end
  end
  g:refresh()
end

function g.key(x,y,z)
  momentary[x][y] = z == 1 and true or false
  grid_dirty = true
end
```

### toggles

press a key and it toggles on. press it again to toggle off. demonstrates two techniques: short and long press. two gestures per key!

#### core concepts:
- using `clock` to track held time
- managing `clock` state to cancel clocks with unmet criteria

```lua
g = grid.connect()

grid_dirty = true

function init()
  toggled = {}
  counter = {}
  for x = 1,16 do
    toggled[x] = {}
    counter[x] = {}
    for y = 1,8 do
      toggled[x][y] = false
      -- counters don't need futher initialization because they start as nil
    end
  end
  clock.run(grid_redraw_clock)
end

function g.key(x,y,z)
  if z == 1 then
    counter[x][y] = clock.run(long_press,x,y)
  elseif z == 0 then
    if counter[x][y] then -- long press still waiting
      clock.cancel(counter[x][y])
      short_press(x,y)
    end
  end
end

function long_press(x,y)
  clock.sleep(1)
  toggled[x][y] = not toggled[x][y]
  counter[x][y] = nil -- set this to nil so key-up doesn't trigger a shortpress
  grid_dirty = true
end

function short_press(x,y)
  toggled[x][y] = not toggled[x][y]
  grid_dirty = true
end

function grid_redraw()
  g:all(0)
  for x=1,16 do
    for y=1,8 do
      if toggled[x][y] then
        g:led(x,y,15)
      end
    end
  end
  g:refresh()
end

function grid_redraw_clock()
  while true do
    if grid_dirty then
      grid_redraw()
      grid_dirty = false
    end
    clock.sleep(1/30)
  end
end
```

### machine states

sorta like toggles, but a long press momentarily inverts the state of the key whereas a short press flips the state.

```lua
g = grid.connect()

grid_dirty = true

function init()
  toggled = {}
  alt = {}
  counter = {}
  for x = 1,16 do
    toggled[x] = {}
    alt[x] = {}
    counter[x] = {}
    for y = 1,8 do
      toggled[x][y] = false
      alt[x][y] = false
      -- counters don't need futher initialization because they start as nil
    end
  end
  clock.run(grid_redraw_clock)
end

function g.key(x,y,z)
  if z == 1 then
    counter[x][y] = clock.run(long_press,x,y)
  elseif z == 0 then
    if counter[x][y] then -- long press still waiting
      clock.cancel(counter[x][y])
      short_press(x,y)
    end
    long_release(x,y)
  end
end

function long_press(x,y)
  clock.sleep(0.25)
  alt[x][y] = true
  counter[x][y] = nil -- set this to nil so key-up doesn't trigger a shortpress
  grid_dirty = true
end

function long_release(x,y)
  alt[x][y] = false
  grid_dirty = true
end

function short_press(x,y)
  toggled[x][y] = not toggled[x][y]
  grid_dirty = true
end

function grid_redraw()
  g:all(0)
  for x=1,16 do
    for y=1,8 do
      if toggled[x][y] and not alt[x][y] then
        g:led(x,y,15)
      elseif alt[x][y] then
        g:led(x,y,toggled[x][y] == true and 0 or 15)
      end
    end
  end
  g:refresh()
end

function grid_redraw_clock()
  while true do
    if grid_dirty then
      grid_redraw()
      grid_dirty = false
    end
    clock.sleep(1/30)
  end
end
```


### switches

foundation for a step sequencer -- 16 columns of switches, stealing vertically.

#### core concepts:
- using nested tables + methods to segment grid display

```lua
g = grid.connect()

grid_dirty = true

function init()
  switch = {}
  for i = 1,16 do
    switch[i] = {y = 8}
  end
  clock.run(grid_redraw_clock)
end

function grid_redraw_clock()
  while true do
    if grid_dirty then
      grid_redraw()
      grid_dirty = false
    end
    clock.sleep(1/30)
  end
end

function grid_redraw()
  g:all(0)
  for i = 1,16 do
    g:led(i, switch[i].y, 15)
  end
  g:refresh()
end

function g.key(x,y,z)
  if z == 1 then
    switch[x].y = y
    grid_dirty = true
  end
end
```

### range

hold a grid key and press another to establish a range. move the range around. destroy it.

#### core concepts:
- nested tables with multiple methods to track state
- using if/then conditions to define all possible interactions

```lua
g = grid.connect()

function init()
  grid_dirty = true
  range = {}
  for i = 1,8 do
    range[i] = {x1 = 1, x2 = 1, held = 0}
  end
  clock.run(grid_redraw_clock)
end

function grid_redraw_clock()
  while true do
    clock.sleep(1/30)
    if grid_dirty then
      grid_redraw()
      grid_dirty = false
    end
  end
end

function grid_redraw()
  g:all(0)
  for y = 1,8 do
    for x = range[y].x1, range[y].x2 do
      g:led(x,y,15)
    end
  end
  g:refresh()
end

function g.key(x,y,z)
  if z == 1 then
    range[y].held = range[y].held + 1
    local difference = range[y].x2 - range[y].x1
    if range[y].held == 1 then
      range[y].x1 = x
      range[y].x2 = x
      if difference > 0 and x + difference < 16 then
        range[y].x2 = x + difference
      elseif difference > 0 then
        range[y].x2 = 16
      end
    elseif range[y].held == 2 then
      range[y].x2 = x
    end
    if range[y].x2 < range[y].x1 then
      range[y].x2 = range[y].x1
    end
  elseif z == 0 then
    range[y].held = range[y].held - 1
  end
  grid_dirty = true
end
```

### sliders

16 vertical sliders, use E3 to change height.

#### core concepts:
- more advanced table nesting + methods
- reverse `for` count
- `g:led` features in-line comparison

```lua
g = grid.connect()

function init()
  grid_dirty = true
  meter = {{},selected = 1}
  for x = 1,16 do
    meter[x] = {height = 0}
  end
  clock.run(grid_redraw_clock)
end

function grid_redraw_clock()
  while true do
    clock.sleep(1/30)
    if grid_dirty then
      grid_redraw()
      grid_dirty = false
    end
  end
end

function grid_redraw()
  g:all(0)
  for x = 1,16 do
    for y = 8,8-meter[x].height,-1 do
      g:led(x,y,meter.selected == x and 15 or 3)
    end
    g:led(meter.selected,8,10)
  end
  g:refresh()
end

function g.key(x,y,z)
  if z == 1 then
    meter.selected = x
  end
  grid_dirty = true
end

function enc(n,d)
  if n == 3 then
    meter[meter.selected].height = util.clamp(meter[meter.selected].height+d,0,7)
    grid_dirty = true
  end
end
```