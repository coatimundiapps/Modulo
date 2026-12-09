<p align="center">
  <img src="assets/icon.png" width="120" alt="Modulo icon">
</p>

<h1 align="center">Modulo</h1>

<p align="center">Frosted-glass desktop widgets for Deepin.</p>

<p align="center">
  <img src="https://img.shields.io/badge/license-GPL--3.0--or--later-blue" alt="License: GPL-3.0-or-later">
  <img src="https://img.shields.io/badge/platform-Deepin%2025%20%2F%20X11-2ea44f" alt="Platform: Deepin 25, X11">
  <img src="https://img.shields.io/badge/python-3.10%2B-3776AB" alt="Python 3.10 or later">
  <img src="https://img.shields.io/badge/widgets-48-ff69b4" alt="48 widgets">
</p>

Modulo puts small translucent widgets on the desktop. They show the time, the date,
the weather, the state of the computer, your notes and your photos. A manager window
adds, removes and configures the widgets.

The widgets are frosted glass: the desktop is blurred behind them, and the light or
dark theme follows the desktop. Widgets snap to a grid and never overlap.

<p align="center">
  <img src="assets/coatimundi.png" width="300" alt="The Modulo mascot">
</p>

## Highlights

- **48 widgets** in eight categories: clocks, calendars, notes, weather, hardware,
  networks and photos.
- **Real backdrop blur** where KWin can do it, and a captured, blurred desktop
  elsewhere.
- **One manager window** for the gallery, the shared settings and the about page.
- **Moving and placing**: drag a widget, and it snaps to the nearest free cell.
- **Shared settings**: widget size, theme (automatic, frosted glass, light, dark),
  opacity for each theme, and language.
- **Weather** from Open-Meteo (no key), OpenWeather or QWeather, with the computer's
  position or a city. Animated weather scenes.
- **Photos** with two pictures included, a photo widget, a slideshow, and large
  versions of both.
- **No extra runtime**: Python, PyQt6 and a few system tools.
- **Translated** into German, English, Spanish, French, Japanese, Portuguese, Thai
  and Simplified Chinese.

## Widgets

| Category | Widgets | Number |
|---|---|---|
| Digital clocks | digital, wide, large, stacked, with seconds, minimal | 6 |
| Analogue clocks | classic, minimal, dark, numbered, dark numbered | 5 |
| Calendars | month, today, Luma day, Luma agenda | 4 |
| Notes | notes, plain, dark | 3 |
| Weather | current, wide, scene, wide scene, air quality, wide air quality, air details, day progress | 8 |
| Hardware | battery, battery bar, battery segments, mouse battery, processor, memory, disk, Lumina cache, system overview, CPU graph, memory bar, disk bar, network graph, hardware gauges | 14 |
| Networks | Wi-Fi, Ethernet, download speed, upload speed | 4 |
| Photos | photo, slideshow, large photo, large slideshow | 4 |

A click on a photo or a weather widget turns it over. The back shows its own
settings: the picture, the folder, the city, and so on.

## Install

### From the .deb package (Deepin 25)

Download the latest package from the
[Releases](https://github.com/coatimundiapps/Modulo/releases) page, then run:

```sh
sudo apt install ./coati-modulo_0.1.0_all.deb
```

Start Modulo from the application menu, or run `coati-modulo`.


## Settings

Open the manager from the tray icon, or run `coati-modulo` while it is running.
The settings cover:

- start with the session;
- language;
- widget size, theme and opacity;
- weather city, position, service, API key and refresh delay;
- photos: file, folder and delay between two pictures.

The configuration is stored in `~/.config/modulo/config.json`. The language is
applied after a restart.


## Contributing

Bug reports and ideas are welcome in
[Issues](https://github.com/coatimundiapps/Modulo/issues). Pull requests are welcome
too. Run `make test` before you send one, and keep the user texts translated in every
language under `po/`.

Copyright © 2025 David — [coatimundi.app](https://coatimundi.app/)
