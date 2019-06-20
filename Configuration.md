## Global configuration file

#### confgen.force

#### midi.enable

#### midi.soundfont

#### dosbox.fullscreenmode

#### dosbox.scaler

#### dosbox.bin

## DOSBox configuration

#### Automatic .conf file

#### User .conf file

## Environment and configuration variables

| Name                  | Values       | Description
|:---                   |:---          |:---
| `SDOS_NO_MIDI`        | `0` or `1`   | Set `1` to turn off software MIDI synthesiser.
| `SDOS_NO_MIDI_PRESET` | `0` or `1`   | Set `1` to prevent patching of game files.
| `SDOS_RUN_EXE`        | path&nbsp;to&nbsp;file | Set path to executable file to be launched instead of Steam-selected one.<br> Example: `SDOS_RUN_EXE="GAME/SETUP.EXE" %command%`
| `SDOS_SCREEN`         | number       | Set to number of the screen, that you want the game to use. Use `xrandr --listmonitors` to learn what numbers you can use. Defaults to `0`, which is your primary display. 
| `SDOS_SIERRA_GAME`    | number       | Set to number of the game in Sierra Launcher, that you want to start. Check `SierraLauncher.ini` file in game's installation dir to learn which number corresponds to which game. Defaults to `1`. 





