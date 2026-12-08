# COMPAS Mission Control

A single-page dashboard that lets a COMPAS maintainer answer, at a glance:

- **Is each package keeping up?** — maintenance health (last release, CI status, issue/PR backlog, staleness).
- **Where are we in the 3.x migration?** — which COMPAS-core version each package pins, which Python versions it supports, which host apps (Rhino/Grasshopper/Blender).
- **What still needs adoption across the board?** — a curated adoption matrix (new Scene API, MkDocs migration, dropping deprecated calls, …).
- **How does the ecosystem fit together?** — a layered dependency diagram, from `compas` at the base up to end-user applications.

It is the spiritual successor to the archived `compas-dev/compas_dashboard`. See [SPEC.md](SPEC.md) for the full design and data contract.

## How it works

A **static site built by a scheduled GitHub Action** — no server, no runtime cost, hosted on GitHub Pages.

```
collector (Python)                     frontend (Vite + Vue 3)
  reads  repos.yml + features.yml        fetches site/public/data.json
  calls  GitHub + package-registry APIs  renders adaptive views:
  parses Python and Node manifests /       Fleet · Ecosystem · Roadmap
         CI workflows
  writes site/public/data.json    ─────►  (a dumb renderer — no live API calls)
         + data-history/*.json

materials collector                     frontend Materials view
  reads materials.yml                     fetches site/public/materials.json
  fetches repository metadata only ────►  sorts sources by recent activity
```

The collector is the heart of the project; the frontend renders `data.json` and works by opening the built site with no backend. Data is at most ~24h stale; a "last updated" timestamp is shown in the UI.

## Repository layout

| Path | What |
|---|---|
| [`repos.yml`](repos.yml) | Curated list of tracked repositories (owner, category, tier, runtime, distributions). |
| [`materials.yml`](materials.yml) | Workshops, courses, projects, and historical references excluded from fleet metrics. |
| [`features.yml`](features.yml) | Adoption-matrix columns and their detection rules. |
| [`collector/`](collector/) | Python data collector (`python -m collector`). Stdlib `urllib` + `PyYAML` + `packaging`. |
| [`site/`](site/) | Vite + Vue 3 frontend. `site/public/data.json` is the committed sample and `site/public/roadmap.json` holds the editable release-roadmap. |
| [`data-history/`](data-history/) | Compact, versioned daily snapshots with per-feature adoption statuses. |
| `.github/workflows/` | Nightly ecosystem collection/deploy plus weekly lightweight material metadata refresh. |

## Local development

**Collector** (needs a GitHub token for reasonable rate limits):

```bash
python -m venv .venv && . .venv/bin/activate
pip install PyYAML packaging
python -m collector --root . --token "$(gh auth token)" --local-scan
```

This writes `site/public/data.json` and a dated snapshot in `data-history/`.

`--local-scan` fetches each repository's source tarball once and answers all
content and `code` checks from disk. It is what CI runs, and it is strongly
preferred: the GitHub code-search API it replaces is capped at 10 requests per
minute, which made a full run take over two hours and recorded rate-limit
failures as `unknown` cells. Add `--scan-dir DIR` to keep the extracted trees
between runs (they total ~2.5 GB), and `--scan-workers N` to tune the parallel
fetch (default 8). Omit the flag to fall back to the pure-API backend.
To refresh selected repositories without producing a partial history snapshot,
repeat `--repo` as needed:

```bash
python -m collector --root . --repo compas_pb_ts --no-history
```

Workshop and project metadata uses a separate lightweight pass. It performs one
repository-metadata request per entry and writes `site/public/materials.json`;
it does not collect CI, issues, releases, registries, adoption features, or
history:

```bash
python -m collector --root . --materials
```

**Frontend** (renders the committed `data.json`, no collection needed):

```bash
cd site
npm install
npm run dev      # http://localhost:5173
```

Views are deep-linkable: `#fleet`, `#ecosystem`, `#roadmap`, `#materials`, and `#<package>` opens a package detail page. The Materials view prioritizes recent activity and has its own category, type, owner, status, and text filters; it does not affect fleet totals.

## Configuration

- **Track a repo** — add an entry to [`repos.yml`](repos.yml) (deliberately curated, not auto-discovered). `owner` defaults to `compas-dev`; override per entry. `runtime` defaults to `python` and also accepts `node`. `tier` (`core` / `foundation` / `domain` / `apps` / `tooling`) defaults from `category` and drives the Ecosystem diagram.
- **Track workshop/project material** — add it to [`materials.yml`](materials.yml) with `kind: workshop`, `course`, `tutorial`, `project`, or `reference`, plus the same broad `category` used by fleet repositories. Materials are refreshed weekly and stay out of fleet health, adoption, ecosystem totals, and daily history.
- **Configure distributions** — existing Python projects can keep using `pypi: <name>`. Mixed-language projects use `distributions`, whose supported registries are `pypi`, `npm`, and `jsr`. Use `release_tag_prefix` when GitHub tags include a package-specific prefix.
- **Add an adoption check** — add a column to [`features.yml`](features.yml). `applies_to: [python]` or `[node]` keeps runtime-specific checks out of unrelated projects. Detection kinds: `pin`, `pin-upper-bound` (the dependency specifier caps the next major), `pin-admits` (the specifier can resolve to a given major), `python`, `file` (`any_of` / `none_of`), `readme` (snippet match in the repository README; linked-image Markdown also matches equivalent HTML), `code` (GitHub code search), `registry-match`, `conda` (published on conda-forge), `manual`.
- **Move the headline migration** — the KPI ribbon and fleet lanes track the feature marked `headline: true` (with an optional `short` label such as `3.x`). Move the flag to switch the dashboard to the next major.
- **Add a non-manifest dependency** — use `ecosystem_deps` in `repos.yml`. These explicit edges are combined with dependencies discovered from Python manifests or `package.json`.

For example, the TypeScript protobuf wrapper is configured as:

```yaml
- name: compas_pb_ts
  owner: gramaziokohler
  category: tooling
  runtime: node
  release_tag_prefix: compas-pb-ts-v
  distributions:
    - registry: npm
      name: "@gramaziokohler/compas-pb-ts"
    - registry: jsr
      name: "@gramaziokohler/compas-pb-ts"
  ecosystem_deps: [compas_pb]
```

## Deployment

The main GitHub Action runs nightly (and on push / manual dispatch): it runs the full ecosystem collector, commits the history snapshot, builds the site, and deploys to Pages. A separate weekly/manual workflow refreshes lightweight material metadata. Enable **Settings → Pages → Source: GitHub Actions**. Both workflows need only the default `GITHUB_TOKEN`.
