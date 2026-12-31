---
name: thelia3
description: "Thelia 3 (Symfony 7.4, API Platform, Propel, Flexy Twig front, default-twig back-office): modules and configureServices, auto-discovered hooks and loops, theme hooks, Flexy LiveComponents, resources() and attr(), facades, API resources, payment and delivery modules, tests. Use on a Thelia 3 project. Not for Thelia 2 (Smarty)."
---

# Thelia 3 - Module Development Guide

> Stack: Symfony 7.4 LTS, API Platform 4.4, PHP 8.3 to 8.5, Propel ORM. Front in Twig (Flexy, AssetMapper, Tailwind CLI), back-office in Twig via the default-twig theme. Email and PDF templates are Twig too. No Doctrine ORM, no Mercure; Messenger carries mails, webhooks, exports, imports and search indexing; Turbo ships with Flexy but Drive is off by default.

## 0. Install and version constraints

Thelia 3 is installed from tagged releases, not from a development branch. Since 3.0.0 every package has a stable release, so plain Composer defaults work:

```bash
composer create-project thelia/thelia-project my-shop
```

Constraints for an existing project:

| Package | Constraint |
|---|---|
| `thelia/core` | `^3.5` |
| `thelia/backoffice-default-twig-template` | `^2.0` (the 1.x theme does not work on a 3.5 core) |
| `thelia/flexy`, `thelia/email-default-template`, `thelia/pdf-default-template` | `^1.0` |
| `thelia/*-module` | the module's current major |

No `--stability` flag and no `"minimum-stability"` tweak are needed anymore; a project upgrading from a beta should remove its `"minimum-stability": "beta"` line.

Check the current tags of `thelia/core` and of each template before pinning a constraint; templates move on their own tracks. Update the core and the four templates in the same `composer update`. Thelia 3.5 is the last minor that runs on PHP 8.3; the next one needs PHP 8.4.

**An update that stays on the previous minor.** When the project's own `composer.json` still asks for an older major of a package the skeleton raised (the back-office theme, a payment module), `composer update` keeps the whole shop on the previous minor and reports no error. Check with `composer show thelia/core`, and find the package that blocks with `composer why-not thelia/thelia-skeleton <version> --locked`. To stay on a minor on purpose, pin the core (`"thelia/core": "~3.4.0"`): the skeleton's own constraint accepts any later 3.x core.

**When a fix you need is not released yet**, require the development branch of `thelia/core`, `thelia/config` and `thelia/setup` together (`dev-main`), and of the templates concerned, directly in the project's `composer.json`, with `"minimum-stability": "dev"` and `"prefer-stable": true`. `thelia/core` on `dev-main` carries the alias of the upcoming minor (`3.y.x-dev`), which sorts above every release of that minor: a module that declares `conflict: thelia/core <3.y.0` installs anyway, so pin the exact version of a module you bump during that time. Its constraint on `thelia/setup` and `thelia/config` also accepts tagged releases, so `prefer-stable` keeps a tagged `thelia/setup`: name all three explicitly in `dev-main`. While `thelia/setup` comes from a branch, the update script of the next version keeps growing after your database passed it, and `setup/update.php` only compares version numbers: replay that script at each deployment (scripts are re-runnable). Moving to the published tag of that same version needs one more replay: the database already carries the version number, and the published script holds the blocks merged since your last one (a front in 500 on a missing column otherwise). Replay it once, then drop the replay. Production goes on tags only: write down the tags you wait for and check them before going live.

**Composer needs a GitHub token.** Without one, Flex cannot reach `thelia/thelia-recipes`, silently falls back to auto-generated recipes, never writes Thelia's `config/packages/*.yaml`, and the install dies far downstream on `You must either configure a "public_key" or a "secret_key"`. See the `thelia3-tooling` skill.

The live branch of `thelia/thelia`, `thelia/docs` and the `thelia-templates/*` repos is `main`. The old `twig` branches have been deleted; Thelia 2 maintenance lives on the `2.6` branch of `thelia/thelia` and on the `thelia2` branch of the modules.

## 1. Decision router - "I want to..."

