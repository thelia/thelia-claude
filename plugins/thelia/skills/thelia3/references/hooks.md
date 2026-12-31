# Events and back-office extensions - Thelia 3

> Symfony listeners + back-office hooks (Twig) + front theme hooks (Twig) + legacy loops. Everything is auto-tagged from `BaseHookInterface` / `ThemeHookInterface` / `LoopInterface` / `EventSubscriberInterface` - NO XML declaration required.

## 1. `TheliaEvents`

`final class TheliaEvents` with `string` constants (NOT an enum). Readable events: `'action.addArticle'`, `'cart.persist'`, etc.

Top module events:

| Constant | Value | Use |
|---|---|---|
| `CART_ADDITEM` / `AFTER_CARTADDITEM` | `'action.addArticle'` / `'cart.after.addItem'` | Cart add |
| `CART_UPDATEITEM` / `CART_DELETEITEM` | - | Update / delete cart item |
| `CART_SET_DELIVERY_MODULE` / `CART_SET_PAYMENT_MODULE` | - | Carrier / payment selection |
| `ORDER_PAY` / `ORDER_BEFORE_PAYMENT` | - | Payment |
| `ORDER_UPDATE_STATUS` / `ORDER_SEND_CONFIRMATION_EMAIL` | - | Order cycle |
| `ORDER_PRODUCT_BEFORE_CREATE` / `ORDER_PRODUCT_AFTER_CREATE` | - | Each line of an order being created (there is no `ORDER_BEFORE_CREATE` nor `ORDER_AFTER_CREATE`) |
| `CUSTOMER_CREATEACCOUNT` / `CUSTOMER_LOGIN` / `CUSTOMER_LOGOUT` / `CUSTOMER_UPDATEACCOUNT` | - | Customer lifecycle |
| `PRODUCT_CREATE` / `PRODUCT_UPDATE` / `CATEGORY_CREATE` | - | Catalog CRUD |
| `COUPON_CONSUME` / `NEWSLETTER_SUBSCRIBE` | - | Marketing |
| `FORM_AFTER_BUILD` / `FORM_BEFORE_BUILD` | - | Form extension |
| `MODULE_TOGGLE_ACTIVATION` | - | Module activation |
| `LOOP_EXTENDS_*` | - | Legacy loop extension |

Module events: `TheliaEvents::getModuleEvent(MODULE_PAY, 'MyPayment')` -> `'thelia.module.pay.mypayment'`.

Priority conventions:
- `192+` = pre-processing / guard
- `128` = core / business handler
- `100` = transversal / log
- `64` = post-processing

Higher = earlier.

Cart duplication at login: when the cart is duplicated (already attached to a customer, or a visitor-dependent pricing applies to a non-empty cart), the core dispatches `CART_ITEM_DUPLICATE` per line and then `CART_DUPLICATED`, never `CART_ADDITEM`, and gift lines are not copied. Otherwise the cart is only attached to the customer, with no event.

## 2. Symfony listeners (`EventSubscriberInterface`)

Dominant pattern in core and modules: static `EventSubscriberInterface::getSubscribedEvents()`. **Not** `#[AsEventListener]` (zero usage in core/modules).

Auto-tagged via native Symfony autoconfigure. No XML declaration required.

```php
namespace MyModule\EventListener;

use Symfony\Component\EventDispatcher\EventSubscriberInterface;
use Thelia\Core\Event\TheliaEvents;
use Thelia\Core\Event\Customer\CustomerEvent;

class CustomerListener implements EventSubscriberInterface
{
    public function __construct(private LoggerInterface $logger) {}

    public static function getSubscribedEvents(): array
    {
        return [
            TheliaEvents::CUSTOMER_CREATEACCOUNT => ['onCustomerCreate', 128],
            TheliaEvents::FORM_AFTER_BUILD.'.thelia.customer.create' => ['extendForm', 100],
        ];
    }

    public function onCustomerCreate(CustomerEvent $event): void
    {
        $this->logger->info('Customer created', ['id' => $event->getCustomer()->getId()]);
    }

    public function extendForm($event): void { /* ... */ }
}
```

**Evolution candidate**: `#[AsEventListener]` SF 7.4 - viable but not adopted in Thelia.

```php
// Modern pattern (to adopt when context allows):
use Symfony\Component\EventDispatcher\Attribute\AsEventListener;

#[AsEventListener(event: TheliaEvents::CUSTOMER_CREATEACCOUNT, priority: 128)]
class CustomerCreatedListener
{
    public function __invoke(CustomerEvent $event): void { /* ... */ }
}
```

## 3. Back-office hooks - AUTO-DISCOVERY

`BaseHookInterface` (`Hook/BaseHookInterface.php:17`) auto-configured in `TheliaKernel::loadAutoConfigureInterfaces()` (`TheliaKernel.php:503-505`):

