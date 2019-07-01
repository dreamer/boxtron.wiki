# Fallout

1. Install game normally.
2. Obtain `FALLOUT.EXE` from either the DOS version, [official 1.1 DOS patch](http://www.nma-fallout.com/resources/fallout-official-v1-1-patch-dos.49/) or [unofficial 1.2 Fixd](https://github.com/Sduibek/fixtsrc/releases).
3. Obtain a DOS Extender, originally shipped with DOS4GW 1.97, but [DOS32A 9.12](https://dos32a.narechk.net/index_en.html) works as well, make sure the name is `DOS4GW.EXE`.
4. Obtain `hmidet.386` and `hmidrv.386` either from the original game, a different DOS game or finding them online (without them, sound will probably not work).
5. Either use `SOUND.EXE` if you have a DOS copy to configure sound deviece, or manually edit `fallout.cfg` to include `device=57344`, `dma=1`, `irq=7` and `port=544` (other values might work as well, feel free to experiment).
6. Finally launch the game with the following command line parameter `SDOS_RUN_EXE=FALLOUT.EXE %command%`.

# Quake

TODO: list the steps here
