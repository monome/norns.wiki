# folder layout

```
dust/
  audio/
  data/
  code/
```

## audio

```
dust/
  audio/
    tape/
    ...
```

- `tape` is where the tape recordings go, executed from the menu UI
- other user audio files can be stored here. if scripts want to make their own local `audio` subfolder, they can (ie, if mlr wants to export clips, it can create `dust/audio/mlr` and export stuff there).

## data

psets (parameter sets) get saved to a folder `data` inside the script folder. so if you use `awake` and save a pset through the param menu, it will get saved to `dust/awake/data/`

it is suggested that other script data gets saved inside this folder.

the folder is auto-created when the script is loaded.

## code

scripts go here. ie:

```
dust/
  code/
    awake/awake.lua
    mlr/mlr.lua
    mlr/mlr-mod.lua
    we/angl.lua
    we/test/draw.lua
```

## engines

supercollider engines should go inside a `lib/` folder within a script/project. ie:

```
dust/
  code/
    awake/
      awake.lua
      lib/
        Engine_PolyPerc.sc
```

# libs

the `lib` folder can also include other lua files that are not directly-run scripts (via the menu SELECT) ie:

```
dust/code/awake/lib/extra.lua
```

this can be included in `awake.lua` thusly:

```
require 'awake/lib/extra`
```

you can include files from other scripts, though keep in mind they might change over time and break compatibility.

if you want to contribute a core lib for shared use, please consider the main norns repo: `/norns/lua/lib`



# menu select

selections will be shown as such:

```
awake/awake.lua          awake
awake/mod.lua            awake/mod
tehn/mlr.lua             tehn/mlr
this.lua                 this
why/so/deep.lua          why/so/deep
why/so/so.lua            why/so
```

basically if the script is the same name as its enclosing folder, it simplifies the name

`lib`, `audio`, and `data` folders will not be scanned for file select tree building.


# sharing

the easiest way is to post the plain text (or zip) to lines in the Library category (tbd). use SFTP (cyberduck/etc) to move files between your laptop and norns.

the existing `dust` repo (community script repo) will be evaluated to ensure everything is 2.0 syntax correct.

the new shared/community repo is https://github.com/monome/we whic requires moderation and approvals/feedback.

you can also create your own git repo for your script, or many scripts. ie, a repo called `wanderings` where i put a bunch of scripts or a repo called `mlr` that is more of an open invitation for collaboration. inside `dust` you can add your repo. ie:

```
cd ~/dust
git clone https://github.com/monome/we.git
```

you can also post a gist link TODO


# gathering

scripts can be collected many ways.

1. plain text, ie on lines. just paste them into maiden. works well if script just a single file without libs, data, etc
2. .zip archive. download to computer. unzip, copy to norns hardware `dust` folder using sftp
3. you can clone a git project. presently requires ssh. **TODO** use `git pull` to update a specific repo **TODO**
4. you can clone a gist **TODO**
---

a little bit more technical info: https://github.com/monome/norns/pull/664
