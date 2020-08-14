## Windows Installation

I did not sign the application - Windows *will* prevent the app from running. [Here is a video](https://streamable.com/y24mq) that shows how to install and use csgoverview.

1. Download latest version from the [releases
   page](https://github.com/Linus4/csgoverview/releases).
1. Run `CertUtil -hashfile csgoverview_windows_v<VERSION_NUMBER>.zip SHA256` on the command 
  line (in the directory where you downloaded the .zip file) and make sure the checksum matches the one provided on the corresponding
  release page.
1. Create a folder and extract `csgoverview.exe` into it.
1. Create a folder called 'csgoverview' in your user directory. (e.g.
   `C:\Users\Username\csgoverview`)
1. Move the `.ttf` file from the .zip archive into the csgoverview folder.
1. Download the overview images from [this
   repository](https://github.com/zoidbergwill/csgo-overviews) and put them
   into the csgoverview folder.
1. Right click a demo and select 'Open with' to open it with csgoverview.

## v1.0.0+

1. Download latest installer from the [releases page](https://github.com/Linus4/csgoverview/releases).
1. Run the installer to install csgoverview.
1. Right click a demo and select 'Open with' to open it with csgoverview.