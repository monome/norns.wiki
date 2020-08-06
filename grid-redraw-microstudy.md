first 5 rows: momentary press  
6th row: switch  
7th row: quick toggle  
8th row: hold-to-toggle  

```lua
g = grid.connect()

grid_dirty = true

function init()
  build_momentary_area()
  build_switch_area()
  build_toggle_area()
  clock.run(grid_update)
end

function build_momentary_area()
  momentary = {}
  for x = 1,16 do
    momentary[x] = {}
    for y = 1,5 do
      momentary[x][y] = false
    end
  end
end

function build_toggle_area()
  toggle = {}
  counter = {}
  for x = 1,16 do
    counter[x] = {}
    toggle[x] = {}
    for y = 7,8 do
      -- counters don't need futher initialization because they start as nil
      toggle[x][y] = false
    end
  end
end

function build_switch_area()
  switch = {"x","y"}
  switch["x"] = 1
  switch["y"] = 6
end

function g.key(x,y,z)
  if y >= 1 and y <= 5 then
    momentary_press(x,y,z)
  elseif y == 6 and z == 1 then
    switch_press(x,y)
  elseif y == 7 then
    if z == 1 then
      short_toggle(x,y)
    end
  elseif y == 8 then
    if z == 1 then
      counter[x][y] = clock.run(long_toggle,x,y)
    elseif z == 0 then
      if counter[x][y] then
        clock.cancel(counter[x][y])
      end
    end
  end
end

function momentary_press(x,y,z)
  momentary[x][y] = z == 1 and true or false
  grid_dirty = true
end

function switch_press(x,y)
  switch["x"] = x
  switch["y"] = y
  grid_dirty = true
end

function short_toggle(x,y)
  toggle[x][y] = not toggle[x][y]
  grid_dirty = true
end

function long_toggle(x,y)
  clock.sleep(1)
  toggle[x][y] = not toggle[x][y]
  counter[x][y] = nil -- set this to nil so key-up doesn't trigger a shortpress
  grid_dirty = true
end

function grid_redraw()
  g:all(0)
  for x=1,16 do
    for y=1,8 do
      if toggle[x][y] or momentary[x][y] then
        g:led(x,y,15)
      end
    end
  end
  g:led(switch["x"],switch["y"],15)
  g:refresh()
end

function grid_update()
  while true do
    if grid_dirty then
      grid_redraw()
      grid_dirty = false
    end
    clock.sleep(1/30)
  end
end
```