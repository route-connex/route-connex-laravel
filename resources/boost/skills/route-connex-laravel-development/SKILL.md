---
name: route-connex-laravel-development
description: >
  Configure and apply the RouteConnex package in Laravel applications: Credentials in .env, the RouteConnex facade, config and model Apps, Callback tokens, Meta, stored Runs, responses and exceptions.
license: MIT
metadata:
  author: Leo Oberle
---

# RouteConnex

Use this skill when a Laravel application calls the RouteConnex API through `route-connex/route-connex-laravel`, a Laravel layer over `route-connex/route-connex-sdk-php`.

## Primary Goal

- call RouteConnex through the `RouteConnex` facade, with Credentials from `.env` and the package's exceptions handled

## Workflow

### 1. Configure the Credentials

Set them in `.env`:

```dotenv
ROUTE_CONNEX_CLIENT_ID=your-client-id
ROUTE_CONNEX_CLIENT_SECRET=your-client-secret
# Optional: another RouteConnex environment (default https://app.routeconnex.com/api)
ROUTE_CONNEX_BASE_URL=https://app.routeconnex.com/api
# Optional: the App used when a call doesn't name one (default "default")
ROUTE_CONNEX_APP=default
# Optional: the default App's Callback token, a long random value (see step 7)
ROUTE_CONNEX_CALLBACK_TOKEN=
```

Publish the config only to add more Apps or change it:

```bash
php artisan vendor:publish --tag="route-connex-laravel-config"
```

