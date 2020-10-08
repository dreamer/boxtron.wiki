This article is for documenting various forks and patches floating around. Over the years DOSBox accumulated a lot of patch series that were presented on Vogons forum but never merged upstream…

## DOSBox (upstream)

https://www.dosbox.com/

https://sourceforge.net/p/dosbox/code-0/HEAD/tree/

* official version
* well documented and accessible
* packaged everywhere
* extremely slow development cycle
* major detriment: uses SVN; community overwhelmingly wants to go to Git, maintainers refuse
* development forum split betweens Vogons and SourceForge
* no CI, no tests, no clear code review rules
* no clear guidelines for contributing changes back
* still uses SDL1.2, which is a major pain point

## DOSBox-X

https://dosbox-x.com/

https://github.com/joncampbell123/dosbox-x

* aims to be a complete and accurate DOS emulator
* active development
* lots of improvements compared to Vanilla
* allows for changing options in runtime
* support for DOS applications including Windows 3.x/9x
* changes upstream shortcuts (e.g. f11/f12-f to leave fullscreen)
* has a Flatpak and snap package

## DOSBox Enhanced Community Edition

https://yesterplay.net/dosbox-ece-en/

* regularly rebases popular patch series on top of SVN upstream (*manually?! -- dreamer_*)
* development seems focused around Vogons thread
* Linux builds working only on Ubuntu
* Expects munt to be manually compiled
* no version control (*?? - dreamer_*)

## duganchen/dosbox

https://github.com/duganchen/dosbox

* Patch for OpenGL fullscreen bug (*which one? -- dreamer_*)
* FluidSynth soundfont patch
* Basic GLSL shader support (prototype)
* An adaptation to SDL 2.0 (*hurray! -- dreamer_*)
* Based on SVN exports (*:( -- dreamer_*)

buildfiles for Arch by Glog78 against SDL2_Sound (needed a patch) : https://github.com/Glog78/dosbox-sdl2

## DOSBox Daum

http://ykhwong.x-y.net/

https://github.com/ykhwong/dosbox-svn-daum

* Seems inactive, hard to tell
* Focuses on Windows (or it seems so)
* Included with several Steam game releases
* Somehow related to DOSBox-X, not sure (?)


## subversioned-upstream/dosbox

https://github.com/subversioned-upstream/dosbox

* Only an automatic mirror of SVN DOSBox trunk, preserving history, nothing more

## Patch series

TODO: link to Vogons threads for significant patch series not merged upstream