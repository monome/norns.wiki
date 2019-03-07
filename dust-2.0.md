# folder layout

```
dust/
  audio/
    tape/
  data/
    system.state
    system.pset
  scripts/
    (projects/)
```

where `projects` also can have an internal `data` and `audio` and `lib` folder.

## audio

- `tape` is where the tape recordings go, executed from the menu UI
- other user audio files can be stored here. if scripts want to make their own local `audio` subfolder, they can (ie, if mlr wants to export clips, it can create `dust/audio/mlr` and export stuff there).

## data

this is the "local" data folder, where system and script pset data are stored in a folder tree. ie, `awake` puts its data in `dust/data/awake`. the param system automatically creates/uses these folders.

## scripts/projects

scripts go in the `scripts` folder.

they can have their own subfolder if needed/desired for organization. for example, if a script includes audio files, default data files, or lib (let's call this a "project") it should have its own folder. ie:

```
dust/scripts/thing
  thing.lua
  lib/special.lua
  audio/noise.aiff
  data/thing.pset
  data/thing-01.pset
```

projects can be nested into subfolders:

```
dust/scripts/sky/awake
dust/scripts/sky/mlr
```

SuperCollider engines can also go anywhere inside a project folder.

# libs

lua files in a `lib` subfolder are "private" and should only be used by the owning script. this is to help prevent future breakage.

within a script, include a private lib this way: `include("special")

this helper function checks the lib folder of the calling script.

if you want to contribute a lib for shared use, please use the main norns repo: `/norns/lua/user/lib`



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

the existing `dust` repo (community script repo) will be evaluated to ensure everything is 2.0 syntax correct.

the new shared/community repo is https://github.com/monome/we

`we` requires moderation and approvals/feedback.

you can also create your own git repo for your script, or many scripts. ie, a repo called `tehn` where i put a bunch of scripts or a repo called `mlr` that is more of an open invitation for collaboration. inside `dust` you can add your repo.

you can simply post the plain text (or zip) to lines in the Library category (tbd)

you can post a gist link **TODO**


# gathering

scripts can be shared many ways.

1. plain text, ie on lines. just paste them into maiden. works well if script is not a "project" (libs, data, etc)
2. .zip archive. download to computer. unzip, copy to norns hardware `dust` folder using sftp
3. you can clone a git project. presently requires ssh. **TODO** use `git pull` to update a specific repo **TODO**
4. you can clone a gist **TODO**
---

a little bit more technical info: https://github.com/monome/norns/pull/664