| Goal | Canonical approach | Reference |
|---|---|---|
| Create a module | `local/modules/MyModule/` (takes priority over `vendor/thelia/modules/`) | modules.md |
| Initialize module DI | `MyModule::configureServices()` static + `load()->autowire()->autoconfigure()` | modules.md |
| Declare metadata | `Config/module.xml` (XSD `module-2_2.xsd`) | modules.md |
| Persist a DB schema | `Config/schema.xml` Propel + `Config/TheliaMain.sql` | modules.md |
| Migrate a version | `Config/update/{version}.sql` + override `update()` | modules.md |
| Initialize after activation | `postActivation()` with `is_initialized` guard | modules.md |
| Prefix all module routes | `BaseModule::getRoutePrefix()` (NOT the deprecated `getAnnotationRoutePrefix()`) | modules.md |
| Define a route | PHP 8 `#[Route]` on Controller (auto-scanned by `ModuleAttributeLoader`) | modules.md |
| Expose an API resource | `PropelResourceInterface` + `PropelResourceTrait` | api-integration.md |
| Add i18n to a resource | `extends AbstractTranslatableResource` + `getI18nResourceClass()` | api-integration.md |
| Extend a native resource | `ResourceAddonInterface` + `ResourceAddonTrait` (auto-tagged) | api-integration.md |
| Filter an API collection | `#[QueryParameter]` with Thelia filter classes (`SearchFilter`, `OrderFilter`...) | api-integration.md |
| Secure an admin operation | path `/api/admin/*` (auto `ROLE_ADMIN`) + `security:` expression | api-integration.md |
| Secure a front authenticated operation | path `/api/front/account/*` (auto `ROLE_CUSTOMER`) | api-integration.md |
| Customize a query | `QueryCollectionExtensionInterface` (auto-tagged) | api-integration.md |
| Fetch data in Twig | `resources('/api/front/...')` | front-office.md |
| Read a contextual attribute | `attr('cart', '...')`, `attr('customer', '...')` | front-office.md |
| Interactive component (Ajax) | `#[AsLiveComponent]` + `LiveProp` + `LiveAction` | front-office.md |
| Static component | `#[AsTwigComponent]` (pure render) | front-office.md |
| Slider / modal / map JS | Stimulus controller in `assets/controllers/` | front-office.md |
| HTML web form | Thelia `BaseForm` + `validateForm()` + auto CSRF | code-patterns.md |
| Extend an existing form | listen to `TheliaEvents::FORM_AFTER_BUILD.{name}` | code-patterns.md |
| REST API form (modern) | DTO + `#[MapRequestPayload]` + Validator (to adopt) | code-patterns.md |
| Listen to a Thelia event | class + static `EventSubscriberInterface` | hooks.md |
| Back-office hook | `extends BaseHook` + `getSubscribedHooks()` (AUTO-tagged, NO XML) | hooks.md |
| Inject HTML in the front theme | implement `ThemeHookInterface` (AUTO-tagged `thelia.theme_hook`), theme declares points via `theme_hook()` | hooks.md |
| Legacy loop | `extends BaseLoop` (AUTO-tagged, snake_case auto, `@deprecated`) | hooks.md |
| Propel query or third-party API call in a controller/listener/component | NEVER inline - always via Repository / ApiClient with business-named methods | code-patterns.md §9 |
| Manipulate the cart | inject `CartFacade` (NOT `CartItemService`) | front-office.md |
| Handle checkout/payment | `CheckoutFacade::pay()`, `validateForOrder()` | front-office.md |
| Customer login/logout | `CustomerFacade::login()` / `logout()` | front-office.md |
| CLI command | `#[AsCommand]` + `extends ContainerAwareCommand` | code-patterns.md |
| Payment module | `extends AbstractPaymentModule` + `pay(Order)` + `isValidPayment()` | payment-delivery.md |
| Refund through the provider | implement `PaymentModuleWithRefundInterface` (`supportsRefund()`, `refund()`) | payment-delivery.md |
| Store an API key or a password | name it in `BaseModule::getSecretConfigNames()`, read it with `getConfigValue()` | modules.md |
| Search the catalogue, or plug a search engine | `SearchService`; implement `SearchEngineInterface` (auto-tagged) | code-patterns.md §12 |
| Run a recurring task | `#[AsCronTask(..., schedule: 'thelia')]` on a command | code-patterns.md §8 |
| Ask for a customer password | `Thelia\Domain\Customer\Validator\CustomerPassword` constraint | code-patterns.md §2 |
| Delivery module | `extends AbstractDeliveryModule` + `getPostage(Country)` | payment-delivery.md |
| Test a service | `extends IntegrationTestCase` + `createFixtureFactory()` | testing.md |
| Test an Action listener | `extends ActionIntegrationTestCase` + `dispatch()` | testing.md |
| Test an API endpoint | `extends ApiTestCase` + JWT login + `jsonRequest()` | testing.md |
| i18n DB data | Propel `i18n` behavior + `setLocale()->getTitle()` | modules.md |
| i18n UI strings | `MyModule/I18n/{locale}.php` + `Translator::trans('msg', [], 'mymodule')` | modules.md |
| Override a theme template | place in `{module}/templates/frontOffice/flexy/` | front-office.md |
| Hide a root template from the front catch-all | list it under `internal:` in the theme's `config/views.yaml` | front-office.md |
| Add a section to the customer data export | implement `CustomerPersonalDataProviderInterface` (auto-tagged) | code-patterns.md |
| Compile front assets | AssetMapper (`importmap.php`) + Tailwind CLI - `bin/install` runs both | front-office.md |
| Distribute via Composer | `"type": "thelia-module"` + `thelia/installer` + `extra.installer-name` | modules.md |
| Release a module, read its CI | `ReusableWorkflow` `module_ci.yml`; bump `<version>` to a never-tagged version | modules.md §12 |
| Module page rendered on every public page reads `resources('/api/...')` | implement `SharedCacheContributorInterface` or no page is shared | front-office.md §3 |
| Remove or rename something public in the core | deprecate first (`trigger_deprecation`, Twig `deprecation_info`) | contributing.md |
| Open a PR on the core | read the CI evidence report, merge through the queue | contributing.md |
| Migrate a T2 module | see the dedicated guide | See thelia3-module-migration skill |

