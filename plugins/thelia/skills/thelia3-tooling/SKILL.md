---
name: thelia3-tooling
description: "Thelia 3 tooling gotchas: Thelia console versus bin/console, stale PHPStan cache on Propel, PHPUnit config, JWT keys for API tests, theme asset builds, install and deployment steps, LiveComponents answering 404, stale test container, Composer quirks. Use when a command, install, test or deployment behaves in a way the code does not explain."
---

# Thelia 3 tooling

Operational traps that cost time when you do not know them. None of these is a code bug.

## Thelia console vs bin/console

Thelia's own commands run through the Thelia console, not the Symfony one.

- `php Thelia <command>` for Thelia commands: `cache:clear`, `module:install`, `module:activate`, `admin:create`, `template:set`, demo import.
- `bin/console <command>` only for Symfony-native commands: `lint:twig`, `debug:router`, `debug:container`.

`php Thelia cache:clear` clears more than the Symfony cache (it also handles the Propel and template caches), so prefer it when a stale cache is suspected.

## A stale PHPStan result cache on Propel classes

PHPStan caches results, and the cache can go stale on generated Propel `Base` classes, producing phantom errors on classes that are actually fine. Before treating such an error as real, clear the cache:

```bash
vendor/bin/phpstan clear-result-cache
```

## A PHPStan `includes:` merges `paths`, it does not replace them

A second PHPStan config that includes the main one inherits every parameter, and array parameters are merged rather than overwritten. Include a root config that analyses `core`, add your own `paths`, and the run analyses both: the extra config is a superset of the first, not a narrower scope.

```neon
includes:
    - phpstan.neon      # already declares paths and a level
parameters:
    paths:
        - templates/backOffice/default-twig/src
```

Scalars behave the other way round and simply override, so a config that does not restate `level` silently runs at the included one. The two combine into a gate you believe is scoped to one directory at one level while it re-analyses everything at a level someone else chose.

Mark the key with `!` to replace instead of append:

```neon
parameters:
    level: 5
    paths!:
        - templates/backOffice/default-twig/src
```

`vendor/bin/phpstan dump-parameters -c <config>` prints the merged result and settles the question without running an analysis. Relative paths in it resolve against the directory of the config file that declares them, not the working directory.

## PHPUnit 11 fails on deprecated XML

A deprecated attribute in `phpunit.xml` (for example `cacheResultFile`, or the old `listeners` element) makes PHPUnit 11 exit with code 1 even when every test passes. Inside a `composer test` chain this looks like a test failure but is a configuration warning. Migrate the config: use `cacheDirectory`, and move listeners to `extensions` and bootstrap entries.

## JWT keys and the API test suite

If the dev and test environments share the same `config/jwt/` keypair but use different passphrases, the API test suite cannot decrypt the key and reports `bad decrypt`. The fix is to regenerate the keypair without a passphrase, so the unencrypted key loads in both environments. Suspect this before any application bug when the API suite turns red right after a restart or a test database rebuild.

## Every theme's assets are built for you

`bin/install` builds all the theme assets itself: it runs `importmap:install`, `tailwind:build` and `sass:build` when those commands exist. Flexy is an AssetMapper plus Tailwind CLI theme; the `default-twig` back office (since 1.0.0-beta9) is an AssetMapper plus sass-bundle theme. No `npm install`, no bundler step, no Node anywhere.

An admin that renders with no styling means `sass:build` has not run: the core predates 3.0.0-beta4 (its installer does not know the command), or the stylesheet needs a rebuild after a `composer update` on the theme:

```bash
php bin/console sass:build
```

After `template:set`, run `tailwind:build` in a new process: the entry stylesheet is computed when the container is built, from the active theme, so the same process still builds the previous theme's sheet.

Deploying to production adds a step that no install script runs for you: `asset-map:compile`, which rebuilds the stylesheets of both themes minified and writes the mapped assets into the public directory. Run `importmap:install` before it, after a theme update above all: the new release may import a package the old one did not. AssetMapper's dev server, which serves them on the fly during development, follows the debug flag and is off in production, so a front office deployed without the compile loads with no CSS and no JavaScript.

## A missing GitHub token fails an install on an unrelated message

Composer needs a GitHub token to fetch `thelia/thelia-recipes`. Without one, Symfony Flex does not stop: it falls back to auto-generated recipes, so Thelia's `config/packages/*.yaml` files are never written. The install proceeds and dies much later on a message that names none of this:

