There are lots of ways to make a Linux Appliance. Here are some of the ones I've found.

|Name|Description|Devices Supported|Pricing|Notes|
|--|--|--|--|---|
|Balena|Operating System and cloud management. Apps are deployed in containers. Built on Yocto it can be extended for most platforms|OSS Tools or Commercial Frontend|Can push incremental image updates for smaller deployment sizes|
|[Buildroot](https://buildroot.org/)|`Buildroot is a simple, efficient and easy-to-use tool to generate embedded Linux systems through cross-compilation.`|[Boards on Github)[https://github.com/buildroot/buildroot/tree/master/board]|OSS|Long compile time since it builds everything from scratch. Many configuration options.|
|Fedora|RPM-OSTree based systems. Can be built and customized with [osbuild](https://osbuild.org)|[Fedor IOT Reference Platforms](https://docs.fedoraproject.org/en-US/iot/reference-platforms/)|OSS|Fedora uses rpm-ostree and greenboot to make a revisioned filesystem that can fall back to a good state in case of a boot error.|
|[Suse Kiwi](https://osinside.github.io/kiwi/)|System Image Builder that can build several different distrobutions for appliances.|[Depends on the distro](https://osinside.github.io/kiwi/troubleshooting/architectures.html)|OSS||
|NixOS|Package manager that can create a full OS image. Lots of configuration options.|[NixOS or ARM](https://nixos.wiki/wiki/NixOS_on_ARM)|OSS||
|[Torizon](https://developer.toradex.com/torizon)|`Torizon is a new Linux-based software platform that simplifies the process of developing and maintaining embedded software. It allows you to configure the system for your use case quickly and easily, so you can focus on application development instead of Linux builds.`|Toradex Hardware and Raspberry Pi 3/4|OSS|Focused on Toradex hardware|