## 2. Modern Thelia 3 module skeleton

```
local/modules/MyModule/
+- Config/
|  +- module.xml             # REQUIRED - XSD module-2_2.xsd
|  +- schema.xml             # REQUIRED if DB tables
|  +- TheliaMain.sql         # Initial SQL (postActivation)
|  +- update/                # Versioned *.sql files (1.0.1.sql, 1.1.0.sql...)
|  +- config.xml             # OPTIONAL; only for exports/imports/parameters/loop aliases
+- Controller/               # PHP 8 #[Route] - auto-scanned by ModuleAttributeLoader
+- Api/Resource/             # Auto-discovered via configureServices() + uriTemplate
+- Form/                     # extends BaseForm -> auto-tag thelia.form
+- EventListener/            # EventSubscriberInterface - auto-tagged by SF
+- Hook/                     # extends BaseHook -> auto-tag hook.event_listener
+- Loop/                     # extends BaseLoop -> auto-tag thelia.loop (deprecated)
+- I18n/                     # fr_FR.php, en_US.php
+- templates/
|  +- backOffice/default-twig/ # Twig (.html.twig) - back-office hooks
|  +- frontOffice/flexy/     # Twig overrides (.html.twig)
+- MyModule.php              # extends BaseModule + configureServices()
```

```php
<?php
declare(strict_types=1);

namespace MyModule;

use Propel\Runtime\Connection\ConnectionInterface;
use Symfony\Component\DependencyInjection\Loader\Configurator\ServicesConfigurator;
use Symfony\Component\Finder\Finder;
use Thelia\Core\Install\Database;
use Thelia\Module\BaseModule;

final class MyModule extends BaseModule
{
    public const DOMAIN_NAME = 'mymodule';

    public static function configureServices(ServicesConfigurator $services): void
    {
        $services->load(self::getModuleCode().'\\', __DIR__)
            ->exclude([__DIR__.'/I18n/*', __DIR__.'/Config/**/*.php', __DIR__.'/Tests/*', __DIR__.'/MyModule.php'])
            ->autowire()
            ->autoconfigure();
    }

    public function postActivation(?ConnectionInterface $con = null): void
    {
        if (!self::getConfigValue('is_initialized', false)) {
            (new Database($con))->insertSql(null, [__DIR__.'/Config/TheliaMain.sql']);
            self::setConfigValue('is_initialized', true);
        }
    }

    public function update($currentVersion, $newVersion, ?ConnectionInterface $con = null): void
    {
        $finder = Finder::create()->name('*.sql')->depth(0)->sortByName()->in(__DIR__.'/Config/update');
        $database = new Database($con);
        foreach ($finder as $file) {
            if (version_compare($currentVersion, $file->getBasename('.sql'), '<')) {
                $database->insertSql(null, [$file->getPathname()]);
            }
        }
    }
}
```

## 3. Core capabilities (summary)

### 3.1 Lifecycle and DI
- `configureServices()` static is **REQUIRED** in the Module class: without it, zero classes are scanned (auto-registration was reverted).
- Exclude the directories that hold no class **relative to the module**: `->exclude([__DIR__.'/I18n/*'])`. Never `THELIA_MODULE_DIR.'MyModule/I18n/*'`: that constant is `vendor/thelia/modules/`, so a module living in `local/modules/` (zip uploaded from the back office, development) scans its translation files as classes, `configureServices()` throws "Expected to find class ...\I18n\...", and outside debug the core only logs it: the module runs with **no service at all**.
- `update()` runs inside the core's transaction, right after the core wrote the new version to `module`. A schema change there (`ALTER TABLE` in `Config/update/*.sql`) commits that transaction implicitly on MySQL. On a core that has it (3.3+), put DDL in `postUpdate(string $currentVersion, string $newVersion)`, called once the update is committed (not on install, not retried if it fails: keep it idempotent). Never run DDL on a second connection from `update()`: on MySQL 8 the core transaction holds metadata locks on every table linked to `module` by a foreign key, and the `ALTER` waits for them forever (`lock_wait_timeout` defaults to one year).
- `module.xml` minimal (metadata + `<fullnamespace>`).
- `config.xml`: the whole **file** is optional. The kernel loads it only when it exists, so a module without it compiles. Use it only for `<exports>`, `<imports>`, `<parameters>`, or a `<loop name="alias">` that differs from the auto snake_case name.
- `local/modules/` takes PRIORITY over `vendor/thelia/modules/`.
- Single source of truth at boot: `ModuleQuery::getActivated()`. A module present on the filesystem but absent from the DB is invisible.
- Details: [references/modules.md](references/modules.md)

