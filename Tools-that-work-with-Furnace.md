Furnace does not currently have a ROM export (it is planned for 0.7), but there are already plenty of tools that work with it:

# converters

## convert from .fur

* [furnace2asm](https://github.com/ZoomTen/furnace2asm) - **Pokémon Gen 1 & 2 specific**; converts .fur files to Pokemon sound driver data.

## convert from .vgm

* [vgm2gbs](https://github.com/nununoisy/vgm2gbs) - converts Furnace-generated vgm to Game Boy gbs for hardware playback.

## convert into furnace

* [vgm2furnaceclipboard](https://notabug.org/nitrofurano/vgm2vortextracker/src/master/vgm2furnaceclipboard) - convert vgm into Furnace clipboard format
* [vgm2fui_OPM](https://github.com/ZoomTen/chipstuff/blob/master/furnace/vgm2fui_OPM.py) - extract YM2151 instruments from vgm as Furnace instruments

# libraries

* [chipchune](https://github.com/ZoomTen/chipchune/) - **WORK IN PROGRESS**; library for parsing chiptune tracker formats, only furnace has the most progress for now