# debian4goya-releases

Ready images of **debian4goya** (Debian 13 + the TouchWiz Next desktop) for the Samsung Galaxy Tab 3 Lite (SM-T110).
Download the `.img.xz` from *Releases* and write it to a whole SD card:

    xz -dc debian4goya-1.0-alpha5.img.xz | sudo dd of=/dev/sdX bs=4M status=progress conv=fsync

(Etcher and Rufus accept the `.img.xz` as it is.) The images contain no Samsung files.
Source: [touchwiz-next](https://github.com/as999X/touchwiz-next) (the desktop) · the build tool is private.

Copyright (c) 2026 as999 (github.com/as999X), MIT License.
