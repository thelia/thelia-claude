# Forms, services and commands - Thelia 3

> Code patterns for forms (`BaseForm` + API DTO), services (`final readonly` + DI), and commands (`#[AsCommand]` + `ContainerAwareCommand`).

## 1. Forms - decision matrix

| Use case | Recommended approach | Why |
|---|---|---|
| HTML web form (cart, address, profile, admin) | `BaseForm` + `validateForm()` in controller | CSRF + success_url/error_url + Twig error ParserContext |
| Extend an existing form | listen to `TheliaEvents::FORM_AFTER_BUILD.{name}` | Add fields without subclassing |
| API endpoint (AP) | `#[ApiResource]` + DTO + `#[Assert\...]` | Auto validation, JSON-LD, no HTML form |
| Simple API action without AP | `#[MapRequestPayload]` + DTO + Validator | SF 6.3+, zero boilerplate - to adopt |
| CLI command | No form - `InputInterface::getArgument()` | Console has no CSRF/HTML |

## 2. `BaseForm` Thelia

- Does NOT inherit `AbstractType` Symfony - `implements FormInterface` Thelia.
- `buildForm()` abstract, `$this->formBuilder->add(...)`.
- Constraints via `'constraints' => [new NotBlank(), ...]` in field options (NOT `#[Assert\...]` attributes on the form - those are reserved for DTOs).
- CSRF enabled by default via `CsrfExtension` (override with `'csrf_protection' => false`).
- Hidden fields auto-added: `success_url`, `error_url`, `error_message`. A module that checks a posted `success_url` against open redirects must anchor with `\z` or the `D` modifier (`$` also matches before a trailing newline) and reject control characters: the browser strips tabs and newlines from a URL, so `/\t/evil.example` becomes `//evil.example`.
- Dispatches `FORM_BEFORE_BUILD.{name}` and `FORM_AFTER_BUILD.{name}`.
- `static getName()`: canonical name for `getForm('name')` Twig + `formService->getFormByName()`.
- A field that sets a customer password takes the constraint `new CustomerPassword()` (`Thelia\Domain\Customer\Validator`) next to `new NotBlank()`. It applies the one rule of the shop: `password.length` characters (12 by default), a lowercase letter, an uppercase letter, a digit and a special character. Never write the length in a help text or a `minlength`: read it from `CustomerPasswordRule::minimumLength()`. It does not belong on a sign-in form, since older passwords stay valid.
- `FirewallForm extends BaseForm`: adds rate-limit / brute-force protection.
- `BruteforceForm extends FirewallForm`.

```php
namespace MyModule\Form;

use Symfony\Component\Form\Extension\Core\Type\EmailType;
use Symfony\Component\Form\Extension\Core\Type\TextType;
use Symfony\Component\Validator\Constraints\{Email, NotBlank};
use Thelia\Core\Translation\Translator;
use Thelia\Form\BaseForm;

class ContactForm extends BaseForm
{
    public static function getName(): string
    {
        return 'mymodule.contact';
    }

    protected function buildForm(): void
    {
        $this->formBuilder
            ->add('email', EmailType::class, [
                'constraints' => [new NotBlank(), new Email()],
                'label' => Translator::getInstance()->trans('Email', [], 'mymodule'),
            ])
            ->add('message', TextType::class, [
                'constraints' => [new NotBlank()],
                'label' => Translator::getInstance()->trans('Message', [], 'mymodule'),
            ]);
    }
}
```

Auto-tagged `thelia.form` via `FormInterface` autoconfigure. `<forms>` in `config.xml` is NEVER required.

### Controller usage

```php
#[Route('/contact', name: 'mymodule_contact', methods: ['POST'])]
public function submit(Request $request): Response
{
    $form = $this->createForm(ContactForm::getName());
    try {
        $vform = $this->validateForm($form);
        $data = $vform->getData();
        // ... processing
        return $this->generateSuccessRedirect($form);
    } catch (FormValidationException $e) {
        $this->setupFormErrorContext('contact', $e->getMessage(), $form);
        return $this->generateErrorRedirect($form);
    }
}
```

### Extending a form without subclassing

