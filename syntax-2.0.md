scripting syntax updates for 2.0

# NEW

## softcut

softcut is independent of the engine system.

(see `lua/core/softcut.lua` in advance of formal docs)

## tape

```
audio.tape_play_open(file)
audio.tape_play_start()
audio.tape_play_stop()
audio.tape_record_open(file)
audio.tape_record_start()
audio.tape_record_stop()
```

## mix

_TODO_ and cross-reference signal flow chart

## devices

- arc
- hid



# BREAKING CHANGES

## metro

- `metro.alloc()` -> `metro.init()`

old initialize function syntax works ie:

```
cb = function(x) print(x) end
q = metro(cb, 1, -1)
```

but there is now a new syntax as well:

```
m = metro.init()
n = metro.init{event = function(x) print(x) end}
o = metro.init{time = 2, count = 10, event = function(x) print(x) end}
```

- instance callback function renamed, ie: `m.callback` -> `m.event`

### dust script fix

- `metro.alloc()` -> `metro.init()`
- `m.callback` -> `m.event` (where `m` is metro instance`)

### norns study must be updated!


## devices / vports

- instance methods use colon instead of dot, ie `g.led(...)` -> `g:led(...)`
- grid callback function renamed `g.event` -> `g.key`
- device `attached()` function no longer present. check `g.device` for nil instead.

### dust script fix

- all grid commands `led`, `all`, `refresh` must be changed from dot to colon
- grid instances `g.event` -> `g.key`
- grid dimensions `g.rows() -> g.rows` and `g.cols() -> g.cols`
- `g.attached()` -> `g.device`
- all midi commands must be changed from dot to colon

### norns study  must be updated!


## beatclock lib

- for some scripts, menu list selection of ports needs to be updated to vport system

ie in `awake` line 156 below

```
154   params:add{type = "number", id = "midi_out_device", name = "midi out device",
155     min = 1, max = 4, default = 1,
156     action = function(value) midi_out_device = midi.connect(value) end}
```
