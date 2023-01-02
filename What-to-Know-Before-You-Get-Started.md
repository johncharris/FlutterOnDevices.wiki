## Things to Think About First
### Hardware
Embedded Flutter can run on most any modern hardware. Raspberry Pi is the most common default board, but as of the time of writing, they are hard to get and the Raspberry Pi is much slower than the newer boards like the ones with the RK3588. Other options include x64 based hardware, other ARM boards like Orange Pi, Rock Pi, Nano Pi, and NXP i.MX platforms.

Will this be a Raspberry Pi or some similar device. VERY IMPORTANT - Does the device you want to use have good Linux video drivers? If not, pick a different device. If you will be using Yocto, make sure there is a meta- layer for your device.

Getting started, the easiest device is a Raspberry Pi. Everything is tested on the Raspberry Pi.

### Operating System
Will this be a generic operating system like Fedora or Ubuntu or will it be single purpose like Yocto or Buildroot. Generic operating systems are easy to get running, but require larger images and have a larger attack footprint. Single Purpose operating systems are more work, but provide better security and smaller install images.

### The Embedder
Flutter apps required software to run the Flutter part and convert the inputs and outputs for a specific platform. There are several competing products to do this. Google has provided a Linux Embedder, but that is generally avoided for embedded devices since it relies on GTK which is a heavy dependency. The three major embedders are
* [Flutter Pi](https://github.com/ardera/flutter-pi)
* [Sony Flutter for Embedded Linux (eLinux)](https://github.com/sony/flutter-elinux) 
* [Toyota ivi-homescreen](https://github.com/toyota-connected/ivi-homescreen).

## Getting Help
The `#custom-embedders` channel on the [Flutter Discord](https://github.com/flutter/flutter/wiki/Chat) is the main place to get questions answered.