```
You must either configure a "public_key" or a "secret_key"
```

Check Composer's authentication and the contents of `config/packages/` before reading that message literally.

## LiveComponents return 404

The `/_components` route must carry `ignore_thelia_view: true` in its defaults. Without it, `Thelia\Core\EventListener\ViewListener` answers `kernel.view` with a themed view, `/_components/...` matches no front-office view, and every LiveComponent round-trip answers 404. The current `thelia/thelia-recipes` recipe sets it, but Flex never rewrites a routing file that already exists, so a project created before it keeps the old one:

```yaml
# config/routes/ux_live_component.yaml
live_component:
    resource: '@LiveComponentBundle/config/routes.php'
    prefix: '/_components'
    defaults:
        ignore_thelia_view: true
```

The same flag is the general opt-out from Thelia's view rendering: any route whose controller returns something the theme should not wrap needs it in its defaults. Nothing in the core ever sets it; it comes from route configuration only.

## A stale test container that `cache:clear` cannot fix

PHPUnit runs with `APP_DEBUG=0`, so Symfony never invalidates the compiled test container when a constructor signature, an API serialization group or a template changes. `cache:clear --env=test` boots into a different container hash and fixes nothing; `cache:warmup` keeps the stale metadata. Remove the directory:

```bash
rm -rf var/cache/test
```

Add `var/propel/test/` to the removal after a vendor or bundle resync. Symptoms: `ArgumentCountError`, `ServiceNotFoundException` on a service that exists, or hundreds of failures right after a rebase.

## The console refuses to start without `APP_SECRET`

The core encrypts the API keys of its AI connections with a key derived from `kernel.secret` (`Domain/Ai/Vault/AiKeyCipher`), and the service throws when the secret is empty, so commands fail before they run. `.env.local` is not read under `APP_ENV=test`: a CI job or a test shop needs `APP_SECRET` set in its own environment.

## A module setting or the SMTP password cannot be saved

`EncryptionKeyException` means `THELIA_ENCRYPTION_KEY` is missing or invalid. The shop runs without it and only refuses to store a secret, so an updated shop shows the error long after the update, on the first configuration screen that saves an API key.

```bash
php Thelia thelia:secrets:generate-key      # prints a key: declare it in the environment, or in the Symfony secrets vault
php Thelia thelia:secrets:encrypt           # encrypts what is still stored in clear; --dry-run counts only
```

It is a key of its own, not `APP_SECRET`, and the same on every server that shares the database. To change it, declare the new key in its place, then run `thelia:secrets:encrypt` once with the old one in `THELIA_ENCRYPTION_PREVIOUS_KEY`. A database copied to another environment needs the key it came from, or its secrets typed again. Once the secrets are encrypted, older code cannot read them: to go back, restore the dump taken before the update.

## PHPStan reports a hundred missing classes after clearing `var/propel`

The generated Propel models live under `var/propel/<env>/model/`. Removing that directory (or running on a fresh clone) makes PHPStan and `lint:twig`/`lint:yaml` fail on classes that are not missing but not generated yet. Run `bin/test-prepare` (or the model generation) first, and run the linters with `--env=test` after it.

## PHPUnit warnings exit 0

`phpunit.xml.dist` sets neither `failOnWarning` nor `failOnNotice`. A PHP warning is printed and the run still counts green. Read the summary line, and use `set -o pipefail` when piping the output.

## `ddev composer` hides the failing output

On a non-zero exit, `ddev composer <cmd>` shows only stderr, which hides PHPUnit's report. Run `ddev exec composer <cmd>` to see the whole output. Also, `composer` inside the container resolves to the project's vendored proxy, whose autoloader shadows a Composer plugin class present in the project's vendor tree; a plugin-related crash inside DDEV is not reproducible on the host for that reason.

## `thelia/config` overwrites the local schema

`composer install` extracts the published `thelia/config` package over `local/config/schema.xml`. On a project carrying a schema change that is not released yet, the install silently reverts the schema before Propel generation, and every model built from it lacks the new columns. Restore the file after `composer install` and before `bin/install`, and remember that a schema-only pull request stays red until the package is released.

## Composer refuses an advisory-only version

Composer 2.10 and later refuse by default to install a version covered by a registered security advisory. An exact pin on a series whose every release carries an advisory becomes unsolvable, with a message that names none of this ("could not be found in any version"). Widen the constraint or opt out explicitly.

