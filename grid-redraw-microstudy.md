first 6 rows: momentary press  
7th row: quick toggle  
8th row: hold-to-toggle  

```lua
g = grid.connect()

grid_dirty = true

function init()
  counter, toggled, momentary = {},{},{}
  for i = 1,16 do
    counter[i], toggled[i], momentary[i] = {},{},{}
    for j = 1,8 do
      -- counter[i][j] = nil -- uninitialized is already nil
      toggled[i][j] = false
      momentary[i][j] = false
    end
  end
  clock.run(grid_update)
end

function g.key(x,y,z)
  if y >= 1 and y <= 6 then
    momentary_press(x,y,z)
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

function long_toggle(x,y)
  clock.sleep(1) -- hold time is defined as 1 second
  toggled[x][y] = not toggled[x][y]
  counter[x][y] = nil -- set this to nil so key-up doesn't trigger a shortpress
  grid_dirty = true
end

function short_toggle(x,y)
  toggled[x][y] = not toggled[x][y]
  grid_dirty = true
end

function momentary_press(x,y,z)
  momentary[x][y] = z == 1 and true or false
  grid_dirty = true
end

function grid_redraw()
  g:all(0)
  for x=1,16 do
    for y=1,8 do
      if toggled[x][y] or momentary[x][y] then
        g:led(x,y,15)
      end
    end
  end
  g:refresh()
end

function grid_update()
  while true do
    if grid_dirty then
      grid_redraw()
      grid_dirty = false
    end
    clock.sleep(1/30) -- 30fps refresh rate
  end
end
```