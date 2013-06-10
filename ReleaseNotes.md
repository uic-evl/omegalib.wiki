This page contains release notes for omegalib starting from version 4.
You can find release notes for older versions [here](https://code.google.com/p/omegalib/wiki/ReleaseNotes)

------------------------------------------------------------------------
## omegalib v4.0.x (current developer version)
### Notes
**Sound API changes** All sound paths in applications need to switch to use relative paths.

### Major Changes
**omega**
- Added `Color` from omicron. Added `Color.isValidColor`
- Added per-tile runtime camera controls: `isHostInTileSection`, `setTileCamera`.
- `pointerSize` config option
- Automatic multi-instance port adjustment for NetService
- on the `-I` multi-instance switch, the port pool can be left unspecified. It will be set to 100 by default.
- **4.0.2**: omegalib can build using an external omicron installation
- **4.0.2** (rev2964): python interpreter now does module lookups in the current script directory.
**cyclops**
- Major revision of the Material API. Materials have a lot more properties and flags. Multiple material layers can be added to an entity, without having to use the `setEffect` string. `setEffect` is not just a shorthand version of adding material layers to an Entity.
- **4.0.1** **FIX** incorrect handling of `-t` transparent effect flag.
**omicron**
- Improved sound asset management: sound assets now get copied automatically to the sound server.
- **NOTE FOR APPLICATION DEVELOPERS** All sound paths in applications need to switch to use relative paths.