### 3.2 API Platform 4.4 and DataAccessService
- Resource = implements `PropelResourceInterface` + use `PropelResourceTrait` (or `extends AbstractTranslatableResource` for i18n).
- Extend a native resource without forking = `ResourceAddonInterface` + `ResourceAddonTrait`.
- Filters = `#[QueryParameter]` with the Thelia filter classes (never the Doctrine ones). `#[ApiFilter]` still works on the bridge, but API Platform 4.4 deprecates it.
- DAS `resources()`: bypasses AP internally (but requires an active HTTP Request, NOT usable in CLI).
- Admin/front operations separated via `uriTemplate: '/admin/...'` or `/front/...` + groups.
- Details: [references/api-integration.md](references/api-integration.md)

### 3.3 Flexy front and Symfony UX
- `#[AsLiveComponent]` (interactive Ajax) or `#[AsTwigComponent]` (static).
- Twig: `resources('/api/front/...')`, `attr('product', 'id')`, `getForm(name)`, `hook(name)`, `theme_hook(name, params)`, `path(routeId)`.
- Facades in LiveComponents: `CartFacade`, `CustomerFacade`, `OrderFacade`, `CheckoutFacade`.
- Template overrides: place in `{module}/templates/frontOffice/flexy/`.
- Assets: AssetMapper + Tailwind CLI, no Node build for the theme. Mercure is ABSENT; Turbo ships but Drive is opt-in per zone.
- The theme carries the front catch-all route `/{_view}` (`FlexyBundle\Controller\ViewController`), which serves categories, products, contents and folders. No `thelia/front-module` is involved.
- Details: [references/front-office.md](references/front-office.md)

### 3.4 Events and back-office extensions
- Listeners: `EventSubscriberInterface` (dominant in core) or `#[AsEventListener]` (to adopt when appropriate).
- Back-office hooks: `extends BaseHook` + `getSubscribedHooks()` -> **AUTO-tagged, NO `<hooks>` declaration required**.
- Front theme hooks: implement `ThemeHookInterface` -> AUTO-tagged `thelia.theme_hook`; the theme declares its points with `theme_hook('page.zone.position')` (primary use SEO/analytics). Pure code, no DB, no admin. Flexy renders only `ThemeHookInterface` services: a `BaseHook` is never shown in the front.
- Legacy loops: `extends BaseLoop` -> AUTO-tagged, snake_case auto. `BaseLoop` is `@deprecated` - prefer API Resources.
- Back-office hook templates are Twig in the default-twig theme. See the `thelia3-backoffice-twig` skill for back-office theming, hooks, i18n, and forms.
- Details: [references/hooks.md](references/hooks.md)

### 3.5 Forms
- Web HTML: Thelia `BaseForm` (CSRF + Twig error ParserContext built in).
- REST API: DTO + `#[MapRequestPayload]` + Validator (to push as the modern approach, not yet adopted in core).
- Extending an existing form: listen to `TheliaEvents::FORM_AFTER_BUILD.{name}`.
- Details: [references/code-patterns.md](references/code-patterns.md)

### 3.6 Tests
- `IntegrationTestCase` (kernel + Propel rollback), `WebIntegrationTestCase` (KernelBrowser), `ApiTestCase` (JWT + JSON-LD), `ActionIntegrationTestCase` (Action listeners). The `FixtureFactory` provides fixture methods covering entities, orders, and carts.
- Isolated test DB via `.env.test` `DATABASE_NAME=test`. `bin/test-prepare` clears `var/propel/test/`.
- Details: [references/testing.md](references/testing.md)

### 3.7 Typed modules
- Payment: `extends AbstractPaymentModule` -> `pay(Order)`, `isValidPayment()`.
- Delivery: `extends AbstractDeliveryModule` (or `WithState`) -> `getPostage(Country)`, `isValidDelivery(Country)`.
- Details: [references/payment-delivery.md](references/payment-delivery.md)

## 4. Deprecated patterns - BLOCK THESE

