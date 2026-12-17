# Step 73 (M8.15): the advisory in Pint

2026-12-17, at Maurice's go, after release 0.1.6. Step 71 saw the advisory and left it to its own
step, as step 60 did for Deptrac's packages.

## Measured

- `composer audit` before: one advisory, `laravel/pint` 1.32.1 (GHSA-x3fj-vxgr-g763, medium, an
  arbitrary file write outside the project; affected `>=1.31.0,<1.32.2|<1.30.7`). Pint is a
  development tool: `tools/build.sh` installs with `--no-dev`, so no release of the module held it.
- `composer update laravel/pint`: 1.32.1 → 1.33.0. Only `composer.lock` changed, and in it only
  Pint's own entry. The constraint stays `^1.32`.
- `composer audit` after: "No security vulnerability advisories found."
- `vendor/bin/pint --test` with 1.33.0: passed, no file needs a new format.
- `tools/env/reset.sh`, then `composer check`: exit 0, unit 357, integration 152, release 24.

No release: nothing in the zip changes.
