# Notes for Claude

- Static site, no build step. Served by GitHub Pages from the repo root of `main`.
- Rounds are data: `data/quiz.json` and `data/audio-rounds.json` (formats in README.md). Picture rounds are self-contained pages in `pictures/`; link new ones from `index.html`.
- Venue style: the round's theme is always shown up front. Clues are one long sentence with stacked hints. List rounds cite a source and ask for 8 of 10. Audio rounds mix big hits from the 1970s to the current year, no jazz standards.
- Don't repeat questions or songs already in the data files.
- Picture rounds hotlink TMDB stills by path (see README). Keep TMDB's attribution line on those pages.
- Never commit API keys (for example a TMDB key); the site is public.
