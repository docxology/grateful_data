# Versioning and releases

The planned development version is **2027.01.02**. Use calendar versions
(`YYYY.MM.DD` with an optional `.N` for a same-day revision). Match the
version in `pyproject.toml`, package `__version__` declarations, citation and
deposit metadata, the manuscript configuration and the planned changelog
heading. Python normalizes this version to `2027.1.2` in `uv.lock`.

The [v1.0.0 manuscript](https://doi.org/10.5281/zenodo.20482026) is the
preferred citation. Its publication date and DOI stay with the archived
edition. The [concept DOI](https://doi.org/10.5281/zenodo.20482025) covers
all versions. When using development sources, also record the commit.

Before release, run the [verification checks](../verification.md), rebuild
the [manuscript](../rendering.md) in a disposable checkout and review the
outputs. Add release notes under `docs/releases/` and date the changelog
entry upon release. Tag only with maintainer authorization. Preserve earlier
release tags, DOIs and archived reader files.
