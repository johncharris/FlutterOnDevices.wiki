There are lots of ways to make a Linux Appliance. Here are some of the ones I've found.

|Name|Description|Devices Supported|Pricing|Notes|
|--|--|--|--|---|
|Balena|Operating System and cloud management. Apps are deployed in containers. Built on Yocto it can be extended for most platforms|OSS Tools or Commercial Frontend|Can push incremental image updates for smaller deployment sizes|
|Fedora|RPM-OSTree based systems. Can be built and customized with [osbuild](https://osbuild.org)|[Fedor IOT Reference Platforms](https://docs.fedoraproject.org/en-US/iot/reference-platforms/)|OSS|Fedora uses rpm-ostree and greenboot to make a revisioned filesystem that can fall back to a good state in case of a boot error.|
|[Suse Kiwi](https://osinside.github.io/kiwi/)|System Image Builder that can build several different distrobutions for appliances.|[Depends on the distro](https://osinside.github.io/kiwi/troubleshooting/architectures.html)|OSS||
|NixOS|Package manager that can create a full OS image. Lots of configuration options.|Raspberry Pi 3 and 4|OSS||
