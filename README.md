# Pub trivia practice

Practice rounds for NYC Trivia League nights, served with GitHub Pages.

| Page | What it is | Where the rounds live |
|---|---|---|
| `index.html` | Home page linking to everything | |
| `quiz/` | Themed rounds, list rounds, tiebreakers | `data/quiz.json` |
| `audio/` | Audio rounds (30-second previews from iTunes, Deezer as fallback) | `data/audio-rounds.json` |
| `pictures/*.html` | Picture rounds, one self-contained page each | inside each page |

## Adding rounds

- **Quiz:** add an object to `rounds`, `lists` or `tiebreakers` in `data/quiz.json`.
  - Themed round: `{"name", "theme", "qs": [{"q", "a", "alt"?: [...], "d": "E"|"M"|"H", "note"?}]}`
  - List: `{"q", "need": 8, "items": [["Answer", "accepted alias", ...]], "note"?}`
  - Tiebreaker: `{"q", "a": number, "u": "$" | "" | " ft", "src"}`
- **Audio:** add an object to `data/audio-rounds.json`:
  `{"id", "title", "theme", "ask": "artist"|"song", "tracks": [{"artist", "song", "year", "hint", "search"?}]}`.
  `search` overrides the iTunes/Deezer query when the plain "artist song" search picks the wrong recording.
  The audio page can also generate a round with Claude and keep it in your browser; send the "Copy this round" text to add it here.
- **Pictures:** add a new page under `pictures/` and link it from `index.html`. Images must be embedded or committed to the repo.

## Local preview

Pages load their data with `fetch`, so open them through a server, not as files:

```sh
python3 -m http.server 8000
```