| Pattern | Why | Replacement |
|---|---|---|
| `<hooks>` in `config.xml` | autoconfigure from `BaseHookInterface` | `extends BaseHook` + `getSubscribedHooks()` |
| `<loops>` in `config.xml` (except aliases) | autoconfigure from `LoopInterface` (auto snake_case) | `extends BaseLoop` (alias only in XML) |
| `<forms>` in `config.xml` | autoconfigure from `FormInterface` (`getName()`) | `extends BaseForm` + `static getName()` |
| `<services>` business services in `config.xml` | duplicates `configureServices()` | `configureServices()` `load()->autowire()->autoconfigure()` |
| Module `routing.xml` | `ModuleAttributeLoader` scans `Controller/` | PHP 8 `#[Route]` on controllers |
| `@Route` Doctrine annotations | removed in Symfony 7 | `#[Route]` |
| `getAnnotationRoutePrefix()` | `@deprecated BaseModule` | `getRoutePrefix()` |
| `#[TaggedIterator]` / `#[TaggedLocator]` | deprecated SF 7.1 | `#[AutowireIterator]` / `#[AutowireLocator]` |
| `DataAccessService::loop()` / `loopCount()` | `@deprecated` | `resources('/api/front/...')` |
| Twig `loop()` / `loopCount()` | same; `loop()` still reaches module loops | `resources()` |
| `BaseLoop` extends | `@deprecated` | API Resources (`PropelResourceInterface`) |
| `extends BaseFrontController` in LiveComponent | service locator anti-pattern | explicit constructor injection |
| `final readonly` on Thelia controllers | incompatible with `#[Required]` setters in `BaseController` | follow hierarchy without `readonly` (ok for services and DTOs) |
| `OpenApi @OA\Schema` annotations | T2 residual | API Platform attributes (`#[ApiResource]`) |
| `BaseApiModel` | T2 residual | `PropelResourceInterface` + `PropelResourceTrait` |
| `setRequest()` setter in services | service locator | constructor injection |
| `#[Required]` setter for a dependency of a `BaseHook` | left unwired by autowiring, `render()` throws, hook isolation swallows it, blank output | constructor injection forwarding the parent arguments |
| `$request->get('x')` | ambiguous: searches attributes, then query, then body | read `$request->attributes` / `query` / `request` explicitly |
| `Thelia\Install\Database` (without `\Core`) | legacy namespace | `Thelia\Core\Install\Database` |
| `Thelia\Core\HttpFoundation\Response`, `Response::create()`, `JsonResponse::create()` | removed (fatal when the path runs) | `Symfony\Component\HttpFoundation\Response`, `new Response($content, $status)` (content first) |
| `Thelia\Exception\OrderException`, `Thelia\Core\Template\ParserResolver`, `Thelia\Files\Exception\ProcessFileException` | moved | `Thelia\Domain\Order\Exception\OrderException`, `Thelia\Core\Template\Parser\ParserResolver`, `Thelia\Core\File\Exception\ProcessFileException` |
| `XxxTableMap::TITLE` (constant without prefix) | Propel 2 column constants | `XxxTableMap::COL_TITLE` |
| `@method static XxxQuery create()` docblock on a query class | declares an instance method that hides the static `create()` ("Static call to instance method") | remove the docblock line |
| Smarty plugins (`TheliaSmarty\Template\AbstractSmartyPlugin`), `.html` Smarty templates, loops no Twig template calls | Smarty is not part of Thelia 3 | delete them from a module migrated to Twig (minor version bump) |
| `new Database($con->getWrappedConnection())` | constructor accepts `ConnectionInterface` | `new Database($con)` |
| `ContainerAwareInterface` (services, outside commands) | deprecated | explicit injection |
| `ORDER_SET_POSTAGE` event | deprecated | `CART_SET_POSTAGE` |
| `#[Ignore]` on a `static` method | crashes Serializer | never on static |
| `<commands>` in `config.xml` | autoconfigure `console.command` / `thelia.command` | autoconfigure |
| `ApiPlatform\Api\*` (`IriConverterInterface`, `UrlGeneratorInterface`...) | namespace removed in AP 4 (no alias - fatal at boot) | `ApiPlatform\Metadata\*` |
| `ApiPlatform\Exception\*` | namespace removed in AP 4 | `ApiPlatform\Metadata\Exception\*` |
| `openapiContext:` on an **operation** (`Get`, `Post`...) | removed in AP 4 | `openapi: new Operation(...)` (still supported on `#[ApiProperty]`) |

## 5. Critical traps (security / reliability)

