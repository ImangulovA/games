# Daily Games (moved)

The hub now lives at the site root: **https://imangulov.uk/**, source in the
`ImangulovA/ImangulovA.github.io` repo (`index.html`, `inspirations.html`).
This repo only keeps redirect stubs so the old `/games/` and
`/games/inspirations.html` links still work. The text below is the README as it
was before the move (2026-12-04), kept for reference.

---

# Daily Games

A tiny launcher hub for my daily puzzle games, in the spirit of the NYT Games
page. One place to jump into today's puzzle for each game, see your current
streak, and browse the archive.

**Live:** https://imangulov.uk/

## Games

| Game | Live |
|------|------|
| 🚆 Train Tracks | https://imangulov.uk/train-tracks/ |
| 🚢 Battleships  | https://imangulov.uk/battleships/ |
| 🎣 ru-catfishing | https://imangulov.uk/ru-catfishing/ |
| 🔤 Anagram Daily | https://imangulov.uk/anagram-daily/ |
| 🔡 Анаграмма дня (Russian) | https://imangulov.uk/ru-anagram-daily/ |
| ✈️ Куда летим? (Russian) | https://imangulov.uk/destination_unknown/ |
| 📜 Акросстих (Russian) | https://imangulov.uk/acrosstikh/ |

## How it works

All games are served as GitHub Pages **project sites under the same
origin** (`imangulova.github.io`). Because `localStorage` is scoped per origin
(not per path), the games all share this browser's `localStorage`, so this hub
reads each game's per-day progress records directly — no backend, no accounts,
nothing leaves the browser.

Each game writes one record per day under `` `${prefix}${dayIndex}` ``:

- **Train Tracks / Battleships** (`train-tracks_day*`, `battleships_day*`):
  `{ started, finished, elapsedMs, live, result }`
- **ru-catfishing** (`rucatfish_day*`):
  `{ i, results:['win'|'half'|'lose'|null], done, live }`
- **Anagram Daily / Анаграмма дня** (`anagram_day*`, `ruanagram_day*`):
  `{ started, finished, live, result:{ score }, maxScore }`

The registry (anchor date, key prefix, record shape) lives in `GAMES` at the top
of the `<script>` in `index.html`. To add a new game, add one entry there.

## Deploy

Plain static HTML — no build step. The repo is `ImangulovA/games`, served at
`imangulova.github.io/games/`.
**Settings → Pages → Source = Deploy from a branch → `main` / root.**

## Inspirations page

`inspirations.html` — a hand-curated list of games by other people: what you do
there and why it is on the page. Bilingual (RU/EN toggle, key `games_lang`),
same theme key `games_theme` as the hub, no build step, no fetch — the data is
the `PICKS` array at the top of the `<script>`, exactly like `GAMES` in
`index.html`.

To add an entry, prepend one object to `PICKS`:

```js
{
  title: 'Knotwords',
  author: 'Zach Gage & Jack Schlesinger',
  url:    'https://knotwords.com',
  shot:   'docs/knotwords.png',   // or null while the screenshot is missing
  tags:   ['daily', 'words', 'logic'],
  how:    { ru: 'что там делать', en: 'what you do there' },
  why:    { ru: 'почему здесь',   en: 'why it is here' },
  added:  '2026-09-04'
}
```

- Screenshots live in `docs/`. Any aspect ratio works — cards crop to 16:9 from
  the top and a click opens the full image. ~1200px wide is plenty.
- `shot: null` renders a striped "screenshot coming" strip, so an entry can go
  up before its picture exists.
- Tags build the filter bar automatically; no separate list to maintain.
- A missing language falls back to the other one instead of rendering blank.
- Don't hotlink other people's images — take your own screenshot.
