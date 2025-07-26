Furnace does not currently have a ROM export (it is planned for 0.7), but there are already plenty of tools that work with it:

## sound drivers

* [Zsound](https://github.com/ZeroByteOrg/zsound) - Furnace exports to this format natively! (Commander X16)
* [TIunA](https://github.com/AYCEdemo/twin-tiuna) - the pitch perfect sound driver for the VCS. Furnace also exports natively to this format from version 0.6.5. (Atari 2600)
* [furNES](https://github.com/AnnoyedArt1256/furNES) - a sound driver for the NES.
* [furC64](https://github.com/AnnoyedArt1256/furC64) - a sound driver for the Commodore 64.

## converters

### convert from .fur

* [furnace2asm](https://github.com/ZoomTen/furnace2asm) - **Pokémon Gen 1 & 2 specific**; converts `.fur` files to Pokemon sound driver data. (Game Boy)
* [fur2uge](https://github.com/potatoTeto/fur2uge) - converts `.fur` files to `.uge` files for use with hUGEtracker/driver and GB Studio. (Game Boy)

### convert from .vgm

* [vgmtools](https://github.com/vgmrips/vgmtools/releases/tag/0.1) - not exactly converter, but can be used in exported furnace vgm.
* [vgm2smps](https://github.com/Ivan-YO/vgm2smps/releases/tag/v0.8) - converts Furnace VGM exports to SMPS in sonic 1. (Sega Genesis)
* [vgm2mid](https://vgmrips.net/wiki/Vgm2mid) - A bit inaccurate VGM to MIDI Converter but requires fixing the channel mapping using DAW.
* [vgm2spc](https://www.smspower.org/Music/VGM2SPC) - Only works with PSG sounds.
* [vgmplay](http://mjsstuf.x10host.com/pages/vgmPlay/vgmPlay.htm) - The famous VGM Player by Deadfish to convert any VGM files into Genesis ROM. (XGM Sound Driver)
* [vgm2gbs](https://github.com/nununoisy/vgm2gbs) - converts Furnace VGM exports to gbs for hardware playback. (Game Boy)
* [vgm2gbsfx](https://github.com/untoxa/VGM2GBSFX) - convert Furnace VGM exports to lightweight register commands for sound effects (Game Boy)

### convert into furnace

* [vgm2furnaceclipboard](https://notabug.org/nitrofurano/vgm2vortextracker/src/master/vgm2furnaceclipboard) - convert vgm into Furnace clipboard format (Multi)
* [vgm2fui_OPM](https://github.com/ZoomTen/chipstuff/blob/master/furnace/vgm2fui_OPM.py) - extract YM2151 instruments from vgm as Furnace instruments (YM2151)

## libraries

* [chipchune](https://github.com/ZoomTen/chipchune/) - **WORK IN PROGRESS**; library for parsing chiptune tracker formats, only furnace has the most progress for now

## misc tools

* [VgmGbStudionator](https://github.com/potatoTeto/VgmGbStudionator) - optimize Furnace vgm exports for sound effects to use with GBDK / GB Studio (Game Boy)
