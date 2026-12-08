# Source-Verified Code Status — October 27, 2026

> **Scope:** local source snapshot dated October 27, 2026, compared with the supplied wiki pages. Tests were not rerun, and the live GitHub Wiki was not checked.

## Release confirmed by code

`pyproject.toml` declares **`kristal-container` 1.0.0rc1**. The CLI (`src/kristal_container/cli.py`) and encrypted envelope implementation (`src/kristal_container/crypto.py`) are present, with accompanying security and round-trip tests. The implementation is a local, optionally encrypted/verifiable `.kristal` container, not a general server or a semantic validator of Kristal State authority.

## October 27 consolidation is not a new release

`docs/CONSOLIDATION_2026-10-27_FR.md` documents a **source-archive consolidation**: the two input archives shared 58 byte-identical files; there was **no application-code merge or new release generation**. It preserves the **1.0.0rc1** software baseline. Thus an October 27 documentation timestamp alone must not trigger a false version bump in wiki pages.

## Security and compatibility cautions

The README explicitly rules out claims of independent cryptographic audit, production-critical qualification or normative adoption by Kristal Framework. Native hardware/network providers, post-quantum support and threshold recovery are not part of the delivered scope. Local test files do not replace an independent cryptographic review.

## Source references

`README.md`, `pyproject.toml`, `docs/RELEASE.md`, `docs/CONSOLIDATION_2026-10-27_FR.md`, `src/kristal_container/cli.py`, `src/kristal_container/crypto.py`.
