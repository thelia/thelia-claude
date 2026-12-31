# Thelia 3 Modules - Skeleton, lifecycle, persistence

> Stack: SF 7.4 LTS, AP 4.4, PHP 8.3 or later, Propel ORM. Modules are loaded from the DB (`ModuleQuery::getActivated()`).

## 1. Module discovery

`local/modules/` takes PRIORITY over `vendor/thelia/modules/` (`Module::getModuleDir()`, `Model/Module.php:350-355`).

Composer autoload: both directories are declared as PSR-4 with no namespace prefix (`composer.json`). `MyModule\MyModule` resolves normally through Composer.

`module:refresh` scans `THELIA_MODULE_DIR` and `THELIA_LOCAL_MODULE_DIR` for `module.xml` files (`ModuleManagement.php:56,69`) and inserts them into the DB (table `module`).

Single source of truth at boot: `ModuleQuery::getActivated()` (`TheliaKernel.php:372`). A module present on the filesystem but absent from the DB is invisible.

## 2. `configureServices()` - DI entry point

REQUIRED since the "auto-register module classes" revert. Without an override, ZERO module services are in the container (`BaseModule.php:474-477` returns a no-op).

Called in `core/lib/Thelia/Config/Resources/services.php:121` during the PHP-DSL container boot, BEFORE `loadModulesConfiguration()` (which loads `config.xml`) at `TheliaKernel.php:374`.

```php
public static function configureServices(ServicesConfigurator $services): void
{
    $services->load(self::getModuleCode().'\\', __DIR__)
        ->exclude([__DIR__.'/I18n/*', __DIR__.'/Config/**/*.php', __DIR__.'/Tests/*', __DIR__.'/MyModule.php'])
        ->autowire()
        ->autoconfigure();
}
```

`autoconfigure()` activates ALL relevant tags:
- `BaseHookInterface` -> `hook.event_listener` (`TheliaKernel.php:503-505`)
- `LoopInterface` -> `thelia.loop` (`TheliaKernel.php:492-495`)
- `FormInterface` (Thelia) -> `thelia.form` (`TheliaKernel.php:497-500`)
- `ResourceAddonInterface` -> `thelia.api.resource.addon` (`TheliaKernel.php:476`)
- `EventSubscriberInterface` -> `kernel.event_subscriber` (native Symfony)
- `ContainerAwareInterface` (commands) -> `console.command` / `thelia.command`
- API filters (`FilterInterface`) -> `thelia.api.propel.filter`
- Query extensions -> `thelia.api.propel.query_extension.collection|item`

## 3. `module.xml` - metadata

Target XSD: `module-2_2.xsd`, namespace `http://thelia.net/schema/dic/module`. The old v1 XSD without namespace is legacy.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<module xmlns="http://thelia.net/schema/dic/module"
        xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xsi:schemaLocation="http://thelia.net/schema/dic/module http://thelia.net/schema/dic/module/module-2_2.xsd">
    <fullnamespace>MyModule\MyModule</fullnamespace>
    <descriptive locale="fr_FR"><title>Mon module</title></descriptive>
    <descriptive locale="en_US"><title>My module</title></descriptive>
    <languages><language>fr_FR</language><language>en_US</language></languages>
    <version>1.0.0</version>
    <authors><author><name>Your Name</name><email>you@example.com</email></author></authors>
    <type>classic</type>
    <thelia>3.0.0</thelia>
    <stability>alpha</stability>
    <mandatory>0</mandatory>
    <hidden>0</hidden>