## `composer-patches` on shared hosting

`cweagans/composer-patches` downloads patches into `/tmp/composer-patches`. On a shared host where that folder belongs to another account, the patch fails after the packages were extracted, leaving them unpatched. Run Composer with a `TMPDIR` that belongs to the account, then `composer reinstall <patched package>` to apply the patch.

## `installer-paths` reinstalls over a local clone

A package installed through `installer-paths` (modules, themes) is reinstalled from the registry by any `composer update` or `composer require`, over the directory it targets. A local development clone placed there is clobbered. Use a path repository with `symlink: true` for local work.

## Moving a shop to a new minor

```bash
composer update                                   # the core and the four themes together
php local/setup/update.php                        # --no-interaction in a pipeline: it also answers yes to the backup and to the restore
php Thelia module:refresh                         # applies the schema changes of the modules
php Thelia thelia:secrets:encrypt                 # once, with THELIA_ENCRYPTION_KEY declared
php Thelia mail:check-messages                    # stored e-mails the sandbox would refuse
php Thelia thelia:search:reindex                  # with a search engine installed
php Thelia cache:warmup --env=prod                # then, in production, the assets:
php Thelia importmap:install --env=prod
php Thelia asset-map:compile --env=prod
```

Read `UPGRADE-3.x.md` of the target minor in `thelia/thelia` first. Two failures come up again and again: a screen of a module answers 500 on an unknown column because `module:refresh` was skipped, and a shop that copied a core class (`Thelia\Model\Order`) answers 500 on its first page because the copy lacks the new methods. Compare every copied class with the new source.

A class that extends or decorates a core service declares the arguments its constructor gained and passes them to the parent. The constructors of services are outside the compatibility promise, so expect this at each minor.

## A core upgrade runs Flex recipes

`composer update` of the core installs new bundles through their Flex recipes, which write `config/packages/*.yaml`, routes and `.env.dist` entries. Read and commit them with the lock, and update only the packages concerned (`composer update thelia/core thelia/config thelia/setup ...`): `-W` also moves every unrelated dependency it can, a few dozen packages where a few were needed.

A deprecation from LiipImagineBundle about `Templating\Helper\FilterHelper` at each container build comes from a project created before the recipe turned that integration off: set `templating: false` under `liip_imagine` in `config/packages/liip_imagine.yaml`.

## Module assets are copied once

The assets a module serves to a theme (back-office JS, CSS) are copied to `public/assets/<template>/<module>/` the first time they are requested, then never refreshed unless debug mode is on with `process_assets`: after a module update or a switch to a path repository, production keeps serving the old file. A cache clear does not touch `public/assets`; delete the module's folder there at each deployment.

## Production cache: purge, then warm up

Purging `var/cache/prod` must always be followed by an explicit `cache:warmup`. The LiveComponents template map is produced by a cache warmer that nothing rebuilds lazily, so a purged-but-not-warmed production answers `500` on the first component render. `cache:clear` in production is the wrong tool for the same reason (see the Thelia console section).

## `thelia:dev:db:diff` is never empty

The command diffs a database against the Propel schema (`local/config/schema.xml`) and prints the SQL that would align them. Even a fresh install is not at zero: thousands of lines of `TIMESTAMP`/`DATETIME` type and foreign key name differences. Reading "no output" as the success criterion of an upgrade never works.

To check an upgrade, compare two diffs of the same code: the database moved up by `setup/update.php` and a fresh install. The noise cancels, and any line left is a structure the update scripts did not bring (column, index, foreign key).

```bash
php bin/console thelia:dev:db:diff > updated.sql                        # database that was moved up
DATABASE_NAME=thelia_fresh php bin/console thelia:dev:db:diff > fresh.sql   # fresh install, other database
.github/scripts/upgrade/compare-schema.sh fresh.sql updated.sql         # in thelia/thelia
```

The script also fails when the fresh install itself lacks a column or table of `schema.xml` (`setup/thelia.sql` behind the schema). Rebuild the container and the Propel models before each diff.

## Waiting for a long command

Chaining `sleep N && <command>` to wait for a build or a CI run is refused by the coding agent's safety layer. Poll with the harness's monitoring tool (a bounded `until` loop with a timeout) or run the command in the background and let its completion notify you.
