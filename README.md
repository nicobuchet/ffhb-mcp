# FFHB MCP

TypeScript MCP server for helping AI agents fetch, index, and search content from the FFHandball website.

## Architecture

- `src/index.ts`: stdio entrypoint for local MCP clients.
- `src/mcp/`: MCP server creation plus tool/resource registration.
- `src/config/`: environment-driven runtime configuration.
- `src/ffhb/`: FFHandball website client and HTML parsing.
- `src/indexing/`: page indexing and search use cases.
- `src/storage/`: persistence implementations for indexed pages.
- `src/domain/`: shared domain types and URL policy.
- `data/index/`: default local JSON index location.
- `data/cache/`: reserved for future HTTP/page cache implementations.

## MCP reference

MCP clients launch the server locally and communicate over standard input and
output (stdio). The server exposes no HTTP routes. See [Setup](#setup) for the
launch command.

### Tools

Discover tools with `tools/list` and invoke them with `tools/call`. Each
successful call returns a JSON object in `structuredContent` and the same JSON
as text in `content`. String arguments must be nonempty unless a longer
minimum is specified. URL arguments are subject to the configured URL policy.

| Tool | Required arguments | Optional arguments and defaults | Response |
| --- | --- | --- | --- |
| `ffhb_list_seasons` | None | None | `seasons` with live season URLs and available competition types, plus `warnings`. |
| `ffhb_list_regions` | None | `seasonUrl` from the season list. Defaults to the live current season. | Resolved `seasonUrl`, organizing leagues in `regions`, and `warnings`. |
| `ffhb_list_departments` | None | `seasonUrl` from the season list. Defaults to the live current season. | Resolved `seasonUrl`, organizing committees in `departments`, and `warnings`. |
| `ffhb_search_competitions` | None | `query` (omit for no text filter), `seasonUrl` (defaults to the territory's season or the live current season), `competitionType` (a label from season navigation, defaults to the territory's type or all available types), `territoryUrl` (omit to search all applicable territories), and integer `limit` (1–50, default 10). | `query`, resolved `filters`, competition `results` with canonical URLs, `complete`, and `warnings`. |
| `ffhb_get_competition` | `competitionUrl` | None | `competition` metadata including its region or department when available, `phases` with URLs, and `warnings`. |
| `ffhb_list_poules` | `competitionUrl` | `phaseUrl` from the competition details. Defaults to all poules in the competition. | `competition`, resolved `filters`, `poules` with URLs, and `warnings`. |
| `ffhb_list_journees` | `pouleUrl` | None | `competition`, `poule`, resolved `filters`, `journees` (matchdays) with URLs, and `warnings`. |
| `ffhb_get_standings` | `pouleUrl` | None | `competition`, `poule`, resolved `filters`, normalized `standings`, and `warnings`. |
| `ffhb_list_matches` | `pouleUrl` | `journeeUrl` from the poule's journee list. Defaults to all listed journees for the poule. | `competition`, `poule`, resolved `filters`, `matches` with URLs, and `warnings`. |
| `ffhb_get_match` | `matchUrl` | None | Public match details from the match sheet PDF when available, with HTML as fallback. Includes teams, players, staff, source URLs, and warnings. |
| `ffhb_fetch_page` | `url` (absolute or relative) | None | Compact page summary. The page is fetched and parsed without storing it. |
| `ffhb_index_url` | None | `url` (absolute or relative, defaults to `FFHB_BASE_URL`, which defaults to `https://www.ffhandball.fr`), and integer `maxLinkedPages` (0–25, default 0). | Persists the requested page and optionally pages from its direct same-site links. Returns `indexedCount` and compact summaries in `pages`. |
| `ffhb_search_index` | `query` (at least two characters) | Integer `limit` (1–20, default 5). | `query` and local index `hits` with URL, title, score, and snippets. |

Compact page summaries include `url`, `title`, `fetchedAt`, `source`,
`textPreview` (up to 1,200 characters), and `linkCount`.

Both `players` and `staff` in match details are grouped as
`{ "home": [...], "away": [...] }`, with empty arrays for sides without entries.
Entries retain their `teamSide` fields and player IDs where available.
Player entries use `firstName` for the given name and `lastName` for the family
name. HTML name fields take precedence over display labels. PDF names are split
using FFHB's uppercase-family-name convention. If a display name has no reliable
split, it is preserved in `firstName` and `lastName` is empty. Search includes
both fields.

### Resources

Read resources with `resources/read`. The response contains an
`application/json` content item with the JSON in its `text` field.

- `ffhb://index/stats` appears in `resources/list`. It returns `pageCount` and
  `lastUpdatedAt` (null when the index is empty).
- `ffhb://page/{encodedUrl}` appears in `resources/templates/list`. The template
  has no listing callback, so individual indexed pages do not appear in
  `resources/list`. Encode the entire indexed page URL as one URI component,
  for example with JavaScript's `encodeURIComponent(url)`. For
  `https://www.ffhandball.fr/competitions/`, read
  `ffhb://page/https%3A%2F%2Fwww.ffhandball.fr%2Fcompetitions%2F`. The server
  decodes the component and looks up that URL in the local index. The response
  contains the indexed page's full text, links, and metadata. If the page is
  missing, the JSON is `{"error":"Page is not indexed","url":"<decoded URL>"}`.

### Prompt

Discover `ffhb-research-plan` with `prompts/list` and retrieve it with
`prompts/get`. Pass `topic` as a required string of at least two characters.
The prompt returns a user message that directs the client to search the local
index, index a relevant FFHandball page if results are missing or stale, and
cite page URLs in the answer.

### Example from seasons to matches

Use each returned `url` as-is in the next call. The placeholders below refer
to values from the preceding results.

1. Call `ffhb_list_seasons` with `{}` and pick a season from `seasons`.
2. Call `ffhb_search_competitions` with `{"seasonUrl":"<season url>"}` and pick
   a competition from `results`.
3. Call `ffhb_get_competition` with `{"competitionUrl":"<competition url>"}`
   to inspect its phases.
4. Call `ffhb_list_poules` with
   `{"competitionUrl":"<competition url>","phaseUrl":"<phase url>"}` and pick a
   poule from `poules`. Omit `phaseUrl` to include all phases.
5. Call `ffhb_list_journees` with `{"pouleUrl":"<poule url>"}` and pick a
   journee from `journees`.
6. Call `ffhb_list_matches` with `{"pouleUrl":"<poule url>","journeeUrl":"<journee url>"}`
   and pick a match from `matches`.
7. Call `ffhb_get_match` with `{"matchUrl":"<match url>"}` for the match sheet details.

### Regions, departments, and seasons

Both territory list tools accept an optional `seasonUrl` from `ffhb_list_seasons`.
They return the resolved `seasonUrl`, a `regions` or `departments` array, and
`warnings`. Each territory has `id`, `label`, `url`, `parentUrl`, `seasonUrl`,
`competitionType`, and `externalId`. Its canonical navigation URL is its `id`;
`externalId` identifies the FFHandball organizing structure.

Pass a territory's `url` as `territoryUrl` to `ffhb_search_competitions` to search
within it. Without a territory filter, search visits all territories for the
selected competition types in that season. Regional results include a `region`
reference; departmental results include a `department` reference. Competition
details expose the same references without requiring a prior search. Departmental
competitions do not additionally expose their department's parent region. If
ownership is missing from a competition page, its reference is omitted with a
warning.

An explicit `seasonUrl` takes precedence and must match the season in any
`territoryUrl`. When omitted, search inherits the territory URL's season. With
neither input, search and territory discovery use FFHandball's live current season.
The resolved season is returned in list responses and search `filters.seasonUrl`.
Contradictory season or competition-type inputs are errors. Historical requests
always use historical territory lists; unavailable data never triggers a fallback
to another season.

For example, list regions with `ffhb_list_regions` using
`{"seasonUrl":"https://www.ffhandball.fr/competitions/saison-2025-2026-21/"}`,
then search with `{"territoryUrl":"<url returned by that list>"}`. The search
remains in 2025–26 even when FFHandball's current season changes. Territory URLs
contain an `o-` prefix and are distinct from the competition URLs returned by search.

Search returns `complete: false` when an individual territory cannot be fetched or
interpreted, retaining results from other territories and warnings naming the
failed territory and URL. A failure to establish the season or its territory list
is an error. `complete: true` means all requested sources were covered; `limit`
still caps the number of returned competitions. Broad searches can therefore take
longer than searches restricted to one territory.

## Setup

Requires Node.js 24.12.0 or newer within the Node.js 24 release line, with npm.

```bash
npm ci
npm run build
```

Run as a local stdio MCP server:

```bash
npm run dev
```

For MCP clients that accept a command, use:

```bash
node /absolute/path/to/ffhb-mcp/dist/src/index.js
```

## Configuration

Copy `.env.example` values into your MCP client environment as needed:

- `FFHB_BASE_URL`: default FFHandball base URL.
- `FFHB_ALLOWED_HOSTS`: comma-separated host allowlist.
- `FFHB_USER_AGENT`: HTTP user agent used by the fetch client.
- `FFHB_REQUEST_TIMEOUT_MS`: request timeout.
- `FFHB_INDEX_PATH`: JSON file used by the local index store.

## Development

```bash
npm run test
```

The first implementation intentionally uses a JSON-file store. That keeps the MCP usable immediately while leaving a clear boundary for replacing storage with SQLite, Meilisearch, Typesense, or another search backend later.

## Packaging

The npm package is named `@nicobuchet/ffhb-mcp` and exposes the `ffhb-mcp`
executable. Run `npm pack` to create a local package archive. The `prepack` hook
builds the application automatically; the archive includes `dist/src`, package
metadata, the MIT licence, and this README. Tests, fixtures, and local index data
are excluded.

## Licence

[MIT](LICENSE).
