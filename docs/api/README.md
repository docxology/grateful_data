# Local data interfaces

Use this guide for a bundled dataset, a reconciled snapshot, or a published
file schema. The [offline replay guide](../README.md#offline-replay) shows
how to select a dataset tier in the project CLI.

## Choose a local input

[`resolve_seed_dir(tier=None)`](../../src/tier.py) returns the local
`data/seed` or `data/archival` directory. An omitted argument uses
`GRATEFUL_DATA_TIER` with a default of `seed`. An unknown tier raises
`ValueError`, and a missing archival directory raises `FileNotFoundError`.

[`load_seed_compendium(seed_dir=None, *, enforce_honesty=True)`](../../src/seed.py)
loads the local JSON bundle. Supply a directory for a controlled fixture.
Omitting it delegates directory selection to the tier resolver. The
[`Compendium`](../../src/integration/reconcile.py) holds tuples of
reconciled records. Its `show_by_slug`, `song_by_slug`, and
`venue_by_slug` properties return lookup mappings. The
[entity definitions](../../src/models.py) own field constraints.

## Choose a file format

| Consumer | Contract |
| --- | --- |
| Tabular analysis | [`export_all(comp, out_dir, geo=None)`](../../src/export.py) writes category CSV files to the output directory and returns a dictionary of names and paths. |
| One JSON input | `compendium_full.json` has a `records` mapping of category arrays and a matching `counts` mapping of row counts. |
| Source attribution | [`write_provenance(compendium, out_dir)`](../../src/provenance.py) writes aggregate CSV/JSON and per-entity CSV sidecars. The function returns the aggregate CSV and JSON paths. |

The provenance JSON envelope uses schema `grateful-data-provenance-v1`
and has `record_count`, `entity_type_counts`, and `records`.
Each row contains `entity_type`, `key`, `source_keys`, `confidence`,
`notes`, and `metadata`. JSON stores source keys as a list and metadata
as an object. The CSV representation uses semicolon-separated source
keys and a JSON-encoded metadata cell.

For publication paths and snapshot scope, use the
[artifact guide](../artifacts.md) alongside the file schema.
