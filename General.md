# General stuff

## Installing hardware accelerated chromium (X11)
* install 7Ji's repo to your system, as outlined [here](https://github.com/7Ji/archrepo).
* install required packages with:
```bash
# pacman -Sy
# pacman -S chromium-mpp libv4l-rkmpp-git
```
* enable libv4l wrapper with:
```bash
# systemctl enable --now libv4l-rkmpp-setup.service
```
* open up chromium and check `chrome://gpu` for hardware decode
* done