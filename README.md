# Wedding Album - Ravina & Pushkar

The wedding album as an installable web app: open the page, tap **Install album**,
and it opens full screen and works offline afterwards.

- 38 spreads, page-turn book, music bed
- Service worker precaches every page image and the music track
- `robots.txt` disallows crawlers and the page carries a `noindex` meta tag

Note: this repository is public, so the image files are still reachable directly
by anyone who knows or guesses their URLs. `robots.txt` and `noindex` only keep
search engines from listing them; they are not privacy controls.
