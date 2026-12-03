---
name: php-version-bump
description: "Use when raising the minimum PHP version a WordPress plugin or theme supports, extending the PHP version it is tested up to, or checking whether it works on a PHP range such as 8.2 to 8.5. Takes a path and the min/max versions, gathers evidence (PHPCompatibility 10, php -l on every version, Composer installs from the lock, the test suite on both ends of the range, a runtime check on the newest), then reports or applies the header, Composer, CI and code changes. Triggers: bump minimum PHP, raise Requires PHP, drop PHP 7.4, test up to PHP 8.5, PHP compatibility check."
argument-hint: "[path] [min] [max]"
---

# PHP version bump

Raise the PHP range a WordPress plugin or theme supports to `<min>`–`<max>`, with evidence that it runs on both ends.

**What the range means:**
- `<min>` is declared: the main plugin file's `Requires PHP` header (a theme's `style.css`), `composer.json` `require.php`, and the main file's bootstrap guard. A `readme.txt` `Requires PHP` line is updated only if it already exists.
- `<max>` is proven: the CI test matrix. The PHPCompatibility `testVersion` stays open-ended (`<min>-`), so new PHP versions are checked as soon as the sniffs for them exist.

WordPress has no "tested up to PHP" header. Don't invent one. Don't change the WordPress `Requires at least` or `Tested up to` headers; other places that state the WordPress minimum get aligned to the header (step 5a).

**Evidence and its blind spots.** Each layer catches what the others miss, so run all of them:

| Layer | Catches | Misses |
|---|---|---|
| PHPCompatibility 10 (`scripts/check.sh`) | Removed and deprecated functions, constants, syntax, `E_USER_ERROR`, implicit nullable params | Dynamic properties, `null` passed to internal functions, `setAccessible()`, anything decided at runtime |
| `php -l` on every version (`scripts/check.sh`) | Parse errors and compile-time deprecations, from the real engine | Runtime behaviour |
| Composer install from the lock on `<min>` and `<max>` (`scripts/check.sh`) | Locks that no longer install, such as a stale `platform-overrides` or packages that need a newer PHP | Whether the code works |
| Tests on `<min>` and `<max>`, runtime check on `<max>` ([runtime-checks.md](references/runtime-checks.md)) | Runtime deprecations in own and bundled code, behaviour changes | Code paths nothing exercises |

PHPCompatibility 9.x (the 9.3.5 that `phpcompatibility-wp` 2.x installs) has no sniffs for PHP 8.1 or later. A clean 9.x scan says nothing about an 8.x range. The script uses `phpcompatibility-wp` 3.x (PHPCompatibility 10) from its own cache folder, never from the project.

## 1. Resolve the target and the range

1. **Path.** Use the path argument, or the current directory. It must have a top-level PHP file with a `Plugin Name:` header, or a `style.css` with `Theme Name:`. If the directory holds several plugins, ask which one. Run `git -C <path> status --short` and `git -C <path> branch --show-current`, and mention uncommitted changes. Don't switch or create branches unless the user asks.
2. **Versions.** Accept `8.2 8.5`, `8.2-8.5` or `min=8.2 max=8.5`. If either is missing, ask with AskUserQuestion. Show the current `Requires PHP` and suggest the newest released PHP as `<max>`. Use defaults only when no one can answer, and then say so in the summary.
3. **Sanity checks.**
   - If `<min>` is below the current minimum, this is a lowering; confirm it before going on.
   - If you can reach php.net, read https://www.php.net/supported-versions.php for when `<min>` stops getting security fixes. If that is within about six months, put it in the report as a maintainer decision: a higher `<min>` may be the better target.
   - `<max>` must be a released version. The script reports an unreleased one as missing a Docker image.

## 2. Gather the static evidence

```bash
bash <this skill's dir>/scripts/check.sh <path> <min> <max>
```

- **Requirements:** `php` and `composer` on the host. Docker for `php -l` and the install checks.
- **First run:** installs PHPCompatibility into `~/.cache/php-version-bump/` and pulls `php:X.Y-cli` images. After that it takes under a minute.
- **Side effects:** none. It writes nothing in the target. Any check that cannot run prints `SKIPPED: <reason>`, and the run continues.
- **Before reading the output:** if `vendor/` is not installed, run the project's `composer install` first. Otherwise shipped third-party code is not scanned.

Read all of the output:

