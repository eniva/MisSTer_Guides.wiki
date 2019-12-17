## MiSTer_Enex
Modified MiSTer binary to provide an Enhanced Experience, giving the user more optional power to configure their MiSTer further.

## Features
- **Ignores accidental double presses** (repeated strokes within 100ms) on OSD menu select/esc. This has no impact on other buttons or inputs sent to cores.
- Latest changes from the main repo [2019/12/17]

## Additional Options (MiSTer.ini)
If you're coming from the main MiSTer binary for the first time, you have to add these to your configuration file (MiSTer.ini).
```
osd_skiplines=8        ; Number of lines to jump with Left/PageUp/Right/PageDown.
                       ; while browsing lists (e.g. ROM/cheat list) on OSD.
                       ; 0 = default (left = first item, right = last item).
                       ; 8 = Suggested value
```



## Upcoming Features
- Saving indicator
- **OSD_COLOR**. Specify the color of your OSD. You must use Enex cores for this to apply to core OSDs.

## Download
- [Latest Mister_Enex](https://github.com/eniva/MisSTer_Guides/raw/master/releases/MiSTer)


## Installation
1. Go to the root of your MicroSD (/media/fat/).
2. Rename your current "MiSTer" file to "MiSTer.old".
3. Drop the new MiSTer Enex binary file (MiSTer) into the same location (/media/fat).
4. Reboot MiSTer and you're done!
