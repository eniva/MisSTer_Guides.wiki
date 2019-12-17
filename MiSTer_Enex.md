## MiSTer_Enex
Modified MiSTer binary to provide an Enhanced Experience.

## Features
- **Ignores accidental double presses** (repeated strokes within 100ms) on OSD menu select/esc. This has no impact on other buttons or inputs sent to cores.
- Latest changes from the main repo [2019/12/17]

## Additional Options (MiSTer.ini)
If you're coming from the main MiSTer binary for the first time, you have to add these to your configuration file (MiSTer.ini).
```
osd_skiplines=8        ; Sets how many lines to travel with Left/PageUp or Right/PageDown.
                       ; while browsing lists (e.g. ROM/cheat lists) on OSD.
                       ; 0 = default (left always sets to first item and right always sets to the last item).
                       ; 8 = Suggested value
```



## Upcoming Features
- Saving indicator
- **OSD_COLOR**. Specify the color of your OSD. You must use Enex cores for this to apply to core OSDs.

## Download
- [Latest Mister_Enex](https://github.com/eniva/MisSTer_Guides/raw/master/releases/MiSTer)