| Trap | Cause | Fix |
|---|---|---|
| `Translator::$instance` non-null in test | singleton state leak | `?self = null` |
| `URL::$instance` non-null in test | same | same |
| `#[Ignore]` on a `static` method | crashes Serializer | never on static |
| `resources()` in CLI | `RequestBuilderService` `RuntimeException` if `getMainRequest()` is null | guard / fallback / avoid in CLI |
| `attr()` in CLI | `AttributeAccessService::getRequest()` `RuntimeException` | same |
| `PropelPersistProcessor` write in CLI | `requestStack->getMainRequest()->getContent()` null | do not write API in CLI |
| Propel test cache pointing to wrong DB | stale DSN cache | `bin/test-prepare` clears `var/propel/test/` |
| `/api/front/**` routes public by default | `access_control` covers only `/account/` | explicit `security:` on operation |
| `local/modules` silently overrides `vendor/thelia/modules` | `getModuleDir()` priority | use distinct names |
| LiveProp with Propel objects | not serializable | use simple DTOs or arrays |
| `getRequest()` from `BaseModule` in CLI | `RuntimeException` | guard `$container->has('request_stack')` |
| `active-front-template` = non-existent directory | FlexyBundle crashes at boot | always a valid `flexy` value |
| `postActivation()` throws exception | transaction rollback + module re-deactivated | idempotent `is_initialized` guard |
| `URL instance is not initialized` during `postActivation()` in CLI | saving a model that generates a rewritten URL (a `Folder`, a `Content`...) needs `URL::getInstance()`, and `module:post-activate-all` does not instantiate the URL service | `$this->getContainer()->get('thelia.url.manager')` before the `save()` |
| `hook.event_listener` tag without `type` in `config.xml` | before core 3.3 the container compilation stops on a `TypeError` | always declare `type="front"` (or `back`, `email`, `pdf`) |
| `Undefined variable $tax` then `TypeError` | `Order::getTotalAmount(&$tax)` takes the tax by reference, an undefined variable arrives as `null` | `$tax = 0;` before the call |
| `getModuleCode()` != first FQCN segment | `RegisterHookListenersPass` `explode('\\')[0]` does not match DB | folder = class = FQCN root |
| `getPropelRelatedTableMap()` returns null | `PropelCollectionProvider` NPE | always `new XxxTableMap()` on concrete resource |
| `getCartFromSession()` can be null | no session cart | `getOrCreateFromSession()` for writes |
| `Translator::getInstance()` not initialized in tests/CLI | `RuntimeException` singleton | inject `TranslatorInterface` |
| `SecurityContext::getSession()` in CLI | `requestStack->getMainRequest()->getSession()` null | push Request manually or use `IntegrationTestCase` |
| `getComponent()` Stimulus without `await` | async hydration | always `await getComponent(this.element)` |
| Stale `module_template_dirs.php` cache | not invalidated outside `module:post-activate-all` | `cache:clear` after activation |
| Missing `templates-assets/backOffice/{theme}/dist` symlink | first boot; legacy Encore back-office themes only — neither the AssetMapper front nor `default-twig` (AssetMapper since 1.0.0-beta9) read this path | ensure `THELIA_WEB_DIR/templates-assets/` is writable |
| Propel `TINYINT` setter (`setVisible(true)`...) | column typed `?int`, `strict_types` rejects `bool` | pass `0`/`1` (DECIMAL = `?string`, never `float`) |
| `trans('X')` PHP without domain gives unexpected French text | injected `TranslatorInterface` = **`core`** domain (Twig `\|trans` = `messages` domain); missing key returns raw string | specify module domain (`trans('X', [], 'mymodule')`) |
| `Lang::getDefaultLanguage()` mistaken for current locale | = store default language (often `en_US`) | `$request->getLocale()` for the UI locale |
| `$request->getSession()` without a session | `SessionNotFoundException` (error page, CLI, test) | guard `$request?->hasSession()` |
| `.env.test` ignored in DDEV, wiping dev DB | `web_environment` injects `DATABASE_*` into shell, `Dotenv` does not override (`override=false`) | `env -u DATABASE_*` / `unset()` before `bootEnv` |
| `ConfigQuery::read()` returns stale value | PSR `thelia_config` cache not invalidated by direct SQL UPDATE | `ConfigQuery::write()` or `initCacheConfigs(true)`; `php Thelia cache:clear` |
| `SecurityContext::isGranted([A, B], ...)` | combines resources in **AND** | for OR, iterate resource by resource |
| `_or()` Propel | applies to the next filter only, ORed with the last criterion already added (not the whole WHERE): `filterByA()->filterByB()->_or()->filterByC()` gives `A AND (B OR C)` | `condition()` + `combine([...], 'OR')` when the grouping must be explicit |
| A JSON or webhook route answers a themed 404 page | `ViewListener` renders a themed view for any controller that does not return a `Response`, and `ErrorListener` turns the resulting `NotFoundHttpException` into the theme's error page | `defaults: ['ignore_thelia_view' => true]` on the route, and return a real `Response` |
| Injected `TranslatorInterface` cannot see the theme catalog | the core aliases `TranslatorInterface` to `Thelia\Core\Translation\Translator`, which carries module and validator catalogs, not `translations/messages.<locale>.php` | `#[Autowire(service: 'translator')]` when you want the Symfony translator |
| `app.flashes()` empty on a front page | templates rendered by `TwigParser` get a four-property `app` stub that shadows Symfony's `AppVariable` | read flashes from `app.session.flashBag` |


