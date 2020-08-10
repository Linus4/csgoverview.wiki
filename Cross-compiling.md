## Cross-compiling

Using a Fedora 30 machine:

#### Dependencies

```sh
sudo dnf install make git golang SDL2{,_gfx,_image,_ttf,_mixer} mingw64-SDL2{,_image,_ttf}
```

#### Installing SDL2_gfx library

```sh
wget http://www.ferzkopp.net/Software/SDL2_gfx/SDL2_gfx-1.0.4.tar.gz
tar xf SDL2_gfx-1.0.4.tar.gz
cd SDL2_gfx-1.0.4
mingw64-configure
mingw64-make
sudo mingw64-make install
cd ..
```

#### Cloning the repository

```sh
git clone https://github.com/Linus4/csgoverview.git
cd csgoverview
```

#### Build

```sh
CGO_ENABLED=1 CC=x86_64-w64-mingw32-gcc GOOS=windows GOARCH=amd64 go build -tags static -ldflags "-s -w -H windowsgui"
```

#### Required files

Put the font file (`.ttf`) from the repository and the required map overviews
(next section) into a folder called 'csgoverview' in the user-directory
(`C:\Users\Name\csgoverview`). You can launch the application from the
command-line or right-clicking a demo file and selecting 'Open with' to open
the file with csgoverview.