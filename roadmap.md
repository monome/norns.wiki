# norns roadmap


## softcut

- see https://github.com/monome/softcut-lib/pull/26
- see https://github.com/monome/norns/compare/dev
- issues/features: https://github.com/monome/softcut-lib/issues
- rec/playhead ducking system
- added rise+fall slew times for numerous parameters, which means a ton of params for the lua interface. how do we manage this? also easing functions?
- multi-stage envelopes handled in lua (must decide a syntax)
- fix: queue for value-time segments, ie: set value 1 with time 0 and immediately value 0 over time 10. currently this requires a delay so the first pair doesn't get overwritten
- new saturation/bitcrush
- filter topology change
- waveforms and buffer ops @csboling


## supercollider

- system changes see https://github.com/monome/norns/compare/master...catfact:sc-renew
- we repo changes see https://github.com/monome/we/compare/master...catfact:sc-renew
- facilitate easier creation of engines, clean up existing system
- forthcoming tutorials
- lots of engines need to be fixed as this is a breaking change
- ezra made some "sccode drop-in" engines: https://github.com/catfact/zebra/blob/master/lib/Engine_Scrawp.sc https://github.com/catfact/zebra/blob/master/scrawp.lua


## lv2

- https://github.com/ngwese/lua-lilv
- https://github.com/monome/norns/projects/2
- initial proposition: swap out INSERT and AUX processes (which are currently hardcoded in crone)
- further: more insert points? ie, run a synth as the input to softcut/etc
- lv2 param interface -> norns lua param system


## menu / system

- general overhaul: persistent vu's, reworked "info" screen, mixer, +
- rename `SYSTEM` to `SETTINGS`. in the docs, rename "menu"/"not play" mode to "SYSTEM" for clarity.
- keyboard support for menu nav
- refine TAPE UI
- devices "basic utilities" ie grid rotation/intensity, midi monitor/passthru
- pset defaults / script-supplied psets / script remembers last pset


## lua / docs

- overhaul/evaluate library organization, syntax consistency
- additional libs for common musical needs (identify)
- documentation overhaul, including reworking studies and creation of various smaller studies/recipes
- manually edited/curated "script reference" API, not luadoc


## modules

- sky @ngwese
- tracker @tehn


## matron

- finish cairo threading
- clock updates (?)


## maiden / maiden-repl

- various possible feature improvements (?)


## disk image

- new kernel
- update to buster
- possible update to supercollider