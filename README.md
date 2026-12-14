# Journal

A single-file, mobile-first journal that runs in any modern browser. No build step, no server, no account, no dependencies to install — open `journal.html` and it works.

The copy in this repository comes with a small fictional sample story (five days, three people, four places) so every feature can be seen working before you replace the sample with your own entries.

## Features

- **Timeline** — dated entries with titles, broad subtitles for scene changes, multiple paragraphs, photos, weather (high/low), and locations. Mark milestone entries and filter to just those, or to just entries with pictures. A Contents list jumps to any title or subtitle.
- **Map** — every place pinned on an interactive map, with popups linking back to the entries that mention it. Entry locations also carry an external Google Maps pin.
- **Messages** — text threads, including group texts, texted photos, shared links, and reactions. Filter to photos only or links only.
- **Phone** — call log, including missed calls, each linking to the matching Timeline entry.
- **Gallery** — every picture in one place, deduplicated: a photo that appears in both the Timeline and Messages shows once, with links back to both. Adjustable columns and a thumbnail mode.
- **People** — an entry for everyone mentioned, with a description, mention links back to the Timeline, Messages, and Phone tabs, and small thumbnails of every Gallery picture that person is in. Names link both directions: tap a name anywhere to reach that person, tap a mention to jump to where it happened. Full names and nicknames are both supported — a heading can read Theodore "Theo" Grant while the pill and matching use Theo. Sort by appearances, first mention, last mention, or chronological order, either direction.
- **Search** — Boolean search across all tabs, including People, with results filterable by tab.
- **Themes** — ten color themes, each with day and night variants that follow your system appearance. Some themes change their emoji at night; others keep the same one.
- **Navigation built for a phone** — a bottom tab bar, date/name bars that scroll in proportion with the page in both directions (halfway between two entries, the bar sits halfway between two dates), and end buttons that jump to the beginning or the very end.

## Using it

1. Download or clone this repository.
2. Open `journal.html` in a browser — on a phone, a computer, anywhere. It is one self-contained file; photos are embedded in it, so it can be copied, backed up, or moved as a single file.
3. Replace the sample entries with your own. Entries, messages, calls, people, and places are plain HTML in the file; copy an existing entry block and change the text, dates, and photos. Keep the sample around until your own content is in, as a reference for how each piece is structured.

Because everything lives in one file, the journal keeps working offline and years from now, with nothing to update and nothing that can shut down.

## Privacy

Your journal is yours. This sample contains only fictional people, places, and events, but once you put your own life in it, treat your copy as private: keep it in a private repository or local storage, and do not publish it unless you mean to. There is no sync and no cloud — where the file goes is entirely up to you.

## Sample data

The five-day story (a used bird guide, a community garden plot, and a heron) and all of its people, photos, messages, and calls are made up for demonstration. The locations link to real places so the map pins can be tried out, but no real person's journal is included.

## License

MIT License — anyone may do anything with this journal: use it, copy it, modify it, merge it, publish it, distribute it, sublicense it, and/or sell copies of it, for personal or commercial purposes. Credit is appreciated but not required beyond the MIT notice below; you are free not to credit the author. If you do credit it, a link to [danielgoodwyn.com/journal](https://danielgoodwyn.com/journal) and/or this repository ([github.com/DanielGoodwyn/journal](https://github.com/DanielGoodwyn/journal)) is preferred, so that anyone who finds your copy can also find the original and any improvements made to it since.

Copyright (c) 2026 Daniel Goodwyn

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

---

Created by Daniel Goodwyn — [danielgoodwyn.com/journal](https://danielgoodwyn.com/journal) · [Repository](https://github.com/DanielGoodwyn/journal) · [Live sample](https://danielgoodwyn.com/journal) · [Contact](https://danielgoodwyn.com/contact/)

Credit is welcome but optional. If you share or build on this journal, linking back to [danielgoodwyn.com/journal](https://danielgoodwyn.com/journal) or the repository above is appreciated — it helps others find the original and keep up with improvements — but it is not a condition of using it.