```php
$container->registerForAutoconfiguration(BaseHookInterface::class)
    ->addTag('hook.event_listener')
    ->setPublic(true);
```

`RegisterHookListenersPass::processHook()` (`RegisterHookListenersPass.php:71`):
1. Scans all services tagged `hook.event_listener`.
2. Extracts the module via `explode('\\', $class)[0]`.
3. Calls `getSubscribedHooks()` static on the class.
4. Inserts `ModuleHook` into the DB if absent.
5. Registers active listeners on the event_dispatcher.

**Canonical approach - NO XML config**:

```php
namespace MyModule\Hook;

use Thelia\Core\Event\Hook\HookRenderEvent;
use Thelia\Core\Hook\BaseHook;

class ProductHook extends BaseHook
{
    public static function getSubscribedHooks(): array
    {
        return [
            'product.top' => [
                'type'   => 'front',
                'method' => 'onProductTop',
            ],
            'main.navbar-secondary' => [
                ['type' => 'front', 'method' => 'onNavbar'],
            ],
        ];
    }

    public function onProductTop(HookRenderEvent $event): void
    {
        $event->add($this->render('product-top.html.twig'));
    }

    public function onNavbar(HookRenderEvent $event): void
    {
        $event->add($this->render('navbar-link.html', [
            'link' => $this->getRoute('mymodule.front.list'),
        ]));
    }
}
```

### Dependency injection in `BaseHook`

`BaseHook` has a constructor signature `(?EventDispatcherInterface $dispatcher = null, ?ParserResolver $parserResolver = null)`. Inject your own dependencies **through the constructor**, forwarding the parent arguments:

```php
final class CustomerEditHook extends BaseHook
{
    public function __construct(
        private readonly CustomerLoyaltyRepository $loyaltyRepo,
        ?EventDispatcherInterface $dispatcher = null,
        ?ParserResolver $parserResolver = null,
    ) {
        parent::__construct($dispatcher, $parserResolver);
    }

    public static function getSubscribedHooks(): array { /* ... */ }

    public function onCustomerEdit(HookRenderEvent $event): void
    {
        $loyalty = $this->loyaltyRepo->findByCustomerId($event->getArgument('id'));
        $event->add($this->render('customer-edit-loyalty.html.twig', ['loyalty' => $loyalty]));
    }
}
```

**Never use a `#[Required]` setter or property for a hook dependency.** With autowiring it is silently left unwired, the property stays null, `render()` throws, and hook dispatch isolates the listener and swallows the exception - the hook renders nothing at all, with no error anywhere. Note: `final readonly class` is not possible on a Hook (`BaseHook` carries a `#[Required]` setter for the container, same constraint as controllers).

Back-office hook templates are Twig, in `{module}/templates/backOffice/default-twig/`:
- `render:template.html.twig` -> Twig render
- `js:assets/js/script.js` -> inject JS
- `css:assets/css/style.css` -> inject CSS

**`<hooks>` in `config.xml` is no longer required.** It accumulates as a duplicate alongside `getSubscribedHooks()` (both sources are merged in `processHook()` `:113-128`). Remaining edge case: hooks with purely static template and no PHP logic (still supported in XML but can be replaced by `getSubscribedHooks()` + `addTemplate()`).

`getHooks()` (a `BaseModule` method, distinct from `getSubscribedHooks()`): declares **hook positions DEFINED by the module** (extension points for other modules), inserted into DB on activation.

```php
// MyModule.php
public function getHooks(): array
{
    return [
        ['type' => 'front', 'code' => 'mymodule.special-block', 'title' => 'My Module Special Block'],
    ];
}
```

### Hook type - valid values

`getSubscribedHooks()` returns for each event an array `['type' => '...', 'method' => '...']`. Valid `type` values recognized by `RegisterHookListenersPass:293`:

| Value | Context | Equivalent |
|---|---|---|
| `'front'` | Front-office (Twig, Flexy) | - |
| `'back'` / `'bo'` / `'backoffice'` | Back-office (Twig, default-twig) | **all three are equivalent** |
| `'email'` | Email templates (Twig) | rare |
| `'pdf'` | PDF generation (Twig, dompdf) | rare |

For a BO hook, prefer `'back'` (most used in core). `'admin'` is **NOT** recognized - do not invent it.

```php
public static function getSubscribedHooks(): array
{
    return [
        'customer.edit' => ['type' => 'back', 'method' => 'onCustomerEdit'],
        'product.top'   => ['type' => 'front', 'method' => 'onProductTop'],
    ];
}
```

### Common native hooks