- **Section 1 (inventory)** is your edit list. Also open every workflow file in `.github/workflows/`. Matrices written as block lists, bash arrays, `include:` entries, `WP_ENV_PHP_VERSION` and single `php-version:` pins in lint, build and release jobs don't all fit one line pattern.
  - **Remaining mentions of the old minimum** cover every tracked text file: docs sites, Playground blueprints, release or build Composer files, test helpers and static-analysis config. A comment that explains old-PHP behaviour usually marks a workaround to remove (step 5b).
  - **WordPress minimum:** lines that state the plugin's WordPress minimum and disagree with the header's `Requires at least` are stale (step 5a).
  - **Held-back dependencies:** an exact pin or an `audit.ignore` entry whose reason cites the old PHP version (step 5a).
- **Own-code findings** in sections 2–4 are yours to fix.
- **Third-party findings** (`vendor/…`, `vendor-prefixed/…`) are leads, per package. Vendor code often guards these itself. Handle them in step 5c.
- **Section 5 (Composer).** `FAILS` before you change anything is a pre-existing problem; report it as one. Note the lock's `platform-overrides`: if it sits below `<min>`, the lock must be refreshed in step 5a.
- **The repo's own PHPCompatibility.** If the inventory shows 9.x, its existing `testVersion` checks are blind to PHP 8.1+. Report that, with the pin from step 5a as the suggested fix.

## 3. Runtime baseline on `<max>`

On the unchanged code, run the test suite and the runtime check on `<max>`, following [runtime-checks.md](references/runtime-checks.md). This is the evidence a report needs (deprecations only show at runtime). It is also the baseline that tells pre-existing failures apart from new ones later.

Starting wp-env on a new PHP version takes a minute or two. Keep this `<max>` environment for the step 6 run on `<max>` instead of rebuilding it, but restart it before comparing (see the caching note in the reference).

If Docker or the test runner is unavailable, record it as not run, with the exact command a maintainer should run. Don't present a skipped check as passed.

## 4. Report, then ask

Summarise:
1. **Touchpoints:** each with its current value and the target value.
2. **Own-code findings:** file:line and the PHP version that introduces each.
3. **Third-party findings:** per package, saying whether it ships (`require`) or is dev-only (`require-dev`), and whether a newer release inside the current constraint fixes it (`composer show -a <pkg>`).
4. **Composer state,** including how the lock will be refreshed (step 5a).
5. **Dependencies held back for the old minimum:** each pin or audit ignore, the release it can move to, and the advisories that lifting it clears.
6. **WordPress-minimum drift:** each line that disagrees with the header.
7. **Workarounds for PHP below `<min>`** that can go (step 5b).
8. **Runtime results on `<max>`.**
9. **Decisions maintainers must make.**
10. **Every check that did not run, and why.**

Items 5 and 6 go beyond the version itself, so list them separately; a maintainer may want either in its own PR.

Then ask with AskUserQuestion: **report only**, or **apply the changes**. If items 5 or 6 have entries, ask in the same call whether each belongs in this change. Stop after the report if they choose report only. Offer to save it to a file. If no one can answer, stop at the report and say so.

## 5. Apply

Keep the diff to the version bump and the fixes it needs.

### 5a. Declarations and configuration