```php
class CustomerFamilyFormListener implements EventSubscriberInterface
{
    public static function getSubscribedEvents(): array
    {
        return [
            TheliaEvents::FORM_AFTER_BUILD.'.thelia.customer.create' => ['extend', 100],
        ];
    }

    public function extend(TheliaFormEvent $event): void
    {
        $event->getForm()->getFormBuilder()->add('family_code', ChoiceType::class, [
            'choices' => [...],
        ]);
    }
}
```

## 3. Form rendering in Flexy (Twig)

```twig
{% set form = getForm('thelia.customer.login') %}
{% form_theme form with flexy_form_themes only %}
{{ form_start(form) }}
{{ form_row(form.email) }}
{{ form_row(form.password) }}
{{ form_end(form) }}
```

The `form_theme` tag is required: no form theme is registered globally any more, so a form without it renders as bare Symfony markup. Put it inside the rendered block, before `form_start`.

LiveComponent with form:
```php
use Symfony\UX\LiveComponent\ComponentWithFormTrait;

#[AsLiveComponent]
class Base
{
    use ComponentWithFormTrait;

    public function __construct(private FormService $formService) {}

    protected function instantiateForm(): FormInterface
    {
        return $this->formService->getFormByName(FrontForm::CUSTOMER_LOGIN)->getForm();
    }

    #[LiveAction]
    public function submit(): void
    {
        $this->submitForm();
        $data = $this->getForm()->getData();
        // ...
    }
}
```

`TwigEngine\Service\FormService::getFormByName(name)` reads `Thelia.parser.forms`, looks in `ParserContext` (error case), otherwise creates via `TheliaFormFactory`. Throws `ElementNotFoundException` if form not registered.

Flexy form theme: `@FlexyForm/flexy_form_theme.html.twig`, exposed through the `flexy_form_themes` Twig global. It is deliberately not a global `twig.form_themes` entry, because a global theme would also restyle the back-office forms.

## 3b. Extending the customer personal data export

A module adds its own section to the customer data export by implementing `Thelia\Domain\Customer\Service\CustomerPersonalDataProviderInterface`. It is autoconfigured by interface - no tag to declare.

```php
final readonly class LoyaltyPersonalDataProvider implements CustomerPersonalDataProviderInterface
{
    public function getPersonalDataSectionName(): string
    {
        return 'loyalty';
    }

    public function exportPersonalData(Customer $customer): array
    {
        return ['points' => $this->repository->pointsFor($customer)];
    }

    public function anonymizePersonalData(Customer $customer): void
    {
        $this->repository->forget($customer);
    }
}
```

The core sections are `customer`, `addresses`, `orders`, `carts`, `newsletter`; reusing one of those names throws a `LogicException` at export time. The export runs on `TheliaEvents::CUSTOMER_PERSONAL_DATA_EXPORT` with a `CustomerPersonalDataExportEvent`; the core listener fills its own sections at priority 128, so a later listener can still `addSection()`. The same interface serves the anonymization path (`TheliaEvents::CUSTOMER_ANONYMIZE`), so implement both methods together.

## 3c. Rate-limited activation code resend

`CustomerCodeManager::requestCode(Customer $customer, int $expiryTimeInHours = 24): bool` sends an activation code through a rate limiter and returns `false` when the caller is over quota (sliding window: 3 per hour per email address, 10 per hour per client IP). Prefer it over `createCodeAndSendIt()`, which has no limiter.

Answer identically whether it returned `true` or `false`. A UI that distinguishes the two leaks which addresses have an account.

The forgotten-password request has the same limits (3 per hour per address, 10 per IP), and its page confirms the sending either way. Clearing the `cache.rate_limiter` pool resets every counter.

### `form_end()` renders un-rendered fields

Whenever a field is rendered as raw HTML (`<select name="{{ form.X.vars.full_name }}">`, `<input ...>`) instead of `form_widget`/`form_row`, Symfony does not know it was rendered: `form_end(form)` outputs it again at the end of the form (via `form_rest`), duplicated and outside the layout (sometimes outside a modal). Two fixes:

```twig
{# 1. mark each manually-rendered widget #}
<select name="{{ form.default_category.vars.full_name }}">...</select>
{% do form.default_category.setRendered %}

{# 2. disable automatic rendering of the rest #}
{{ form_end(form, { render_rest: false }) }}
```

## 4. REST API DTO with `MapRequestPayload`