`config/route-connex-laravel.php` has `base_url`, `default` (the default App's name) and `apps`, a list of named Apps, each with `client_id`, `client_secret`, a `callback_token` and an optional `base_url` that wins over the global one:

```php
'apps' => [
    'default' => [
        'client_id' => env('ROUTE_CONNEX_CLIENT_ID'),
        'client_secret' => env('ROUTE_CONNEX_CLIENT_SECRET'),
        'callback_token' => env('ROUTE_CONNEX_CALLBACK_TOKEN'),
    ],
    'hpe' => [
        'client_id' => env('ROUTE_CONNEX_HPE_CLIENT_ID'),
        'client_secret' => env('ROUTE_CONNEX_HPE_CLIENT_SECRET'),
        'callback_token' => env('ROUTE_CONNEX_HPE_CALLBACK_TOKEN'),
        'base_url' => env('ROUTE_CONNEX_HPE_BASE_URL'),
    ],
],
```

Empty values count as unset. The config is checked when an App is first used, not at boot. The Callback token is only stored for now: nothing reads it until Callbacks ship.

### 2. Call the API through the facade

The facade mirrors the SDK's endpoints with the SDK's own names. Calls go to the default App; `RouteConnex::app('hpe')` returns the same API for another config App, and `RouteConnex::app($model)` for an App model (step 7).

```php
use RouteConnex\Laravel\Facades\RouteConnex;

RouteConnex::routeConnex()->about()->get();                 // no token needed
RouteConnex::routeConnex()->testAuth()->get();
RouteConnex::run()->_id_($runId)->get();

RouteConnex::microsoftSharepoint()->files()->get();
RouteConnex::microsoftSharepoint()->files()->post($body);
RouteConnex::microsoftSharepoint()->driveColumns()->get();
RouteConnex::hpeContentManager()->records()->get();
RouteConnex::hpeContentManager()->records()->post($body);

RouteConnex::app('hpe')->hpeContentManager()->records()->get();
```

Signatures (only the HTTP methods the SDK allows are offered):

- `routeConnex()->about()`, `->testAuth()` and `run()->_id_($id)`: `get(array $query = [], array $body = [], array $headers = [])`
- System endpoints (`microsoftSharepoint()->files()`, `->driveColumns()` and `hpeContentManager()->records()`): `get(array $query = [], array $body = [], array $headers = [], array $meta = [])`, and `post(array $body = [], array $query = [], array $headers = [], array $meta = [])` where the endpoint allows `POST` (`files()` and `records()`)

Use named arguments for the optional ones: `->post($body, meta: [...])`.

### 3. Meta on System endpoints

`meta:` is the data you want back in the Run (`$run->meta`). The package sends it where the API expects it: `_meta_` as JSON in the query for `GET`, as an array in the body otherwise. A non-empty `meta:` replaces any `_meta_` already in `$query` or `$body`; an empty one leaves them alone.

```php
RouteConnex::microsoftSharepoint()->files()->post([
    'site_name' => 'Finance',
    'channel' => 'Invoices',
    'file_path' => $path,
    'file_name' => 'invoice.pdf',
], meta: ['invoice_id' => $invoice->id]);
```

### 4. Read the response

Calls to `routeConnex()` and `run()` return a `RouteConnex\Laravel\Http\RouteConnexResponse`, which extends Laravel's HTTP client `Response`. System calls return a stored Run instead (step 5):

```php
$response = RouteConnex::routeConnex()->about()->get();

$response->status();
$response->successful();
$response->json('data');
```

A returned response is always successful: 4xx and 5xx answers throw.

### 5. Read and refresh Runs

Every System call (`files()` `get`/`post`, `driveColumns()->get()`, `records()` `get`/`post`) stores a `RouteConnex\Laravel\Models\RouteConnexRun` once the API returns a Run ID, and returns it. Publish and run the migration first (step 7): it creates `route_connex_runs`.

```php
$run = RouteConnex::app($integration)->microsoftSharepoint()->files()->post($body, meta: ['invoice_id' => $invoice->id]);

$run->run_id;       // RouteConnex's Run ID (string)
$run->status;       // RouteConnexRunStatus::Created
$run->type;         // the Run type's name, e.g. "microsoft-sharepoint/files", or null
$run->service;      // "POST microsoft-sharepoint/files"
$run->meta;         // ['invoice_id' => 42]
$run->request;      // ['query' => [...], 'body' => [...]] as sent, `_meta_` included
$run->response;     // the API's `data` object
$run->app;          // the config App or model App that started it
$run->finished_at;  // set when the Run finishes; $run->purged_at is not set yet

$run->refreshFromRouteConnex(); // gets the Run with its own App, updates it, returns it
$run->status->isFinished();     // true for succeeded, dry-run, failed and errored
```

- `RouteConnexRunStatus` (`RouteConnex\Laravel\Enums`) has `Created`, `Queued`, `Running`, `Succeeded`, `DryRun` (`dry-run`), `Failed` and `Errored`.
- A Run has exactly one of `app_name` (config App) or `app_id` (model App, found again through `models.app`). `$run->app` throws `RouteConnexConfigurationException` when the config App or the model App is gone.
- `refreshFromRouteConnex()` throws `RouteConnexRequestException` when the answer has no known status. A finished status is final: a finished Run isn't updated again.
- `$run->updateFromRouteConnex(RouteConnexRunStatus $status, array $data)` updates a Run from the Run's `data` as the API sends it, and returns whether the status changed. Prefer `refreshFromRouteConnex()`.
- `RouteConnexRunCreated` (`RouteConnex\Laravel\Events`, `$event->run`) fires once a Run is stored. Listeners can be queued; the Run is restored by key. There are no events for later status changes yet.
- No Run is stored when the call fails. An answer with no Run ID or an unknown status throws `RouteConnexRequestException`. System calls need a config App or an instance of exactly the `models.app` class with a key, or `RouteConnexConfigurationException` is thrown before anything is sent. Set a Tenant's connection on the App model class (`$connection` or `getConnectionName()`), not with `->on()` on an instance.
- `run()->_id_($id)->get()` creates no Run.

Config in `config/route-connex-laravel.php`:

```php
'models' => [
    'run' => \RouteConnex\Laravel\Models\RouteConnexRun::class, // or your subclass
],

'runs' => [
    'store_request' => true,  // false stores null in `request`
    'store_response' => true, // false stores null in `response`
],
```

Where a Run is stored: the Run model's own connection if it sets one, else its model App's connection (a Tenant's Runs stay in the Tenant's database), else the default connection. On MongoDB (needs `mongodb/laravel-mongodb`), extend the model with `DocumentModel`, set the subclass in `models.run` and set its `$connection` when MongoDB isn't the default connection or the App is on another connection:

```php
class RouteConnexRun extends \RouteConnex\Laravel\Models\RouteConnexRun
{
    use \MongoDB\Laravel\Eloquent\DocumentModel;

    protected $connection = 'mongodb';
}
```

MySQL stores JSON keys in its own order, so `meta`, `request` and `response` read back with the same values but maybe another key order.

### 6. Handle exceptions

Every exception extends `RouteConnex\Laravel\Exceptions\RouteConnexException` (a `RuntimeException`) and keeps the original as `getPrevious()`:

| Exception                            | When                                                                                                          |
|--------------------------------------|---------------------------------------------------------------------------------------------------------------|
| `RouteConnexConfigurationException`  | no default App, an unknown App name, an empty client ID or secret, an App outside `models.app` or with no key before a System call, or a Run whose model App is gone |
| `RouteConnexAuthenticationException` | the token request failed or issued no usable token; `response()` is the `RouteConnexResponse` or `null` |
| `RouteConnexConnectionException`     | the API couldn't be reached, or a request failed without a 4xx or 5xx answer                                  |
| `RouteConnexRequestException`        | the API answered a call with 4xx or 5xx, including 401 and 403, or a System call's answer has no Run ID or an unknown status; `response()` has the API's answer |

```php
try {
    RouteConnex::microsoftSharepoint()->files()->post($body);
} catch (RouteConnexRequestException $e) {
    $e->response()->status();
    $e->response()->json();
}
```

Request data that can't be encoded as JSON (invalid UTF-8 in a body, or Meta on `GET`) throws `\InvalidArgumentException`, not a package exception. It's a bug in the calling code: fix the data rather than catching it as a `RouteConnexException`.

To silence them all in the app's `bootstrap/app.php`:

```php
->withExceptions(function (Exceptions $exceptions) {
    $exceptions->dontReport(RouteConnexException::class);
})
```

### 7. Use Apps stored in the database (multi-tenant apps)

`RouteConnex::app()` also takes any `RouteConnex\Laravel\Contracts\RouteConnexAppContract`: a model, an unsaved model or any object that implements it. Calls that create no Run (`about`, `test-auth`, `run/{id}`) work with any of them, but System calls need a config App or a saved instance of exactly the `models.app` class, so set your own model in `models.app` (see below). The package doesn't find Tenants or resolve Apps; load the model (from the Tenant's database, say) and pass it in:

