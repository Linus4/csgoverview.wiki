## Mac Installation

### Dependencies

Install dependencies using [Homebrew](https://brew.sh/):

```sh
brew install git golang zenity sdl2{,_gfx,_image,_ttf}
brew tap homebrew/cask-fonts
brew cask install font-dejavu
```

### Build

This project uses go modules. Make sure you have go version `1.12` or higher
installed. Run `go version` to check.

```sh
git clone https://github.com/Linus4/csgoverview.git
cd csgoverview
go build
```

### Executable <- not sure about this

You can move or symlink the executable into a directory in your `$PATH` to make
the program available everywhere on your system.

Example:

```sh
sudo ln -s /usr/bin/csgoverview <path to cloned repository>/csgoverview
```

### Desktop file <- not sure about this

In order to add csgoverview to your applications menu, create a `.desktop`
file (use the path to the executable on your computer in Exec):

```sh
echo "[Desktop Entry]
Name=CSGOverview
Exec=/usr/bin/csgoverview %F
Type=Application
Terminal=false
Categories=Games;" > $HOME/.local/share/applications/csgoverview.desktop
```
### Get overviews

Use [this repository](https://github.com/zoidbergwill/csgo-overviews)
(overviews directory), create a directory with `mkdir -p
$HOME/.local/share/csgoverview/assets/maps`  and copy the overviews that you need to
`$HOME/.local/share/csgoverview/assets/maps`.

You can use other overviews as long as they are `.jpg` files and they match the
naming pattern (e.g. `de_nuke.jpg`). Ideally, their size should be 1024x1024
pixels or larger.

More overviews are available here:

* [alternative generated from game
  files](https://github.com/CSGO-Analysis/csgo-maps-overviews)
* [Simple Radar](www.simpleradar.com)