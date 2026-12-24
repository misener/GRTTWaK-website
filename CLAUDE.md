# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

The Jekyll website for *Grownups Read Things They Wrote as Kids* (GRTTWaK): a live show and podcast, served at grownupsreadthingstheywroteaskids.com (see `CNAME`). It is built on the Hyde/Poole theme. `Readme.md` is Hyde's stock README, not documentation for this site.

## Build, serve and deploy

Needs Ruby 3.4; macOS's system Ruby is too old. `.ruby-version` matches the version preinstalled in Cloudflare's build image, because any other version adds several minutes of compiling to each deploy.

```sh
bundle install
bundle exec jekyll serve      # local preview at http://localhost:4000
bundle exec jekyll build      # writes to _site/ (gitignored)
```

There are no tests or linters.

The site is hosted on Cloudflare as an assets-only Worker (Workers Static Assets, not Pages). `wrangler.jsonc` configures it, including the custom domain. **Every push to `production` deploys the live site** through Workers Builds, which runs `bundle exec jekyll build` and `npx wrangler@4 deploy`. The Worker is `grttwak-website`, in the GRTTWaK Cloudflare account (not the Bumper one).

- Jekyll copies root files that don't start with `_` or `.` into `_site/`, so they get published. Add anything that isn't part of the site to `exclude` in `_config.yml`.
- `_redirects` holds Cloudflare redirect rules. It only reaches `_site/` because `_config.yml` lists it under `include`.
- Cloudflare rejects assets over 25 MiB. The CBC MP3s in `mp3/cbc/` are over that, so they are excluded from the build and served from the R2 bucket `grttwak-media` at `media.grownupsreadthingstheywroteaskids.com/cbc/`. `_redirects` keeps their old URLs working.

## Branches

`production` is the default and only branch. Pushing to it deploys the live site.

## How content is wired

- **Episodes** live in `_posts/` (2015–2019, episodes 201–626). Their front matter holds `number`, `quote` (used as the title), `city`, a `/episode/N/` permalink, and player IDs. Posts don't set a layout. The catch-all default in `_config.yml` gives every file the `episode` layout, so any new page without an explicit `layout:` renders as an episode.
- **Players** are Spotify embeds from `_includes/spotify_player.html`, used by `_layouts/episode.html`, `podcast/index.html` and `index.md` (whole show). Each post needs a `spotify_episode_id`. The podcast is hosted on Spotify for Creators. To find an ID, take the `e…` code that ends the episode's `<link>` in the RSS feed (https://feeds.grownupsreadthingstheywroteaskids.com/podcast) and open `https://creators.spotify.com/pod/profile/dan30/embed/episodes/<code>`, which redirects to `open.spotify.com/embed/episode/<id>`.
- Simplecast, Megaphone, ART19 and SoundCloud IDs in front matter are from earlier hosts. Nothing uses them.
- **Podcast archive** at `/podcast/` uses `jekyll-paginate` (5 per page, `/podcast/pageN/`). It only shows posts in the `episodes` category.
- **Events** come from three sources:
  - The `events_upcoming` collection is rendered at `/event/:slug/` with the `event` layout and Tito ticketing widgets.
  - The `events_past` collection is not rendered as pages. It is only listed on `events.md`.
  - `_data/events.yml` holds older events back to 2007. Its `past[].showtimes[].podcast_episode` + `youtube` fields embed a video on the matching episode page.
  - Event files use `show_date`, `venue{name,city,…}`, `tito_event` and `showtimes[].releases`. To retire an event, move it from `_events_upcoming/` to `_events_past/`. `_events_pending/` holds drafts.
  - `_events_upcoming/` and `_events_pending/` are currently empty, so git doesn't track them and a fresh clone won't have them.
  - In `_layouts/event.html`, the `soldout` branch has a Tito widget hard-coded to `grttwak/vancouver-2018-june`. Fix that before marking a showtime as sold out.
- **Legacy URLs** are kept working with `redirect_from` lists in front matter (e.g. `events.md`, `podcast/index.html`). Preserve these when editing.
- `_data/cbc-episodes.yml` lists the 2014 CBC radio episodes, with MP3s under `mp3/cbc/`.
- **Styles** are plain CSS in `public/css/` (`poole.css`, `hyde.css`, `syntax.css`). `css/main.scss` and `_sass/` still compile, but no page links to the result, so edits there have no effect.
- Analytics are Cloudflare Web Analytics. Cloudflare adds the script to pages as it serves them, so there's nothing in this repo and it doesn't show up in local previews or plain `curl` requests.
- Site-wide `<head>` (fonts, Tito, social tags) lives in `_includes/head.html`. The sidebar nav is hard-coded in `_includes/sidebar.html`.
