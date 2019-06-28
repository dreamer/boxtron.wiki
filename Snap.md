You can use steam-dos with several DOSBox versions available as snap packages:

* [DOSBox-X](https://snapcraft.io/dosbox-x)
* [DOSBox-JZ](https://snapcraft.io/dosbox-jz)

## DOSBox-X

### Installation

    $ sudo snap install dosbox-x

#### For all games

You need to override [`dosbox.cmd`](Configuration#dosboxcmd). Edit `~/.config/steam-dos.conf`:

    cmd = snap run dosbox-x

#### For a single game

Set launch options: `SDOS_DOSBOX_CMD="snap run dosbox-x" %command%`

## DOSBox-JZ

### Installation

    $ sudo snap install dosbox-jz

#### For all games

You need to override [`dosbox.cmd`](Configuration#dosboxcmd). Edit `~/.config/steam-dos.conf`:

    cmd = snap run dosbox-jz.dosbox

#### For a single game

Set launch options: `SDOS_DOSBOX_CMD="snap run dosbox-jz.dosbox" %command%`


## Bugs and issues

* [steam-dos bugtracker](https://github.com/dreamer/steam-dos/issues) - use it if the problem can be reproduced with DOSBox installed using your native package (`.rpm`, `.deb`, etc), otherwise:
* TODO list and link package-specific bugtrackers