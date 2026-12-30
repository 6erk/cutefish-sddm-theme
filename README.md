<div align="center">

# Cutefish Login Screen

A MacShell-style login screen for SDDM, made for Cutefish Desktop. A Liquid Glass clock, a glass password pill and friendly chips over your own wallpaper.

</div>

- [Features](#features)
- [Settings](#settings-cutefish-settings--login-manager)
- [Screenshots](#screenshots)
- [Installation](#installation)
- [Credits and license](#credits-and-license)

<img src="screenshot.png" alt="Cutefish login screen with the Liquid Glass clock and glass password pill" width="920">

Cutefish Login Screen is the SDDM theme of [Cuterfish](https://github.com/6erk/cuterfish). It is a fork of [openkylin/cutefish-sddm-theme](https://github.com/openkylin/cutefish-sddm-theme), restyled after the MacShell lock screen, and it is what Cuterfish shows when you start your computer or log out. It runs under SDDM on X11 with the Qt6 greeter and draws everything itself in QML, so the glass works without a compositor behind it.

## Features

- 🕰️ **Liquid Glass clock** - The big clock and date use the same shaders as MacShell and really refract the pre-blurred wallpaper behind them. Pick a rounded or solid clock, glass or solid style, font, weight and tint in Settings.
- 👤 **Your account** - Your account picture (or the first letter in a glossy circle) and your name sit above the glass password pill.
- 🔐 **Password pill** - Placeholder text, animated dots, Caps Lock warning, an arrow or spinner while signing in, an error message and a short shake on a wrong password.
- 🧩 **Friendly chips** - Session and keyboard layout on the left, a user switcher in the middle, and Sleep, Restart and Shut Down on the right. Wi-Fi or wired network and battery status sit in the top-right corner.
- 🖱️ **Your cursor** - The login screen uses your real system cursor: the cursor theme and size from Cutefish Appearance settings, also mirrored into SDDM's config and X resources.
- 🖥️ **A true live preview** - Cutefish Settings → Login Manager renders the real greeter in a private headless compositor, so the preview is 1:1 with the login screen and updates as you change settings.
- 🌐 **Translated** - English, Russian, German and Spanish.
- ⚙️ **Settings sync** - Your wallpaper, account, clock and language choices are saved by Cutefish Settings and bundled into the theme each time the login screen starts.

## Settings (Cutefish Settings → Login Manager)

The Login Manager page in Cutefish Settings stores its profile in
`/var/lib/cutefish-greeter/users/<user>/profile.json` (account name and picture, wallpaper,
24-hour clock, language, clock font/weight/style/glass amount/tint/date). `cutefish-greeter-sync`
reads those profiles (plus the last user and session, and the network and battery state) and
writes the theme's `config.js`. `/usr/share/sddm/scripts/Xsetup` runs `cutefish-greeter-sync --xsetup`
as root each time the login screen starts; it also applies the system cursor theme and size to
the X display. `cutefish-greeter-sync --sddm-config` keeps SDDM's `CursorTheme` and `CursorSize` in
step and runs from a systemd drop-in before SDDM starts.

`cutefish-greeter-preview` powers the live preview. It starts a private headless sway at your screen
size, runs the real `sddm-greeter-qt6 --test-mode` with the installed theme and writes fresh
preview frames; it exits with Settings and leaves nothing behind. It needs `sway` and `grim`.

## Screenshots

<img src="screenshot.png" alt="Cutefish login screen" width="920">

<img src="screenshots/login-manager.png" alt="Cutefish Settings Login Manager with the live 1:1 preview" width="920">

## Installation

The easy way, as part of [Cuterfish](https://github.com/6erk/cuterfish):

```sh
git clone https://github.com/6erk/cuterfish.git
cd cuterfish
./install.sh --features cutefish-greeter
```

This installs SDDM and Xorg when missing, the theme in `/usr/share/sddm/themes/cutefish`, the
`cutefish-greeter-sync` and `cutefish-greeter-preview` helpers in `/usr/local/bin`, the state
directory `/var/lib/cutefish-greeter`, the Xsetup hook, SDDM configuration and the cursor drop-in.
It enables SDDM as the display manager. If the distro's `/usr/bin/sddm-greeter` is a Qt5 build
whose Qt5 libraries are missing while `sddm-greeter-qt6` exists, it points `sddm-greeter` at the
Qt6 greeter, because this theme needs Qt6.

Manual install on Arch Linux (the installer does all of this for you):

```sh
sudo pacman -S --needed sddm qt6-declarative qt6-shadertools xorg-server xorg-xauth xorg-xrdb sway grim
```

```sh
sudo cp -a . /usr/share/sddm/themes/cutefish
sudo install -Dm755 cutefish-greeter-sync /usr/local/bin/cutefish-greeter-sync
sudo install -Dm755 cutefish-greeter-preview /usr/local/bin/cutefish-greeter-preview
sudo install -d -m 1777 /var/lib/cutefish-greeter /var/lib/cutefish-greeter/users /var/lib/cutefish-greeter/state

echo '[ -x /usr/local/bin/cutefish-greeter-sync ] && /usr/local/bin/cutefish-greeter-sync --xsetup || true' | sudo tee -a /usr/share/sddm/scripts/Xsetup
sudo mkdir -p /etc/sddm.conf.d
printf '[General]\nDisplayServer=x11\n\n[Theme]\nCurrent=cutefish\n' | sudo tee /etc/sddm.conf.d/99-cutefish.conf
sudo cutefish-greeter-sync --sddm-config /etc/sddm.conf.d/99-cutefish.conf
sudo mkdir -p /etc/systemd/system/sddm.service.d
printf '[Service]\nExecStartPre=/usr/local/bin/cutefish-greeter-sync --sddm-config\n' | sudo tee /etc/systemd/system/sddm.service.d/10-cutefish-cursor.conf
sudo systemctl daemon-reload
sudo systemctl disable greetd.service
sudo systemctl enable --force sddm.service
```

If `/usr/bin/sddm-greeter` is a Qt5 binary whose libraries are missing, link it to the Qt6 greeter:

```sh
sudo ln -sfn /usr/bin/sddm-greeter-qt6 /usr/bin/sddm-greeter
```

## Files

- `Main.qml` - the login screen; `Glass.qml`, `MorphText.qml`, `ContourGlow.qml` and `RectangularShadow.qml` - Liquid Glass helpers.
- `*.frag` / `*.frag.qsb` - glass shaders shared with MacShell (see `NOTICE`).
- `fonts/` - Open Runde Regular and Semibold.
- `I18n.js` - translations; `config.js` - generated settings bundle.
- `cutefish-greeter-sync` - builds `config.js`, sets the cursor and writes SDDM's cursor keys.
- `cutefish-greeter-preview` - renders the 1:1 live preview for Cutefish Settings.
- `faces/.face.icon`, `debian/`, `LICENSE`, `NOTICE` - kept from upstream and third-party notices.

## Credits and license

- Upstream: [openkylin/cutefish-sddm-theme](https://github.com/openkylin/cutefish-sddm-theme) (GPL-3.0).
- Glass shaders and the MacShell lock screen look: MacShell (MIT, © 2026 Rickky).
- Open Runde font: SIL Open Font License 1.1.
- Restyle, Settings sync, live preview and cursor support: maintained in [Cuterfish](https://github.com/6erk/cuterfish).

License: GPL-3.0, see [LICENSE](LICENSE).
