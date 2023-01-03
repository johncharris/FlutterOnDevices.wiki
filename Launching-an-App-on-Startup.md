## Flutter-auto
To launch an app on startup, first create a script that launches the app.
```
#! /bin/sh

while [ ! -e $XDG_RUNTIME_DIR/wayland-1 ] ; do sleep 0.1; done
# sleep 1 # Not needed on Raspberry Pi 4, not sure about other boards.

#flutter-auto --f --b=/usr/share/flutter/gallery/3.3.10/release &
```
Then, add the script to /etc/xdg/weston/weston.ini.
```
[autolaunch]
path=/home/weston/launch-homescreen.sh
```

Simply running the app wont work because Weston will launch it in parallel and the app will not have a Wayland backend ready soon enough.

Note the `$XDG_RUNTIME_DIR/wayland-1` on some boards this may be `wayland-0` instead of 1.