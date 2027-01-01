# Conversion Scripts
Scripts for converting various file types suitable for emulation on macOS

## CSO
The CSO file format is a compressed version of an ISO file. It is supported by Sony's PSP and PS2, as well as the PPSSPP and PCSX2 emulators.

## CHD
The CHD file format ([Compressed Hunks of Data](https://en.wikipedia.org/wiki/MAME#ROM_data)) was originally created by the MAME team to handle various disc formats used by arcade machines. But due to its versatility and lossless compression, it has become popular with many emulators for consoles that used disc media storage.<br> 

A few of the emulators that support CHD files include: 

- [Duckstation](https://www.duckstation.org) (PS1)
- [PCSX2](https://pcsx2.net) (PS2)
- [RPCS3](https://rpcs3.net) (PS3)
- [PPSSPP](https://www.ppsspp.org) (PSP)
- [Ymir](https://github.com/ymir-emu/Ymir) (Sega Saturn)
- [Flycast](https://github.com/flyinghead/flycast) (Dreamcast)

It is especially useful for PlayStation 1 games, as the ISO format is incompatible with many games that have multiple tracks. 
> [!NOTE]
> Currently the CHD conversion may lose track data for CD games that have [multiple audio tracks](https://github.com/mamedev/mame/issues/10308).<br>
> This should be fixed in future chdman updates<br>
> The issue only affects a small number of games, but until it is fixed the best format for PS1 and Saturn games is BIN/CUE
