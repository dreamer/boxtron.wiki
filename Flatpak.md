You can use steam-dos with [DOSBox flatpak package](https://flathub.org/apps/details/com.dosbox.DOSBox):

### Installation

    $ sudo flatpak install flathub com.dosbox.DOSBox

#### For all games

You need to override [`dosbox.cmd`](Configuration#dosboxcmd). Edit `~/.config/steam-dos.conf`:

    cmd = flatpak run --filesystem=%install_dir% com.dosbox.DOSBox

steam-dos will expand `%install_dir%` to the absolute path pointing to the game installation directory, blocking DOSBox from accessing any files outside of that sandbox.

#### For a single game

Set launch options: `SDOS_DOSBOX_CMD="flatpak run --filesystem=%install_dir% com.dosbox.DOSBox" %command%`

## Bugs and issues

* [steam-dos bugtracker](https://github.com/dreamer/steam-dos/issues) - use it if the problem can be reproduced with DOSBox installed using your native package (`.rpm`, `.deb`, etc), otherwise:
* [flathub DOSBox bugtracker](https://github.com/flathub/com.dosbox.DOSBox/issues)