Symfony 6.3+ evolution candidate, **not yet adopted** in Thelia 3 core. Enables validation + auto-deserialization without an HTML form for simple REST endpoints.

```php
final readonly class CreateAddressDTO
{
    public function __construct(
        #[Assert\NotBlank, Assert\Length(max: 100)]
        public string $title,

        #[Assert\NotBlank]
        public string $firstname,

        #[Assert\NotBlank]
        public string $lastname,

        #[Assert\NotBlank, Assert\Length(min: 5, max: 10)]
        public string $zipcode,
    ) {}
}
```

```php
#[Route('/api/custom/address', methods: ['POST'])]
public function create(#[MapRequestPayload] CreateAddressDTO $dto): JsonResponse
{
    // $dto already validated, ready to use
    return new JsonResponse(['ok' => true]);
}
```

## 5. Services - required pattern

```php
declare(strict_types=1);

namespace MyModule\Service;

use Psr\Log\LoggerInterface;
use Symfony\Component\DependencyInjection\Attribute\Autowire;
use Symfony\Contracts\EventDispatcher\EventDispatcherInterface;

final readonly class OrderProcessor
{
    public function __construct(
        private EventDispatcherInterface $dispatcher,
        private LoggerInterface $logger,
        #[Autowire(env: 'PAYMENT_API_KEY')]
        private string $apiKey,
    ) {
    }

    public function process(Order $order): void
    {
        if (!$order->isPaid()) {
            return;
        }
        if ($order->isCancelled()) {
            return;
        }

        $this->logger->info('Order processing', ['id' => $order->getId()]);
        // ...
    }
}
```

Rules:
- `final readonly class` for services and DTOs.
- Constructor injection only - no `#[Required]` setters outside Thelia hierarchy.
- `declare(strict_types=1)` everywhere.
- Guard clauses + early return - no nested conditions.
- No abbreviations in naming.
- No redundant PHPDoc - code is doc.

### Null Object for optional extension points

When a core service depends on behavior that a module may not want to override, expose an interface + a `NullXxxService` default. The module that customizes it aliases the interface to its implementation; otherwise the core works without conditions. Avoids `if ($service !== null)` scattered throughout consumers.

```php
interface FormServiceInterface
{
    public function buildLoginForm(): FormInterface;
}

final class NullFormService implements FormServiceInterface
{
    public function buildLoginForm(): FormInterface
    {
        return /* empty / default form */;
    }
}

// core services.php
$services->alias(FormServiceInterface::class, NullFormService::class);

// module services.php that overrides
$services->set(FormServiceInterface::class, MyFormService::class);
```

The core uses this pattern for `FormServiceInterface` (Flexy customizes login/checkout forms). Other legitimate extension points: renderers, validators, accessors - any non-listener dependency that a module may not need to customize.

## 6. Controllers

Minimal, delegate to services. **NOT** `final readonly` (incompatible with `#[Required]` setters in `BaseController`).

```php
namespace MyModule\Controller\Front;

use Symfony\Component\HttpFoundation\Response;
use Symfony\Component\Routing\Attribute\Route;
use Thelia\Controller\Front\BaseFrontController;
use Thelia\Domain\Customer\CustomerFacade;

#[Route('/account', name: 'mymodule_account_')]
final class AccountController extends BaseFrontController
{
    #[Route('/profile', name: 'profile', methods: ['GET'])]
    public function profile(CustomerFacade $customerFacade): Response
    {
        $customer = $customerFacade->getCurrentCustomer();
        if ($customer === null) {
            return $this->redirectToRoute('customer.login');
        }
        return $this->render('account/profile', ['customer' => $customer]);
    }
}
```

An invokable controller (`__invoke()`) that extends `BaseAdminController` needs a signed-in administrator like any other. A route open to visitors sets the default `'not-logged' => '1'`.

Admin: `extends BaseAdminController`, uses `checkAuth([], [], AccessManager::VIEW)`.

```php
final class CategoryController extends BaseAdminController
{
    #[Route('/admin/categories', name: 'admin_categories_list')]
    public function list(): Response
    {
        if ($response = $this->checkAuth(AdminResources::CATEGORY, [], AccessManager::VIEW)) {
            return $response;
        }
        return $this->render('categories');
    }
}
```

