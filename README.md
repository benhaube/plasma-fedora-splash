<p align="center">
    <img alt="Fedora Project full logo" src=".assets/fedora-full.png" width="300" height="300">
</p>
<h1 align="center">
    Plasma Fedora Splash
</h1>

This is a Fedora-themed splash screen for KDE Plasma 6 that is based on the default Breeze splash screen. There are four variants, including two with the standard Fedora logo in white and cyan and two with the full Fedora logo in white and cyan.

## Install

To install the splash screen for a single user, download the latest version from [Releases](https://github.com/benhaube/plasma-fedora-splash/releases/), then extract the tarball's contents into the `~/.local/share/plasma/look-and-feel/` directory. To install the splash screen for every user on the system, download the latest release then extract the tarball into the `/usr/share/plasma/look-and-feel` directory. 

The splash screens are also located in the [KDE Store](https://store.kde.org/p/2384541). The latest release can be downloaded directly from the web browser, or by searching "Fedora Splash" in System Settings. Go to **System Settings** &rarr; **Colors & Themes** &rarr; **Splash Screen** &rarr; **Get New**, then search "Fedora Splash".

*The [Fedora](https://fedoraproject.org) logos are trademarked by RedHat Inc. and are licensed under the [CC-BY-SA 4.0](https://gitlab.com/fedora/design/team/logos/fedora-project-logos/-/blob/main/LICENSE) license.*

## Development 

### Capture Screenshot

1. To capture a screenshot of the splash screen, run the splash and `spectacle` from the terminal inside your Plasma session:
   
    ``` bash
    ksplashqml plasma-fedora-splash --test & spectacle --background --nonotify --current --delay 2500 --output /tmp/splash.png
    ```

    **Tip:** *If the capture happens too early or after the splash closes, adjust `--delay` between `2000` and `3500` ms.*

2. Use the `magick` command to resize the screenshot to `300x169` then move it to `contents/previews/splash.png`:
   
    ``` bash
    magick /tmp/splash.png -resize 300x169 plasma-fedora-splash/contents/previews/splash.png
    ```

    **Optional:** *For sharper rendering on HiDPI screens, `600x338` works as well.*

## Screenshots

![Screenshot of Fedora Splash](.assets/splash.png)

![Screenshot of Fedora Splash - Cyan](.assets/splash-cyan.png)

![Screenshot of Fedora Splash - Full](.assets/splash-full.png)

![Screenshot of Fedora Splash - Cyan Full](.assets/splash-cyan-full.png)
