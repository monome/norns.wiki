tehn@black:~$ cat tracker.txt 

norns tracker.

keyboard-navigated data lists, within the norns interface. (also enable much functionality via enc/key w/o keyboard).


```
OP  --- --- --- ---
```

operator plus four arguments ie:

```
N     1   2   4   1
```

(could mean "note 1 vel 2 len 4 ch 1", keep in mind args are optional)

ie (fictional):

```
function t["N"](a,b,c,d)
  note = a
  vel = b
  len = c
  ch = d
  midi.note(a,b,d)
  start_timer_for_noteoff()
end
```

ops can return values:

```
function t["a"](a,b,c,d)
  return a+b+c+d -- do nil checks first of course
end
```

- each arg cell can also have an OP associated with it, creating a chain of ops. will indicate this with a *

```
N    6* --- --- ---
      A   2   4 --- ---
```

imagine `R` as a range-random

```
N    4*   8* --- ---
           R   5   9
      R    2   9 --- ---
```

^ note number 2-9, vel 5-9

a sort of alternative nomenclature:

```
N 4 (R 2 9) 8 (R 5 9)
```

what's interesting (and possibly confusing) is that the _results_ of all operations are always visible on the tracker interface (here, the 4 and 8). these values get overwritten on each execution of the line, and the values are displayed inline.

in comparison to TT, this line would've been `N R 2 9 R 5 9` and on each execution the line looks the same. i like the idea of visualizing the changing values... the tracker/spreadsheet/data being the heart of the interaction.

so, taking ideas from Orca (devine's, not scanner's), having OPs to push data into other cells (ie, up, down) and be able to see that action happen is interesting to me... or just be able to visually _see_ the score changing as the playhead rolls.

other big-ish ideas:

- multiple tracks/channels of data (though there's no real limitation other than UI)
- dynamic clocking system, ie multiple sources, desynchronized tracks/channels, etc
- a large set of useful default ops, but have them all be redefineable, as lua functions. this editor could be on-screen (minor stretch)
- additional TIMELINE track that is just line numbers with raw lua
- lua REPL onboard to type into... or execute tracker op blobs with parenthesis syntax
- helper visualizers ie selecting param indexes ie `P 20 3.23` (display name for param id 20)... ie, each op could have a helper function which could be displayed in the editor (toggle-able)
- smart UI, ie, if OP specified, indicate expected args (optional vs required)
- playhead follow mode
- getter/setter functions for tracker parameters ie play position
- data import/export
- data display modes (ie decimal vs. midi note?)

questions:
- op names: single letter upper+lower (elegant) or up to three letters (readability, extensibility)


---

from dan:

i love the idea of using * as a way to branch off a cell. as far as UI, i’d love for this to manifest visually. so if the user is first presented with this as home:

```
 fun    a     b     c     d
 ---   ---   ---   ---   ---
 ---   ---   ---   ---   ---
 ---   ---   ---   ---   ---
 ---   ---   ---   ---   ---
```

and arrows navigate across cells...

```
 fun    a     b     c     d
 ---   ---   ---   ---   ---
  N   [---]  ---   ---   ---
 ---   ---   ---   ---   ---
 ---   ---   ---   ---   ---
```

executing * expands the selected cell in the UI, maybe with a helper text about the cell you’re editing (based on op). once we get into a sub-layer, I think it makes sense to constrain the number of arguments to manipulate that first argument to a class of modifiers:

```
note val[---]  ---   ---
```

...where the user wouldn’t use the N function because the note argument is going to be looking for a single number. but they *could* use the R function to generate a random number:

```
note val  R     2   [---]
```

and maybe this goes a few layers deep, so if I were to use `*` in the cell selected above, I’d see:

note val : R max[---]  ---   ---

so, the header is showing the user which layer they’re currently editing *and* in the context of the previous layer in the stack. as the user navigates back upstream (maybe with arrow-up), they see the arguments changing.we might want to limit this depth to 4 layers, maybe with an indicator to show how deep they are? so the last example might look like:

```
note val : R max   (2/2)[---]  ---   ---
```

arrow-up gets you:

```
note val           (1/2)  R     2   [---]
```

and arrow-up again gets you home. and maybe SHIFT + arrow-up immediately gets you home from wherever you are in the stack.

---

notes from brian:

### cascading representation

all sub-ops really do need all four arg slots to be fully functional, so perhaps sub-ops could be represented as an underline in the corresponding cell (imagine below actually is an underline, not bracketing `_`)

```
 24  NOT      _1_    3  ---  ---  
```

fully unfolded:

```
 24  NOT      ---  ---  ---  ---
   1  ADD     ---  ---  ---  ---
    1  RAR    ---  ---  ---  ---
    2  ADD    ---  ---  ---  ---
   2  SUB     ---  ---  ---  ---
```

- show line numbers
- keep "data" aligned
- nest ops according to assignment, with sub-line number referring to arg assignment (in this case, `ADD` is chained to the first arg of `NOT`, etc)

### inc op (which operates on "self")

```
INC     N  MIN  MAX  WRP
```

- N --- amount to increment (default 1, can be negative, or OP)
- MIN / MAX --- limits
- WRP --- wrap (default 0=off) wrap around limits

ex:

```
 12  ADD    1  2
   1  INC   3
```

on each execution, the first arg gets incremented by 3

need some UI to highlight the connection between the first arg and the INC op line

### clocks

- specify source per track
- source can be another track's clock ie

```
tr1 = crow in 1
tr2 = tr1
tr3 = none
tr4 = tr3

so 1/2 and 3/4 are sync'd, tr3 called manually via op)
```

- "next" function ie `t[2].next(n)` where `n` can be whatever value (respects track loop position/etc)

### position

- functions for cue vs. set+execute.
