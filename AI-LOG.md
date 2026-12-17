# AI log

This project is built with Claude Code (Anthropic), driven and reviewed by
Maurice van Loon. Every contribution the assistant produces is logged here,
newest at the bottom, in the same commit as the work it describes. What is
*measured* (a command was run) is kept apart from what is *reasoned* (a
conclusion from reading). Decisions are Maurice's; the assistant proposes.

The assistant is not listed as an author in commit metadata; this log and the
README are where the disclosure lives.

## 2026-11-03: Repository created, start-up decisions (M0.1)

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: read the local project brief and the sister-project files it names,
  walk the open decisions one at a time, then set up the repository.
- Produced: `.gitignore` (the local brief on the first line, `vendor/`,
  Docker overrides, tool caches, build output, editor files, and `*.key`
  unconditionally); this `AI-LOG.md`; `NOTES.md` with the six decisions
  below and the facts still to be measured. One commit, no remote.
- Read: `provemark/c2pa-verifier` README ("Use", "Public API"),
  `docs/trust-settings.md`, `docs/evidence-format.md`;
  `provemark/tracefern-image-check` `specs/TEMPLATE.md`, `NOTES.md` (the
  decisions and the first open items), `tools/build.sh`.
- Measured: the module list on `omeka.org/s/modules/` (189 modules, `curl`)
  has no module matching "C2PA", "Content Credentials", "provenance" or
  "Tracefern"; `gh search repos` finds no Omeka module for C2PA or Content
  Credentials; `gh api repos/<repo>/license` gives GPL-3.0 for
  `omeka/omeka-s`, `omeka-s-modules/FileSideload`, `CSVImport` and
  `Mapping`, CeCILL-2.1 for `Daniel-KM/Omeka-S-module-Common`; the omeka.org
  page "Register an add-on" states no licence requirement. Local tools:
  PHP 8.5.12, Composer 2.10.2, Docker 29.6.2 with its daemon running.
- Reasoned, not measured: that an Omeka module's namespace must equal its
  directory; the storage options of decision 3 (Omeka values editable, the
  media `data` column owned by the ingester); that the file store's API
  needs a local source path; that `evidenceToJson()` output is ASCII (read
  in `docs/evidence-format.md`).
- Decided by Maurice: (1) name "Content Credentials (C2PA)", module
  directory and namespace `ContentCredentials`; (2) licence
  GPL-3.0-or-later; (3) the verdict in a module-owned table (direction; ADR
  after measurement); (4) trust lists as Tracefern: the two C2PA lists
  bundled with their date, replaceable by the administrator, DigiCert
  Trusted Root G4 behind its own option, on by default, a warning when the
  copy is old, never fetched; (5) evidence in its own database table, one
  row per check, never updated, built in M5; (6) local until M0 is done,
  then a private GitHub repository; public and omeka.org only with
  Maurice's go.

## 2026-11-03: The plan, the licence, a README (M0.2)

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: M0.2 as proposed: `docs/milestones.md`, `LICENSE`, `README.md`,
  `CHANGELOG.md`.
- Produced: `docs/milestones.md` (M0 to M7 from the brief, still a draft
  for M1 to M7, and the M0 steps with their status); `LICENSE`, the GPL-3.0
  text from `gnu.org/licenses/gpl-3.0.txt` (SHA-256
  `3972dc97…36986`); `README.md` with the status and the disclosure of
  this log; `CHANGELOG.md`; in `NOTES.md` decision 2 the open point
  replaced by the measurement below.
- Measured: Omeka S's `LICENSE` (`gh api repos/omeka/omeka-s/contents/LICENSE`)
  differs from the gnu.org text only in four URLs; Omeka S's README says
  "version 3 (GPLv3)" without "or later"; `provemark/c2pa-verifier` is a
  public repository and on Packagist (HTTP 200), so the README's link to it
  holds.
- Reasoned, not measured: nothing new.
- Decided by Maurice: the M0 steps as proposed ("ok, begin met M0.2").

## 2026-11-03: The integration environment (M0.3)

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: M0.3 with an image of our own, built from the release zip.
- Produced: `docker/omeka/` (Dockerfile, entrypoint, a form-less install
  script), `compose.yaml`, `tools/env/up.sh`, `down.sh`, `reset.sh`;
  `notes/step-03-test-environment.md`; the M0.3 row in
  `docs/milestones.md`, an index of steps in `NOTES.md`, `CHANGELOG.md`.
- Read: in the Omeka S 4.2.1 release, `composer.json`,
  `Omeka\Stdlib\Environment`, `Omeka\Installation\Installer` and its tasks,
  `InstallController`, `Omeka\Mvc\Status`, `perform-job.php`,
  `config/local.config.php`; the verifier's `composer.json`.
- Measured: v4.2.1 is the latest release and its zip matches GitHub's
  SHA-256; the base image lacks only `pdo_mysql` and ImageMagick; a fresh
  environment installs in 7 s, the admin logs in (302 to `/admin`),
  `/admin/module` lists the mounted module as having an invalid
  `module.ini`, a second `up.sh` changes nothing; an admin address under
  `.test` makes the installer stop after the schema, which Omeka S then
  takes for installed. Details and commands in the step note.
- Reasoned, not measured: PHP 8.3 as the environment's version; that the
  pinned digests give the same images on amd64; that the unpinned Debian
  packages stay the same.
