# General stuff

## Installing hardware accelerated chromium (X11)
* install 7Ji's repo to your system, as outlined [here](https://github.com/7Ji/archrepo).
* install required packages with:
```bash
# pacman -Sy
# pacman -S chromium-mpp libv4l-rkmpp-git libmali-valhall-g610-x11-gbm --overwrite \*
```
* enable libv4l wrapper with:
```bash
# systemctl enable --now libv4l-rkmpp-setup.service
```
* add the following to `/etc/chromium-browser/default` (create if it doesn't exist)
```bash
# Default settings for chromium-browser. This file is sourced by /bin/sh from
# /usr/bin/chromium-browser

# Options to pass to chromium-browser
LD_LIBRARY_PATH=/usr/lib/mali-valhall-g610/x11-gbm
CHROMIUM_FLAGS="--use-gl=egl"
```
* open up chromium and check `chrome://gpu` for hardware decode
* done