- **Main file `Requires PHP`** (a theme's `style.css`): set to `<min>`. If the script reports `MISSING`, add the line to the header block, matching the block's alignment, and leave every other header line byte-for-byte as it was. Also update the bootstrap guard to `<min>`: the function that returns the minimum, or the literal in `version_compare( PHP_VERSION, … )`. **Keep the guard.** It protects sites still on an older PHP.
- **`readme.txt` `Requires PHP`:** if the line exists, set it to `<min>`. **Never add one.** Core's activation check reads only the main file header (`validate_plugin_requirements()` in `wp-admin/includes/plugin.php`), so a second copy only drifts.
- **Every other place that states the supported PHP version.** Work through the script's "Remaining mentions of the old minimum" list, which covers every tracked text file, and update each hit that states the supported version:
  - README and docs, including a separate docs site folder
  - Playground or other blueprints (`preferredVersions.php` in `blueprint*.json`)
  - release or build Composer files (for example `bin/composer-release.json`)
  - comments that describe the old minimum

  Leave changelog history and advisory notes alone. If a hit is unclear, list it in the summary instead of guessing.
- **WordPress-minimum drift:** where a line the script lists states the plugin's WordPress minimum and disagrees with the header's `Requires at least` (or `readme.txt`'s, when the header has none), set it to that value. Typical places: the guard's WordPress check, phpcs `minimum_supported_wp_version`, README and docs requirements, and the plugin `Description`. A line about something else (a feature that needs a newer WordPress) is not drift: list it in the summary instead. Never change the header itself. List the changes as their own item in the summary.
- **`composer.json` `require.php`:** raise the lower bound to `<min>` in the existing style (`>=7.4` becomes `>=<min>`; `^7.4 || ^8.0` becomes `^<min>`). Don't add an upper bound. If it is absent, add `">=<min>"` only when the project has runtime `require` packages; otherwise list adding it as optional in the summary.
- **`config.platform.php`:** if set, change it to `<min>` in the same format. If it's absent, leave it absent, unless the step 6 install check on `<min>` fails because the lock was resolved on a newer PHP.
- **Dependencies held back for the old minimum:** an exact pin, or an `audit.ignore` entry, whose stated reason is the old PHP version. Move the package to the newest release in its current major that resolves on `<min>` (`composer require <pkg>:<version> --with-dependencies`; add `--dev` for a `require-dev` package), and drop the ignores that existed only for it. A new major stays a maintainer decision (step 5c). A runtime package change means the step 6 tests must pass on the new lock.
- **`composer.lock`:** if it is tracked and `composer.json` changed (other than `scripts`), the lock is part of this change. Also refresh it when `composer validate` says it is out of date, or when its `platform`/`platform-overrides` php is below `<min>`. Never hand back a stale lock as a "maintainer decision".
  - **How:** with Composer, never by hand: `composer update --lock --no-interaction`. Then `git diff composer.lock` should only touch `content-hash`, `platform`, `platform-overrides` and possibly `plugin-api-version`. Use Composer 2.8 or newer to avoid a `plugin-api-version` downgrade.
  - **If `--lock` cannot resolve,** read the error for the package that blocks it, then try these in order:
    1. **Update only the packages the error names,** transitive ones included (a locked dev branch such as `dev-master` or `9.6.x-dev` that has moved on): `composer update <pkg> <pkg> --with-dependencies`. Read the `Upgrading` lines. If a package jumps a major (a test framework allowed only through a loose transitive constraint, for example), hold it at its current major and run the same command again with `--with <pkg>:^<current>` (such as `--with phpunit/phpunit:^9.6`).
    2. **A `dev-*` branch constraint in `composer.json`** (`dev-master`, `dev-develop`, `dev-trunk`) that no longer resolves: change it to the newest tagged release that resolves (`composer show -a <pkg>`), then update that package as in rung 1.
    3. **Never remove a package** from `require` or `require-dev` to make the lock resolve, and don't run an unscoped `composer update` or `-W` on everything: that moves unrelated majors.

    List every package that moved, with old and new versions, and run lint and tests on the new lock. Only when none of these resolves, report a blocker with the error.
- **PHPCompatibility 10 in the repo:** if `require-dev` already has `phpcompatibility/php-compatibility` 10 (often `"dev-develop as 9.99.99"`), keep it. If it no longer installs next to the repo's PHPCS major, pin a 10.x release whose `require` still allows that major. Check with `composer show -a phpcompatibility/php-compatibility <version>`: `10.0.0-alpha2` allows PHPCS 3 and 4; `10.0.0-alpha3` needs PHPCS 4. Write it as `"<version> as 9.99.99"`. If the repo is on 9.x only, suggest the same pin in the report; don't add it unasked.
- **`testVersion`:** in phpcs config, composer scripts and workflow `run:` lines, set it to `<min>-`. Never add an upper bound; if one is there, remove it unless a comment explains why it's needed. Leave a separate low `testVersion` (such as `5.6-`) on the main file alone: it keeps the bootstrap guard parseable on old PHP.
- **Static analysis:** PHPStan `phpVersion` (`80200` form, or its `min`/`max` object) and Psalm `phpVersion`. Remove stub and scan files that only polyfill functions native in `<min>` (for example `str_contains` stubs), and comments about an old `config.platform`. Run the analyser afterwards to prove they weren't needed.
- **CI:**
  - Test matrices list every version from `<min>` to `<max>`. Drop versions below `<min>`.
  - Released versions are normal, required entries, not "experimental" and not `continue-on-error`.
  - Single `php-version` pins in lint, build, docs and release jobs go up to at least `<min>`. Keep a lint job on a version the repo's PHPCS/WPCS can run on.
  - Apply the same to WP × PHP combination lists, E2E PHP variants, and `.wp-env.json` `phpVersion` when it is below `<min>`.

### 5b. Own code

- **PHPCompatibility and `php -l` findings:** fix each with the smallest change.
- **`setAccessible()`:** remove the calls. They have been a no-op since 8.1 and are deprecated in 8.5. If `<min>` is below 8.1, guard them with `PHP_VERSION_ID < 80100` instead.
- **Workarounds for PHP below `<min>`:** remove them wherever they are, tests and test helpers included. This is part of the bump, even when the PR says "no refactoring".
  - Polyfills of functions native in `<min>`, with their `require`s and polyfill packages (`symfony/polyfill-php80` and similar).
  - Branches on PHP version checks below `<min>`.
  - Fallbacks for an older PHP's behaviour that have no version check, such as converting an old output format. A comment like "PHP 7.4 does X" usually marks them, and the old-minimum list finds that comment. Prove the fallback can't run on `<min>` (run it there) before deleting it, and delete its helpers and comments with it.
  - Leave WordPress version checks (`$wp_version`, `get_bloginfo( 'version' )`) alone.
  - Comments that explain avoiding a language feature `<min>` now has (trait constants, enums) are suggestions for the summary, not edits.
- **Name collisions:** a global, unguarded function named like one PHP adds by `<max>` is a fatal redeclaration. Rename it or guard it.
- **Runtime findings from step 3:** dynamic properties, `null` passed to internal functions, and similar. Declare the property, or cast or default the value.
- **Nothing else:**
  - No syntax modernisation: constructor promotion, `match`, typed properties, `readonly`, new parameter types on public methods or hook callbacks.
  - No `phpcbf` or style churn.
  - No unrelated cleanup.

  List worthwhile modernisations as suggestions in the summary instead.

### 5c. Third-party code

- **Never edit `vendor/` or `vendor-prefixed/`.**
- **Fix within the current constraint:** if a newer release inside the constraint fixes a shipped package, run `composer update <pkg> --with-dependencies` (and the repo's prefixing script, if it has one). Name the package in the summary.
- **Major bump or abandoned package:** report it as a maintainer decision with the evidence (finding counts on `<max>`, the last release date). Don't change it.
- **`require-dev` packages** only affect CI, so they're lower priority. Report them if they stop the tests running on `<max>`.

### 5d. Changelog

Don't edit `CHANGELOG.md`, the `readme.txt` changelog or its `== Upgrade Notice ==` section. They are assembled at release time. Put the entry text in the summary for the PR description, and note that the release should add an upgrade notice for the new minimum.

The entry claims only what you verified. A change that silences a deprecation says "avoid the deprecation notice", not "fix broken output", unless you reproduced the bug before the change and saw it gone after.

## 6. Verify

1. **Re-run `scripts/check.sh`** before you commit (it compares against `HEAD`).
   - Own-code findings should be gone.
   - The lock should install on `<min>` and `<max>`, and `composer validate` should report it in sync. If `composer.json` is in the diff and `composer.lock` is tracked, `composer.lock` must be in the diff too.
   - The old-minimum list should hold only changelog history and advisory notes.
   - The WordPress-minimum list should hold only lines you listed in the summary as not being the plugin's minimum.
2. **Tests on `<min>` and `<max>`, runtime check on `<max>`:** follow [runtime-checks.md](references/runtime-checks.md).
   - Compare with the step 3 baseline.
   - A failure that was already there before your changes is pre-existing. Report it as such; don't fix it in this change.
   - If a run is not possible, report it as a **blocker** with the exact command. It is not an optional follow-up.
3. **Lint** with the repo's own PHPCS (`composer lint`, `composer phpcs` or `vendor/bin/phpcs`, whichever it uses), on the PHP version you pinned for the lint job: `docker run --rm -v "$PWD":/app -w /app php:<pin>-cli vendor/bin/phpcs <changed files>`. This proves the new pin works.
4. **Read the whole diff** (`git diff`). Every hunk must be a version change or a fix named in the summary:
   - Header edits change only the intended line; the alignment of neighbouring lines is unchanged.
   - No whitespace or formatting changes (`function()` to `function ()`, reflowed arrays).
   - No `Requires PHP` line added to `readme.txt`, and no changelog edits.
   - No `testVersion` with an upper bound.

## 7. Hand back

- **A table of every check:**
  - PHPCompatibility own and third-party
  - `php -l` per version
  - Composer install on `<min>` and `<max>`
  - tests on each version, with the `Runtime: PHP x.y` PHPUnit printed
  - the runtime check
  - lint

  For each: the version it ran on and the result, or **not run** and why. Never claim a version that did not run.
- **The files you changed.**
- **Decisions left to maintainers.**
- **The changelog entry text,** and the upgrade notice the release should add.
- **Optionally,** a recommended permanent compatibility check: the workflow in [runtime-checks.md](references/runtime-checks.md#permanent-compatibility-check). Recommend only. Don't add it in this change.
- **Don't commit, create branches, push or open a PR** unless the user asks.
- **Tear down everything you started** (wp-env, containers). Leave the cached PHPCompatibility install and the `php:X.Y-cli` images; later runs reuse them.