`SecurityContext::isGranted([roles], [resources], [modules], [accesses])` (underlying `checkAuth`) combines resources and accesses in **AND**: all resources AND all accesses are required (`isUserGranted` returns `false` at the first missing one). To authorize on resource A **OR** B, do not pass `[A, B]` (that means A AND B) - iterate manually and accept at the first true `isGranted`.

## 7. Commands - `#[AsCommand]`

Dominant pattern in Thelia 3:

```php
namespace MyModule\Command;

use Symfony\Component\Console\Attribute\AsCommand;
use Symfony\Component\Console\Command\Command;
use Symfony\Component\Console\Input\{InputArgument, InputInterface};
use Symfony\Component\Console\Output\OutputInterface;
use Thelia\Command\ContainerAwareCommand;

#[AsCommand(name: 'mymodule:do-something', description: 'Short description')]
class DoSomethingCommand extends ContainerAwareCommand
{
    protected function configure(): void
    {
        $this->addArgument('id', InputArgument::REQUIRED);
    }

    protected function execute(InputInterface $input, OutputInterface $output): int
    {
        $service = $this->getContainer()->get(MyService::class);
        $service->doSomething((int) $input->getArgument('id'));

        $output->writeln('<info>Done.</info>');
        return Command::SUCCESS;
    }
}
```

`ContainerAwareCommand` (`core/lib/Thelia/Command/ContainerAwareCommand.php:38`) provides:
- `getContainer()` - full SF container
- `getDispatcher()` - event_dispatcher
- `initRequest()` - pushes a Request with Session when needed (for `resources()` / `attr()`)

`extends Command` pure (without ContainerAware): for install/DB commands that do not need the full container (`DatabaseCreateCommand`, `ModuleSchemaApplyCommand`).

Auto-tagged `thelia.command` via `TheliaKernel.php:469`. `RegisterCommandPass` makes it public + populates `command.definition`.

**SF 7.4 evolution candidate** (not adopted in Thelia):
```php
#[AsCommand('module:do-something')]
final class DoSomethingCommand
{
    public function __invoke(
        #[Argument] string $moduleCode,
        #[Option] bool $force = false,
        SymfonyStyle $io,
    ): int {
        // ...
        return Command::SUCCESS;
    }
}
```

## 8. Async (Messenger)

The core configures Messenger (`Config/Resources/packages/framework.php`): `SendEmailMessage` and webhooks go to the `async` transport, exports and imports to `async_heavy`, failures to `failed` (shop database). With `MESSENGER_TRANSPORT_DSN` empty the transport is `sync://` and every job runs in the request that dispatched it; once it names a queue, nothing is sent until a worker runs `messenger:consume`.

Mail traps, queue or not, since `MailerFactory::send()` goes through the bus:

- `MessageEvent` fires twice per mail: once when queued (`isQueued()` true, on a clone that Symfony then throws away), once when the transport sends it. A listener that rewrites the message, or a test that counts sent mails, acts only when `!$event->isQueued()`.
- A guard on outgoing mail (redirect, subject prefix) therefore runs where the transport runs: in the worker once a queue is set. Give the worker the same guard configuration as the web server, or a shop built from production data mails its customers.
- Anything written "after sending" (order history of a mail) belongs in a transport-time listener, not after `MailerFactory::send()`, which returns as soon as the mail is queued.

For other slow work (stock recalculation, PDF generation), dispatch a message to `async` rather than building another queue.

### Recurring tasks

The shop has one Symfony schedule, `thelia`. A worker plays it (`messenger:consume scheduler_thelia`), or the server's crontab runs the same commands one by one; never both. A module adds its task on a command:

```php
#[AsCommand(name: 'mymodule:sync-stock')]
#[AsCronTask('15 * * * *', schedule: 'thelia')]
final class SyncStockCommand extends Command { /* ... */ }
```

Give the command in the README of the module too: a shop on a crontab does not see the attribute. The tasks of the core read their cron expression from the environment (`THELIA_SCHEDULE_*`), and an empty value turns one off.

## 9. Repository pattern - Propel queries and third-party APIs

**Mandatory project rule**: no Propel query or third-party API call should live directly in a controller, listener, command, hook, LiveComponent, or template. All interaction with a data source goes through a dedicated **Repository** class with **business-vocabulary** methods (not SQL/ORM).

### Why

