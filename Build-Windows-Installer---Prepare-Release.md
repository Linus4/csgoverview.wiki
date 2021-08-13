## Build Windows Installer

* On Windows, install [NSIS (Nullsoft Scriptable Install System)](https://nsis.sourceforge.io/Main_Page)
* Install [Inetc Plugin](https://nsis.sourceforge.io/Inetc_plug-in) ([How can I install a plugin](https://nsis.sourceforge.io/How_can_I_install_a_plugin%3F))
* Copy `FileAssociation.nsh` from the [wiki](https://nsis.sourceforge.io/File_Association) to `Include` directory in NSIS installation directory.
* Don't forget to update `OutFile` in `windows_installer.nsi` and `appVersion` in `app.go` to latest version number.
* `csgoverview.exe`, `LICENSE` and `DejaVuSans.ttf` must be in the same directory as `windows_installer.nsi`.
* Run NSIS and select `Compile NSI scripts`, then drag and drop `windows_installer.nsi` into the window.
* Run `CertUtil -hashfile csgoverview_windows_<version_number>_install.exe SHA256` and list this checksum in `README_WINDOWS.txt`.
* Merge `dev` into `master` and create a tag in `master`.
* Create release.