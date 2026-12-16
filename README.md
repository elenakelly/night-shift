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

## Publishing

- **GitHub Pages** (free hosting): `.github/workflows/pages.yml` deploys the game on every push to `main`.
  In the repo go to *Settings → Pages → Build and deployment → Source: GitHub Actions*.
- **itch.io**: `.github/workflows/itch.yml` uploads the game with itch.io's `butler` tool when you run it by hand
  (*Actions → Publish to itch.io → Run workflow*) or push a tag like `v1.0`.
  Setup: create the game page on itch.io first (Kind of project: HTML), set `ITCH_USER` and `ITCH_GAME` in the workflow,
  and add a repository secret `BUTLER_CREDENTIALS` with your API key from https://itch.io/user/settings/api-keys

## Disclaimer

This is a work of fiction. It is not based on true events. Names, characters, companies and incidents
are products of the author's imagination. Any resemblance to actual persons, living or dead,
or to actual companies or events is purely coincidental.