```php
RouteConnex::app($app)->microsoftSharepoint()->files()->post($body, meta: [...]);
```

With the shipped model, publish and run the migrations. They create `route_connex_apps` (`name`, `client_id`, `client_secret`, `callback_token`, `base_url`) and `route_connex_runs` (see step 5); skip them when neither is needed:

```bash
php artisan vendor:publish --tag="route-connex-laravel-migrations"
php artisan migrate
```

```php
use RouteConnex\Laravel\Models\RouteConnexApp;

$app = RouteConnexApp::create([
    'name' => 'SharePoint',
    'client_id' => $clientId,
    'client_secret' => $clientSecret, // encrypted and hidden, like callback_token
]);

$app->callback_token; // a 64-character hex token, generated on create when none is given
```

With the app's own model, use the trait. It reads `client_id`, `client_secret`, `callback_token` and `base_url`; override a method to read another column. The trait doesn't encrypt or generate anything:

```php
use RouteConnex\Laravel\Concerns\InteractsWithRouteConnexApp;
use RouteConnex\Laravel\Contracts\RouteConnexAppContract;
use RouteConnex\Laravel\Facades\RouteConnex;

class Integration extends Model implements RouteConnexAppContract
{
    use InteractsWithRouteConnexApp;

    public function getRouteConnexClientId(): ?string
    {
        return $this->settings['route_connex_client_id'] ?? null;
    }
}

RouteConnex::app($integration)->hpeContentManager()->records()->get();
```

Set `Integration::class` in `models.app` (`config/route-connex-laravel.php`), or the System call above throws `RouteConnexConfigurationException`.

The contract's methods are `getRouteConnexKey()` (`string|int|null`, `null` while unsaved), `getRouteConnexClientId()`, `getRouteConnexClientSecret()`, `getRouteConnexCallbackToken()` and `getRouteConnexBaseUrl()`, all nullable strings. A `null` or empty client ID or secret throws `RouteConnexConfigurationException`, naming the class and key. An App's own base URL wins over the global `base_url`.

`RouteConnex::generateCallbackToken()` returns a new random 64-hex Callback token, for own models or to fill `ROUTE_CONNEX_CALLBACK_TOKEN`.

Set the model Callbacks will use to find Apps in `config/route-connex-laravel.php` (publish the config first). It defaults to `RouteConnexApp`:

