# MXMOD
A mxmod file is a renamed zip file containing palettes and music packs<br>
A mxmod file must have a mod_meta.json file in its root
### Example
```
example.mxmod
  - mod_meta.json
  - music/
    - example.mxmusic
  - palettes/
    - example.mxpalette
```
### mod_meta format
```json
{
    "name": "name of mod pack",
    "author": "pack author",
    "version": 1,
    "palette": true,
    "music": true

}
```
`version` is the format version (currently 1) of the pack, newer versions of mixolumia-mod-installer may change this and newer pack formats will not work with older versions of mixolumia-mod-installer><br>
`palette` and `music` say weather the pack has mxpalette and mxmusic files