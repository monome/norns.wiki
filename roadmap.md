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