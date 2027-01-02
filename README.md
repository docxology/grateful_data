# The Music Never Stopped — Grateful Data Compendium

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.20482025.svg)](https://doi.org/10.5281/zenodo.20482025)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

The development version is **2027.01.02** (planned). Cite the
[published v1.0.0 manuscript](https://doi.org/10.5281/zenodo.20482026)
using [CITATION.cff](CITATION.cff). The [release](https://github.com/docxology/grateful_data/releases/tag/v1.0.0)
preserves the corresponding source. The DOI badge above covers all versions.

A modular, citation-bound data compendium for the Grateful Dead universe: shows,
songs, performances, lyrics metadata, personnel timelines, recordings, venues,
and reception — paired with a category-theoretic interpretation of the
performance graph. The manuscript now has an explicit source dossier spanning
official archives, community taping history, MIR setlist segmentation, and
transformational/category-theoretic music scholarship, plus checked historical
context for formation, sound-system engineering, liveness, Deadhead sociology,
and public recognition. The statistical layer now reports distribution shape,
concentration, fixed-seed bootstrap intervals, and explicitly labelled
exploratory repertoire structure instead of leaving those facts implicit in
the figures. A first-principles claim ledger now binds major manuscript claims
to hard constraints, assumptions, validation artifacts, and interpretation
limits. Every registered panel also declares its data source, statistic,
exclusion rule, claim class, screen-reader alt text, and plotted CSV/JSON rows
under `output/data/figures/`. The publication pass now adds sidecar
provenance, pointer-only external audio/lyric manifests, a static explorer
with related figure/provenance links, a peer-review dossier, and a strict
publication-output validator without changing the frozen entity schema or
promoting the project out of `working/`.

**Status:** Dual-tier compendium: **`data/seed/`** (83-show CI demonstrator,
pinned tests) and **`data/archival/`** (committed gdshowsdb snapshot, **3,341
ingested shows**; community literature estimates ~2,318 canonical concerts for
the full corpus). Ten **reference parsers** in `src/sources/` plus **`src/ingest/`**
online fetch/normalize paths (gdshowsdb + truckin-through-time gap-fill at
archival scale). Tests default to the seed tier — deterministic, network-free,
no mocks.

## Documentation

The [documentation index](docs/README.md) covers setup, corpus tiers, CLI
queries, outputs, and offline verification. The [publication guide](docs/rendering.md)
rebuilds and renders the [canonical manuscript](docs/manuscript/README.md)
from the checked-in archival snapshot. [CI](.github/workflows/tests.yml) runs
the documented seed test and coverage gate on pushes and pull requests.

## What's bundled vs scalable

| Tier | Path | Shows | Role |
| --- | --- | ---: | --- |
| Seed (CI) | `data/seed/` | 83 | Pinned tests, fast pipeline |
| Archival | `data/archival/` | 3,341 | gdshowsdb + truckin gap-fill + curated layers; 16.6k segue markers |

See the [archival source record](data/archival/README.md) for source attribution
and the [replay guide](docs/README.md#offline-replay) for local use.

| Layer | Seed | Archival (typical) | Scales by |
| --- | ---: | ---: | --- |
| Shows | 83 | 3,341 | gdshowsdb YAML + truckin SQLite + optional Setlist.fm |
| Songs | 88 | 645 | gdshowsdb + truckin + `sources/alex_allan` / whitegum |
| Performances | 341 | 40,757 | `performances.json` at archival tier (segue markers preserved) |
| Personnel | 14 | 14 (curated) | `sources/dead_net` + Wikipedia |
| Venues | 25 | 912 | derived from show ingestion |
| Recordings | 6 | 7,122 | Internet Archive LMA (`--archival-max`) |
| Reviews | 12 | 1,888 | maximinus corpus + curated exemplar |
| Citations | 26 | 139 | bibliography MD + `docs/manuscript/references.bib` |
| Lyric pointers | 25 | 548 | CMU index + curated overlay + dead.net URLs (no lyric text) |
| Full lyric text | **NOT bundled** | **NOT bundled** | pointers only |

The compendium is honest about what it contains. The seed supports test fixtures and demonstrations. The manuscript's corpus
results are derived from the committed archival tier.

## Architecture

```mermaid
graph TD
    A[sources/*] --> B[integration/reconcile]
    B --> C[Compendium]
    C --> D[analysis/*]
    C --> E[cattheory/*]
    D --> F[figures + reports]
    E --> F
    F --> G[figure CSV/JSON exports]
    F --> I[first-principles claim ledger]
    F --> J[sidecar provenance + peer-review dossier]
    G --> H[dashboard + manuscript variables + explorer]
    I --> H
    J --> H
```

See [AGENTS.md](AGENTS.md) for module-by-module documentation.
See the [backlog](docs/backlog.md) for planned improvements.

## Citations and Scholarship

`docs/manuscript/references.bib` carries both source-parser references and the
scholarly frame for the paper: UCSC and Internet Archive archival context,
dead.net and Wallace on taping/community curation, Dodd/Trist on lyric
annotation, MIR setlist segmentation, Brackett and Marshall on liveness and
tape-trading, Adams/Sardiello and Dodd/Weiner on Deadhead scholarship and
bibliographic scope, official Rock Hall/Recording Academy/Kennedy Center
recognition sources, and Lewin/NIST/Popoff-Andreatta for the music-theory and
category-theory framing. The integration layer is designed so each source
parser is independently testable on its bundled fixture and independently
swappable for an online fetcher.