- Readability: `$customerRepository->findActivePremiumCustomersFor($company)` reads clearly; `CustomerQuery::create()->filterByActive(1)->filterByTier('premium')->joinCompany()->where(...)->find()` is a technical pattern that pollutes business logic.
- Reuse: the same query often appears in 3-5 places (controller + command + listener + LiveComponent). Centralizing means one place to evolve.
- Tests: a Repository is trivially mockable/stubbable. An inline `Query::create()` is not.
- Propel / external data source coupling: if a module later switches to a third-party REST API (or cache / search index), only the Repository class changes.
- Audit / cache / monitoring: a single place to add logs, cache, retry, circuit breaker.

### Structure

One Repository per business aggregate: `CustomerRepository`, `OrderRepository`, `WishlistRepository`, `LoyaltyRepository`, `StripeApiClient` (for third-party API). Place under `MyModule\Repository\` or `MyModule\Service\Api\` (for external API clients).

```php
namespace MyModule\Repository;

use MyModule\Model\WishlistQuery;
use MyModule\Model\Wishlist;
use Thelia\Model\Customer;

final readonly class WishlistRepository
{
    public function findDefaultFor(Customer $customer): ?Wishlist
    {
        return WishlistQuery::create()
            ->filterByCustomer($customer)
            ->filterByIsDefault(true)
            ->findOne();
    }

    public function findOrCreateDefaultFor(Customer $customer): Wishlist
    {
        return $this->findDefaultFor($customer) ?? $this->createDefaultFor($customer);
    }

    public function listForCustomerOrderedByCreatedAt(Customer $customer): array
    {
        return WishlistQuery::create()
            ->filterByCustomer($customer)
            ->orderByCreatedAt()
            ->find()
            ->getData();
    }

    private function createDefaultFor(Customer $customer): Wishlist
    {
        $wishlist = (new Wishlist())
            ->setCustomer($customer)
            ->setIsDefault(true);
        $wishlist->save();
        return $wishlist;
    }
}
```

### Third-party API - same rule

For an external REST client (PSP, ESP, search engine, CRM...): create a class with business methods that ENCAPSULATE the HTTP client.

```php
namespace MyModule\Service\Api;

use Symfony\Contracts\HttpClient\HttpClientInterface;

final readonly class StripeApiClient
{
    public function __construct(
        private HttpClientInterface $stripeClient,  // SF scoped client
    ) {}

    public function chargeOrder(int $orderId, int $amountCents, string $currency, string $idempotencyKey): string
    {
        $response = $this->stripeClient->request('POST', '/v1/charges', [
            'headers' => ['Idempotency-Key' => $idempotencyKey],
            'body' => [
                'amount' => $amountCents,
                'currency' => $currency,
                'metadata[order_id]' => $orderId,
            ],
        ]);
        return $response->toArray()['id'];
    }

    public function refundCharge(string $chargeId, ?int $amountCents = null): bool
    {
        $payload = ['charge' => $chargeId];
        if ($amountCents !== null) {
            $payload['amount'] = $amountCents;
        }
        $response = $this->stripeClient->request('POST', '/v1/refunds', ['body' => $payload]);
        return $response->getStatusCode() === 200;
    }
}
```

Method naming = **business action**, not HTTP verb: `chargeOrder()` not `postCharge()`, `findOrCreateDefaultFor()` not `selectByCustomerOrInsert()`.

### Anti-patterns to avoid

| Pattern | Why it is bad |
|---|---|
| `CustomerQuery::create()` directly in controller / listener / command / template | mixes query + business logic, untestable, duplicated |
| `WishlistQuery::create()` in a business service (`WishlistManager`) | OK for a `final readonly` Manager if only one class uses the query, but delegate to a Repository once a second class uses it |
| HttpClient injected directly in listener | wrap in `XxxApiClient` with named methods |
| `$repository->find()`, `findAll()`, `findBy(...)` as public API | return by business name (`findActiveFor()`, `findOverdueAt()`) |
| Repository with >15 methods | split into multiple Repositories or a `XxxQueryService` |
| Repository that mutates via setters and `save()` more complex than CRUD | extract mutation logic into a `XxxManager` - Repository = read/simple CRUD, Manager = orchestration |

### Core Thelia models - same rule, no exception

The Repository rule applies to ALL Propel queries, including those on core models (`Customer`, `Country`, `TaxRule`, `Order`, `Product`...). Common argument: "it's just a simple lookup on a core model, it doesn't deserve a Repository". Bad argument - readability and testability always matter, and a Repository on a core model has the same benefits.

Pattern: create an `XxxCoreRepository` (or simply `XxxRepository`) in the module that encapsulates useful core reads:

```php
namespace MyModule\Repository;

