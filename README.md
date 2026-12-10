# Risk register

**[▶ Open the viewer](https://aaronp.github.io/risk-register/)** ·
[Acme example](https://aaronp.github.io/risk-register/?src=examples/acme-risks/risks.md)

A static viewer for risk registers kept as markdown elsewhere. This repo is
only the presentation; the content lives in its own repo (see
[Publishing your own register](#publishing-your-own-register)) and is pointed
at with query parameters.

## Adding it to your project

From your project's root (Bun shown; `npm i -D`, `npm pkg set` and `npm run` work the same):

```sh
bun add -d @pritzlaff/risk-register
bun pm pkg set scripts.risks="risk-register docs/risks/risks.md"
mkdir -p docs/risks
cat > docs/risks/risks.md <<'EOF'
---
register: My app risks
as_at: 2026-11-19
---

## R01 · Payment provider fails
- impact: 4
- likelihood: 2
- target: 4x1
- appetite: 6
- category: Operations
- driver: Priya (Ops lead)
- approver: Tom (CTO)
- related: O01

Our only payment provider has a long outage or goes under.

### Controls
| Control | Type | Effectiveness |
|---|---|---|
| Second provider on standby | Preventive | Partial |

## O01 · Partner bundle
- value: 4
- effort: 2
- realisation: 2027-03-01

Bundle with a partner's onboarding to reach their users.
EOF
bun run risks    # opens it on localhost
```

**File → Save** writes your edits back to `docs/risks/risks.md`; commit it like any other source. An entry
needs only a `##` title and its two scores (`impact`/`likelihood` for a risk, `value`/`effort` for an
opportunity). The full format is in **[spec.md](spec.md)**, also published at <https://aaronp.github.io/risk-register/spec.md> and shipped in the package as `node_modules/@pritzlaff/risk-register/spec.md`, so people and agents working in your repo can read the version they run.

`risk-register card docs/risks/risks.md` and `risk-register badge docs/risks/risks.md` write `card.json`
and `badge.svg` beside it, for a dashboard or a README badge ([Card and badge](#card-and-badge)).
To publish it on GitHub Pages as well, copy `risks/index.html` and `.github/workflows/pages.yml` from
[examples/bun-app](examples/bun-app), which is this setup end to end with the file in `risks/`
(change that path in the workflow to match yours).
[aaronp/template](https://github.com/aaronp/template) is a project with this and its sibling tools (goals, architecture, decisions, risks, schedule, delivery) set up together behind one dashboard.

| Query | Shows |
|-------|-------|
| _(none)_ | Data → Form on a blank register, `untitled.md`, ready to fill in. |
| `?src=<url>` | The register on its own; Compare lets you pick a second source in the page. |
| `?ours=<url>&theirs=<url>` | The Compare view from A = ours to B = theirs. |
| `#data=<packed>` | A register carried in the link itself (File → Copy link): the markdown, deflated and base64url-encoded; `?name=` names it (default `risks.md`). |

Add any of these to preset the controls (unknown values are ignored):

| Query | Values |
|-------|--------|
| `theme` | `paper` (default), `slate`, `night`, `contrast` |
| `kind` | `risk` (default), `opportunity` |
| `page` | `register`, `data`, `card`; defaults to `data` with no source, else `register` |
| `view` | `matrix` (default), `distribution`, `balance`, `table`, `compare`, `trajectories`; opens `register` unless `page` says otherwise |

The address bar keeps up with these as you change them, so you can copy it to share the current view.

Two pickers at the top choose the sources: **B** is the register on view and
**A** is an optional baseline. Every view shows B, with changes measured from A;
with A set to None, Compare and Trajectories are hidden. Compare has a Summary layout (the change list) and side-by-side layouts (Butterfly, Twin matrices, Shift matrix).

URLs may be relative to the page or absolute. Sources on another host must
allow CORS — `https://raw.githubusercontent.com/<owner>/<repo>/<branch>/risks.md`
works for public repos; private repos won't.

## Format

The full format is in **[spec.md](spec.md)**. The minimum is a `##` heading
per entry with its two scores; front matter, ids, people, prose and tables are
all optional, and anything unrecognised is ignored:

    ## Supplier fails
    - impact: 4
    - likelihood: 2

    Our only supplier of X goes under.

`value`/`effort` instead of `impact`/`likelihood` makes it an opportunity.

Data → Form edits entries field by field; each change rewrites only that
entry's lines in the markdown (tables are edited in Data → Source).

`examples/acme-risks/` is a fictional register, laid out as a
standalone data repo; `examples/partenaire.md` is a second register to compare
it with, and `examples/minimal.md` is the smallest valid one.

**File** (top right) works on the register on view: New register…, Open…, Save (when it
can be written back: a file opened from disk in Chromium, or one served by `make dev` / the CLI),
Download, Copy link and Design card….
**Autosave** (in the File menu beside Save; on by default) writes each change back 1.5 s after
the last edit, and when the tab closes (served files only). Opening a file never rewrites it; a file
opened from disk is autosaved once a Save has granted write permission. Beside File, a status shows
Saved, Saving…, Unsaved (autosave off, or no write permission yet) or Not saved (the last write failed).

## Viewing locally

`make dev` serves the folder with Bun on http://localhost:8000 and prints the
example's URL; some browsers block the scripts over file://. **File → Save**
writes the `?src=` file back to disk (only existing `.md` files in the repo,
plus `.card.json` card settings beside them; loopback only). It also proxies
`/typesafe/*` to the TypeSafe API, which the page can't call directly (no CORS):
that's what Data → Form → Related → **Suggest** uses, with the Jev API key set
under the settings cog. Suggest only works when served this way.

An OpenRouter API key (also under the cog) adds a Suggest button to the form's
Details, Controls/Enablers and Evidence tabs' toolbars: better wording, new
rows, and web-searched sources (only links the search actually cited), shown
in a dialog where you add them one by one or all at once. The
model is a setting; the default `openrouter/auto` picks one that can answer in
JSON. Keys stay in this browser's localStorage.

## The `risk-register` CLI

```sh
bunx @pritzlaff/risk-register risks.md   # or npx; serves the viewer and that file, opens the browser
```

The file is re-read on each reload and **File → Save** writes it back. `PORT=8000` fixes the port;
`NO_OPEN=1` skips opening a browser. [examples/bun-app](examples/bun-app) is a Bun project using it as a
dev dependency (`bun run risks`), with a Pages workflow that publishes its register, badge and card.

### Card and badge

```sh
risk-register card risks.md [out-dir]    # → card.json: open entries per score band, as data
risk-register badge risks.md [out-dir]   # → badge.svg: drawn from the same card
risk-register card risks.md --kind opportunity    # → card-opportunity.json (badge: badge-opportunity.svg)
```

`card.json` uses the same tool-neutral format as the adr project (title, status pill, big number,
legend with counts, source link). The status is "N outside appetite", else "N critical", else
"Within appetite". What it says (title, risks or opportunities, labels, colours, which bands) comes from
an optional `risks.card.json` beside the markdown: design it with **File → Design card…**
(`?page=card`), which previews both and saves or downloads the file. Links open the viewer at
`RR_HOST` (default `https://aaronp.github.io/risk-register/`) on `RR_SRC` (where your markdown is
published); set both as environment variables.

### Releasing

`make bump-patch` (or `bump-minor` / `bump-major`; commits and tags), then `make publish` (tests, then
`npm publish`). `make dist` packs the same thing into a local `.tgz`. `make test` runs `test/`.

## Hosting & external data

Served on GitHub Pages by `.github/workflows/pages.yml` on pushes to `main`
(Settings → Pages → Source: **GitHub Actions**; the `github-pages` environment
must allow `main`). `.md` files are served raw, without Jekyll.

Load any register with `?src=<url>` (absolute, or relative to the page), e.g.
`https://aaronp.github.io/risk-register/?src=examples/acme-risks/risks.md`.
The source must allow CORS (GitHub Pages and raw.githubusercontent.com do).

## Publishing your own register

Your register lives in its own data-only repo (`risks.md`, a
redirecting `index.html` and a Pages workflow); this repo stays the viewer.
Create an empty repo on GitHub, then either:

**A. Start from `examples/` in this repo**

```sh
git clone https://github.com/aaronp/risk-register.git
cd risk-register/examples/acme-risks
make clone REPO=you/your-risks    # or ./clone.sh to be prompted
```

This copies the example to `../your-risks` as a fresh repo on `main`, points
its README link at `https://you.github.io/your-risks/` and sets the `origin`
remote.

**B. Clone the standalone example**

```sh
git clone https://github.com/aaronp/risk-register-example.git your-risks
cd your-risks
git remote set-url origin git@github.com:you/your-risks.git
```

Then change the **View** link in its README to `https://you.github.io/your-risks/`.

Either way, edit `risks.md`, commit and `git push -u origin main`, then on
GitHub set Settings → Pages → Source: **GitHub Actions**. Your site at
`https://you.github.io/your-risks/` redirects here with `?src=` pointing at
your `risks.md`, passing on any other query params
(`https://you.github.io/your-risks/?page=data`).

## Files

- `index.html` — the page: an `<x-dc>` template, its logic class, and the loader
  that fetches the markdown before booting.
- `support.js`, `vendor/react*.js` — the runtime that renders the component.
- `dev.js` — the local server behind `make dev`: File → Save (PUT) and the TypeSafe proxy.
- `bin/risk-register.mjs` — the npm CLI: serve a file, or write `card.json` / `badge.svg` by running the page's own script in Node.
- `test/card.test.mjs` — card, badge and share-link checks (`make test`).
