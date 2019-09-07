## How crone things work _right now_, basically:

### C++ based crone process

- handles bussing of hardware inputs, outputs and monitor signals and signals to and from loaded SuperCollider-based engine
- implements tape record to disk
- implements tape playback from disk
- implements the always-available (yet enabled/disabled upon demand) softcut engine
- provides softcut voice position via polls: 
- provides coarse ADC and DAC levels for VU, via polls (https://github.com/monome/norns/blob/master/crone/src/MixerClient.cpp#L65

### SC based crone process...

- maintains engine metadata (names of all engines), sent to matron upon request via OSC
- maintains engine command metadata, sent to matron upon request after an engine has been loaded via OSC
- maintains engine poll metadata, sent to matron upon request after an engine has been loaded via OSC
- maintains crone none-engine poll metadata (amp, pitch)
- handles loading & freeing engines
- starts and stops registered engine and non-engine (amp, pitch) polls
- sets up amp envelope used in engines
- sets up optional pitch envelope possible to use in engines
- forwards a number of messages originally handled in SC to the C++ based crone.
- answers /crone/ready when it receives a /ready osc message from matron
- dictates dsp processing in scsynth server process (well, custom engine subclasses do, but anyway)
- connects C++ crone and SC crone: https://github.com/monome/norns/blob/master/sc/core/Crone.sc#L82-L88
- clears some environment variables for jack defaults: https://github.com/monome/norns/blob/master/sc/core/Crone.sc#L42

## Architectural change proposals

Suggestions by @antonhornquist when adding support for multiple/arbitrary engine backends is added and clean up things a bit

### C++ based crone process

still...
- handles bussing of hardware inputs, outputs and monitor signals and signals to and from loaded SuperCollider-based engine
- implements tape record to disk
- implements tape playback from disk
- implements the always-available (yet enabled/disabled upon demand) softcut engine
- implements VU and softcut phase polls

but also...
- implements higher-resolution amp env polls
- implements pitch polls 

### .lua engine metadata files are introduced to
- maintain engine metadata (names of all engines)
- maintain engine command metadata
- maintain engine poll metadata
- maintain engine backend and configuration settings required to spawn engines
- possibly: maintain lua utility functions automatically loaded on engine load

complete engine metadata will be read from disk and not sent to matron upon request via OSC

pros: full engine schema always available

con: limits dynamic metadata possible to leverage with using OSC

### Engines of different kinds / with different backends

- replace sclang based engines in the current solution.
- adhere to an osc protocol to handle commands and start/stop of polls, as required
- answers /engine/ready when it receives a /ready osc message from matron

### Matron - or some linux service-kind-of-thing (systemd?)

- handles loading & freeing engines by providing ways of complete engine setup and teardown on engine load / free based on a number of supported backends
- connects engine jack clients

### Matron

- forwards the messages for C++ crone backend directly to the C++ process instead of via SC.
- connects core always-running jack clients(?)

## Other stuff

### Outstanding issues

- How to handle lua metadata files with engines of the same name gracefully?

### Install step / resources

Adopting some kind of install step when ie. adding engines to include custom ugens or classes was discussed on slack. One way to work around this would be to make sclang extension dir dynamic (as in a field in the lua engine metadata file) and set this as part of the process of selecting / booting a new engine.

### Challenges / Implications

- Time for changing scripts (and thus, engines) may be longer - at least if we’re to restart processes all the time.
- On the interpreted scd engines approach
  - Interpreted sclang performance vs compiled sclang performance (on desktop IMO this is a non-issue but on the rpi it might be wise to do some tests)
  - Interpreted sclang code is a bit harder to debug than class based sc code (we can give some tips here).
  - Migration of existing class based engines.
  - Engine backwards compatibility may get broken, though there are not that many engines yet.
  - CroneGenEngine which generates engines from a SynthDef, needs to be rewritten. I'm already rewriting this, so it's not a big deal. Migration of the few CroneGenEngines engines will be simple. (outline somewhere how a 3.0 cronegenengine may look)
- Error reporting, Failures, Monitoring, Logging (this is not my area of expertise, especially not on linux)

## Links

universal engine things https://github.com/monome/norns/wiki/universal-engine-approach

lua engine metadata details https://gist.github.com/antonhornquist/20253f0489a91a4f3b88497998ca320b