- Decided by Maurice: an image of our own from the release zip ("ok, eigen
  image").

## 2026-11-03: The PHP floor and the first dependencies (M0.4)

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: M0.4 as proposed: ADR-0001 the PHP floor, ADR-0002 the
  dependencies, then `composer.json`.
- Produced: `docs/adr/ADR-0001-php-floor.md` and
  `docs/adr/ADR-0002-dependencies.md`, both `proposed`; `composer.json`
  and `composer.lock`; `notes/step-04-dependencies.md`; the M0.4 row in
  `docs/milestones.md`, the index in `NOTES.md`, `CHANGELOG.md`.
- Read: the verifier's ADR-0001 (for the form) and `composer.json`;
  Tracefern's `composer.json`; Omeka S 4.2.1's `composer.lock`.
- Measured: the latest versions on Packagist; Pest 5 needs PHP 8.4, so
  Pest 4.7; `omeka/omeka-s` 4.2.1 cannot be required (it needs
  `omeka-s-themes/default dev-develop`); the five packages resolve on the
  8.3.0 platform and each starts on PHP 8.3, 8.4 and 8.5; Omeka S 4.2.1's
  locked packages exclude PHP 8.4 (4 of 81) and 8.5 (29 of 81), none
  excludes 8.3; the verifier runs in the integration container. Details in
  the step note.
- Reasoned, not measured: that Omeka S's autoloader and the module's
  `vendor/` coexist; that `module.ini` can state a PHP requirement; the
  composer package name.
- Decided by Maurice: to start M0.4 ("ok, begin met M0.4"). The two ADRs
  await his acceptance.

## 2026-11-03: ADR-0001 and ADR-0002 accepted

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: record the acceptance.
- Produced: both ADRs `accepted`, decided by Maurice van Loon; the M0.4
  row in `docs/milestones.md`.
- Decided by Maurice: ADR-0001 and ADR-0002 accepted as proposed; the
  composer package name `mauricevanloon/omeka-s-content-credentials` kept
  ("ok, ADR's aangenomen, naam is goed").

## 2026-11-03: The empty module skeleton (M0.5)

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: M0.5 as proposed: an empty skeleton; measure whether the
  namespace must equal the directory and that it installs and uninstalls
  cleanly.
- Produced: `config/module.ini`, `Module.php`, `config/module.config.php`,
  `src/.gitkeep`; `notes/step-05-module-skeleton.md`; the M0.5 row in
  `docs/milestones.md`, the index in `NOTES.md`, `CHANGELOG.md`.
- Read: in Omeka S 4.2.1, `ModuleManagerFactory`, `Module\Manager`,
  `AbstractModule`, `ModuleCannotInstallException`, the admin
  `ModuleController` and the module browse and uninstall-confirm views.
- Measured: the module is recognised, installs, deactivates, activates and
  uninstalls through the admin interface, leaving the database as before
  except for login sessions; admin and public pages answer 200 with it
  active; `Module.php` lints on PHP 8.1, 8.2 and 8.5; a probe module whose
  namespace differs from its directory fails to install with HTTP 500 and
  no row; 13 of the module's development packages are Omeka S runtime
  packages, several at another major version. Details in the step note.
- Reasoned, not measured: that the 500 is "class not found" (read from
  `getModuleObject()`); that loading the module's whole `vendor/` would
  break Omeka S; that the two autoload mappings agree; the behaviour on
  PHP 8.1 or 8.2.
- Decided by Maurice: to start M0.5 ("ok, ADR's aangenomen, naam is goed,
  begin met M0.5").

## 2026-11-03: The spec template and SPEC-000 as a draft (M0.6a)

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: M0.6: the spec template, SPEC-000 and `bin/spec-check.php`, tests
  first.
- Produced: `specs/TEMPLATE.md` (Tracefern's, with the Omeka S
  documentation and source, the Docker environment, the Laminas escaper and
  a status line under each open question); `specs/SPEC-000-spec-traceability.md`
  as `draft`: the verifier's SPEC-000 with its amendments 1 and 2 folded
  in as AC11 and AC12, and a new AC13 (one file per spec ID; filenames
  `SPEC-###-`). M0.6 split into 6a (this) and 6b (tests, script), because
  no code may be written while SPEC-000 is a draft.
- Read: the verifier's `specs/SPEC-000-spec-traceability.md` and
  `bin/spec-check.php` (v0.10.0); Tracefern's `specs/TEMPLATE.md`.
- Measured: with `php -r` on PHP 8.5.12, the verifier's filename pattern
  reads `SPEC-0071-x.md` as `SPEC-007`, and keying by ID keeps only the last
  of two files with the same ID.
- Reasoned, not measured: that the verifier's whole script, run on such a
  tree, would let the first file take part in nothing.
- Decided by Maurice: to start M0.6 ("ok, begin met M0.6"). SPEC-000
  awaits his approval.

## 2026-11-04: SPEC-000 implemented (M0.6b)

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: M0.6b after approving SPEC-000: tests first and seen red, then the
  script.
- Produced: SPEC-000 `approved` (Maurice van Loon, 2026-11-04) with a
  status line under its open question (its own AC12), then `implemented`
  with the Traceability filled; `tests/Unit/SpecCheckTest.php`; the
  verifier's fixture trees and two new ones; `bin/spec-check.php`;
  `tests/Pest.php`, `phpunit.xml`; scripts in `composer.json`;
  `notes/step-06-spec-check.md`; `docs/milestones.md`, `NOTES.md`,
  `CHANGELOG.md`.
- Read: the verifier's `tests/Unit/SpecCheckTest.php`, its fixture trees
  and `phpunit.xml`.
- Measured: red on a missing script, then 15 of 16 red on a stub, and AC10
  red with the check order reversed; green, 16 passed, on PHP 8.3, 8.4 and
  8.5; on a copy with SPEC-000 implemented and untraced, `composer check`
  stops at spec-check with exit 1 and Pest does not run. Details in the
  step note.
- Reasoned, not measured: that Pest never collects the fixture trees
  (inferred from the test count).
- Decided by Maurice: SPEC-000 approved ("ok, SPEC-000 goedgekeurd, begin
  met M0.6b").

## 2026-11-04: `composer check` (M0.7a)

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: M0.7: the rest of `composer check`.
- Produced: `pint.json`, `phpstan.neon`, `deptrac.yaml`,
  `tools/fetch-omeka.sh`, the `check` chain in `composer.json`; type and
  style fixes in `docker/omeka/install.php` (with `OMEKA_ROOT` in
  `compose.yaml`), `Module.php` and SPEC-000's AC10 test;
  `notes/step-07-composer-check.md`; `docs/milestones.md` (M0.7 split into
  7a and 7b, because the integration test needs SPEC-001 first),
  `NOTES.md`, `CHANGELOG.md`.
- Read: the verifier's and Tracefern's `pint.json`, `phpstan.neon` and
  `deptrac.yaml`, and the verifier's scripts; in the Omeka S release, the
  signatures of `Application::init()` and `Installer`.
- Measured: Pint's and PHPStan's findings and their fixes; that PHPStan
  knows Omeka S only through the scan (falsified without it); that the MVC
  application is Omeka's fork `omeka/sanimal-mvc`; that Deptrac with
  `--fail-on-uncovered` passes a class in no layer; `composer check` green;
  the environment and the module's lifecycle again after the changes.
  Details in the step note.
- Reasoned, not measured: nothing new.
- Decided by Maurice: to start M0.7 ("ok, begin met M0.7").

## 2026-11-04: SPEC-001 as a draft (M0.7b)

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: M0.7, the integration test of installing and uninstalling, which
  needs a spec first.
- Produced: `specs/SPEC-001-install-and-uninstall.md` as `draft`: AC1–AC4
  make step 05's by-hand measurement into integration tests; AC5 refuses
  PHP below 8.3 with a message (a unit-tested check); AC6 measures the
  refusal on an Omeka S running PHP 8.2. Two open questions: how AC6 gets
  that Omeka S (proposed: a second service built from `php:8.2-apache`),
  and whether `composer check` starts the environment itself.
- Read: `Omeka\View\Helper\Messages` in Omeka S 4.2.1: a plain-string
  message is escaped with `escapeHtml`. That answered a third open
  question before the draft was handed over.
- Measured: `composer check` passes with SPEC-001 listed as draft.
- Decided by Maurice: nothing yet; SPEC-001 awaits his approval.

## 2026-11-04: SPEC-001 implemented; M0 done (M0.7b)

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: SPEC-001 approved with both proposals; tests first, then the
  implementation.
- Produced: SPEC-001 `approved` (status lines under its two open
  questions), then `implemented` with the Traceability filled;
  `src/Requirements.php`, `Module::install()`; the unit and integration
  tests and their support classes; the PHP 8.2 installation in
  `compose.yaml` with `BASE_IMAGE` in the Dockerfile; `tools/env/up.sh`
  for both; the integration suite in `phpunit.xml` and `composer check`;
  SPEC-000's AC8 test made to count test files itself; the second part of
  `notes/step-07-composer-check.md`; `docs/milestones.md` (M0 done),
  `NOTES.md`, `CHANGELOG.md`.
- Read: `Omeka\Mvc\Application::init()` (only active modules are loaded).
- Measured: red for AC5 and AC6 on the missing behaviour, and for AC1–AC4
  with a temporary sabotage `Module.php` (never committed); a module's
  `src/` is not autoloadable during its own install, which made the first
  implementation fail with HTTP 500; `composer check` green in 30 s; the
  unit suite on PHP 8.3 and 8.4; the refusal message on the PHP 8.2 page.
  Details in the step note.
- Reasoned, not measured: that the message is escaped (it holds nothing
  escaping would change); the integration support code on PHP 8.3.
- Decided by Maurice: SPEC-001 approved with both proposals ("ok, SPEC-001
  goedgekeurd met beide voorstellen, begin").

## 2026-11-04: The private GitHub repository

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: the repository first, before M1.
- Produced: the private repository `provemark/omeka-s-content-credentials`
  with `main` pushed; the commit address rewritten before the push; this
  repository's `user.email` and `user.name` set; decision 6 in `NOTES.md`
  marked done; `docs/milestones.md`.
- Measured: `gh` logged in as Maurice1969DB, a member of `provemark`; the
  name free; the eleven commits carried the global configuration's address,
  while the verifier's history uses the GitHub noreply address; no tracked
  file names a commit hash, so rewriting changed no record; after
  `git filter-repo --mailmap`, all 22 author and committer fields carry the
  noreply address; no tracked file holds the old address, a key or a
  token, and no commit message carries attribution; the GitHub API lists
  only the noreply address on the pushed commits. A bundle of the history
  before the rewrite was kept outside the repository, in the session's
  scratch directory.
- Reasoned, not measured: nothing new.
- Decided by Maurice: owner and name `provemark/omeka-s-content-credentials`;
  rewrite to the noreply address before pushing.

## 2026-11-04: CI

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: CI as proposed: static checks and unit tests on PHP 8.3–8.5, the
  integration tests in a job of their own.
- Produced: `.github/workflows/ci.yml` (three jobs, and a parse check of
  the files Omeka S loads on PHP 8.1 and 8.2, which was added to the
  proposal); `notes/step-08-ci.md`; `docs/milestones.md`, `NOTES.md`,
  `CHANGELOG.md`.
- Read: the verifier's `.github/workflows/ci.yml`.
- Measured: the first run (41792666292) green on all six jobs, with the
  PHP versions, test counts and installs read from its log; that settles
  two points step 07 had reasoned (the integration support code on PHP
  8.3; the pinned images on the runner). Details in the step note.
- Reasoned, not measured: that the runner is x64 (GitHub's documentation);
  that a failing step turns the run red (no deliberately red commit was
  pushed).
- Decided by Maurice: to build CI ("ok, begin met CI").

## 2026-11-04: M1.1, the events around a new media item

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: begin M1.
- Produced: the M1 steps in `docs/milestones.md` (proposed); the
  measurement-only module `tools/probes/EventProbe/`;
  `notes/step-09-events-and-original.md`; `NOTES.md`.
- Read: `Omeka\Api\Manager`, `Omeka\Api\Adapter\ItemAdapter` and
  `MediaAdapter`, `Omeka\File\TempFile`, `Omeka\Media\Ingester\Upload`,
  `Omeka\Db\Event\Subscriber\Entity` in the pinned 4.2.1 source.
- Measured: on the admin form, the API (with an item and onto an item) and
  the URL ingester, `entity.persist.post` on media fires once per new
  media with the id set and the original present and byte-identical to
  the upload; `api.create.post` on the media adapter fires only for
  `POST /api/media`, which falsifies the brief's candidate; media without
  a file and a refused upload; update; delete of a media and of an item
  (no media `api.delete.post` then). The test environment was reset
  afterwards.
- Reasoned, not measured: that storing must wait until after the flush;
  which hook that is, CSV Import, File Sideload and batch create.
- Decided by Maurice: to start M1 ("ok, begin met M1").

## 2026-11-04: M1.2, a module-owned table and the hook after the commit

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: M1.2.
- Produced: the measurement-only module `tools/probes/StorageProbe/`;
  `notes/step-10-storage-and-after-flush.md`; `docs/adr/ADR-0003-storage.md`
  (proposed); `NOTES.md`, `docs/milestones.md`.
- Read: `Omeka\Service\EntityManagerFactory`, Doctrine's
  `UnitOfWork::commit()`, the Mapping module's `Module.php` and
  `config/module.config.php` (GitHub).
- Measured: the table installs and uninstalls with the schema back as it
  was; `postFlush` after the commit on four routes, batch create from the
  CLI included; writing there through DBAL and the entity manager; an
  exception there gives HTTP 500 for a committed upload; reading and a
  DQL join without proxies; rows removed with their media and with the
  item. The test environment was reset afterwards.
- Reasoned, not measured: when proxies would be needed; outer
  transactions opened by other modules; the cost of verifying in the
  request.
- Decided by Maurice: to do M1.2 ("ok, begin met M1.2"); ADR-0003 awaits
  his decision.

## 2026-11-04: ADR-0003 accepted

- Decided by Maurice: ADR-0003 (storing the verdict) accepted ("ok,
  ADR-0003 aangenomen").

## 2026-11-04: M1.3, loading the verifier inside Omeka S

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: M1.3.
- Produced: the measurement-only module `tools/probes/AutoloadProbe/`;
  `notes/step-11-loading-the-verifier.md`; `NOTES.md`,
  `docs/milestones.md`. Measurement scripts and build copies stayed outside
  the repository or were removed.
- Read: the verifier's `composer.json`, README (Use, Public API) and
  `Cli/Command.php`; Tracefern's SPEC-009 and `tools/build.sh`.
- Measured: thirteen packages in both vendors at other versions; the whole
  development `vendor/autoload.php` gives HTTP 500 on PHP 8.2 and a latent
  fatal in Omeka's PSR logger on 8.3; a one-namespace autoloader gives the
  CLI's verdict (state and JSON hash) on 16 fixtures inside Omeka, the
  logger intact; a Strauss 0.30.0 build copy does the same, its
  `autoload.php` fatal on 8.2; Strauss rewrites namespace strings but not
  paths. The test environment was reset.
- Reasoned, not measured: the conclusions for the spec in the note.
- Decided by Maurice: to do M1.3 ("ok, ADR-0003 aangenomen, begin met
  M1.3").

## 2026-11-04: M1.4, SPEC-002 as a draft

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: M1.4.
- Produced: `specs/SPEC-002-verify-on-upload.md` (`draft`, 14 criteria, two
  open questions, SPEC-001 amendment 1 proposed in its scope);
  `docs/milestones.md`.
- Read: `specs/TEMPLATE.md`; Tracefern's SPEC-001 (behaviour section);
  `Omeka\File\Store\StoreInterface` and `Local`; the allowed media types in
  Omeka S 4.2.1's `config/module.config.php`.
- Measured: the CLI's report shape for `fixture-signed.jpg` (the active
  manifest's `signature_info` has `issuer` and `common_name`, no `time`);
  the unsigned fixtures give `Invalid`, `has_manifest` false, no status;
  the altered JPEG of AC4 gives `Invalid` with `signingCredential.untrusted`
  and `assertion.dataHash.mismatch`; the six fixtures are 249,809 bytes.
- Reasoned, not measured: the request-time cost of verifying large files
  (an open question in the spec).
- Decided by Maurice: to write the spec ("ok, begin met M1.4"); approval
  pending.

## 2026-11-04: SPEC-002 approved, SPEC-001 amendment 1

- Decided by Maurice: SPEC-002 approved with both recommendations (verify
  in the request; copy the fixtures), and with it SPEC-001 amendment 1
  ("ok, SPEC-002 goedgekeurd met beide aanbevelingen, begin").
- Produced: the status and the answered questions in SPEC-002; AC1 and an
  Amendments section in SPEC-001.

## 2026-11-04: M1.5, SPEC-002 implemented

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: implement SPEC-002 ("begin").
- Produced: `src/Check/` (Verdict, MediaCheck, Recorder, VerdictStore),
  `src/Omeka/` (AfterFlushListener, DbalVerdictStore, Schema,
  VerifierLoader), `src/Entity/StoredVerdict.php`; `Module.php` (install,
  uninstall, the listener); `config/module.config.php`; three Deptrac
  layers; PHPStan scan of Omeka's Doctrine packages; the tests
  (`tests/Unit/VerifyOnUploadTest.php`,
  `tests/Integration/VerifyOnUploadTest.php`, `tests/Support/VerifierCli.php`,
  `tests/Integration/Support/included-files.php`, additions to
  `OmekaInstallation`); SPEC-001's AC1 test for amendment 1; the fixtures
  in `tests/Fixtures/c2pa/`; CI's parse check over all of `src/`;
  SPEC-002's Traceability; `notes/step-12-verify-on-upload.md`; README,
  CHANGELOG, NOTES, milestones.
- Measured: the red runs before the implementation; the green
  `composer check`; what each integration test measures (in the note);
  three defects in the tests found and fixed, among them that Omeka's
  `application.config.php` sets `$url` in its caller's scope.
- Reasoned, not measured: AC8–AC10 and AC12 through stand-ins; `verifier`
  `NULL` for `requirements`; the time verifying adds to large uploads.
- Decided by Maurice: SPEC-002 and its two recommendations, SPEC-001
  amendment 1.

## 2026-11-04: M2.1, the admin view hooks

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: begin M2 (the module version stays 0.1.0 until a release,
  decided by Maurice).
- Produced: the M2 steps in `docs/milestones.md`; the measurement-only
  module `tools/probes/ViewProbe/`; `notes/step-13-admin-views.md`;
  `NOTES.md`.
- Read: `view/omeka/admin/media/show.phtml`, `show-details.phtml`,
  `browse.phtml`, `search.phtml`, `view/common/advanced-search.phtml`;
  `Omeka\View\Helper\Trigger`, `Browse`, `SearchFilters`;
  `Omeka\ColumnType\ColumnTypeInterface`, `Omeka\Stdlib\Browse`;
  `AbstractEntityAdapter::sortQuery()`.
- Measured: each hook fires on its page with what the note lists; a
  module column shows through `column_defaults` without user settings; a
  search partial, a filter label and an `api.search.query` condition
  work together; a hostile string through `escapeHtml` arrives escaped on
  every page; an unknown `sort_by` is ignored. The test environment was
  reset afterwards.
- Reasoned, not measured: the conclusions for the spec in the note.
- Decided by Maurice: version left at 0.1.0 until release; begin M2.

## 2026-11-04: M2.2, SPEC-003 as a draft

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: M2.2.
- Produced: `specs/SPEC-003-show-the-result.md` (`draft`, 11 criteria, two
  open questions); `docs/milestones.md`.
- Read: Tracefern's SPEC-002 (wording, escaping of control and direction
  characters), ported; `Omeka\Mvc\Status`.
- Measured: the test environment has no site.
- Reasoned, not measured: that `Status::isAdminRequest()` separates the
  admin side (AC11 will measure it).
- Decided by Maurice: to write the spec ("ok, begin met M2.2"); approval
  pending.

## 2026-11-04: SPEC-003 approved

- Decided by Maurice: SPEC-003 approved with both recommendations (the
  filter on admin requests only; the column for administrators with own
  columns accepted, said in the README) ("ok, SPEC-003 goedgekeurd met
  beide aanbevelingen, begin").

## 2026-11-04: M2.3, SPEC-003 implemented

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "ok, SPEC-003 goedgekeurd met beide aanbevelingen, begin".
- Produced: `tests/Unit/ShowTheResultTest.php` and
  `tests/Integration/ShowTheResultTest.php` (first, seen red: 41 unit
  failures on missing classes, 10 of 11 integration failures);
  `src/Display/` (Presentation, Text, FilterValue) and the Deptrac layer
  `Display`; `src/Omeka/` AdminDisplay, StateColumn(Factory), VerdictHtml,
  VerdictReader, ViewText; `view/content-credentials/advanced-search.phtml`;
  `config/module.config.php`; `Module.php`; SPEC-003 Traceability and
  status `implemented`; `notes/step-14-show-the-result.md`; README,
  milestones, NOTES, CHANGELOG.
- Measured: the red and green runs; AC11 made to fail by removing the
  admin-only guard, then green with it; `composer check` green (88 unit,
  31 integration tests); the new files lint on PHP 8.2.35.
- Mistakes of mine, caught by the tests: `toContain()` given a message as
  a second argument (Pest reads it as a needle); AC10 first checked the
  whole page for the echoed value, where Omeka's own escaped link holds it.
- Interpretation for Maurice to confirm: AC10's "never echoed" read as
  "by the module".
- Not measured: the browse's cost (one row query per media item), the
  column picker, the look in a browser.

## 2026-11-04: M3 steps proposed

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "ok, lezing klopt, stel M3-stappen voor".
- Decided by Maurice: AC10's "never echoed" in SPEC-003 means "by the
  module" (the reading in `notes/step-14-show-the-result.md` stands).
- Produced: the M3 steps table in `docs/milestones.md`.
- Read: `NOTES.md` §4; the verifier's `docs/trust-settings.md`;
  Tracefern's `specs/SPEC-004-trust-settings.md` (criteria) and
  `trust/README.md`; the list of Tracefern's fixtures. Nothing measured.

## 2026-11-04: M3.1, settings in Omeka S measured

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "ok, begin met M3.1".
- Produced: `tools/probes/SettingsProbe/` (measurement only);
  `notes/step-15-settings.md`; `docs/milestones.md`; `NOTES.md`.
- Read: `AbstractModule`, `ModuleController::configureAction()`,
  `AclFactory`, `AbstractSettings`, `Module\Manager`, `layout-admin.phtml`
  (Omeka S 4.2.1).
- Measured: everything in the note's table, in the PHP 8.3 container.
- Mistake of mine: the first probe used `messenger()` as a view helper,
  and every admin page gave 500 until it was corrected; the note says so.
- Not measured: a checkbox field, Laminas form elements, PHP 8.2.

## 2026-11-04: M3.2, the verifier with the bundled trust lists measured

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "ok, begin met M3.2".
- Produced: `tools/probes/TrustSettings/` (three measurement scripts and
  the main result); `notes/step-16-trust-lists.md`; `docs/milestones.md`;
  `NOTES.md`.
- Measured: the list copy against upstream (two `gh api` reads of
  public files, the only network use, from the development machine); 52
  library-against-CLI pairs; the same inside Omeka with the module's
  loader; the cost of `fromJson()`; verdicts at five dates and the
  OpenAI image's expiry by binary search.
- Reasoned: which fixtures to propose for M3's tests; nothing copied yet.

## 2026-11-04: M3.3, ADR-0004 proposed

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "ok, begin met M3.3".
- Produced: `docs/adr/ADR-0004-bundled-trust-lists.md` (`proposed`);
  `docs/milestones.md`; `NOTES.md`.
- Rests on: `notes/step-16-trust-lists.md`; decision 4 in `NOTES.md`.
- Proposed for Maurice to decide: the age warning counts from the date
  of the last comparison with upstream, not from the upstream commit
  date; both are shown.

## 2026-11-04: ADR-0004 accepted

- Decided by Maurice: ADR-0004 accepted, the age warning counted from the
  comparison date ("ok, ADR-0004 aangenomen, begin met M3.4").

## 2026-11-04: M3.4, SPEC-004 as a draft

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "ok, ADR-0004 aangenomen, begin met M3.4".
- Produced: `specs/SPEC-004-trust-settings.md` (`draft`, 10 criteria,
  SPEC-002 amendment 1 and SPEC-003 amendment 1 proposed, four open
  questions); `docs/milestones.md`.
- Read: Tracefern's SPEC-004 criteria (ported); steps 15 and 16; ADR-0004.
- Measured: SPEC-002's altered JPEG gives the same verdict with and
  without the bundled lists (for the amendment's claim).
- Decided by Maurice: approval pending.

## 2026-11-04: SPEC-004 approved

- Decided by Maurice: SPEC-004 approved with all recommendations (change
  the `CREATE TABLE`, no `upgrade()`; the age warning on the configure page
  only; custom settings in `Omeka\Settings`; copy the Pixel 10 photo), and
  with it SPEC-002 amendment 1 and SPEC-003 amendment 1 ("ok, SPEC-004
  goedgekeurd met alle aanbevelingen, begin").

## 2026-11-04: M3.5, SPEC-004 implemented

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "ok, SPEC-004 goedgekeurd met alle aanbevelingen, begin".
- Produced: the tests first (`tests/Unit/TrustSettingsTest.php`,
  `tests/Integration/TrustSettingsTest.php`, seen red: 37 of 38 and 10 of
  11); `trust/` and its README; `src/Trust/`; changes in `src/Check/`,
  `src/Display/`, `src/Omeka/`, `src/Entity/`, `Module.php`, `deptrac.yaml`;
  `tools/trust/compare.sh`; three fixtures and two licence files; the
  test environment's upload limit; SPEC-004 Traceability and status
  `implemented`; `notes/step-17-trust-settings.md`; README, CHANGELOG,
  NOTES, milestones.
- Measured: the red and green runs; AC9 made to fail with an old
  comparison date; PHP's upload limits in the container; `compare.sh`
  against upstream (`gh api`, public files).
- Mistakes of mine, caught by the tests: a regex on a 1 MiB textarea,
  and `verdictRow()` without the new column.
- Not measured: the page in a browser; a POST without the hidden field.

## 2026-11-04: M4 steps proposed

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "ok, stel M4-stappen voor".
- Produced: the M4 steps table in `docs/milestones.md`.
- Read: `Omeka\Job\AbstractJob`, `Dispatcher`, the `PhpCli` and
  `Synchronous` strategies (file list and signatures only). Nothing
  measured.

## 2026-11-04: M4.1, jobs in Omeka S measured

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "ok, begin met M4.1".
- Produced: `tools/probes/JobProbe/` (module and scripts, measurement
  only); `notes/step-18-jobs.md`; `docs/milestones.md`; `NOTES.md`.
- Read: `Dispatcher`, `PhpCli`, `Synchronous`, `AbstractJob`, `Cli`,
  `perform-job.php`, `JobController` (Omeka S 4.2.1).
- Measured: the table in the note, in the PHP 8.3 container; the
  container's `local.config.php` was changed for one case and restored.
- Not measured: scale, concurrency, restart after a stop (M4.2); a host
  with `exec` disabled.

## 2026-11-04: SPEC-004 amendment 1, the Configure link

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "Hoe kan ik vanuit het home naar die configuratie?"; then
  "ok, amendement goedgekeurd, voer het uit".
- Found: no Configure link on the modules page; Omeka requires
  `configurable = true` in `module.ini`. My oversight in M3: the page was
  only ever opened by URL.
- Decided by Maurice: SPEC-004 amendment 1 (AC11).
- Produced: the AC11 test (seen red after correcting a too-strict first
  version, see the note); `config/module.ini`; SPEC-004 AC11, Amendments
  and Traceability; `notes/step-19-configure-link.md`; NOTES, CHANGELOG.

## 2026-11-04: SPEC-001 amendment 2, the install redirect

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "ok, SPEC-001 amendement 2 goedgekeurd, voer het uit".
- Mistake of mine: commit `9e72de5` was pushed with a red `composer check`
  (check and commit chained with `;`). Its failure, SPEC-001 AC1, showed
  that `configurable = true` also changes the redirect after install.
- Decided by Maurice: SPEC-001 amendment 2.
- Produced: SPEC-001 AC1 and its Amendments; the AC1 test (seen red
  without `configurable`, green with it); `notes/step-19-configure-link.md`;
  CHANGELOG, NOTES.

## 2026-11-04: M4.2, a re-check at scale measured

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "ok, begin met M4.2".
- Produced: `tools/probes/RecheckProbe/` (module, seed and measure
  scripts, measurement only); `notes/step-20-recheck-at-scale.md`;
  `docs/milestones.md`; `NOTES.md`.
- Measured: the table in the note, in the PHP 8.3 container, with 2 530
  seeded media that were deleted afterwards (one extra test item went
  with them, see the note).
- Not measured: large originals one by one, slower hosts, a progress
  display.

## 2026-11-04: M4.3, SPEC-005 drafted

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "ok, begin met M4.3".
- Produced: `specs/SPEC-005-recheck-existing-media.md` (`draft`, 13 ACs,
  five open questions with recommendations); `docs/milestones.md`.
- Rests on steps 18 and 20; nothing new measured.

## 2026-11-04: M4.4, SPEC-005 implemented

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "ok, SPEC-005 goedgekeurd met alle aanbevelingen, begin".
- Produced: `src/Check/Recheck.php`, `src/Check/RecheckCounts.php`,
  `src/Display/RecheckSection.php`, `src/Omeka/RecheckJob.php`,
  `src/Omeka/RecheckRuns.php`, `Module.php`; `tests/Unit/RecheckTest.php`,
  `tests/Integration/RecheckTest.php`, `OmekaInstallation::rootShell()`;
  SPEC-005 (status, open-question statuses, Traceability);
  `notes/step-21-recheck.md`; README, CHANGELOG, NOTES, milestones.
- Tests seen red before the code (unit 2 failed; integration 11 failed,
  3 passed); AC10 falsified with a `global_admin` case.
- Found while testing: opcache delays a change to `local.config.php`
  (measured, see the note).
- Mistake of mine, caught before the commit: a message with an
  apostrophe inside a single-quoted PHP string, made by a `sed` edit;
  seen when reading the edited line back, fixed, then checked with
  `php -l`.

## 2026-11-04: SPEC-004 amendment 2, the settings texts

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "ok, stel het amendement voor punt 1 voor"; then "ok, amendement
  2 goedgekeurd met de AC6-zin, voer het uit".
- Decided by Maurice: amendment 2, with the AC6 sentence as well.
- Produced: the four tests (seen red: 4 failed), `SettingsPage`,
  SPEC-004 (Scope, AC6, AC8, Amendments), `notes/step-22-settings-texts.md`,
  NOTES, CHANGELOG.

## 2026-11-04: M5 steps proposed

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "ok, stel M5-stappen voor".
- Produced: `docs/milestones.md` ("M4 is done", "M5 steps").
- Read: the verifier's `docs/evidence-format.md`, the `TrustSettings`
  signatures, decision 5 in `NOTES.md`. Nothing measured.

## 2026-11-05: M5.1, the evidence document measured

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "ok, begin met M5.1".
- Produced: `tools/probes/EvidenceProbe/measure.php` (never shipped),
  `notes/step-23-evidence-document.md`, NOTES, milestones.
- Measured: 13 inputs × 5 trust settings with verifier 0.10.0, on PHP
  8.5.12 (host) and 8.3.36 (container); results and the commands in the
  note. The reasoned parts (the size per run, the choices for SPEC-006)
  are marked as such there.

## 2026-11-05: M5.2, evidence in Omeka measured

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "ok, begin met M5.2".
- Produced: `tools/probes/EvidenceRouteProbe/` (never shipped: module,
  job, controller, view, `scripts/measure.php`),
  `notes/step-24-evidence-in-omeka.md`, NOTES, milestones.
- Measured in the PHP 8.3 test environment; commands and results in the
  note. Over the 1 103 media present, not the 3 000 the plan named (the
  seed of step 20 was deleted); the 3 000 figure is reasoned.
- Mistakes of mine, caught while measuring: the first route inherited
  the admin `__NAMESPACE__` (every request 404; recorded as a finding);
  a query used `media.is_public`, which lives on `resource`.

## 2026-11-05: M5.3, ADR-0005 proposed

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "ok, begin met M5.3".
- Produced: `docs/adr/ADR-0005-evidence-table.md` (`proposed`);
  `docs/milestones.md`; `NOTES.md`.
- Rests on: steps 23 and 24; decision 5 and ADR-0003, ADR-0004. Nothing
  new measured.
- Proposed for Maurice to decide: keep `fromJson()` and record
  `trust_sha256`; evidence deleted with its media item and on uninstall;
  left to SPEC-006: who may see it, every check or only a changed
  document, and files without a manifest.

## 2026-11-05: ADR-0005 accepted

- Decided by Maurice: ADR-0005 accepted as proposed (`fromJson()` kept
  with `trust_sha256`; evidence deleted with its media item and on
  uninstall) ("ok, ADR-0005 aangenomen, begin met M5.4").

## 2026-11-05: M5.4, SPEC-006 as a draft

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "ok, ADR-0005 aangenomen, begin met M5.4".
- Produced: `specs/SPEC-006-keep-the-evidence.md` (`draft`, 12 criteria,
  SPEC-003 amendment 2 proposed, three open questions); ADR-0005's
  status; `docs/milestones.md`; `NOTES.md`.
- Rests on: steps 23 and 24, ADR-0005, decision 5; the Omeka S 4.2.1
  files it cites (checked to exist). Nothing new measured.
- Decided by Maurice: approval pending.

## 2026-11-05: SPEC-006 approved

- Decided by Maurice: SPEC-006 approved with all three recommendations
  (access follows the media item; every check adds a row; no row for
  `none`), and with it SPEC-003 amendment 2 ("ok, SPEC-006 goedgekeurd met
  alle aanbevelingen, begin met M5.5").

## 2026-11-05: M5.5, SPEC-006 implemented

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "ok, SPEC-006 goedgekeurd met alle aanbevelingen, begin met M5.5";
  then "ok, amendement 3 en de U+202E-correctie goedgekeurd, rond af".
- Decided by Maurice: SPEC-001 amendment 3; the correction of U+202E in
  SPEC-006 AC7.
- Produced: `src/Check/Evidence.php`, `Checked.php`, `MediaCheck.php`,
  `Recorder.php`, `RecheckCounts.php`, `VerdictStore.php`;
  `src/Trust/BuiltTrust.php`, `TrustChoice.php`;
  `src/Display/Presentation.php`; `src/Omeka/EvidenceController.php`,
  `EvidenceControllerFactory.php`, `EvidenceHtml.php`, `EvidenceReader.php`,
  `DbalVerdictStore.php`, `Schema.php`, `VerdictHtml.php`,
  `AdminDisplay.php`; `Module.php`, `config/module.config.php`,
  `view/content-credentials/evidence/`; `tests/Unit/EvidenceTest.php`,
  `tests/Integration/EvidenceTest.php`, `HttpResponse`; SPEC-001, SPEC-003,
  SPEC-006; `notes/step-25-keep-the-evidence.md`; README, CHANGELOG, NOTES,
  milestones.
- Tests seen red before the code; AC3, AC11 and the second AC9 test
  falsified. AC11's check of the response body could not be falsified (see
  the note).
- Mistakes of mine: no SPEC-001 amendment proposed with ADR-0005 and the
  draft; the character U+202E written into SPEC-006 and a test instead of
  six ASCII characters, and the spec corrected before Maurice approved it;
  a test that turned a correct null into 'missing'.

## 2026-11-05: M6 steps proposed

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "ok, stel M6-stappen voor".
- Produced: `docs/milestones.md` ("M6 steps").
- Read: Tracefern's SPEC-003, SPEC-027 and `notes/m3-ai-label.md`; the
  verifier's `docs/evidence-format.md`; steps 13 and 16. Nothing measured.

## 2026-11-05: M6.1, the AI statement measured

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "ok, begin met M6.1".
- Produced: `tools/probes/AiProbe/` (never shipped),
  `notes/step-26-ai-statement.md`, NOTES, milestones.
- Measured: 17 files with three settings on PHP 8.5.12 and 8.3.36, and a
  census of 570 files, with verifier 0.10.0; no fixture added to the
  repository. Found: `fixture-signed` turns `Invalid` on 2030-08-27, which
  dates this module's own tests.
- Reasoned, marked in the note: the consequences for M6.2; the meaning of
  `algorithmicMedia` is from memory and still to be cited.

## 2026-11-05: M6.1, corrections to the note

- Model: Claude Opus 5.5, Claude Code CLI
- Not asked: found by the assistant when checking its own note after the
  commit `65528dc`.
- Corrected in `notes/step-26-ai-statement.md` and `NOTES.md`: the dates were
  up to a day late (the previous entry's 2030-08-27 is 2030-08-26), and "ten
  lines" was a wrong count.
- Measured: expiry to the second; the evidence document holds no assertions.

## 2026-11-05: M6.2, SPEC-007 drafted

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "ok, begin met M6.2".
- Produced: `specs/SPEC-007-ai-label.md` (draft, with seven open questions and
  recommendations, and two proposed amendments, not yet applied),
  `tools/probes/AiProbe/deltas.php`, an addition to step 26.
- Measured: the delta URI on 668 files. Read: the IPTC vocabulary through a
  summarising fetch, marked as such in the spec. Tracefern's SPEC-027 is the
  source of the rule; C2PA 2.4 was not opened again.

## 2026-11-05: M6.3, SPEC-007 implemented

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "akkoord met de aanbevelingen", then "ok, amendementen goedgekeurd,
  process-timeout op 0, rond af".
- Produced: `src/Check/AiStatement.php`, `src/Display/AiFilterValue.php`, the
  column, the labels and the filter, two fixtures, the tests,
  `notes/step-27-the-ai-label.md`, SPEC-002 amendment 2, SPEC-003 amendment 3,
  SPEC-007 amendments 1 and 2, `process-timeout` in `composer.json`.
- The assistant's own errors, found while building and recorded in the note: a
  hostile value too long for the column it specified, a public page Omeka S does
  not have, a test that contradicted AC6, and `Expr::in()` that gave a 500.
- Not done: the assistant did not look at the pages in a browser; Maurice was
  given the addresses. No falsification of the cycle guard.

## 2026-11-05: M7 steps proposed

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "ok, stel M7-stappen voor".
- Produced: the M7 section of `docs/milestones.md`, from the records of steps 11
  and 21, ADR-0002, ADR-0004, ADR-0005, SPEC-006 and Tracefern's `tools/build.sh`.
  Nothing measured in this step.

## 2026-11-05: M7.1, the release build measured on a copy

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "ok, begin met M7.1".
- Produced: `tools/probes/BuildProbe/`, `notes/step-28-the-release-build.md`.
- The assistant's own errors, found while measuring and recorded in the note: a
  `sed` that left the second copy's version unchanged, which made one run
  meaningless; a wrong `time_source` value and a wrong count; a comparison of a
  column that is empty by the spec.
- Not done: the zip on PHP 8.4 and 8.5, a build on Linux, a look at a page in a browser.

## 2026-11-05: M7.2, what uninstall leaves behind

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "ga gewoon verder" (after M7.1).
- Produced: `tools/probes/UninstallProbe/`, `notes/step-29-uninstall.md`.
- Not done: the `session` table and file contents were not compared; no browser; why a
  job's process ends when its row is deleted was not read.

## 2026-11-06: M7.3, ADR-0006 proposed

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "ok, begin met M7.3".
- Produced: `docs/adr/ADR-0006-prefixing-the-verifier.md`, status proposed, on the
  measurements of steps 11 and 28. Nothing new measured; the choice of 0.31.1 over
  0.30.0 and the `composer.lock` consequence are reasoned or read, and marked so.

## 2026-11-06: M7.3 accepted, M7.4, SPEC-008 drafted

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "ok, ADR-0006 aangenomen, begin met M7.4".
- Produced: ADR-0006's status, a pointer in ADR-0002, `specs/SPEC-008-release-build.md` as a
  draft with six choices and recommendations, and a proposed amendment to SPEC-002 AC13.
- Read, not measured: why a job's process ends when its row is deleted, and a possible race at
  the end of a run; both marked in the spec.

## 2026-11-06: M7.5, SPEC-008 implemented

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "ok, SPEC-008 goedgekeurd met alle aanbevelingen, begin met M7.5", then "ok,
  amendementen goedgekeurd, rond af".
- Produced: `tools/build.sh`, `tools/env/release.sh`, `tools/env/compose.release.yaml`, the loader's
  two layouts, the job rows in `uninstall()`, the sentence in the description, the tests, the CI job,
  `notes/step-30-the-release-build-built.md`, SPEC-002 amendment 3, SPEC-008 amendments 1 to 3.
- The assistant's own errors, recorded in the note: a test that compared the helper's own API key,
  seven PHPStan errors in new tests, a command that hung, two falsifications that had to be redone.
- Not done: the build on Linux is left to CI; the zip on PHP 8.4 and 8.5; no browser.

## 2026-11-06: M7.5, a correction after the first push

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: nothing new; the job `release` of CI failed on the commit of M7.5.
- Produced: AC1's and AC2's setup without `git clone --shared`, recorded in step 30. The assistant's
  error: a test setup that does not work on CI's shallow checkout.

## 2026-11-06: M7.6, the release check

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "ok, begin met M7.6".
- Produced: `notes/step-31-the-release-check.md`, `tools/probes/ReleaseCheck/`. Nothing in the module
  changed, and nothing published.
- The assistant's own error, recorded in the note: a first comparison that used the bundled lists
  twice; its own check showed it. omeka.org's pages were read through a summarising fetch.

## 2026-11-06: M7.7, the bundled lists refreshed

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "ok, akkoord met 1 tot en met 5".
- Produced: the two lists at `64b3f9c`, `BundledLists`, `trust/README.md`, the tests' values,
  SPEC-004 amendment 3, SPEC-005 amendment 1, the refresh recorded in ADR-0004,
  `notes/step-32-refreshing-the-lists.md`, milestones M7.7 to M7.10.
- Not measured: a file signed under the new root.

## 2026-11-06: M7.8, the zip on PHP 8.4 and 8.5

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "ok, akkoord met 1 tot en met 5" (point 3).
- Produced: `--php` in `tools/env/release.sh`, the CI matrix, AC16 and SPEC-008 amendment 4,
  `notes/step-33-the-zip-on-newer-php.md`.
- The assistant's own errors, recorded in the note: two log measurements that could not have seen a
  deprecation, the first with a control that never ran; a third with a working control replaced them.

## 2026-11-06: M7.9, the README and the changelog

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "ok, akkoord met 1 tot en met 5" (point 4).
- Produced: `README.md` rewritten for someone installing the module, the changelog's section for
  0.1.0, `notes/step-34-readme-and-paths.md`.

## 2026-11-06: M7.10, the probes' paths

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "ok, akkoord met 1 tot en met 5" (point 5).
- Produced: four probe files with relative paths, the section in step 34. The probes were not run again.

## 2026-11-06: the code review, recorded

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "Ik wil wel een goede review nu.", then "ok, leg vast en begin met punt 1".
- Produced: the review (a separate agent's read, then the assistant's checks and measurements),
  `notes/step-35-the-code-review.md`, `tools/probes/ReleaseCheck/review-*.php`, milestones M7.11 to
  M7.14.
- These are defects in the assistant's own earlier work, which its tests had not found.

## 2026-11-06: M7.11, ending a run whose process has gone

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "ok, AC14 goedgekeurd met beide keuzes, schrijf de tests", then "ok, bouw het".
- Produced: `RecheckRuns::end()`, the button in `RecheckSection`, the path in `handleConfigForm()`, the
  tests, SPEC-005 amendment 2, `notes/step-36-ending-a-run-that-has-gone.md`, a sentence in the README.
- The assistant's own errors, recorded in the note: a test that held up the next one's set-up for five
  minutes while red, and a falsification of the access test that left `site_admin` green at first.

## 2026-11-06: M7.12, a run that fails is not `completed`

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "ok, begin met punt 2", "ok, AC15 goedgekeurd met beide keuzes, schrijf de tests", then "ok,
  bouw het".
- Produced: `Check\RunFailed`, the count in `Check\Recheck`, the path in `RecheckJob::perform()`, the
  tests, SPEC-005 amendment 3, `notes/step-37-a-run-that-fails.md`, a sentence in the README,
  `tools/probes/ReleaseCheck/review-failed-run.php`.
- The defect is in the assistant's own earlier work. The inconclusive measurement of a killed
  connection during the review was the assistant's too: it waited too briefly.

## 2026-11-07: M7.13, instance labels in the AI label

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: AC15 approved by Maurice, then "ga maar verder".
- Produced: `AiStatement::isActions()`, the tests, SPEC-007 amendment 3,
  `notes/step-38-instance-labels.md`, `tools/probes/ReleaseCheck/review-ai-instance-labels.php`.
- The defect is in the assistant's own earlier work. The first run of the falsification script gave no
  results, as it passed an option Pest does not know; it was corrected and run again.

## 2026-11-07: M7.14, finding 4, the DigiCert choice on a refused form

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "ok, begin met punt 4", "ok, AC12 goedgekeurd, schrijf de tests", then "ok, bouw het".
- Produced: `TrustConfig::submittedDigicert()`, the changes to `form()` and `Module`, the tests, SPEC-004
  amendment 4, `notes/step-39-a-refused-form.md`.
- The defect is in the assistant's own earlier work.

## 2026-11-07: M7.14, finding 5, a refused start or end

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "ok, ga door met punt 5", "ok, AC16 goedgekeurd met ja op beide, schrijf de tests", then "ok,
  bouw het".
- Produced: the return values in `Module::handleConfigForm()`, the tests, SPEC-005 amendment 4,
  `notes/step-40-a-refused-start.md`.
- The defect is in the assistant's own earlier work, and the review, also the assistant's, missed the
  same defect in the refused end.

## 2026-11-07: M7.14, finding 6, a bundled list that is not the shipped file

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "ok, ga door met punt 6", "ok, AC13 goedgekeurd met ja op beide, schrijf de tests", then "ok,
  bouw het".
- Produced: the hash check in `TrustChoice`, the warning choice in `SettingsPage` and `TrustConfig`,
  the tests, SPEC-004 amendment 5, `notes/step-41-a-damaged-list.md`.
- The defect is in the assistant's own earlier work; the empty list was found while measuring the
  review's finding. The assistant's falsification runs of steps 39 and 40 did not wait for the bind
  mount, which this step found; recorded as open in the note.
- Then: "ok, draai ze opnieuw met het wachten erin". Produced: the falsifications of steps 39 and 40
  run again with the wait, and the AC13 test corrected after CI failed on the release zip, where the
  test had damaged a file the installed module does not read; both recorded in step 41.

## 2026-11-07: M7.14, finding 7, invisible characters

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "ok, ga door met punt 7", "ok, amendment 4 goedgekeurd, schrijf de tests", then "ok, bouw het".
- Produced: the pattern in `Text::visible()`, the tests, SPEC-003 amendment 4,
  `notes/step-42-invisible-characters.md`.
- The defect is in the assistant's own earlier work: the comment promised more than the list did.

## 2026-11-07: M7.14, finding 8, the signer line

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "ok, ga door met punt 8", "ok, amendment 5 goedgekeurd met \"Signed by Org\", schrijf de
  tests", then "ok, bouw het".
- Produced: `Presentation::present()` and the signer line, the tests, SPEC-003 amendment 5,
  `notes/step-43-the-signer-line.md`. M7.14 is done.
- The defect is in the assistant's own earlier work. Its first build trimmed in the wrong order, which
  a test caught.

## 2026-11-07: M7.15, two unused constants

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "wat zijn die opschoningen?", then "ok, doe 1 tot en met 3 vóór de release".
- Produced: the two constants removed, `notes/step-44-two-unused-constants.md`, row M7.15.

## 2026-11-07: M7.15, the build when Strauss fails

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "ok, AC17 goedgekeurd, schrijf de tests", then "ok, bouw het".
- Produced: the check in `tools/build.sh`, the tests, SPEC-008 amendment 5,
  `notes/step-45-when-strauss-fails.md`.
- The assistant's first falsification table was wrong, through a test folder that could not be
  removed between quick runs; recorded in the note.

## 2026-11-07: M7.16, the check before going public, and a read-only CI

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "ok, begin met de controle vóór openbaarmaking", then "ok, doe punt 3 en 4".
- Produced: the check (read only) in `notes/step-46-before-going-public.md`, and in
  `.github/workflows/ci.yml` a read-only token and actions pinned to commits.
- Decided by Maurice: which points to do. Going public, and turning on private vulnerability
  reporting, are still his.

## 2026-11-07: M7.17, a security policy

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "ok, doe punt 3 en 4" (point 4).
- Produced: `SECURITY.md`, after the verifier's, the README's link to it, and
  `notes/step-47-security-policy.md`. The acknowledgement within a week is the verifier's promise,
  taken over; Maurice may change it.

## 2026-11-07: the repository keeps its owner

- Asked: "ok, het blijft provemark".
- Recorded in `NOTES.md` (decision 6) by the assistant; the decision is Maurice's. Also added to
  step 46: the CI log after the change.

## 2026-11-07: the repository goes public

- Asked: "ok, akkoord met punt 1, doe punt 3 en 2" (Maurice's name and quotes public; topics and
  Projects off; public with private vulnerability reporting).
- Done by the assistant with `gh`, at that go; recorded in `NOTES.md`, decision 6.

## 2026-11-08: M7.18, the trial, and the release date

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "kan je een schone installatie doen", then "ok, begin met stapnotitie 48 en de release".
- Produced: the trial environment (not in the repository), the database reading and
  `notes/step-48-the-trial.md`; the CHANGELOG's date for 0.1.0. The trial itself was Maurice's.
- The assistant ran `composer check` twice at once that morning, which failed both; recorded in the
  note.

## 2026-11-08: M7.19, release 0.1.0

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "ok, go voor de tag en de release".
- Done by the assistant with `git` and `gh`, after green CI: the tag, the release and its text, the
  download check, `notes/step-49-release-0-1-0.md`.

## 2026-11-08: M7.20, retrying GitHub's release downloads

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "ok, voeg de --retry toe".
- Produced: the retry on the three downloads, the measurements and
  `notes/step-50-retrying-downloads.md`. The assistant first reran CI too early, and first
  measured `--retry` only against a local HTTP/1.1 server, which hid that it does nothing over
  HTTP/2 here; both recorded in the note.

## 2026-11-08: M7.21, CI keeps its downloads

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "ok, werk stap 51 uit".
- Produced: the fetch-and-copy in `tools/fetch-omeka.sh`, the Dockerfile's `COPY`, the fetch in
  `up.sh` and `release.sh`, the CI cache, the measurements and `notes/step-51-caching-downloads.md`.
- Then: the assistant's first cache used one key for both files, so only the first job's files were
  kept (no Strauss); split into two caches, recorded in the note.
- Then: asked "ok, doe punt 1 en 2": the tag run's green fourth attempt recorded in the note, and
  the trial and test environments taken down.

## 2026-11-08: M7.22, stalled downloads end

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "wat adviseer je nu voor de module?", then "ok, werk stap 52 uit". The assistant had
  proposed the curl limit and Dependabot as one step 52; it split them into steps 52 and 53, one
  concept each, and said so.
- Produced: the measurements against stalling local servers and an unroutable address, the curl
  limits in `tools/fetch-omeka.sh` and `tools/build.sh`, `notes/step-52-stalled-downloads.md`, and an
  `Unreleased` section in `CHANGELOG.md` that also covers steps 50 and 51, whose entries the
  assistant had left out.
- Then: the first local measurement failed with curl exit 2 because zsh did not split `$F` into
  words (the same mistake as in step 50); rerun with `${=F}`.

## 2026-11-08: M7.23, Dependabot for the Actions

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "ok, werk stap 52 uit" (the second half of the proposal, split off as its own step).
- Produced: `.github/dependabot.yml` (GitHub Actions only, monthly) and
  `notes/step-53-dependabot-for-actions.md`. No repository setting was changed.

## 2026-11-08: M7.24, the AI label in the browse column

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "wat adviseer je voor de registratie op omeka.org? Moet er niet ook een uitleg?", then
  "ok, werk stap 54 uit, met schermafbeeldingen", then "ok, akkoord met beide, author_link naar
  github.com/provemark".
- Produced: the screenshots that showed the fault, the measurement of Omeka's flex cell, SPEC-007
  amendment 4 (approved), the red test, the change in `VerdictHtml::cell()` and
  `notes/step-54-the-label-in-the-column.md`.
- Then: the integration tests filled the environment the screenshots were taken in; it was reset
  and the four media added again before the screenshots were retaken.

## 2026-11-08: M7.25, the README outside GitHub

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: as for M7.24.
- Produced: the reading of omeka.org's registration page, SPEC-008 amendment 6 (approved), the tests
  for AC18 and AC19, the README's introduction, links and screenshots, the links in `module.ini`,
  and `notes/step-55-the-readme-outside-github.md`.
- Then: AC19's first version expected the link as written, not as Omeka escapes it; the test now
  decodes it. AC18's second test was never red (it tests the test's helper); recorded in the note.

## 2026-11-08: M7.26, release 0.1.1

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "ok, go voor release 0.1.1 en ruim de testomgeving op".
- Produced: the version commit, the measurement of the upgrade from 0.1.0, the tag, the release with
  its text, the download checks and `notes/step-56-release-0-1-1.md`; the environments taken down.
- Then: the first check for the Upgrade button looked for the wrong string and said "no"; the page
  was looked at again after setting the stored version back, and showed it.

## 2026-11-08: M7.27 and M7.28, requirements and security review

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "Ik wil helemaal zeker weten of het veilig is en voldoet aan alle eisen van omeka s.",
  then "ok, begin met stap 1 en 2".
- Produced: the reading of Omeka's developer documentation and the checklist in
  `notes/step-57-omeka-requirements.md`; a separate review agent, kept away from the notes and specs,
  whose findings are in `notes/step-58-security-review.md` with the assistant's own check of L1;
  `composer audit`. No code changed.
- Then: three references in the first checklist pointed at the wrong steps; corrected before commit.

## 2026-11-08: M7.29, evidence for Omeka's roles only

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "ok, begin met 1 tot en met 3".
- Produced: the ACL measurement, SPEC-006 amendment 1, the red test, the change in
  `Module::onBootstrap()` and `notes/step-59-evidence-for-omeka-roles.md`.
- Then: the first probe answered `false` for every role because the fresh environment had no module
  installed; installed, it showed the finding.

## 2026-11-08: M7.30, the development tools' advisories

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "ok, begin met 1 tot en met 3".
- Produced: the audit, the targeted update of three Symfony packages and
  `notes/step-60-dev-tool-advisories.md`.

## 2026-11-08: M7.31, time, memory and evidence size

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "ok, begin met 1 tot en met 3".
- Produced: the measurements and `notes/step-61-time-memory-and-evidence-size.md`.
- Then: the first script read the state from a field that does not exist and printed `NULL`;
  corrected. A Pixel photo `Invalid` without trust settings looked wrong and was traced to its
  expired signer before the numbers were used.

## 2026-11-08: M7.32, release 0.1.2

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "ok, go voor release 0.1.2".
- Produced: the version commit, the measurement of the upgrade from 0.1.1, the tag, the release with
  its text, the download checks and `notes/step-62-release-0-1-2.md`; the environments taken down.
- Then: `tools/build.sh` is not executable and builds from the commit, so the version was committed
  before the zip was built; the first after-upgrade hash included the new upload and was redone for
  the same two rows.

## 2026-11-08: M8.1 and M8.2, how Omeka translates, and SPEC-009 draft

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "ok, werk de vertaalspec uit, Nederlands eerst".
- Produced: the measurement in a clean Omeka S 4.2.1 with a hand-made `nl_NL.mo`, recorded in
  `notes/step-63-how-omeka-translates.md`; `specs/SPEC-009-translation.md` as `draft` with six open
  questions and SPEC-008 amendment 7; the M8 rows in `docs/milestones.md`. No code changed.
- Then: the first test translation had a wrong placeholder by design; it took the media page down
  (500), which became AC7.

## 2026-11-08: SPEC-009 approved

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "ok, akkoord met alle aanbevelingen. Maar is omeka nederlands?"
- Produced: the approval and the answered open questions in SPEC-009; the count of Omeka S 4.2.1's
  own Dutch translation (`msgfmt --statistics`: 1089 translated, 639 untranslated), recorded in the
  spec.
- Then: the approval commit (`546c3e9`) was made while `bin/spec-check.php` failed on it (the
  amendment block sat under the open questions without a status line; the exit code was lost in a
  pipe); the block was moved to its own section, as in SPEC-008, and the check passes.

## 2026-11-08: SPEC-009 amendment 1 proposed

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "maar waarom moet ik een nederlandse vertaling toevoegen?", then "ok, werk het amendement
  uit".
- Produced: SPEC-009 amendment 1, proposed: the module becomes translatable and ships no language;
  the tests use a pseudo translation made from the template; AC5 and AC6 move to a later spec of a
  shipped translation.
- Then: the earlier recommendation had joined Omeka's requirement (translatable) and a choice
  (a Dutch translation) into one; the amendment separates them.

## 2026-11-08: M8.4, translatable text

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "ok, akkoord met het amendement, begin met M8.4".
- Produced: the tests of SPEC-009 (unit, integration, release), seen red; `bin/i18n-template.php`,
  `language/template.pot`, `src/Display/Format.php`, the `translator` key, the `// @translate`
  marks and the sentences made whole; SPEC-008 amendment 7 recorded; the tmpfs in `compose.yaml`;
  `notes/step-64-translatable-text.md`.
- Then: AC7's first expectation named the wrong headline for its fixture; the template script first
  took the word `error` from a comparison on a marked line, so the message moved to a line of its
  own; the test's `.mo` written on the host reached the container stale and gave a 500, so it is now
  written in the container.

## 2026-11-08: M8.5, the README section on translating

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "ok, doe de README-alinea en daarna release 0.1.3".
- Produced: the section "Translating" in `README.md`, and its CHANGELOG line.

## 2026-11-08: M8.6, release 0.1.3

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "ok, doe de README-alinea en daarna release 0.1.3".
- Produced: the version commit, the measurement of the upgrade from 0.1.2 (rows, English pages, a
  `.mo` on the released layout), the tag, the release with its text, the download checks and
  `notes/step-65-release-0-1-3.md`; the environments taken down.
- Then: the first `composer check` failed because the test database still held 0.1.2; and the
  version commit was pushed by the same command before the check was read. The environment was
  reset, the check run again green, and the tag waited for it and for CI.

## 2026-11-08: M8.7, the maintenance rhythm

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "ok, werk het onderhoudsritme uit".
- Produced: `docs/maintenance.md`: a monthly and a quarterly rhythm, the quarterly check (trust lists,
  verifier, Omeka S, development tools, PHP), security reports, and the release routine with the
  lesson of step 65.

## 2026-11-11: M8.8, registration on omeka.org

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "wat adviseer je nu echt?", then "ja" to collecting omeka.org's requirements.
- Produced: the advice to register without waiting for a pilot; the requirements, read from
  omeka.org and its registration form; the check of release 0.1.3 against them;
  `notes/step-66-omeka-org-registration.md`.
- Decided by Maurice: to register; he filled in and submitted the form himself.

## 2026-11-11: M8.9, c2pa-verifier 0.10.1

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "werk de verifier in omeka bij naar 0.10.1".
- Produced: `composer.lock` (v0.10.0 → v0.10.1); a CHANGELOG entry under Unreleased;
  `notes/step-67-verifier-0-10-1.md`; M8.9 in `docs/milestones.md`.
- Measured: `tools/env/reset.sh` and `composer check`, exit 0 (spec-check 10 specs, phpstan,
  deptrac, unit 357, integration 152, release 24); `grep` finds no `StatusCode` in `src/`.
- Reasoned: no module code changes; stored entries keep their verdicts and evidence.
- Decided by Maurice: the update. A 0.1.4 release is his decision.

## 2026-11-11: M8.10, release 0.1.4

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "bereid release 0.1.4 voor"; "push maar"; "tag en release v0.1.4 maar".
- Produced: `74dc364` (version and CHANGELOG); the upgrade measurement from the published 0.1.3 zip in
  a clean Omeka S; the tag `v0.1.4`, the GitHub release with the zip; `notes/step-68-release-0-1-4.md`;
  M8.10 in `docs/milestones.md`.
- Measured: after the upgrade the verdict and evidence tables byte-identical and the pages unchanged;
  a new upload of `agents-icon.png` `Invalid` with `hashedURI.missing`; `composer check` exit 0 (357,
  152, 24); CI 9 of 9; the tag's build unpacked identical to the measured one; the download with
  `gh` and anonymously equal to the release text's SHA-256.
- Decided by Maurice: the release, the push, the tag.

## 2026-11-13: M8.11, c2pa-verifier 0.11.0

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "werk Omeka bij naar verifier 0.11.0".
- Produced:
  - `composer.json` (`^0.10` → `^0.11`) and `composer.lock` (v0.10.1 → v0.11.0);
  - ADR-0002 dated, `docs/maintenance.md`, a CHANGELOG entry under
    Unreleased;
  - `notes/step-69-verifier-0-11-0.md`; M8.11 in `docs/milestones.md`.
- Measured:
  - The evidence format is unchanged between v0.10.1 and v0.11.0.
  - Under the module's bundled trust settings, DigiCert off and on: 1,468
    runs per version, 0 exceptions.
    - The module's own fixtures: no verdict, report or evidence changes.
    - The verifier's five new probes go `Invalid` → `Valid`.
    - The Bing file goes `Invalid` → `Valid` with DigiCert on only (its
      time-stamp validates).
    - `Trusted` stays 6.
  - `tools/env/reset.sh` and `composer check`, exit 0 (unit 357,
    integration 152, release 24).
- Reasoned: no module code changes; stored entries keep their verdicts and
  evidence.
- Decided by Maurice: the update. A release is his decision.

## 2026-11-13: M8.12, release 0.1.5

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "bereid omeka 0.1.5 voor"; "push"; "tag en release v0.1.5 maar".
- Produced:
  - `ba50b06` "Version 0.1.5" (local), with `config/module.ini` 0.1.5 and the CHANGELOG section
    dated;
  - the zip built from it;
  - `notes/step-70-release-0-1-5.md` and M8.12 in `docs/milestones.md` (uncommitted).
- Measured:
  - The upgrade from the published 0.1.4 zip in a clean Omeka S 4.2.1 on PHP 8.3:
    - the verdict and evidence tables are byte-identical after the upgrade;
    - the box-hash JPEG stored under 0.10.1 stays `Invalid`;
    - a new upload of it is `Valid` with verifier 0.11.0.
  - `tools/env/reset.sh` and `composer check`, exit 0 (unit 357, integration 152, release 24).
- Published: the push of `ba50b06` (CI run 43411631346, 9 of 9); the annotated tag `v0.1.5`; the
  zip rebuilt from the tag (unpacked identical to the measured one) and the GitHub release with it
  (`5d0b8151…`, the same after `gh` and anonymous download).
- Decided by Maurice: the release, the push, the tag and the GitHub release.

## 2026-11-30: M8.8, the omeka.org listing measured

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "moet hier wat gebeuren?", then "ok, werk het bij en push maar".
- Produced: the check of the repository (no issues, pull requests or alerts; CI green) and of the
  listing on omeka.org (0.1.0 to 0.1.5, its download the 0.1.5 release asset by SHA-256); the
  section "Listed" in `notes/step-66-omeka-org-registration.md` and the M8.8 rows.
- Decided by Maurice: the push.

## 2026-12-17: M8.13, c2pa-verifier 0.13.1

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "deze module moet een update omdat de verifier is vernieuwd."
- Produced: `composer.json` (`^0.11` → `^0.13.1`) and `composer.lock` (v0.11.0 → v0.13.1); ADR-0002,
  `docs/maintenance.md` and the CHANGELOG (Unreleased); `notes/step-71-verifier-0-13-1.md`; M8.13 in
  `docs/milestones.md`.
- Measured:
  - The evidence format is unchanged between v0.11.0 and v0.13.1.
  - 814 files under the module's bundled trust settings, DigiCert off and on, 1,628 runs per
    version, 0 exceptions: the module's fixtures keep their verdicts and evidence; 26 of the
    verifier's probes change verdict; `Trusted` stays at 6.
  - `tools/env/reset.sh` and `composer check`, exit 0 (unit 357, integration 152, release 24).
- Reasoned: no module code changes; stored entries keep their verdicts and evidence.
- Decided by Maurice: the update. The push and a release are open.

## 2026-12-17: M8.14, release 0.1.6

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "ja" to preparing 0.1.6, then "ja" to publishing it.
- Produced: the version commit, the measurement of the upgrade from 0.1.5, the tag, the release with
  its text, the download checks and `notes/step-72-release-0-1-6.md`.
- Measured: the rows byte-identical after the upgrade; two new uploads get the verdicts of 0.13.1;
  `composer check` exit 0 (357, 152, 24); CI 9 of 9 before the tag; the tag's build unpacked
  identical to the measured one; the download with `gh` and anonymously equal to the release text's
  SHA-256.
- Decided by Maurice: the release, the push, the tag.

## 2026-12-17: M8.15, the advisory in Pint

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "ja" to pushing the record of 0.1.6 and updating Pint.
- Produced: `composer.lock` (Pint 1.32.1 → 1.33.0), `notes/step-73-pint-advisory.md`, M8.15.
- Measured: `composer audit` clean; `composer check` exit 0 (357, 152, 24).
- Decided by Maurice: the update and the push.