use Thelia\Model\TaxRule;
use Thelia\Model\TaxRuleQuery;

final readonly class TaxRuleRepository
{
    public function findById(int $id): ?TaxRule
    {
        return TaxRuleQuery::create()->findPk($id);
    }

    public function findByCode(string $code): ?TaxRule
    {
        return TaxRuleQuery::create()->filterByCode($code)->findOne();
    }
}
```

```php
// In the consuming service
public function __construct(
    private TaxRuleRepository $taxRuleRepository,
) {}

public function buildPostage(): OrderPostage
{
    $taxRule = $this->taxRuleRepository->findById(self::getConfigValue('tax_rule_id'));
    // ...
}
```

**Hard line**: as soon as a Propel query appears outside a Repository - module or core - it is a violation.

### Repository vs Manager vs Query Service

- **Repository**: read + simple CRUD on 1 aggregate. Methods `findX()`, `addX()`, `removeX()`. No business logic.
- **Manager** (`XxxManager`): multi-aggregate orchestration, business calculations, event dispatch. Injects Repositories.
- **Query Service** (`XxxQueryService`): for complex reads/aggregates without a clear root aggregate (reports, dashboards). Returns DTOs, not entities.

Example for Wishlist:
- `WishlistRepository`: `findDefaultFor`, `listForCustomerOrderedByCreatedAt`, `addItem`, `removeItem`
- `WishlistManager`: `mergeWishlists()`, `convertToCart()`, `cleanupExpired()` - orchestrates Repository + dispatches events
- `WishlistStatsQueryService`: `getMostWishlistedProducts(int $limit, int $days)` for BO

### Testing a Repository

No internal mocks. Integration test (`IntegrationTestCase`) with Propel rollback. Covers real queries.

```php
final class WishlistRepositoryTest extends IntegrationTestCase
{
    public function testFindDefaultForReturnsExistingDefault(): void
    {
        $factory = $this->createFixtureFactory();
        $customer = $factory->customer();
        $repo = $this->getService(WishlistRepository::class);

        $wishlist = $repo->findOrCreateDefaultFor($customer);
        self::assertTrue($wishlist->getIsDefault());
        self::assertSame($wishlist->getId(), $repo->findDefaultFor($customer)?->getId());
    }
}
```

## 10. CSRF tokens (`TokenProvider`) and SSR fragments

### CSRF tokens outside a form

Beyond the auto CSRF from `BaseForm` and `#[LiveAction]`, an action button or a script goes through `Thelia\Tools\TokenProvider`. The action is a `POST` (or `DELETE`), never a GET link:

- `assignToken()` returns a token **stable per session**: it reads the token of the session and only generates a new one (stored in session) **if absent**. All buttons and forms on the same page share the same token - no need to generate one per button.
- `checkRequestToken($request)` reads the `_token` body field, then the `X-CSRF-Token` header, and throws `TokenAuthenticationException` on a missing or wrong token. A token that only travels in the URL is refused: it would leak through access logs and the `Referer` header.
- `checkToken($value)` compares a value you read yourself, and refuses it the same way when it came from the query string.

Diagnosing "Tried to validate an invalid token": if `_token` values in the DOM are consistent but the click fails, the session changed between render and click - look for a login, a logout or a request (often AJAX) that replaced the session. "Tried to validate a token sent in the URL" means the link or the script still uses `?_token=`.

### SSR fragments via `render(controller(...))`

When a template embeds a sub-controller (`render(controller('App\\Controller\\X::method', {param: value}))`), parameters arrive in `$request->attributes`, **not** in the query string. Declare the parameter as a typed controller argument so Symfony resolves it from the attributes, or read `$request->attributes` explicitly. Do not fall back to `$request->get()`: it silently searches attributes, then query, then body, so the source of a value is unknown and a query parameter can shadow a route attribute. If the same endpoint is also called as a GET AJAX request, read both bags explicitly:

