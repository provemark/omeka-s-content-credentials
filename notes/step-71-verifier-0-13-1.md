# Step 71 (M8.13): c2pa-verifier 0.13.1

2026-12-17, at Maurice's request ("deze module moet een update omdat de verifier is vernieuwd"). The
module was at 0.11.0; nine releases followed, 0.11.1 to 0.13.1. `docs/maintenance.md` step 2 says
that a new minor is its own step: read its changelog for changes to verdicts, status codes and the
evidence format, and measure before deciding.

## What changed

- `composer.json` moves from `^0.11` to `^0.13.1`, and `composer.lock` from v0.11.0 to v0.13.1. The
  constraint names the patch, because 0.13.0 still has the two wrong `Trusted` below.
- No module code changes.
- `docs/adr/ADR-0002-dependencies.md`, `docs/maintenance.md`, the CHANGELOG (Unreleased) and
  `docs/milestones.md` (M8.13) follow.

## What the releases bring

From the verifier's CHANGELOG and `SECURITY.md`, read. Only what reaches a JPEG, PNG or WebP:

- **Two cases of a wrong `Trusted` fixed (0.13.1).** Under an update manifest, an older manifest's
  hash could answer for a nearer one that did not match (0.1.0 to 0.13.0). A box hash the signer
  lists only in `gathered_assertions` counted as the hard binding (0.11.0 to 0.13.0). Neither can be
  used without a trusted key. The module's releases up to 0.1.5 bundle an affected verifier.
- **An out-of-memory error fixed (0.13.1):** a URI of millions of slashes in a small file.
- **The multi-asset hash (0.13.1):** when the hash over the whole file fails, the signer's list of
  parts decides, as for a Pixel photo with its gain map. A file from which only an optional part was
  removed goes from `Invalid` to `Valid` or `Trusted`.
- **A time-stamp authority off the certificate profile (0.11.4)** makes the time-stamp untrusted, no
  longer the file `Invalid`.
- **Three rules of C2PA 2.5 (0.12.1),** two of which reach an image: the same chain under two header
  labels is one credential, and a redacted assertion kept as a zeroed placeholder is a redaction.
- **A second data box of unknown type (0.12.0)** under an icon's label makes the file `Invalid`.
- **Status codes on a refused or expired credential (0.11.5)** follow `c2patool` 0.29.0; no verdict
  changes. `ManifestEvidence::$signer` is null where the report does not trust the signer.

Not used by the module: ML-DSA (off by default), TIFF (the module checks JPEG, PNG and WebP only),
plain text and crJSON.

## Measured

- **The evidence format is unchanged.** `git diff v0.11.0 v0.13.1` is empty for
  `docs/evidence-format.md`, `src/Verifier/EvidenceDocument.php` and
  `src/Verifier/VerificationReport.php`.
- **Both versions under this module's bundled trust settings** (`TrustChoice::bundledJson()`,
  DigiCert off and on), each from its own vendor tree, at validation time 2026-12-17T12:00:00Z. The
  input was the module's C2PA fixtures and the verifier's JPEG, PNG, WebP and GIF fixtures at
  v0.13.1: 814 files, 1,628 runs per version, 0 exceptions. Each result went through
  `Verdict::fromReport()`, so what is compared is what the module stores.
  - The module's own fixtures: no verdict, code, signer, AI statement or evidence document changes
    (version string removed). Two reports (`toJson()`) differ, `amazon-20240925-titan-g1.png` and
    `c2pa-rs-ocsp.jpg` with DigiCert off; both stay `Invalid`.
  - Across all files, `Trusted` stays at 6 and no AI statement changes.
  - 26 files change verdict, the same 26 with DigiCert off and on, and all are the verifier's own
    probes:
    - 5 go from `Valid` to `Invalid`: four in `binding-kind/` (the two wrong `Trusted`) and
      `databox/databox-twin-unknown-uuid.png`;
    - 21 go from `Invalid` to `Valid`: 11 in `timestamp/`, 5 in `multi-asset/`, 3 in
      `binding-kind/`, `chain-constraints/x5chain-same-unprotected.png` and
      `redaction-uuid/zeroed.png`.
  - One further file changes its evidence but not its verdict: `cose/double-label.png`, `Invalid`,
    no longer names a signer.
- **`sh tools/env/reset.sh`, then `composer check`:** exit 0. That covers spec-check (10 specs),
  Pint, PHPStan, Deptrac (0 violations), unit 357, integration 152 and release 24. The release tests
  build the zip from the working tree, so with verifier 0.13.1.

## Reasoned

- **No module code changes.** The module has no `match` over `StatusCode`, and it constructs
  `new Verifier` without arguments, so the four new cases and the new last parameters do not reach it.
- **Stored entries keep their verdict and evidence.** Only a re-check records 0.13.1. An
  administrator who wants the fixed verifier's verdict on existing media uses "Check all media".
- **Releasing is Maurice's decision.** The wrong `Trusted` is the reason to do it without waiting for
  the quarterly check.

## Seen, not changed

`composer audit` names one advisory, in a development tool: `laravel/pint` (GHSA-x3fj-vxgr-g763,
medium, an arbitrary file write outside the project). It is not in the zip. Updating it is its own
step, as step 60 was.
