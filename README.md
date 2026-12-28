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
    A question that wants several answers ("name any 2 of 4") also takes `"need": 2, "items": [["Answer", "alias", ...]]`; `a` is then the text shown on reveal.
  - List: `{"q", "need": 8, "items": [["Answer", "accepted alias", ...]], "note"?}`
  - Tiebreaker: `{"q", "a": number, "u": "$" | "" | " ft", "src"}`
- **Audio:** add an object to `data/audio-rounds.json`:
  `{"id", "title", "theme", "ask": "artist"|"song", "tracks": [{"artist", "song", "year", "hint", "search"?}]}`.
  `search` overrides the iTunes/Deezer query when the plain "artist song" search picks the wrong recording.
  A track can ask something other than the artist: add `"q"` (the question) and `"a"` (its answer). `"album"` picks the clip by album name, for soundtracks.
  The audio page can also generate a round with Claude and keep it in your browser; send the "Copy this round" text to add it here.
- **Pictures:** add a new page under `pictures/` (copy `robots.html`) and link it from `index.html`. Film and TV stills are hotlinked from `image.tmdb.org` by file path; look the paths up with the TMDB API while building, using a key that is never committed. Prefer textless backdrops (`include_image_language=null`) and list several per picture so the page can fall back.

## Local preview

Pages load their data with `fetch`, so open them through a server, not as files:

```sh
python3 -m http.server 8000
```
