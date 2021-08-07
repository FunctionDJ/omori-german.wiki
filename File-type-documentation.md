- `.js`: replaces `.js`, no delta patching (right now), the current packages Chrome version supports ~ES2018
  - [TODO: insert link to mod intercompatibility magic function wrapper patching guide here]
- `.json`: it's JSON. you can use `.jsond` as a [patch format](https://github.com/FunctionDJ/omori-german/wiki/Creating-patches-or-deltas) to patch JSON files in the game without shipping the entire file again. this is done by OneLoader, so you can't do this with baked files, since you just use those to literally replace the original files on the FS.
- `.png`: png files, what more can i say
- `.yaml`: YAML, except that when you want to [patch these](https://github.com/FunctionDJ/omori-german/wiki/Creating-patches-or-deltas), you use `.yamld` and it must contain **actual JSON, not YAML**. a bit confusing, but that's how it is.

### mod.json is kinda f*cky
- for all `files` properties (`text`, `plugins`, `data`) you can put the folder/files whereever you want and it's all fine and dandy, BUT
- for `files.assets`, the files/folders listed in here will directly be mounted to `www/`, which means you have no freedom in their naming or positions or location. you **must** name the folders `fonts` or `img/characters` (so a `characters` folder inside a `img` folder inside your mod folder) and you can't name them anything else or move them around. thanks gomori :(