| Hook | Position | Use |
|---|---|---|
| `product.top` / `product.bottom` | front - product page | Before / after product info |
| `category.top` / `category.bottom` | front - category | Banner / bottom of category |
| `main.navbar-secondary` | front - navbar | Link in the navbar |
| `main.body-top` / `main.body-bottom` | front - all pages | Global banners |
| `module.configuration` | back-office | Module config page in BO |
| `main.top-menu-tools` | back-office | Link in admin tools menu |
| `customer.edit` | back-office - admin customer page | Block in customer edit page (no `customer.tab-content`) |
| `customer-edit.top` / `customer-edit.bottom` | back-office - customer page | Above / below the customer sheet |
| `order-edit.top` / `order-edit.bottom` | back-office - order page | Block in order sheet |
| `cart.top` / `cart.bottom` | front - cart page | Banners on cart page |

### How to list AVAILABLE hooks in a project

BO hooks are strings registered dynamically in the DB via `getHooks()` from modules + those placed in templates. To enumerate the extension points actually available in a given project:

```bash
# Hooks placed in BO templates (Twig): safe_hook(), hook_block() and hook_cards()
grep -rhoE "(safe_hook|hook_block|hook_cards)\('[^']+'" templates/backOffice/default-twig/ | sed -E "s/.*\('//; s/'$//" | sort -u

# Legacy hooks placed in front templates (Twig)
grep -rn 'hook(' templates/frontOffice/flexy/ | grep -E "hook\('([^']+)'" | sed -E "s/.*hook\('([^']+)'.*/\1/" | sort -u

# Theme hook points declared by the front theme (see section 4)
grep -rhoE "theme_hook\('[^']+'" templates/frontOffice/flexy/ | sort -u

# Active hooks in DB
ddev exec mysql -udb -pdb thelia -e "SELECT code, type FROM hook WHERE activate=1 ORDER BY type, code;"
```

Inventing a hook code (e.g. `customer.tab-content`) that does not exist = listener silently inactive. Always verify a hook exists before attaching code to it.

Read the arguments at the call too: a hook listener that expects a name the template does not pass reads `null` and falls back silently. The product tabs pass `product` (the id), never `product_id`: `hook_block('product.tab', {product: product.id, id: product.id})` and `hook_cards('product.tab-content', {product: product.id, ...})`. A statistics tab that read `product_id` showed the whole catalogue instead of the product.

## 4. Front theme hooks - `theme_hook()` + `ThemeHookInterface`

Front themes declare extension points in Twig; modules answer them in pure code. No database rows, no admin screen, no relation to the legacy `hook()` system (which stays for BO/email/PDF).

Theme side (convention `page.zone.position`):

```twig
{{ theme_hook('layout.head.bottom', {breadcrumb}) }}
{{ theme_hook('product.details.bottom', {product: product}) }}
```

Module side - implement the interface, done (tag `thelia.theme_hook` autoconfigured):

```php
namespace MyModule\Hook\Theme;

use Thelia\Core\Hook\Theme\ThemeHookInterface;
use Twig\Environment;

final readonly class MyThemeHook implements ThemeHookInterface
{
    public function __construct(private Environment $twig) {}

    public function supports(string $hookName): bool
    {
        return 'layout.header.bottom' === $hookName;
    }

    public function render(string $hookName, array $parameters): string
    {
        return $this->twig->render('@MyModuleModule/theme-hook/banner.html.twig');
    }
}
```

Key facts:
- Rendered by `TwigEngine\Service\ThemeHookRenderer` (`#[AutowireIterator('thelia.theme_hook')]`): all supporting handlers concatenated, order = tag priority (`#[AutoconfigureTag('thelia.theme_hook', ['priority' => 100])]` renders first).
- Error isolation per handler: rethrow in debug, log + skip in prod.
- Return `''` when there is nothing to show (module installed but not configured).
- One handler can answer several points (`supports()` with `in_array`, `match` in `render()`).
- Layout points pass NO parameters - inject `RequestStack` to know the current page (SEO/analytics modules). Page points pass their entity: read the id from `$parameters` (`account.bottom` receives `customer`, `product.details.bottom` receives `product`), never from the request.
- Flexy renders ONLY services implementing `ThemeHookInterface` (discovered automatically, no registration). A `BaseHook` declared through `getSubscribedHooks()` is never rendered by `theme_hook()`, even with a matching hook name: port it to `supports()` + `render()`.
- Typical insertion points: `layout.head.bottom`, `layout.body.bottom`, `account.bottom` (check the active theme for the exact list).
- Flexy points on every page: `layout.head.top`, `layout.head.bottom`, `layout.head.<view>` (`layout.head.product`, `layout.head.checkout-cart`: a stylesheet or a script for one page), `layout.body.top`, `layout.header.actions`, `layout.header.bottom`, `layout.footer.top`, `layout.footer.links`, `layout.body.bottom`. Most pages have a `.top` and a `.bottom` (`home`, `product`, `category`, `brand`, `cart`, `checkout`, `account`, `order-placed`), and some blocks have their own (`product.details.bottom`, `product-card.bottom`, `cart.item.bottom`, `checkout.payment.extra`, `account-order.item.bottom`). Nothing calls a bare `layout.head`. The README of Flexy lists the points with their parameters.
- `product-card.bottom` renders once per card of a listing: read what it needs for the whole page at once.
- `checkout.payment.extra` sits in a LiveComponent, where a `<script>` does not run on a re-render: load the script from `layout.head.checkout-payment`.
- `final readonly class` works here (constructor DI, unlike `BaseHook`).
- To hide or limit what a module's theme hook renders, decorate (`#[AsDecorator]`) the service that implements `ThemeHookInterface`: the `thelia.theme_hook` tag moves to the decorator, and the module stays untouched.

