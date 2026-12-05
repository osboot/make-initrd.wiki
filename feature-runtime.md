# Feature: Runtime

The directory contains files that will always be packed into initramfs. Feature
provides init, services, and other basic components.

- **data** -- directory contains static files that will be copied as is.
- **src** -- directory contains the source code of the utilities that will be
  compiled and added to the initramfs.

## See also

- The article about [runtime](BootInitramfs).
- The article about [boot parameters](BootParameters).
- About [initramfs services](InitramfsServices).
- About [initramfs mounts](InitramfsMounts).
