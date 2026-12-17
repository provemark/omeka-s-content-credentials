# Step 72 (M8.14): release 0.1.6

2026-12-17, at Maurice's go, after the verifier bump of M8.13 (`158d261`, CI 9 of 9 green). A
security release: the verifier in 0.1.5 and earlier has two cases of a wrong `Trusted` (step 71).

## What was published

- `f8c013c`, "Version 0.1.6": `config/module.ini` at 0.1.6, `CHANGELOG.md`'s "Unreleased" made
  "0.1.6 (2026-12-17)" with a summary. CI run 50008839370, 9 of 9 green, before the tag.
- The annotated tag `v0.1.6` on `f8c013c`.
- The GitHub release
  [`v0.1.6`](https://github.com/provemark/omeka-s-content-credentials/releases/tag/v0.1.6), not a
  draft and not a pre-release, with one asset, `ContentCredentials-0.1.6.zip`, SHA-256
  `0580a86378a4410bdd325ddb1792eb2f2c40343d8a8559ff30be54d4c09ecb04`, which the release text gives.
  The text recommends updating and names "Check all media" for media checked before.

## The zips (measured)

The zip the upgrade below was measured with was built from `f8c013c` (`1d589599…`); it carries
`version = "0.1.6"` and the verifier's `MultiAssetHashCheck.php`, new in 0.13.1. After the tag it was
built again from `v0.1.6` (`0580a863…`): `diff -r` of the two unpacked is empty, the hashes differ
because a build stamps the time into the zip. The released zip is the second one.
`gh release download v0.1.6` and an anonymous `curl -L` at 08:29:18 UTC: both `0580a863…`, the
anonymous one HTTP 200.

## The upgrade from 0.1.5 (measured)

In a clean Omeka S 4.2.1 on PHP 8.3: `tools/env/compose.release.yaml` as its own project,
`content-credentials-trial`, on `127.0.0.1:8090`, volumes removed before and after.

1. **Install 0.1.5.** The published zip, downloaded with `gh release download v0.1.5` (`5d0b8151…`,
   the hash of step 70), installed on the modules page (HTTP 302). Four uploads through the admin
   item form, all with verifier `0.11.0`:

   | Media | File | Verdict | Codes | Page reads |
   |---|---|---|---|---|
   | 2 | the Pixel photo | `Trusted` | | "Verified: trusted signer" |
   | 4 | the Amazon Titan PNG | `Valid` | | "Intact: signer not trusted / AI-generated (signed)" |
   | 6 | the verifier's `binding-kind/box-gathered.jpg` | `Valid` | | "Intact: signer not trusted" |
   | 8 | the verifier's `multi-asset/optional-missing.jpg` | `Invalid` | `["signingCredential.untrusted","assertion.dataHash.mismatch"]` | "Does not verify" |

2. **Upgrade.** The folder replaced with the 0.1.6 build, Upgrade on the modules page: HTTP 302, the
   stored version 0.1.6, the module active.
3. **After the upgrade.** `SELECT *` of the verdict and the evidence table byte-identical to before
   (`cmp`), and the four media pages read the same.
4. **New uploads**, with verifier `0.13.1`; the earlier rows were unchanged after them:
   - `box-gathered.jpg` (media 10): `Invalid`, `["signingCredential.untrusted","claim.hardBindings.missing"]`,
     "Does not verify". With a trusted signer this is one of the two wrong `Trusted`.
   - `optional-missing.jpg` (media 12): `Valid`, no codes, "Intact: signer not trusted".

The module has no `upgrade()` method: no table changes between 0.1.5 and 0.1.6.

## The check (measured)

`tools/env/reset.sh`, then `composer check` on `f8c013c`, exit 0: spec-check (10 specs), Pint,
PHPStan, Deptrac (0 violations), unit 357, integration 152, release 24.

## Afterwards

The test and trial environments are down. omeka.org still offered 0.1.5 right after the
publication; it picks up a release that is not a draft by itself (step 66).
