## CroneAudioContext
CroneAudioContext can probably be removed altogether, since a lot of dsp done in sc today (amp, pitch) is moved elsewhere, and there will IMO be no core requirements for groups.
Input/output busses for SC to become the busses to read/write signals to.

## Commands and polls
Instead of addCommand and addPoll, I'd suggest to approach this with sending back funcs and metadata from scd files as dictionaries (is possible).

Commands to be returned as events of name -> (format: str, handler: func) associations, possibly extended with an optional descriptive name, and an array of controlspecs(?). the latter can be used in lua engine metadata generation. 
Polls also to be returned as events of name -> (handler: func)

These events are good injection points for other stuff like docstrings...

(TODO: write new examples to exemplify this)

## CroneGenEngine
How will a genengine in 3.0 look like?

CroneGenEngine to be rewritten as a core class for scd style engines - this is already in the works as I’m rewriting it. 

Or I'll just make a .scd library of this and have it non-core.