```php
'models' => [
    'app' => \App\Models\Integration::class,
],
```

On MongoDB (needs `mongodb/laravel-mongodb`), extend the shipped model with `DocumentModel` and set the subclass in `models.app`. Set its `$connection` when MongoDB isn't the default connection:

```php
class RouteConnexApp extends \RouteConnex\Laravel\Models\RouteConnexApp
{
    use \MongoDB\Laravel\Eloquent\DocumentModel;

    // Only needed when MongoDB isn't the default connection.
    protected $connection = 'mongodb';
}
```

Each `RouteConnex::app($model)` call returns a client bound to that model. Clients are shared per class, key and Credentials, so Tenants with the same IDs never share one and a rotated secret applies on the next call.

### 8. Use the SDK client for anything else

`RouteConnex::sdk()` (or `RouteConnex::app('hpe')->sdk()`) returns the configured SDK `ErClient` as it is. Calls made through it return raw PSR-7 responses and throw the SDK's and Guzzle's own exceptions, not the package's.

### 9. Test code that calls the API

`Http::fake()` doesn't see these calls, because the SDK sends them with its own Guzzle client. Mock the facade instead, with the chained method names:

```php
use RouteConnex\Laravel\Enums\RouteConnexRunStatus;
use RouteConnex\Laravel\Facades\RouteConnex;
use RouteConnex\Laravel\Models\RouteConnexRun;

RouteConnex::shouldReceive('microsoftSharepoint->files->post')
    ->andReturn(new RouteConnexRun([
        'run_id' => 'run-1',
        'app_name' => 'default',
        'service' => 'POST microsoft-sharepoint/files',
        'status' => RouteConnexRunStatus::Created,
    ]));
```

### 10. Change how SDK clients are built

Extend `RouteConnex\Laravel\RouteConnexClientFactory` and bind it in a service provider, for example to add a proxy. The factory is resolved from the container each time an App's client is first built:

```php
$this->app->bind(RouteConnexClientFactory::class, MyClientFactory::class);
```

Override its protected `newClient()` or `configure()` steps. It receives a `RouteConnexAppContract` (a config App or a model); read its Credentials and base URL through the contract's getters.

To change how Runs are stored (for example to fill extra columns), extend `RouteConnex\Laravel\Runs\RouteConnexRunRecorder` and bind it the same way. It is resolved on every call; override its protected steps (`attributes()`, `newRun()`, `connection()`, `save()`, `dispatchCreated()` and others):

```php
$this->app->bind(RouteConnexRunRecorder::class, MyRunRecorder::class);
```

## Rules, References, and Templates

Read before executing:

- the package README for installation and publish tags
- `config/route-connex-laravel.php` in the app, if it was published

Rules:

- a config App's client is kept for the life of the PHP process; a model App gets a new client per `RouteConnex::app()` call, around an SDK client shared per class, key and Credentials; tokens are reused until they are about to expire
- the package works with Guzzle 7.9+ or 8 (`guzzlehttp/guzzle` `^7.9 || ^8.0`)
- `RouteConnex::app()` takes a config App's name or a `RouteConnexAppContract`; never pass a model App's key
- the client secret and Callback token of `RouteConnexApp` are encrypted with the app's `APP_KEY`
- System calls return a stored `RouteConnexRun`; the package does not handle Callbacks, fire status events or purge payloads yet

## Examples

- Check the Credentials work: `RouteConnex::routeConnex()->testAuth()->get()->successful()`
- Upload a file with Meta: see step 3
- Follow a Run: `$run = ...->files()->post($body); $run->refreshFromRouteConnex()->status`
- Use a second App: `RouteConnex::app('hpe')->hpeContentManager()->records()->get()`
- Use a Tenant's App: `RouteConnex::app($tenantApp)->hpeContentManager()->records()->get()`

## Anti-patterns

- do not build an `ErClient` by hand or call the API with `Http::`; use the facade
- do not call `->json()` or `->status()` on a System call's result: it is a `RouteConnexRun`; use `$run->response` or its `status`
- do not catch Guzzle exceptions around facade calls; catch the package's exceptions
- do not read the Credentials with `env()` outside config files
- do not store a model App's Credentials in config or cache a client for it yourself; pass the model to `RouteConnex::app()`
- do not document package internals here; keep the skill focused on adoption in Laravel apps
