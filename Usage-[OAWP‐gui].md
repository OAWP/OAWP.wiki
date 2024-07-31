**NOTE:** This wiki is still missing a lot of information and will be updated soon.<br>
**NOTE:** OAWP-gui is still in early development and it's not usable **at all**!

# Introduction
OAWP-gui is the official wrapper for OAWP. The vision for OAWP-gui is quite simple:
- [ ] User friendly Graphical User Interface (GUI) made in GTK+
- [ ] Edit configuration files
- [ ] Edit and convert animations
- [ ] Preview the wallpaper
- [ ] Manage the running state of the OAWP daemon
- [ ] Display a cache history for quicker configuration file search
- [ ] And more coming on the way of developing OAWP-gui...

OAWP-gui is not yet capable of doing anything besides rendering a basic GTK+ GUI, however the aforementioned features are coming.. hopefully soon. You can check the development of OAWP-gui in the dev branch of [OAWP/OAWP-gui](https://github.com/OAWP/OAWP-gui/tree/dev).

# Running OAWP-gui
Just execute `oawp-gui` with arguments at your choice. Note that if you close the shell or terminal, oawp will be killed when not using setsid.
```sh
foo$ oawp-gui
```

If you have a command-like menu such as [`dmenu`](https://tools.suckless.org/dmenu/), you can use that as well and you wouldn't need to bother running a terminal.

# Optional arguments for GTK
See the GTK help list by running `oawp-gui --help` or `oawp -h`
```
Usage:
  oawp-gui [OPTION…]

Help Options:
  -h, --help                 Show help options
  --help-all                 Show all help options
  --help-gapplication        Show GApplication options
  --help-gtk                 Show GTK+ Options

Application Options:
  --display=DISPLAY          X display to use
```