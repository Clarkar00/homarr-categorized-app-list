# Categorized App List with Status Dots

App links grouped into categories, with Docker or HTTP status dots. Built for Homarr Custom Widgets.

**[Install from Homarr Workshop](https://homarr.dev/workshop/8y1z2nta8mutdx8)** · [Download the manifest](widget.json)

## Screenshots


### Dashboard example

![Homarr dashboard with categorized app cards](screenshots/dashboard.png)

### Automatic category columns

![Automatic category columns adapting the same widget from two columns at a narrow width to four columns at a wider width](screenshots/automatic-category-columns.png)

### Spread apps across

![A full-width widget with each category's apps side by side, up to 8 per row, and left-aligned category titles](screenshots/spread-apps-across.png)

### Status examples

![Categorized app cards demonstrating green, orange, red, and gray status dots](screenshots/status-examples.png)

*Illustrative apps and statuses, not live observations. See the status table below for the exact behavior.*

### Setup

![Generic setup illustration showing a Radarr description tag and example grouped cards](screenshots/setup.png)

*Tag app descriptions to control grouping and order.*

## Requirements

- Homarr 2.0+ with Custom Widgets support.
- An admin API token for your Homarr instance.
- Docker configured in Homarr for container status. If container status is unavailable, the widget can fall back to HTTP checks.
- A Homarr URL reachable **from the Homarr server**, not just your browser. Do not use `localhost`.

The widget uses Homarr's internal tRPC routes as well as `/api/apps`. Those routes can change between Homarr versions; compatibility with every future version is not guaranteed.

## Install

1. Install from Workshop, or download `widget.json` and open **Management → Custom Widgets → Import** in Homarr.
2. Create an API token under **Management → Tools → AI & MCP → Authentication → Create API token**. Copy it immediately; it is only shown once.
3. Add the token to the widget's source credentials under the **ApiKey** header. Never paste it into the manifest or commit it to git.
4. Change the default API source from `https://homarr.example.com` to your real Homarr URL. The example address is a placeholder and will not work as-is.
5. Set app descriptions to `NN-CATEGORY-NN`, then place the widget on your board.

For example:

| App | Description | Result |
| --- | --- | --- |
| Radarr | `02-MEDIA-01` | MEDIA group, first app |
| Sonarr | `02-MEDIA-02` | MEDIA group, second app |
| Docs | `03-TOOLS-01` | TOOLS group, first app |

The first number controls category order; the text is the category label; the final number controls order within the category. Category labels are matched ignoring letter case and surrounding spaces, so `02-Media-01` and `02-MEDIA-02` land in the same group.

## Options

| Option | Default | What it does |
| --- | --- | --- |
| Categories to show | All categories | Select a range, odd categories, or even categories. Use multiple widget instances to split the list into columns. |
| Custom categories | Empty | Type the category numbers to show, e.g. `2` or `1,4,7-9`. Overrides Categories to show. Commas, spaces and semicolons all work as separators. Blank or unrecognized text uses the dropdown. |
| Show status dots | On | Turn off for a plain app list: no dots on any app, and no HTTP checks. |
| HTTP check for apps without a container | On | Uses Homarr's ping URL, or the app link, for apps without a matching container. |
| Show apps without a category | Off | Adds untagged apps to an Other group. Other ignores the category filter, so enable it in only one instance when splitting columns. |
| Container name overrides | Empty | Comma-separated `app=container` pairs, e.g. `immich=immich-server`. Matching ignores case, spaces, and punctuation. |
| Fuzzy container matching | Off | Allows partial matches. Can pick the wrong container; explicit overrides are safer. Adds work per app, so on larger setups (about 40+ apps) it can hit Homarr's template limit. |
| Category columns | 1 | Manual mode: up to 6 columns. Empty columns are dropped, so you never get more columns than categories. Ignored when Automatic category columns is on. |
| Save space | Off | Manual mode: with 2+ columns, assigns each category to the column with the lowest estimated height (header plus app count). Category order across columns can change. |
| Automatic category columns | Off | Fits category columns to the widget's width as you resize it, with up to 6 columns. Keeps categories together and uses browser-balanced flow instead of manual placement. |
| Spread apps across | Off | Lays out each category's apps side by side, as many per row as the width allows (about 150px each). Category titles are left-aligned and long names wrap. Works best with Category columns at 1 and Automatic category columns off. |
| Apps per row (across) | Auto | How many apps go side by side when Spread apps across is on. For 6 across, pick 6; Category columns doesn't change this. Auto fits as many as the width allows and wraps long names. 2 to 6 gives equal cards, sized and spaced like the same number of Category columns, with names kept to one line. Apps fill left to right, then the next row. |

Automatic category columns is opt-in, so existing layouts stay the same. It aims for about 200px per column, but a narrow widget can use a narrower single column. Categories read down each column, then across. This is not masonry; a large category can leave whitespace. Turn Auto off to use manual Category columns and Save space again.

### After updating

When a revision adds an option, a tile you already have may show "Error - Check logs" while the board is in edit mode. The normal board is not affected. Open that tile's settings and save once to clear it. Homarr's edit-mode preview does not fill in defaults for newly added options, so this cannot be fixed in the widget.

An update also replaces any choices you added to Categories to show yourself. Use Custom categories instead.

## Status dots

| Source | Condition | Color |
| --- | --- | --- |
| Docker | Running | Green |
| Docker | Exited or dead | Red |
| Docker | Other state | Orange |
| HTTP | 2xx, 3xx, 401, or 403 | Green |
| HTTP | 502–504 or an invalid/missing status code in a returned result | Red |
| HTTP | Other 4xx or 5xx | Orange |
| HTTP | Checking | Gray |

To hide every dot, turn off **Show status dots**.

Hover a dot for details. HTTP green means reachable, not necessarily healthy or authenticated; a running container is not proof that its application is healthy.

App cards remain outside the HTTP request callback. A request-level batch failure uses Homarr's built-in error UI within the dot area, rather than a returned HTTP-code dot.

## Styling and hover effect

App tiles are standard Homarr cards, so they follow your board's opacity, theme colors and any custom CSS that targets cards.

Homarr's widget sandbox does not allow hover styles, so there is no built-in hover animation. Each tile has a `data-catlist-tile` attribute you can target from **Board settings > Custom CSS**. For example:

```css
[data-catlist-tile]:hover > .mantine-Card-root {
  transform: translateY(-2px);
  border-color: var(--mantine-primary-color-filled);
}
```

The tiles already have a short transition, so this animates smoothly.

## Requests and limits

- Loads the app list from `/api/apps` and Docker state from `/api/trpc/docker.getContainers`.
- HTTP fallback uses Homarr's internal `widget.app.ping` procedure in one variable-length batch, cached for 60 seconds. Homarr's native app ping uses HEAD, so a service that rejects HEAD may show an error even when its page opens.
- At most **24 unmatched apps per widget instance** receive HTTP checks; additional unmatched apps have no HTTP dot, and a note under the list says how many were not checked. Disabling fallback leaves unmatched apps without dots.
- With Show status dots off, no HTTP checks run. The Docker list is still requested, because a widget option can't stop it, but it isn't used and the list doesn't wait for it.
- If Docker status fails, a note is shown and HTTP fallback may check unmatched apps, subject to the same cap.
- Caching is not the board refresh interval. Multiple widget instances can increase request volume.
- Requests run through Homarr; this manifest contains no external telemetry endpoint.
- Homarr limits how much work a widget template can do per render. Tested comfortably at about 50 apps with fuzzy matching off and about 40 with it on; much bigger lists can show a template-limit error. Splitting categories across several widget instances keeps each one smaller.

## Privacy

The public manifest has a generic source URL and empty container overrides. Configure credentials in Homarr, not in `widget.json`.

Keep private exports and mappings outside the repository, or in ignored `private/`, `local/`, or `*.local.json` files. A private branch in a public repository is **not** private. Ignore rules do not remove files already tracked by git, and deleting a secret from a later commit does not erase it from history.

Before publishing, inspect staged files, screenshots, and the complete git history for secrets, internal addresses, private app names, and mappings. Automated checks are a guardrail, not a complete secret scanner.

## Development and releases

This repo starts with the exact public source from **Workshop revision 17**; no widget code was changed for the initial import. See [CHANGELOG.md](CHANGELOG.md) and [the import provenance](PROVENANCE.md).

1. Edit the public `widget.json`; keep personal configuration separate.
2. Run `python3 scripts/check_public.py` (also run by GitHub Actions).
3. Import into a test definition/board and use Homarr's fresh preview validation. Exercise loading, errors, empty lists, Docker-unavailable fallback, both themes, and your relevant options before touching a live instance.
4. Check a clean install and an upgrade from the previous revision. Static checks alone do not validate JSX or prove runtime compatibility.
5. Update the changelog, review the complete diff, and commit.
6. Publish to Workshop after review, read back its saved source, and compare it with the committed manifest. Tag the matching commit `workshop-rN`.

GitHub is the source history and feedback channel; Workshop remains the installation/discovery page. Nothing here automatically deploys to Homarr or publishes Workshop revisions.

## Credits

The category columns and save-space layout in revision 18, the native tile styling and hover hook in revision 19, and the automatic layout in revision 20 came from [@Lefky](https://github.com/Lefky)'s suggestions in [#1](https://github.com/Clarkar00/homarr-categorized-app-list/issues/1).

Custom categories and Spread apps across in revision 24, and Apps per row in revision 25, came from [@PureLoneWolf](https://github.com/PureLoneWolf)'s suggestions on the [Workshop page](https://homarr.dev/workshop/8y1z2nta8mutdx8).

## Feedback and license

Issues and pull requests are welcome. Include your Homarr version, a redacted error, and steps to reproduce. Do not post API tokens, private URLs, or unredacted exports.

[MIT License](LICENSE).
