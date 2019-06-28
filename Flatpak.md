You can use steam-dos with [DOSBox flatpak package](https://flathub.org/apps/details/com.dosbox.DOSBox):

### Installation

    $ sudo flatpak install flathub com.dosbox.DOSBox
    $ sudo flatpak override --filesystem=home com.dosbox.DOSBox

#### For all games

You need to override [`dosbox.cmd`](Configuration#dosboxcmd). Edit `~/.config/steam-dos.conf`:

    cmd = flatpak run com.dosbox.DOSBox

#### For a single game

Set launch options: `SDOS_DOSBOX_CMD="flatpak run com.dosbox.DOSBox" %command%`

### Bugs and issues

* [steam-dos bugtracker](https://github.com/dreamer/steam-dos/issues) - use it if the problem can be reproduced with DOSBox installed using your native package (`.rpm`, `.deb`, etc), otherwise:
* [flathub DOSBox bugtracker](https://github.com/flathub/com.dosbox.DOSBox/issues)