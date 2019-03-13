# MODE: PLAY

on startup the last script will be resumed, in PLAY mode.

PLAY means the screen, encoders, and keys are all managed by the user script. it's the script's interface.

EDIT (need a different word??) mode is where you select a script, change parameters, and control various system-level operations.

toggle between PLAY and SYSTEM with a short press of KEY1.

# MODE: EDIT (call this something else?)

EDIT mode has several views, navigated with ENC1. imagine the panels as four screens horizontally, as shown by the position indicator which briefly appears when rotating ENC1. the screens are:

`LEVELS - TAPE - HOME - PARAMS`

we start at HOME. rotate ENC1 counterclockwise (left) to go to TAPE then LEVELS, or clockwise (right) to PARAMS.

when at the HOME screen push KEY2 to toggle system details: battery, cpu%, cpu temp, disk free, IP address, software version

## HOME

use ENC2 to scroll, KEY3 to go forward, KEY2 to go back.

you have three options:

### SELECT

select a script to run. upon selection you'll be presented with an information preview of the script. use ENC2 to scroll and read the preview. KEY3 again to load, which will activate the script and take you to PLAY mode.

### SYSTEM

system options:

- AUDIO params
- DEVICES
- WIFI
- RESET AUDIO

### SLEEP

cleanly shuts down norns

## LEVELS

a mixer for the fundamental signals in the norns system:

- OUT: outputs 1/2
- IN: inputs 1/2
- MON: monitor, level of input thru to output
- EXT: external level, ie supercollider
- CUT: softcut level
- TP: tape level, basic playback from the TAPE unit

use KEY2 and KEY3 to move the selection left/right. the highlighted bars are then controlled with ENC2 and ENC3.

## TAPE

tape can play back and record sound files.

KEY2 toggles focus between PLAY and REC.

### PLAY

KEY3 opens a file selector. ENC2 to scroll, KEY3 to navigate tree and select a file, KEY2 to cancel.

if selected, KEY3 again to START play. KEY3 again to STOP. file will auto-stop at end.

### REC

KEY3 arms recording. press KEY3 again to START, then once again to STOP.

file names are ascending numbers and stored in `~/dust/audio/tape/`

remaining recording time shown on bottom right


## PARAMS

parameters are defined by the script.

(todo: additionally system audio params, etc)

- ENC2 to scroll
- ENC3 to change
- some parameters (such as FILE and TRIGGER accept KEY3 for actions)

(below will change in future)

hold KEY1 to access pset and mapping menu. with KEY1 held:

- ENC2 to scroll
- ENC3 to change value
- KEY3 to save/load

psets are stored in `~/dust/data/(scriptname)`

toggle MIDI-CC MAPPING on and the param screen now shows cc channels. params with a dash are mappable. use ENC3 to scroll cc number. push KEY3 to toggle MIDI LEARN, where the next incoming midi cc will be assigned to the parameter.

# SIGNAL FLOW

_TODO: diagram_