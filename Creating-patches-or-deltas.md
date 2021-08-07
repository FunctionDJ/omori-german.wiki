Patches or deltas are files that instead of containing all of the data for a JSON or YAML file, only [contain instructions](http://jsonpatch.com/) on how to modify these files.

With OneLoader, this can currently done on `.json` files by using the `.jsond` extension instead, which should contain the patch. You can also patch YAML files using `.yamld`, but the content **must be JSON, not YAML** for the patch file in any case. A bit confusing, but YAML is a superset of JSON after all. Imagine `.yamld` as the same as `.jsond`, except that the file that should be modified is a YAML file.

### Rph's patching api
![](https://i.imgur.com/d3TE9Y3.png)

When you have a decrypted `www` folder available, use that to generate patches instead of using his API. I'll personally only use it for the GitHub actions build step in the repository.
Patches are good because you can potentially dramastically reduce the amount of data you're shipping in your mod. Also you reduce (nearly eliminate) the amount of unmodified game data and text that you ship in files where this is possible, which you can imagine why that's also good (copyright).