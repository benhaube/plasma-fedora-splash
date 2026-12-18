# Plasma Fedora Splash

This is a Fedora-themed splash screen for KDE Plasma 6 that is based on the default Breeze splash screen.

![Screenshot of Fedora Splash - Cyan](.assets/splash-cyan.png)

## Install

To install the splash screen, download the latest version from [Releases](https://github.com/benhaube/plasma-fedora-splash/releases/), then extract the tarball's contents into the `~/.local/share/plasma/look-and-feel/` directory.

## Development 

### Capture Screenshot

1. To capture a screenshot of the splash screen, run the splash and `spectacle` from the terminal inside your Plasma session:
   
    ``` bash
    ksplashqml plasma-fedora-splash --test & spectacle --background --nonotify --current --delay 2500 --output /tmp/splash-full.png
    ```

    **Tip:** *If the capture happens too early or after the splash closes, adjust `--delay` between `2000` and `3500` ms.*

2. Use the `magick` command to resize the screenshot to `300x169` then move it to `contents/previews/splash.png`:
   
    ``` bash
    magick /tmp/splash-full.png -resize 300x169 plasma-fedora-splash/contents/previews/splash.png
    ```

    **Optional:** *For sharper rendering on HiDPI screens, `600x338` works as well.*
