# hn-live

A Hacker News reader in one HTML file. It has the look of [hn-daily](https://github.com/ecarter/hn-daily)
(packed grid, story panel, keyboard), but nothing runs ahead of time: no agents, no schedule, no build step and no
server code. Everything is fetched in the browser when the page opens, so it is always current.

![The For you strip above the front page grid, with invented stories](docs/screenshot.jpg)

The trade-off: no preview images, screenshots or summaries. A browser page can't read other sites' HTML or image
pixels, so those need something server-side (see [Not built](#not-built)).

## Running it

Serve the folder and open it:

```sh
python3 -m http.server 3236 --bind 127.0.0.1   # http://localhost:3236
```

Any static host works the same way. There are no dependencies and nothing to install.

## Where the stories come from

Both APIs are public and send CORS headers, so the page calls them directly.

- **Front page:** the top 50 from the official HN API (`hacker-news.firebaseio.com/v0`), in HN's current rank order.
- **Left the front page:** stories from Algolia's HN search (`hn.algolia.com/api/v1`) with 150+ points in the last
  30 hours that are no longer in the top 50. Up to 15, highest score first.
- **Past days** (`[` and `]`): the top 40 stories posted that day, ranked by their points now. Algolia has no record
  of the front page as it stood, so this is not a replay of that day's front page.
- **Comments:** Algolia gives a story's whole comment tree in one request; the HN API gives the order HN ranks the
  top-level comments in. The panel shows the top 12 with replies folded.

The limits (50, 150 points, 30 hours, 40 per day, rising thresholds) are constants at the top of the `<script>`.

## Reading

Each section is a packed grid. The section's top story by points gets a 2x2 tile and the next three a double
width. A tile's colour comes from a hash of its domain, so a source always looks the same; text posts are coloured
by kind (Show HN, Ask HN, other). The big letter is the domain's monogram, and the small icon is the site's own
`/favicon.ico`. A comment count drawn in the tile's colour means the thread has more comments than points.

Click a tile, or press `Enter`, for the story panel: the post text if there is one, links to the article and the
HN thread, and the top comments. Cmd-click or middle-click opens the article directly.

**Since your last visit** (live view only): the page keeps a snapshot of the front page it last showed. After 30
minutes away, that snapshot becomes the baseline for the whole next visit, so refreshing mid-visit keeps the marks.
New stories get a `NEW` flag, rank changes of 3 or more show as `↑5` or `↓4`, and the header says how many are
new since when.

**Rising:** the five front-page stories gaining points fastest (points per hour since posting, counting at least
one hour, minimum 20 an hour) show `▲ 42/h`.

**For you and Mute** (the For you button or `,`): two lists of words or phrases, one per line, matched as whole
words against the title and domain, ignoring case. Stories matching an interest move out of their section into a
For you section at the top, tagged with the word that matched. Muted stories are hidden, with a count and a Show
link at the bottom. The default interests cover the same topics as hn-daily's
`config.toml`.

**Filter** (`/`): shows only stories whose title or domain contains every word typed. While filtering, For you
stories stay in their own sections. `Esc` clears it.

**Read state:** stories you open (panel or article) are dimmed, the header counts them, and `N` jumps to the next
unread one. The live view refreshes itself when you return to the tab after 10 minutes away.

### Keys

| Key | Does |
| --- | --- |
| `J` `K`, `←` `→` | Move between stories (in the panel, `↑` `↓` too) |
| `Enter`, `C` | Open the story panel |
| `O` | Open the article in a new tab |
| `N` | Next unread story |
| `[` `]` | Previous / next day |
| `T` | Back to the live front page |
| `R` | Refresh |
| `/` | Filter |
| `,` | Edit interests and mute list |
| `?` | Show the keys |
| `Esc` | Close the panel or sheet, or clear the filter |

## What it stores

Only in this browser's `localStorage`, so each device and browser has its own:

| Key | Holds |
| --- | --- |
| `hn-live-seen` | Story ids you opened, with the time; entries older than 30 days are dropped |
| `hn-live-snap` | The last front page shown and the current visit's baseline (ranks by id) |
| `hn-live-prefs` | The interests and mute lists |

Clearing site data resets all three. Scripted tests on localhost write to the same storage as your own tab, so
clear these keys after testing.

## Safety

- Titles, domains, names and other text are escaped before they reach the page.
- Story and comment HTML from HN and Algolia goes through `clean()`, which rebuilds it keeping only the tags HN
  produces (`p i em b strong pre code br`) and links with http(s) addresses, opened with `noopener noreferrer`.
- The only third-party requests are the two APIs and each story site's `/favicon.ico`, sent with no referrer. That
  favicon request does tell each site your IP address, as visiting it would.

## Not built

Discussed and left out for now:

- **Preview images and accent colours:** a small Cloudflare Worker behind the same Access login as hn-daily
  would fetch each article's `og:image` server-side, cache it, and serve the image from our own origin, so the
  page could also sample its colour. Roughly 60 to 65% of stories have one. Screenshots for the rest would need
  Cloudflare's paid Browser Rendering.
- **Summaries on demand** and **read state shared across devices:** both would fit in the same Worker.
- **Smaller things:** a This week view (Algolia, free), marking the poster's own comments with jump-to-next,
  hosting on the Access site with swipe navigation and home-screen install.

## Testing notes

- A synthetic `keydown` dispatched on `document` has `document` as its target, which has no `.matches`; the key
  handler guards with `instanceof Element`.
- Saving the For you editor without opening it saves empty lists, since the textareas are only filled on open.
- To see NEW marks without waiting, write a fake `hn-live-snap` whose `last.at` is 3 hours old with a few ids
  removed from `last.ranks`, then reload.
- Check layout at a wide window and at 500 px: tiles must not overlap and the page must not scroll sideways. Rows
  have a minimum height rather than a fixed one, because fixed rows clipped long titles.

## License

MIT. See [LICENSE](LICENSE).
