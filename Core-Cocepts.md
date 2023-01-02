* Embedded Flutter - Flutter that runs on single purpose or appliance device.
* Flutter Engine - The engine to runs the Flutter App. The engine uses an embedder to render the app on any given platform.
* Yocto - A tool to build an Embedded Linux distribution. Yocto is considered the hardest to use, but most flexible solution.
* Buildroot - A tool for building an Embedded Linux Distribution. With menus to simplify the build process it is considered less flexible than Yocto. 

* DRM - Direct Rendering Manager. A way render directly to a display in Linux. Embedders that use this do not require running Wayland or X11.
* Wayland - A protocol for a Window Manager. This defines the interaction between an application and the Window Manager.
* Weston - A Window Manager that implements the Wayland protocol.
* X11 - The old standard for Window Managment. Don't use this.

* OpenGL - The industry standard for graphics. This is being replaced by Vulcan.
* Vulcan -  Vulkan is a next generation graphics and compute API that provides high-efficiency, cross-platform access to modern GPUs used in PCs, consoles, mobile phones and embedded platforms. (Taken from their website)