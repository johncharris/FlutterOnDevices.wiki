The page goes through the github action [here](https://github.com/meta-flutter/meta-flutter/blob/kirkstone/.github/workflows/kirkstone-rpi-zero2w-64.yml) for the Raspberry Pi Zero2w and explains some of the parts.

```
    env:
      YOCTO_BRANCH: "kirkstone"
      MACHINE: raspberrypi0-2w-64
```
This sets some environment variables. Kirkstone is the name of the latest branch of Yocto supported by meta-flutter.

```
          /home/dev/bin/repo init -u https://github.com/jwinarske/manifests.git -m rpi64.xml -b $YOCTO_BRANCH
          /home/dev/bin/repo sync --force-sync --no-clone-bundle -j `grep -c ^processor /proc/cpuinfo` &
```
Yocto requires a bunch of layers be pulled down. Using the repo command makes it easier to do this. See [here](https://github.com/jwinarske/manifests#manifest-files-for-building-linux-images-via-yocto) for instructions on how to get that.

`cp tmp/deploy/images/raspberrypi0-2w-64/rpi-image-flutter-wayland-raspberrypi0-2w-64.wic.bz2 /home/dev/artifacts`
The output SD Card image will be a file named tmp/deploy/images/raspberrypi0-2w-64/rpi-image-flutter-wayland-raspberrypi0-2w-64.wic.bz2 in the '`build'` directory.

## After the image is created
Once the image is crated a tool like Balena Etcher, Raspbery Pi Imager or dd can be used to write it to a SD card.

When booted, the device will come to an empty Weston Session.
Flutter Auto Demos:
* To see the flutter auto demos, open the terminal in the top left corner and run `flutter-auto --b=/etc/share/flutter/{app}/{version}/release`
  * Note that the `--b` argument has two leading `-`.
  * `--f` for fullscreen.
* For the flutter-pi demos, change to a terminal window. Flutter Pi can't run on the same terminal Weston is running on. Log in as `root`, with no password and run `flutter-pi /etc/share/flutter/{app}/{version}/release --release`