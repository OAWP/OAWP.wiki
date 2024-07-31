# Introduction
OAWP is an animated wallpaper player written with the Imlib2 library for X11 desktops such as GNU/Linux or FreeBSD (and more).

The basics of it are very simple: Every frame will have it's own image files which OAWP will display each with specific time interval and repeat.

It's uses a lot resources such as RAM and CPU. A simple animated wallpaper with 15 frames and with a resolution of 1920x1080 (1080p/FullHD) can easily use 130MiB of RAM and if running on an old processor(before Intel Core Duo), the CPU usage can be quite noticeable.

It is not yet supposed to run in modern Desktop Environments such as KDE Plasma, Cinnamon, Gnome Shell and more. Instead, OAWP is was conceptually written for X11 Window Managers that do not have a wallpaper manager by default, such as [dwm](https://dwm.suckless.org).

Unlike most FOSS Animated Wallpaper Players/Engines, OAWP can run along with screen compositors such as compton or it's fork, picom. So you can actually see the animated wallpaper in a transparent terminal or window.

_Note: OAWP will implement support for Wayland, popular Desktop Environments and more operating systems in the future_

# Running OAWP
Before running, OAWP needs to be configured.<br>
To see how to configure OAWP, check the [configuring](Configuring) wiki page.<br>

## Automatically
If using `startx`, `.xinitrc` needs to contain the `oawp &` command, with arguments at your choice:
```bash
# .xinitrc

oawp &  # Execute OAWP to run in background
exec dwm > /home/foo/.dwm.log  # Execute dwm Window Manager
```

## Manually
OAWP can also be run manually after the Window Manager started running.
Just execute `oawp` with arguments at your choice. You can also add `&` at the end to still be able to run commands in the terminal, or append `setsid` to the begining of the program. Note that if you close the shell or terminal, oawp will be killed when not using setsid.
```bash
# With child process ID
foo$ oawp &

# With detached process ID
foo$ setsid oawp
```

If you have a command-like menu such as [`dmenu`](https://tools.suckless.org/dmenu/), you can use that as well and you wouldn't need to bother running a terminal. 

# Optional arguments
AWP supports both configuration files and command-line arguments. Using arguments can greatly reduce the time for testing, troubleshoting and tweaking in a stateless manner, so they won't be saved in the configuration file.

## Help
`oawp --help` or `oawp -h` can be used to list the following list of commands:
```
OAWP - Open Animated Wallpaper Player
Play animated wallpapers

Usage: oawp [options]

Options:
-h, --help			Output this help list and exit
-t, --time			Set the time OAWP needs to wait between the
				change of images: --time seconds.milliseconds

-v, --version			Output version information and license and exit
-D, --debug			Output the debug log
-d, --directory			Set directory containing animation frames:
				--directory /home/foo/wallgif/

-c, --config			Set another configuration file than the default
				/home/foo/.config/oawp/oawp.conf configuration file

-S, --set-static-wallpaper	Set a static wallpaper and exit

Note that OAWP uses a lot of system resources like RAM and CPU!
```

## Time
`oawp --time 1.3` or `oawp -t 1.3` are 2 examples of how to set the time interval between frames. It accepts a floating number, the integer representing the seconds and the float representing 10^2 of a millisecond. Basically the example sets the time interval to 1 second and 300 milliseconds, or 1300 milliseconds. Of course, it can be set a lower interval than 1.0.

The time set in the argument takes over the time set in the configuration file.

## Version
`oawp --version` or `oawp -v` prints the version of OAWP and a copyright license of GNU GPL v3+:
```
OAWP version <ver_string>

Copyright (C) 2022 TheRealOne78
License GPLv3+: GNU GPL version 3 or later <https://gnu.org/licenses/gpl.html>.
This is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.
```
## Debug
`oawp --debug` or `oawp -D` triggers the debug info when OAWP is running. It's useful when catching a bug.

## Directory
`oawp --directory /home/foo/wallgif/` or `oawp -d /home/foo/wallgif/` is used when the user wants to set a specific directory of frames. Notice that the other paramenters from the configuration file will still be used.

## Config
`oawp --config` or `oawp -c` can be used to set another configuration file than _$HOME/.config/oawp/oawp.conf_. Best when tweaking or using random configuration files each time the user logins.

## Set static wallpaper
`oawp --set-static-wallpaper /home/foo/wallpaper.png` or `oawp -S /home/foo/wallpaper.png` is used when the user decides to set a simple background image. The principle is to set the background image and exit. This isn't very resource demanding.

# Configuring
OAWP supports both configuration files and commands. Using configuration files might be the best choice for stable desktop rices.

## Locating the configuration file
On a typical *nix system, the default configuration file is located in '$HOME/.config/oawp/oawp.conf', and for Microsoft Windows it located in '%AppData%\oawp\oawp.conf'.

If it does not exist, you can copy the template from [here](https://github.com/OAWP/OAWP/blob/stable/.config/oawp/oawp.conf).

Another option would be to use another configuration file that can be run with the `oawp -c /path/to/conf` command. This file can be located anywhere, with the condition to have read permissions. See the [arguments](Arguments) wiki page for more info about the `-c` argument. 

## Parameters
### Path
The `path` parameter contains the path to the directory containing the animation frames.
To locate it, open a terminal in the frames directory and execute `pwd`. This will print the location of the directory which will be put in the _path_ parameter.
```
path = "/home/foo/wallgif"
```

### Time
The `time` parameter sets the time interval between frames. It accepts a floating number, the integer representing the seconds and the float representing 10^2 of a millisecond. For instance, setting the value as _1.83_ sets the time interval between 2 frames to 1 second and 830 milliseconds, or 1830 milliseconds. It is obviously a big interval and it can be less than 1.0 as well.
```
time = 0.12
```

### Debug
If the `debug` parameter is true, debug info will start displaying on the terminal. Otherwise, OAWP would print just normal output and errors. It's likely used for catching bugs(not the ones from the kitchen).
```
debug=true
```

### Static image wallpaper
By default, the `static-wallpaper` parameter is commented with a '#' at the beginning (`#static-wallpaper`).
If uncommented, OAWP would not loop anymore in the background but display a static background image.

The value should contain a path to a real image, like in the example below. If the path does not exist or it's wrong, visual garbage may be set as wallpaper.
```
static-wallpaper="/home/foo/wallpaper.png"
```