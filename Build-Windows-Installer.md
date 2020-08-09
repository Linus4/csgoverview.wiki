## Build Windows Installer

* On Windows, install [NSIS (Nullsoft Scriptable Install System)](https://nsis.sourceforge.io/Main_Page)
* Install [Inetc Plugin](https://nsis.sourceforge.io/Inetc_plug-in) ([How can I install a plugin](https://nsis.sourceforge.io/How_can_I_install_a_plugin%3F))
* Don't forget to update `OutFile` in `windows_installer.nsi` and `appVersion` in `app.go` to latest version number.
* Run NSIS and select `Compile NSI scripts`, then drag and drop `windows_installer.nsi` into the window.