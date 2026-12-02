# SimWheel firmware

Firmware packages (`.prfw`) for the SimWheel direct-drive wheel base. Each release holds one
package: `simwheel-<version>.prfw`.

Install them with the SimWheel config app (Firmware tab): it lists the releases here,
downloads the one you pick and installs it over USB. Your settings stay on the base.

The packages are encrypted and signed. The base's bootloader installs only packages signed for
this product and stays in the bootloader if a download was damaged, so a bad file cannot brick it.

The releases are published automatically by the build; this repository holds no source code.