</module>
```

Required fields: `<fullnamespace>`, `<descriptive locale><title>`, `<version>`, `<type>` (`classic|delivery|payment|marketplace|price|accounting|seo|administration|statistic`), `<stability>` (`alpha|beta|rc|prod|other` - `production` is not a valid value and fails XSD validation).

`<thelia>` holds the minimum core version a module needs: `3.0.0` for a Thelia 3 module.

Optional: `<required><module version="x.y">Code</module>` (dependencies), `<thelia>` (min version), `<mandatory>` (1 = cannot be uninstalled), `<hidden>`.

## 4. `config.xml` - OPTIONAL

The whole file is optional: the kernel loads it only when it exists. Keep it ONLY for:

- `<exports>` / `<imports>` (Thelia import/export channels)
- `<parameters>` (Symfony parameters specific to the module)
- `<loop name="alias" class="...">` when a short alias differs from the auto snake_case name

DO NOT add these any more:

| Element | Why obsolete |
|---|---|
| `<services>` (business services) | Covered by `configureServices()` |
| `<hooks>` | Auto-tagged from `BaseHookInterface` |
| `<loops>` (except aliases) | Auto-tagged + auto snake_case name |
| `<forms>` | Auto-tagged from `FormInterface` + `getName()` |
| `<commands>` | Auto-tagged `console.command` / `thelia.command` |
| Module `routing.xml` | `ModuleAttributeLoader` scans `Controller/` |

## 5. Lifecycle methods (`BaseModuleInterface`)

| Method | When | Use |
|---|---|---|
| `install(?ConnectionInterface)` | First install (rare) | Initial setup before activation |
| `preActivation(?ConnectionInterface): bool` | Before activate save | Guard. `false` blocks activation + exception (`BaseModule.php:92-94`) |
| `postActivation(?ConnectionInterface)` | After save activate=1, SAME TRANSACTION | Seed + insertSql. **Exception = rollback AND `setActivate(0)`** |
| `update($from, $to, ?ConnectionInterface)` | When DB version != module version | SQL migrations via `Config/update/*.sql` |
| `preDeactivation(?ConnectionInterface): bool` | Before deactivate save | `false` blocks deactivation |
| `postDeactivation(?ConnectionInterface)` | After save activate=0 | Cleanup cache, optional data |
| `destroy(?ConnectionInterface, bool $deleteData)` | Physical removal | DROP tables if `$deleteData` |
| `getHooks(): array` | Activation + `module:refresh` | Declares hook positions DEFINED by the module (extension points for other modules) |

Canonical `postActivation` pattern:
```php
public function postActivation(?ConnectionInterface $con = null): void
{
    if (!self::getConfigValue('is_initialized', false)) {
        (new Database($con))->insertSql(null, [__DIR__.'/Config/TheliaMain.sql']);
        $this->seedDefaultData($con);              // SEED INSIDE THE GUARD
        self::setConfigValue('is_initialized', true);
    }
}
```

**Strict rule**: ALL code in `postActivation()` (insertSql, Propel seed, default hook creation, fixtures) MUST be inside the `if (!is_initialized)` block. Outside the guard = re-executes on every reactivation, causing N+1 on all customers/products, timeout risk in production, duplicate data, and unexpected side effects.

**Propel seed on first activation**: `MyModule\Model\*` Propel classes are generated under `var/propel/{APP_ENV}/model/`, and only after `module:post-activate-all` (`bin/install`). A `Class not found` on a module model later in the project life is the same cache being stale, not a namespace error. If the seed instantiates `MyModuleQuery::create()` directly in `postActivation()`, the first pass results in `Class not found`. Three solutions:
1. Seed via raw SQL in `Config/TheliaMain.sql` (simplest, guaranteed idempotent via `INSERT ... ON DUPLICATE KEY UPDATE`)
2. Seed in a dedicated command `app:my-module:seed` launched after `module:post-activate-all`
3. Lazy pattern: detect `class_exists(MyModuleQuery::class)` before seeding, otherwise defer

Solution 1 is recommended for simple seeds; solution 2 for complex seeds (loop over existing entities).

Activation flow via BO: dispatch `TheliaEvents::MODULE_TOGGLE_ACTIVATION` -> `checkToggleActivation` (prio 255) -> `toggleActivation` (prio 128) -> `activate()` or `deActivate()` -> cache clear.

CLI: `ModuleManagement::installModule()` validates, inserts into DB, dispatches `MODULE_TOGGLE_ACTIVATION`. `module:post-activate-all` is run by `bin/install`.

The module's title and description (`module_i18n`) are copied from `module.xml` at install only (`ModuleManagement::saveDescription()`), so that an administrator's edits survive updates. A title changed in a later release never reaches an installed shop: rewrite it in `update()` when it matters, for example a payment module whose title is shown to buyers.

## 6. Routes

Canonical convention: PHP 8 `#[Route]` on controllers. `ModuleAttributeLoader` (`ModuleAttributeLoader.php:35`) scans `Controller/` of each active module with `AttributeDirectoryLoader` + `AttributeRouteControllerLoader`.

`routing.xml` is deprecated for modules. `#[Route]` attributes are the only documented way to declare module routes. An empty or fully commented `Config/routing.xml` is still loaded and raises a deprecation: delete the file once the routes are attributes.

Module prefix: override `static getRoutePrefix(): string` (NOT the deprecated `getAnnotationRoutePrefix()`).

```php
#[Route('/admin/mymodule', name: 'mymodule_')]
final class FooController extends BaseAdminController
{
    #[Route('', name: 'list', methods: ['GET'])]
    public function list(): Response
    {
        if ($response = $this->checkAuth(AdminResources::MODULE, ['MyModule'], AccessManager::VIEW)) {
            return $response;
        }
        return $this->render('mymodule.list');
    }
}
```

HTTP routing goes through a CMF `ChainRouter` assembled by `RegisterRouterPass` (`core/lib/Thelia/Core/DependencyInjection/Compiler/RegisterRouterPass.php`), four routers tried by descending priority:
- `router.rewrite` (prio 1024) — `RewritingRouter`, SEO URLs stored in `rewriting_url`; a miss falls through to the next router.
- `router.default` (prio 512) — the standard Symfony router. It loads the core PHP routes plus the tagged `routing.loader` services: `ModuleAttributeLoader` (`#[Route]` of active modules, prefixed by `getRoutePrefix()`), `TemplateAttributeLoader` (routes declared in the active themes' `src/`) and the deprecated `ModuleXmlLoader`. `ModuleAttributeLoader` is a loader feeding this router, not a router of its own.
- `router.front` (prio 128) — XML routes of the Front module, including the catch-all `/{_view}`. It exists only while the Front module is active: a bare install without it (some test kernels, a headless API deployment) has no `router.front` service, and code that references the service by id fails there.
- `router.admin` (prio 0) — routes of the active back-office bundle.

Diagnostic trap: `bin/console debug:router` and `router:match` only query `router.default`. A URL can match in HTTP (via `router.rewrite`, `router.front` or `router.admin`) without appearing there. To know which router and controller really served a request, read the WebProfiler request panel (`curl -D-` for the `X-Debug-Token`, then `/_profiler/<token>?panel=request`), or `grep -rl <route-name> var/cache/dev/routing/` to see which router compiled it.

Note: `BaseController` has `#[Required]` setters -> NEVER use `final readonly` on a Thelia controller. `final readonly` remains required for services and DTOs.

## 7. Propel persistence

### 7.1 `schema.xml`

`SchemaLocator::findForAllModules()` (`SchemaLocator.php:29,46`) scans `*/Config/*schema.xml` in both module directories and merges with the core schema.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<database defaultIdMethod="native" name="TheliaMain"
          xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          xsi:noNamespaceSchemaLocation="../../../../core/vendor/propel/propel/resources/xsd/database.xsd">
    <table name="my_module_entity" namespace="MyModule\Model">
        <column autoIncrement="true" name="id" primaryKey="true" required="true" type="INTEGER" />
        <column name="visible" type="TINYINT" />
        <behavior name="timestampable" />
        <behavior name="i18n">
            <parameter name="i18n_columns" value="title, description" />
        </behavior>
    </table>
    <external-schema filename="local/config/schema.xml" referenceOnly="true" />
</database>
```

Required: `name="TheliaMain"` on `<database>`, `namespace="MyModule\Model"` on each `<table>`. `external-schema` is required whenever you have a `<foreign-key>` pointing to core tables (customer, order, product...).

Common behaviors: `timestampable` (created_at/updated_at), `i18n` (generates `*_i18n` + `setLocale()/getTitle()`).

### 7.2 SQL migrations

Convention: `Config/update/{version}.sql`, merged by `version_compare`.

```php
public function update($currentVersion, $newVersion, ?ConnectionInterface $con = null): void
{
    $files = iterator_to_array(Finder::create()->name('*.sql')->depth(0)->in(__DIR__.'/Config/update'), false);
    usort($files, static fn ($a, $b) => version_compare($a->getBasename('.sql'), $b->getBasename('.sql')));
    $database = new Database($con);
    foreach ($files as $file) {
        $version = $file->getBasename('.sql');
        if (version_compare($version, (string) $currentVersion, '>') && version_compare($version, (string) $newVersion, '<=')) {
            $database->insertSql(null, [$file->getPathname()]);
        }
    }
}
```

Both bounds matter. Without `<= $newVersion`, a script already shipped for a later version replays on the next update and fails (`Duplicate column`). `sortByName()` sorts `3.10.0.sql` before `3.2.0.sql`: sort with `version_compare`.

No auto-generated Doctrine/Propel migrations - only raw SQL via `Thelia\Core\Install\Database::insertSql()`.

### 7.3 Propel ORM - basic rules

```php
// CRUD
$product = ProductQuery::create()->findPk($id);
$products = ProductQuery::create()->filterByVisible(true)->orderByPosition()->find();

// Joins via useQuery/endUse
$products = ProductQuery::create()
    ->useProductCategoryQuery()
        ->filterByCategoryId($categoryId)
    ->endUse()
    ->find();

// i18n
$category->setLocale('fr_FR')->getTitle();

// Connection
$con = Propel::getConnection('TheliaMain');
```

Rules:
- Each `->save()` persists IMMEDIATELY (no Doctrine `flush()`, no `EntityManager`).
- No Doctrine, ever.

### 7.4 Strict Propel setter types

Generated setters are natively typed and, under `declare(strict_types=1)` (the norm throughout T3), reject any coercion:

- **`TINYINT` columns** (`visible`, `activate`, `active`, `native`, `is_default`, `is_free_text`, `default_folder`, `default_category`, `unsubscribed`...) -> setter `?int`. Pass `0`/`1`, **never** `true`/`false`: `setVisible(false)` raises `TypeError: Argument #1 ($v) must be of type ?int, bool given`. Toggle: `setVisible($obj->getVisible() ? 0 : 1)`. Mass update: `update(['Visible' => 0])`.
- **`DECIMAL` columns** (`price`, `weight`, `amount`...) -> setter `?string`. Pass a string (`'12.5'`), **never** a `float`.
- **`INTEGER` columns** -> setter `?int`.

Note: these constraints apply to **Propel models**. Native PHP Event classes (`$event->setActive(true)`) keep their own types (often `bool`) - do not confuse the two.

### 7.5 Propel query traps

- **`_or()` ORs the next filter with the last criterion only**: `$query->filterByStatus($s)->filterByType($t)->_or()->filterByRef($r)` produces `status AND (type OR ref)`, not an OR over the whole WHERE. `filterBy*()` on a column that already has a criterion ANDs onto it; only a direct `add()` replaces the entry of the same key. To make a grouped OR explicit, use `condition()` + `combine()`:
  ```php
  $query
      ->condition('c1', OrderTableMap::COL_REF.' LIKE ?', $needle)
      ->condition('c2', OrderTableMap::COL_INVOICE_REF.' LIKE ?', $needle)
      ->combine(['c1', 'c2'], 'OR');   // WHERE (existing filters) AND (c1 OR c2)
  ```
- **`Criteria::NOT_IN` / `IN` on an empty array**: `filterById([], Criteria::NOT_IN)` does not generate a valid clause and **returns all rows**. Always guard with `if ($ids !== []) { ... }` before applying the filter.
- **`Model::TABLE_MAP`** returns the **PHP FQCN** (`\Thelia\Model\Map\OrderTableMap`), not the SQL table name. For a column name in raw SQL, use the `XxxTableMap::COL_*` constants (e.g. `OrderTableMap::COL_REF` = `'order.ref'`).

## 8. i18n

### Propel i18n (business DB data)
Behavior in `schema.xml`:
```xml
<behavior name="i18n">
    <parameter name="i18n_columns" value="title, description" />
</behavior>
```
Generates a `*_i18n` table + `setLocale('fr_FR')->getTitle()` methods.

### Symfony Translation (UI strings)
`MyModule/I18n/{locale}.php` (Thelia format: array<string,string>) or `translations/`. Domain = module code in lowercase.

```php
// MyModule/I18n/fr_FR.php
return [
    'My message' => 'Mon message',
];
```

```php
// Preferred usage: injection
public function __construct(private TranslatorInterface $translator) {}
$this->translator->trans('My message', [], 'mymodule');
```

#### The TWO translators (central trap)

T3 runs two translation systems with different default domains:

| Call | Actual service | Default domain | Loaded from |
|---|---|---|---|
| **PHP** `$this->translator->trans('X')` (injected `TranslatorInterface`) | `Thelia\Core\Translation\Translator` (alias of `TranslatorInterface`) | **`core`** (`$domain ??= 'core'`) | Thelia catalogs (`I18n/*.php` from modules, core) |
| **Twig** `{{ 'X'\|trans }}` | Symfony FrameworkBundle `translator` (not overridden by Thelia) | **`messages`** | `translations/` + `framework.translator.paths` |

Consequences:
- **In PHP, always specify the module domain** (`trans('X', [], 'mymodule')`): without it, the `core` catalog is queried, not the module's.
- **Fallback = raw key**: if the key is missing from the catalog, `Translator::trans()` returns `strtr($id, $parameters)` - the source string as-is (gettext model: the string IS the key). An untranslated string displays in plain text (often the English source), with no error - a silent trap if you assume the translation is loaded.

#### Translation domains follow the template folders

A module's BO domains are derived from its template directories: `<module>.bo.default` exists only while `templates/backOffice/default/` (Smarty) does. Removing that folder unregisters the domain, and every string using it falls back to the raw key. When porting to Twig, move `I18n/backOffice/default` to `I18n/backOffice/default-twig` and use `<module>.bo.default-twig` everywhere, forms included.

#### `Lang::getDefaultLanguage()` is not the request locale

`Lang::getDefaultLanguage()` returns the language marked as default **in the store** (often `en_US` on a fresh install), independent of the current user. To create/display i18n content in the active interface language, use `$request->getLocale()` - never the default language. A common mistake: content created from a `fr_FR` UI gets persisted in `en_US` because the controller passed the store default language as the locale.

**Trap**: `Translator::getInstance()` can throw `RuntimeException` if the singleton is not initialized (tests, CLI). Prefer injected service.

## 9. Composer distribution

```json
{
  "name": "vendor/my-module",
  "type": "thelia-module",
  "license": "LGPL-3.0-or-later",
  "require": {"thelia/installer": "~1.1"},
  "extra": {"installer-name": "MyModule"}
}
```

`thelia/installer` copies to `vendor/thelia/modules/{installer-name}/`. Modules in `local/modules/` do NOT need a `composer.json`.

## 10. Traps

| Trap | Fix |
|---|---|
| `getModuleCode()` != first FQCN segment | folder = class = FQCN root (`RegisterHookListenersPass:81` `explode('\\')[0]`) |
| `local/modules` silently overrides `vendor/thelia/modules` | use distinct names |
| `postActivation()` not idempotent | `is_initialized` guard + `setConfigValue` |
| `Thelia\Install\Database` (without `\Core`) | use `Thelia\Core\Install\Database` |
| `new Database($con->getWrappedConnection())` | `new Database($con)` - accepts `ConnectionInterface` |
| `getRequest()` from BaseModule in CLI | guard `$container->has('request_stack')` |
| `RegisterHookListenersPass` DB query at compile time | DB must be available at cache warmup |
| Module removed from disk (or its files deleted) while still active in the database | the container fails to build, console and site both break: run `module:deactivate <Module>` BEFORE removing the files |
| `ConfigQuery::read()` returns a stale value | PSR `thelia_config` cache (see §11) - force via `ConfigQuery::write()` or purge |
| `update()` or `postActivation()` hangs on an `ALTER TABLE` | the core runs both inside a transaction (`ModuleManagement::updateModule`); the transaction keeps a metadata lock on the tables it touched, so DDL sent through another connection waits for it forever on MySQL 8. Run the module's SQL through the `$con` it receives (`new Database($con)`), never through a second `Propel::getConnection()` or PDO handle |

### Settings that hold a secret

An API key, a password or a signing key is declared by its name in the module class. The core then encrypts it in the database with `THELIA_ENCRYPTION_KEY`:

```php
public static function getSecretConfigNames(): array
{
    return ['api_key', 'webhook_secret'];
}
```

`getConfigValue()` and `setConfigValue()` still take and return the value in clear, so nothing else changes in the module. On a core before 3.5 the method is never called, which lets one release serve both.

- Read a secret with `getConfigValue()` only. A SQL query or the raw `ModuleConfigI18n` row gives the encrypted text (`thelia:enc:v1:...`).
- A value saved before the declaration stays in clear until it is saved again, or until `php Thelia thelia:secrets:encrypt` runs.
- Without a key, `setConfigValue()` on a declared name throws `EncryptionKeyException`. Catch it in the configuration controller and show its message, which names the variable to set.
- The admin API never returns a declared secret. Do the same on the configuration screen: show whether a value is stored, and keep the stored one when the field comes back empty.
- A shop that lost its key cannot read its secrets: `getConfigValue()` throws `SecretDecryptionException`. Do not read one on every page.

### Configuration cache `thelia_config`

`ConfigQuery::read()` does NOT read the `config` table on every call: `ConfigCacheService` caches a snapshot of all configs in the PSR `thelia.cache` pool (key `thelia_config`). Consequences:
- A direct SQL `UPDATE` on the `config` table **does not invalidate** this cache -> `read()` may return the old value. Use `ConfigQuery::write()` (updates DB + cache) or force `ConfigCacheService::initCacheConfigs(true)`.
- `bin/console cache:clear` may not purge this pool depending on its config. `php Thelia cache:clear` purges more completely (see below).
| A statement of `Config/TheliaMain.sql` or `Config/update/*.sql` silently not run | `Database::insertSql()` splits on `";\n"`: end every statement with `;` and a newline, never two statements on one line |
| `update()` never replays after merging two branches | both bumped `module.xml` to the same version; the core calls `update()` only when the declared version is greater than the stored one. Fix the version when the branch is merged, not when it is opened |
| A data fix in `update()` overwrites a value the merchant changed | condition it on the version being left (`version_compare($currentVersion, 'x.y.z', '<')`); only writes that fill what is missing may run on every update |
| Container fails only outside debug, on a module with a lowercase `tests/` folder | `exclude()` is case-sensitive: exclude `Tests/*` and `tests/*` (and `I18n/*`) relative to the module; PHPUnit is absent in production |

## 11. Useful CLI commands

Two CLI entrypoints coexist:
- **`php Thelia X`** - Thelia-aware bootstrap. **Required** for Thelia commands: `template:set`, `*:demo:import`, `admin:create`, `admin:updatePassword`, `module:*`, and **`cache:clear`** (more complete purge, including Thelia PSR pools like `thelia_config`). `bin/console template:set` crashes.
- **`bin/console X`** - pure Symfony console. OK for `lint:twig`, `debug:router`, `debug:container`, `debug:event-dispatcher`.

```bash
ddev exec php Thelia cache:clear
ddev exec php Thelia module:activate MyModule
ddev exec php Thelia module:refresh
ddev exec php Thelia module:post-activate-all
ddev exec php Thelia module:generate MyModule
ddev exec php Thelia module:generate:model MyModule --generate-sql
ddev exec php Thelia admin:create
```

## 12. CI and releases of a module

Modules of the `thelia-modules` organisation share one CI and one auto-release, both from `thelia-modules/ReusableWorkflow`. A module's `.github/workflows/ci.yml` only calls it:

```yaml
on:
  pull_request:
    branches: [ main ]
  push:
    branches: [ main ]
permissions:
  contents: read
jobs:
  ci:
    uses: thelia-modules/ReusableWorkflow/.github/workflows/module_ci.yml@main
```

Jobs of `module_ci.yml`:

| Job | What it proves |
|---|---|
| Version bump (PRs only) | a PR that changes shipped files moves `<version>` of `Config/module.xml` past the base branch, to a version that has no tag yet |
| Install on published Thelia | a new shop from Packagist (`thelia/thelia-project`) with the module in place, `bin/install`, module activation, container lint, cache warmup, storefront and back-office login served |
| PHPStan level 0 on published Thelia | every class, function and method the module calls exists in the **published** core |
| Module tests | the module's PHPUnit tests, run inside `thelia/thelia` `main` (skipped when there is none) |
| Signal: install on Thelia main | the install job against the development tip of the core; informational, never fails the workflow |

**Release rules.** The auto-release (`auto_release.yml`, on every push to `main`) tags and publishes `<version>` of `Config/module.xml` when that version has no tag yet.
- A PR that changes code the module ships bumps `<version>` to a version that was **never tagged**. Merged without a bump, nothing is published and the run on `main` goes red; the next PR must then bump. Two PRs aiming at the same version: the second takes the next one.
- Files that are not shipped need no bump: `*.md`, `docs/`, `.github/`, `Tests/` and `tests/`, `phpunit*.xml(.dist)`, `phpstan*.neon`, `rector.php`, `.php-cs-fixer*`, `.gitignore`, `.gitattributes`, `.editorconfig`, `.scrutinizer.yml`, `LICENSE*`, `COPYING*` (the `not_shipped` regex of both scripts).

**Optional dependencies and PHPStan.** The level 0 job sees the published core only. Symbols of the core that the module guards with `class_exists()` / `interface_exists()` (a newer core API, an optional module) are reported as unknown. List them in a `phpstan-baseline.neon` at the module root; the job includes it when present:

```neon
parameters:
    reportUnmatchedIgnoredErrors: false
    ignoreErrors:
        -
            message: '#^Instantiated class Vendor\\Optional\\Model\\Thing not found\.$#'
            count: 1
            path: Controller/ThingController.php
```

**Tests.** The job runs `phpunit.xml.dist` / `phpunit.xml` of the module when present, from the root of the Thelia checkout, the module being copied to `local/modules/<Code>`. The checkout holds the module, `Cheque` and `CustomDelivery`, and nothing else: no demo data, no other module. The database is `thelia_test` (module tests may refuse a name that does not end with `_test`), and the job writes an empty `bootstrap.php` at the root when there is none, for bootstraps written for a `thelia-project` root (`require getcwd().'/bootstrap.php'`). A test that needs an order, a customer or another payment module builds it with `FixtureFactory` (never `markTestSkipped` when the data is missing, never a random `findOne()`), and a test that renders a shared hook asserts on the module's own markup, not on the whole hook output. From there the bootstrap of the core is three levels up:

```xml
<phpunit bootstrap="../../../tests/bootstrap.php" ...>
```

Without a config of its own, the core's `phpunit.xml.dist` runs the module's `Tests/` or `tests/` directory, with `bootstrap.php` of that directory when it has one. A bootstrap that does not load the core's `tests/bootstrap.php` (Composer autoloader and generated Propel models) must find the autoloader itself.

**Reading a red job.** "Signal: install on Thelia main" runs with debug on and the module in `local/modules`: it is the job that shows a `configureServices()` that throws (see the exclusion trap in the main skill), while the published install, without debug, stays green. The GitHub annotations of a job stop at 10 errors: for the full PHPStan list, reproduce the job locally (published shop from Packagist with the module as a path repository, then the `phpstan.sh` of `ReusableWorkflow`). A module still tested with `PHPUnit_Framework_TestCase` is ported to `PHPUnit\Framework\TestCase` (and `IntegrationTestCase` when it reads the database).