| A core `*_UPDATE` event dispatched with a partially filled event | the Action listener rewrites every editable field from the event, blanking the others | hydrate the event from the model first, then change the target field, or use the narrower dedicated event when one exists |
| A listener on `kernel.exception` never runs | Thelia's own error listener calls `setResponse()` at priority 128, which stops propagation | register above 128, or decorate the response instead |
| Fetching the generic parser service directly | in a Twig-only install it is a fallback that throws on any call | resolve the active parser through the parser resolver service |
| "Parser for template X not found" | detection (parser support check) and rendering (loader file lookup) disagreed; the file may exist | compare the two before assuming the template is missing |
| `class_exists(Foo::class)` always false | `Foo::class` resolves in the current namespace at compile time when the `use` import is missing; no error is raised | always import the class you test for |
| A Twig function or filter silently replaced | the last extension registered wins on a name collision | run `bin/console debug:twig` before adding one; prefix module functions |
| A `disabled` form field rejected by validation | Symfony still runs the field's constraints even though the submitted value is ignored | a locked field carries no constraints |
| `TypeError` when saving an empty optional form field through an event | many core event setters are non-nullable | cast the empty value to the type's sentinel (`''`, `0`) before calling the setter, never pass `null` |
| `rewriting_url.redirected` pointing at another view or object | the resolver only follows a redirect to the same view, object and locale; anything else is a 500, not a redirect | create a real redirect rule instead |
| `aria-*`, `role` and `open` attributes vanish from stored HTML | `HtmlSanitizerConfig::allowSafeElements()` strips them by default | allow the attributes explicitly in the sanitizer configuration |
| An access rule keyed on `?view=` is bypassed | the route's `_view` wins; the `view` parameter (query string, then body) is read only when `_view` is empty, which is the case on `/`, so `/?view=product` renders the requested view | key the rule on the resolved view, in that order |
| Native import or export lets any user with the screen right run any handler | only the screen right is checked (import: `UPDATE`, export: `VIEW`) and handlers are built with `new` | add the fine-grained check on `IMPORT_BEGIN` / `EXPORT_BEGIN` |

## 6. Symfony-native evolution candidates

When working on a module, these patterns are more modern but not yet standard Thelia. Use them when the context allows:

- Listeners: `EventSubscriberInterface` -> `#[AsEventListener]` SF 7.4
- Console: `ContainerAwareCommand::execute()` -> invokable command SF 7.4 + `#[Argument]`/`#[Option]`
- API forms: DTO + `#[MapRequestPayload]` + Validator (zero core usage)
- Async: Messenger is in the core (mails, webhooks, exports and imports); move other slow work (stock recalculation, PDF) onto its `async` transport rather than a home-made queue
- DTO mapping: manual transformations -> `ObjectMapper` SF 7.3
- Web security: Thelia `SecurityContext` + `checkAuth()` -> Symfony Voters + `#[IsGranted]` (Propel profile integration to design)
- AP serialization perf: `JsonStreamer` SF 7.3 on large collections
- Front interactivity: LiveComponents, plus Turbo Drive on the checkout only -> Drive site-wide + Streams + Mercure (real-time)

## 7. Essential vocabulary

