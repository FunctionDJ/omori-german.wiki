* generate: https://rph.space/olid/generator.html
* put the resulting .olid file somewhere in your mod
* in mod.json, enable the `do_olid` flag:
```json
  "_flags": [
    "do_olid"
  ]
```
* for each .olid file, declare what image to apply it to
```json
  "image_deltas": [
    {"patch":"img/faces/01_something_i_forgot.png", "with":"deltas/faces/01_goodshit.olid"}
  ],
```
* if you keep the www/ file locations and names, you can do:
```json
  "image_deltas": [
    {"patch":"img/characters/", "with":"delta/characters/", "dir":true},
    {"patch":"img/animations/", "with":"delta/animations/", "dir":true},
    {"patch":"img/atlases/", "with":"delta/atlases/", "dir":true},
    {"patch":"img/faces/", "with":"delta/faces/", "dir":true},
    {"patch":"img/pictures/", "with":"delta/pictures/", "dir":true}
  ],
```
* for reference you can have a look at the shiba hoodie kel mod
* to reverse a delta, use this: https://rph.space/olid/applier.html
  * you can also use a blank image for the original to see what pixels were changed