## 5. Loops - AUTO-DISCOVERY (DEPRECATED)

`LoopInterface` auto-configured (`TheliaKernel.php:492-495`):
```php
$container->registerForAutoconfiguration(LoopInterface::class)
    ->setPublic(true)
    ->setShared(false)
    ->addTag('thelia.loop');
```

`LoopCompilerPass::process()` (`LoopCompilerPass.php:23-53`) derives the auto name via snake_case of the class name (`CategoryPath` -> `category_path`).

```php
namespace MyModule\Loop;

use Thelia\Core\Template\Element\BaseLoop;
use Thelia\Core\Template\Element\PropelSearchLoopInterface;
use Thelia\Core\Template\Loop\Argument\ArgumentCollection;

class ProductLoop extends BaseLoop implements PropelSearchLoopInterface
{
    protected function getArgDefinitions(): ArgumentCollection { /* ... */ }
    public function buildModelCriteria() { /* ... */ }
    public function parseResults(LoopResult $loopResult): LoopResult { /* ... */ }
}
// Accessible: {loop type="product_loop" ...}
```

`<loops>` in `config.xml` required **only if the alias differs from the auto snake_case name**:
```xml
<loop name="product" class="MyModule\Loop\ProductLoop" />  <!-- short alias -->
```

**NOTE**: `BaseLoop` is `@deprecated` in Thelia 3, the future path is API Resources (`PropelResourceInterface`). Create a new loop only if:
- Back-office compatibility with an existing `{loop}` call is required
- No equivalent API Resource can be exposed

For all new front development: **API Resources + `resources()`** or **LiveComponent + `DataAccessService`**.

## 6. Back-office forms - AUTO-DISCOVERY

`FormInterface` (Thelia, distinct from SF) auto-configured (`TheliaKernel.php:497-500`) tag `thelia.form`. `RegisterFormPass` reads `getName()` static and populates `Thelia.parser.forms`.

`<forms>` in `config.xml` is **NEVER required** if the form extends `BaseForm` and is in an autoconfigured namespace. See `code-patterns.md`.

## 7. Traps

| Trap | Fix |
|---|---|
| `getModuleCode()` != first FQCN segment | folder = class = FQCN root |
| `RegisterHookListenersPass` DB query at compile time | DB must be available at cache warmup |
| `getSubscribedHooks()` not static | must be static (`RegisterHookListenersPass:71`) |
| Front hook via `BaseHook`/`getSubscribedHooks()` (T2 reflex): the block silently never appears in Flexy | front = theme hooks (`ThemeHookInterface` + `theme_hook()`), `BaseHook` is BO/email/PDF only |
| Inventing a theme hook name in a module | the THEME declares the points - check `theme_hook(` calls in the active theme first |
| `EventSubscriberInterface` but service not public | autoconfigure makes it public automatically, or `setPublic(true)` |
| `BaseLoop` for new development | prefer API Resources + `resources()` |
| Duplicate `<hooks>` in config.xml + `getSubscribedHooks()` | remove `<hooks>` from XML |
| Wrong event priority | 128 = core handler, 192+ = guard, 64 = post-processing |
| `ORDER_SET_POSTAGE` deprecated | use `CART_SET_POSTAGE` |
| Back-office hook listener never called, log says `Hook <name> is unknown.` | the hook code has no row in the `hook` table; check `SELECT code FROM hook` before subscribing, and declare a new hook through the module's `getHooks()` |
| Two hook classes of one module subscribe the same hook with the same method name, and one of them is never called (menu entries vanish, no error) | `module_hook` holds one row per module, hook and method; the second class finds the row of the first and adds nothing. Give each class its own method name |
| A position declared for a module hook has no effect | the declared position is read only when the `module_hook` row is created; an existing row (a migrated one included, when its method name is reused) keeps the position stored in the back office |
| A hook declared by a module becomes inactive at each activation or update | `createOrUpdateHook()` sets `active` only when the declaration carries `'active' => true`; the last module activated decides |
