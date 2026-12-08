Welcome to the BMLFS wiki!

Pure Wayland System:
* Terminal Emulator: [Foot](https://codeberg.org/dnkl/foot)
* compositor/WM: [Sway](https://github.com/swaywm/sway) or [Wayfire](https://github.com/WayfireWM/wayfire)
* GTK3 Editor: [Geany](https://www.geany.org/)
* App launcher: [nwg-launchers](https://github.com/nwg-piotr/nwg-launchers)
* WM bar: [Waybar](https://github.com/Alexays/Waybar)
* Serial(Alternative for PUTTY): [GTKTerm](https://github.com/Jeija/gtkterm)
* Volume Control/Mixer: [pulsemixer](https://github.com/GeorgeFilipkin/pulsemixer)
* Photo Viewer: IMV
* Brightness Control - [brightness_control](https://github.com/Hendrikto/backlight_control)
* Web Browser: Chromium(Ozone-Wayland) OR WPEwebkit+COG OR FireFox
* File Manager: [COSMIC Files](https://github.com/pop-os/cosmic-files) or [luciole](https://github.com/noctalia-dev/luciole)
* Bluetooth Control: [bluetuith](https://github.com/bluetuith-org/bluetuith) .. TUI via terminal emulator
* Wifi Control (GUI): [iwgtk](https://github.com/J-Lentz/iwgtk) or [iwdgui](https://pypi.org/project/iwdgui)

~~For working GL(OpenGL, OpenGLESv1/2/3/4, and EGL) support and working VA-API, X11 libraries are still required for build time, but not necessarily for runtime. Installing X11 libraries also allows XWayland for packages unable to run on Wayland~~ _Turns out wrong VA-API driver was installed._

Wayland with Xorg support:
* WM or DE: [Wayfire](https://github.com/WayfireWM/wayfire) or [Labwc](https://github.com/labwc/labwc)
* Web Browser: [WaterFox](https://www.waterfox.com) or FireFox
* Desktop Dock: [Cairo-Doc](https://github.com/Cairo-Dock/cairo-dock-core)
* File Manager: [luciole](https://github.com/noctalia-dev/luciole)
* Photo Viewer: [loupe](https://gitlab.gnome.org/GNOME/loupe)
* PDF Viewer: [miro-pdf](https://github.com/vincent-uden/miro)
* Bluetooth Control: [bluetuith](https://github.com/bluetuith-org/bluetuith) .. TUI via terminal emulator
* Wifi Control (GUI): [iwgtk](https://github.com/J-Lentz/iwgtk) or [iwdgui](https://pypi.org/project/iwdgui)
* Sound Volume Control: [pwvucontrol](https://github.com/saivert/pwvucontrol)
* Auto sleep screen when idle: swayidle + wlopm
* Mouse configuration: solaar or piper or logitune
* Disk Partitioning: gparted or blivet
* Video Player: VLC-4.x (VLC 3.x cannot display video in Wayland)
