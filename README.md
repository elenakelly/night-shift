# Night Shift

A pixel-art story game about starting with €0 and a night-shift job at a parcel sorting centre.
Work the belt, the scanner or the loading dock, hear your coworkers' stories on your breaks,
pay your bills, take extra shifts at Support, and climb from a light-blue vest to CEO.

![Cover](docs/cover.png)

## Play

Open `index.html` in any modern browser. The whole game is that one file.

- Move: arrow keys or WASD, or tap/click where you want to go
- Act / advance text: E, Space or the orange button
- Sort: number keys 1–7
- Pause: P

Progress is saved in your browser.

## Screenshots

![Canteen](docs/canteen.png)
![Sorting](docs/sorting.png)
![Scanner](docs/scanner.png)
![Loading dock](docs/dock.png)

## Play on your phone (app)

Open https://elenakelly.github.io/night-shift/ on your phone, then:

- **iPhone (Safari):** Share → *Add to Home Screen*
- **Android (Chrome):** menu → *Install app* / *Add to Home screen*

It gets its own icon, opens full screen and works offline. Updates arrive automatically.

## Publishing

- **GitHub Pages** (free hosting): `.github/workflows/pages.yml` deploys the game on every push to `main`.
  One-time setup: *Settings → Pages → Build and deployment → Source: GitHub Actions*.
- **itch.io**: `.github/workflows/itch.yml` uploads the game with itch.io's `butler` tool on every push to `main`.
  One-time setup:
  1. Create the game page on itch.io (Kind of project: HTML) and upload `index.html` once by hand.
  2. In this repo: *Settings → Secrets and variables → Actions*:
     - **Secrets** tab → *New repository secret*: name `BUTLER_CREDENTIALS`, value = your API key from https://itch.io/user/settings/api-keys
     - **Variables** tab → *New repository variable*: name `ITCH_USER`, value = your itch.io username
     - optional variable `ITCH_GAME` if your game's itch.io URL does not end in `night-shift`

## Disclaimer

This is a work of fiction. It is not based on true events. Names, characters, companies and incidents
are products of the author's imagination. Any resemblance to actual persons, living or dead,
or to actual companies or events is purely coincidental.
