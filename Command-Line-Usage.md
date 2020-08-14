## Command-Line Usage

```sh
./csgoverview
    -fontpath string
    	Path to font file (.ttf) (default "/usr/share/fonts/dejavu/DejaVuSans.ttf")
    -framerate float
    	Fallback GOTV Framerate (default -1)
    -overviewdir string
        Path to overview directory (default "$HOME/.local/share/csgoverview/assets/maps")
    -tickrate float
    	Fallback Gameserver Tickrate (default -1)

  [path to demo]
```

If you're using GTK, you can also double-click the executable and select a
demo with the GUI.

After you've created the `.desktop` file, you can right click on a demo and
select csgoverview when you select 'Open With'. This way, you can just
double-click on a demo to watch it with csgoverview.