- `BaseModule` - parent module class; `BaseModuleInterface` install/update/destroy/activate/deactivate/getHooks contract
- `configureServices(ServicesConfigurator)` - module DI entry point (REQUIRED)
- `ModuleQuery::getActivated()` - single source of active modules at boot
- `Database` - `Thelia\Core\Install\Database` PDO wrapper (`insertSql()`)
- `module.xml` - XSD `module-2_2.xsd`; `config.xml` - optional, legacy content only
- `PropelResourceInterface` / `PropelResourceTrait` - base API resource
- `AbstractTranslatableResource` / `TranslatableResourceInterface` / `I18nCollection` - i18n API
- `ResourceAddonInterface` / `ResourceAddonTrait` - native resource extension (auto-tagged)
- `PropelCollectionProvider` / `PropelItemProvider` / `PropelPersistProcessor` / `PropelRemoveProcessor` - built-in providers/processors
- `EagerLoadingExtension` / `FilterExtension` / `ResourceAddonExtension` / `PaginationExtension` - Propel bridge extensions
- `QueryCollectionExtensionInterface` / `QueryItemExtensionInterface` - custom query extensions
- `SearchFilter` / `OrderFilter` / `BooleanFilter` / `RangeFilter` / `NotInFilter` / `DateFilter` - Thelia filters (`#[QueryParameter]`)
- `#[Relation]` / `#[Column]` / `#[CompositeIdentifiers]` - Propel bridge attributes
- `DataAccessService::resources()` / `AttributeAccessService::attribute*()` - internal AP bypass + contextual attributes
- `FlexyBundle`; Twig namespaces `@Flexy` (components), `@FlexyForm` (form theme), `@{Module}Module`
- `FlexyBundle\Components\` on the theme's `components/`; empty TwigComponent name prefix, so attributes are written bare
- `FlexyBundle\Controller\ViewController` - theme-owned front catch-all `/{_view}`
- `InternalViewsDeclaration` / `ViewRenderer` / theme `config/views.yaml` - internal views excluded from the catch-all
- `ignore_thelia_view` - route default opting out of themed view rendering
- `CustomerPersonalDataProviderInterface` / `CustomerPersonalDataExportEvent` - module sections in the customer data export
- `CustomerCodeManager::requestCode()` - rate-limited activation code resend
- `AsLiveComponent` / `AsTwigComponent`; `LiveProp` / `LiveAction` / `LiveListener` / `LiveArg` / `PreMount` / `PostMount` / `ExposeInTemplate`
- `ComponentToolsTrait` (`emit`, `dispatchBrowserEvent`); `ComponentWithFormTrait` (`instantiateForm`, `submitForm`); `DefaultActionTrait`
- `CartFacade`, `CustomerFacade`, `CheckoutFacade`, `OrderFacade` - domain facades
- `BaseController`, `BaseAdminController`, `BaseFrontController` - controllers (NOT `final readonly`)
- `BaseAction`, `TheliaEvents` - listeners and event constants
- `BaseForm`, `FirewallForm`, `BruteforceForm`, `TheliaFormFactory`, `TheliaFormValidator`
- `SecurityContext`, `AccessManager`, `AdminResources` - Thelia security (NOT SF Security); `isGranted` combines resources in AND
- `Tools\TokenProvider` - CSRF for actions outside a form (`assignToken()` stable per session, `checkRequestToken()` reads the `_token` body field or the `X-CSRF-Token` header, never the URL)
- `Thelia\Core\Translation\Translator` - alias of `TranslatorInterface`, default domain `core`, fallback = raw key; distinct from Symfony `translator` (Twig `|trans`, domain `messages`)
- `Lang::getDefaultLanguage()` - store default language (not equal to `$request->getLocale()`)
- `BaseHook` / `BaseHookInterface` / `getSubscribedHooks()` - back-office hooks auto-tagged
- `ThemeHookInterface` / tag `thelia.theme_hook` / Twig `theme_hook()` - front theme hooks auto-tagged (renderer in TwigEngine)
- `RegisterHookListenersPass` / `LoopCompilerPass` / `RegisterFormPass` - auto-discovery passes
- `router.admin` / `router.front` / `ModuleAttributeLoader` / `RewritingRouter` - chain routers
- `IntegrationTestCase` / `WebIntegrationTestCase` / `ApiTestCase` / `ActionIntegrationTestCase` / `FixtureFactory`
- `AbstractPaymentModule` / `PaymentModuleInterface`; `AbstractDeliveryModule` / `AbstractDeliveryModuleWithState` / `DeliveryModuleInterface`

## Deep-dive references

- [references/modules.md](references/modules.md) - Skeleton, configureServices, lifecycle, Propel persistence, i18n, Composer distribution, module CI and releases
- [references/api-integration.md](references/api-integration.md) - AP 4.4, resources, addons, filters, security, DAS, providers/processors
- [references/front-office.md](references/front-office.md) - Flexy, LiveComponents, TwigComponents, Stimulus, facades, assets, template overrides
- [references/hooks.md](references/hooks.md) - Thelia events, listeners, back-office hooks auto-tagged, front theme hooks (`theme_hook()`), loops auto-tagged
- [references/code-patterns.md](references/code-patterns.md) - Forms (BaseForm + API DTO), `#[AsCommand]` commands, services
- [references/testing.md](references/testing.md) - Test strategy + FixtureFactory + ApiTestCase
- [references/contributing.md](references/contributing.md) - 3.x compatibility promise, deprecation rules, CI of a core PR, merge queue
- [references/payment-delivery.md](references/payment-delivery.md) - Typed payment / delivery modules
- [references/glossary.md](references/glossary.md) - Complete vocabulary by cluster

For migrating a Thelia 2 module to Thelia 3, see the thelia3-module-migration skill.