```php
$id = $request->attributes->getInt('id') ?: $request->query->getInt('id');
```

## 11. Feature flags

A feature delivered over several releases can ship behind a flag. A service that implements `Thelia\Domain\FeatureFlag\FeatureFlagProviderInterface` (auto-tagged) returns the flags of the module:

```php
public function featureFlags(): iterable
{
    yield new FeatureFlag('mymodule_new_export', 'New export screen', introducedIn: '2.1', removedIn: '3.0', translationDomain: 'mymodule');
}
```

Read it with `FeatureFlags::isEnabled('mymodule_new_export')`, or `feature_flag('mymodule_new_export')` in Twig. The environment variable `FEATURE_FLAG_MYMODULE_NEW_EXPORT` decides first. The store setting comes next, only for a flag declared with `editableByMerchant: true`, then the default. `removedIn` is required: remove the flag and the code it guards in that version.

## 12. Catalogue search

`Thelia\Domain\Search\SearchService` is the one entry point, whatever engine the shop runs:

```php
$result = $this->search->search(new SearchQuery($term, $locale, families: ['product'], limit: 20));
$ids = $result?->idsOf('product');   // null: no engine could answer, query the database
```

`null` and an empty result are two different answers. `null` means there is no engine, it is down, or the language is not indexed: fall back to a Propel query. An empty result means nothing matches. `redirectFor()` gives the page the merchant chose for a term, and synonyms are applied by `search()`.

To plug something in, implement one of these interfaces of `Thelia\Domain\Search\Contract` on an autoconfigured service:

| Interface | Role |
|---|---|
| `SearchEngineInterface` | an engine (`isAvailable()`, `index()`, `remove()`, `purge()`, `search()`) |
| `SearchableDocumentProviderInterface` | one more family of documents to index; the core brings products, categories, contents, folders and brands |
| `SearchTermRewriterInterface` | changes the term before the engine sees it |
| `SearchTermExpanderInterface` | adds equivalent terms |
| `SearchRedirectResolverInterface` | sends a term to a page of the shop |

- One engine answers: the highest priority on the tag `thelia.search.engine`. With two installed, the core logs a warning.
- An engine whose index was never built for the language must throw, not return an empty result: the database then answers instead of telling the shopper that nothing exists.
- The core sends the writes of the catalogue to the engine through Messenger, from the Propel saves. A raw SQL write or a bulk `->update([...])` saves no model and leaves the index as it was: run `php Thelia thelia:search:reindex --family=product`.
- `ProductSearchedEvent`, dispatched under its class name, tells that a shopper submitted a search. A theme with its own search page dispatches it once per search, or the search report of the back office stays empty.
- TntSearch 5 is an engine of this contract. Its `WeightEvent` and `ExtendQueryEvent` only apply to its indexes of customers and orders, and its 4.x classes (`TntSearch\Index\Product`, `Service\Synonym`...) are gone. A project that uses one of them keeps `thelia/tnt-search-module` on `^4.3.4`.

## 13. Code traps

| Trap | Fix |
|---|---|
| `final readonly` on Thelia controller | remove `readonly` (`#[Required]` setters) |
| `$request->getSession()` without attached session | `SessionNotFoundException` (SF7) on HTTP error page / CLI / test without session - guard `$request?->hasSession()` and return a neutral value before `getSession()` |
| Thelia `Request` injected directly in listener/hook/service constructor | use `RequestStack` - the `expr('service("request_stack").getMainRequest()')` binding (`services.php:53`) returns `null` in CLI/warmup, injection fails. Use `$this->requestStack->getMainRequest()` at usage time. |
| `setRequest()` setter in services | constructor injection |
| `ContainerAwareInterface` outside commands | explicit injection |
| Form without `static getName()` | without `getName()`, not registered in `Thelia.parser.forms` |
| `#[Assert\...]` on `BaseForm` | use `'constraints' => [...]` in field options |
| Translation domain != lowercase module code | always lowercase (`'mymodule'`) |
| Translator singleton not initialized in CLI | inject `TranslatorInterface` |
| Untyped exception (`\Exception`) | specific exceptions |
| Redundant PHPDoc | remove - code is doc |
| Mutable services | always `final readonly class` |
| `$request->get('x')` | ambiguous source - read `$request->attributes`, `$request->query` or `$request->request` explicitly |
