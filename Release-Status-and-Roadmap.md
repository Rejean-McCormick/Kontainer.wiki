# Release Status and Roadmap

<!-- koa-wiki-source-review-20261223:topic -->
> **23 December 2026 source update.** The container packages bytes as a STORE/ZIP64 archive with integrity metadata, optional encryption and explicit trust; it is not semantic interpretation or a canon. [Source review — 23 December 2026](Etat-du-snapshot-2026-12-23).


## Snapshot rerun blocked — 2026-12-08

The offline attempt `PYTHONPATH=src python -m pytest -q` stopped during test collection: `nacl` (PyNaCl) and `hypothesis` were absent from the execution environment, resulting in five collection errors. No test result for this rerun is claimed. Install the declared runtime and development dependencies in a controlled environment and rerun. The dated October owner record below is not invalidated or independently reproduced.

> **December 7, 2026 update:** Kontainer 1.0.0rc1 provides local byte-integrity and optional encryption; the Branch 03 read-surface packaging interface is not semantic approval or a public release. See [Private Read Surface Packaging](Private-Read-Surface-Packaging). Dated evidence below retains its original scope.

## October 27, 2026 — source-verified update

The older sections below are retained for context; read the current code-backed checkpoint: [Source-verified code status — October 27, 2026](Code-Status-2026-10-27).

**The October 27 consolidation did not change the software release line: it remains kristal-container 1.0.0rc1, not a new implementation version.**


## Current baseline: 1.0.0rc1

The supplied distribution includes Python source, typed file-format schemas, installable wheel/sdist, documentation, an example open container, a test suite, and a CI workflow. Its **dated validation report (11 October 2026)** describes the following **locally recorded** outcomes:

| Validation item | Recorded result |
| --- | --- |
| Tests, including adversarial and property-based coverage | 62 passing |
| Branch coverage | 82% |
| Local execution environment | Linux x86-64; Python 3.12.14 |
| Ruff lint and formatting | Passed |
| Wheel and source distribution build | Passed |
| Isolated wheel install and CLI smoke workflows | Passed |
| Dependency advisory check for pinned runtime packages | No known advisories found at the dated check |
| Synthetic 64 MiB packaging/opening check | Passed |

These are **claims from the provided delivery record**, not an independently rerun audit in this wiki. They do not prove that all advertised target OS/Python combinations passed remote CI. No independent cryptographic audit, FIPS certification, or high-assurance qualification is claimed.

## Capabilities that are intentionally absent

- Native TPM secure-element or device binding.
- WebAuthn PRF / hardware factor provider with real-world platform qualification.
- Live managed KMS/HSM/Konfid issuance and policy enforcement.
- Post-quantum or hybrid ML-KEM recipient/recovery profile.
- Cryptographic threshold (e.g., 2-of-3) recovery.
- Offline revocation of old copies or already exported plaintext.
- Direct partial-decryption/random-access encryption index without full verification.
- Desktop GUI and OS file association.
- Normative ratification of container v1 by Kristal Framework.

These must not be toggled on with a label or assumed to work because a provider protocol exists in Python.

## Gates before sensitive production

1. Independent security review of key-slot composition, header authentication, cryptographic framing, key files and recovery.
2. Executed CI across actual target Python versions and OS/filesystem combinations, especially Windows/NTFS controls.
3. Multi-GiB/ZIP64, power-loss, interrupted-write, disk-full, and hostile input testing on deployment hardware.
4. Supply-chain verification: fresh vulnerability review, reviewed dependency lock/hashes and provenance appropriate to releases.
5. Explicit Framework adoption, compatibility vectors, and independent interoperability reader/writer tests.
6. Key-recovery exercises using actual owners, backup storage, hardware, and organizational policies.
7. Real provider integration qualification for any TPM, WebAuthn, or managed key operations before advertising them.
8. Repository owner decisions on licensing and a private vulnerability-reporting channel before public distribution.

## Future directions — not release promises

Where a demonstrated use case warrants it: qualified hardware-/identity-based key providers; enterprise authorization through separate KMS infrastructure; hybrid classical/post-quantum recipient paths protecting **all relevant unlock routes**; and a separately designed secure partial-access profile for very large archives. A blockchain is **not** a baseline dependency: it does not solve the primary threats of copying, key loss, or decrypted-content leakage.

## Upgrade and compatibility policy

A format or cryptography change should create a reviewed profile/version with explicit tests and migration. Do not silently accept unknown slots, drop recovery access, overwrite existing files, or confuse ciphertext rotation with semantic changes. Keep validated backups until the new path and recovery route are tested.

See [Security Model](Security-Model) and source `docs/VALIDATION.md` / `docs/RELEASE.md`.
