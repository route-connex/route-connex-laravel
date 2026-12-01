# `RouteConnexRun` tracking

**Status:** in review
**Branch:** `feature/run-tracking` → **Target:** `release/0.x`
**Planned on:** `gandalf`
**Planning session:**

```shell
claude --ide --resume b904391f-1524-465a-86b7-0df02ed3d82a
```

## Implementation

- [x] **1. The `route_connex_runs` migration, `RouteConnexRunStatus` and the `RouteConnexRun` model**
  - **Model:** `opus`
  - **Effort:** `medium`
  - **Session:** `same`
  - **Resume:** `claude --ide --resume b904391f-1524-465a-86b7-0df02ed3d82a` (gandalf)
  - **Why:** Database work that must pass on MySQL 8.0, PostgreSQL 14, MongoDB 7.0 and SQLite, including the MongoDB subclass and string `app_id` lookups across key types. The planning session already holds the design.
  - **Prompt:** Implement Step 1 of PLAN.md: The `route_connex_runs` migration, `RouteConnexRunStatus` and the `RouteConnexRun` model. Follow AGENTS.md (Task Plan Workflow) and the step's section in PLAN.md. The design is in PLAN.md → Decisions, `docs/features/run-tracking.md` (Scope, Database & compatibility notes) and decisions 0004 and 0006. Issue #6 added `RouteConnexAppContract`, `RouteConnexConfigApp`, `RouteConnexApp` with its migration, `models.app` and the `MongoRouteConnexApp` test fixture that `TestCase` sets on MongoDB. Read them and their tests first. Use the `package-scaffold`, `package-testing` and `package-compatibility` skills. Tick the step's boxes as you go, update the plan if the implementation differs from it, and ask before any unplanned change. Before changing any code, fill this entry's Resume item with `claude --ide --resume <this session's ID>` followed by this computer's hostname in parentheses. Add the step's items to `CHANGELOG.md` under `# feature/run-tracking`. Run its Validate commands, set this entry's Done to [x], then stop and give a suggested commit message. Don't start Step 2.
- [x] **2. `RouteConnexRunRecorder`: System calls store and return the Run**
  - **Model:** `opus`
  - **Effort:** `medium`
  - **Session:** `same`
  - **Resume:** `claude --ide --resume b904391f-1524-465a-86b7-0df02ed3d82a` (gandalf)
  - **Why:** Changes the return type of every System endpoint and adds a public extension point. The connection rule (Run model, then the App's connection, then the default) has to be right for Tenants and across databases. It builds directly on Step 1's model.
  - **Prompt:** Implement Step 2 of PLAN.md: `RouteConnexRunRecorder`: System calls store and return the Run. Follow AGENTS.md (Task Plan Workflow) and the step's section in PLAN.md. The design is in PLAN.md → Decisions and `docs/features/run-tracking.md`. Step 1 added the `route_connex_runs` migration, `RouteConnexRunStatus`, `RouteConnexRun` (with its app check and `app` accessor), `models.run` and the `MongoRouteConnexRun` fixture. Issue #5 added `RouteConnexSystemEndpoint::call()` and `result()`, which this step changes. Read them and `tests/Feature/RouteConnexEndpointsTest.php` first. Use the `package-scaffold` and `package-testing` skills. Tick the step's boxes as you go, update the plan if the implementation differs from it, and ask before any unplanned change. Before changing any code, fill this entry's Resume item with `claude --ide --resume <this session's ID>` followed by this computer's hostname in parentheses. Add the step's items to `CHANGELOG.md` under `# feature/run-tracking`. Run its Validate commands, set this entry's Done to [x], then stop and give a suggested commit message. Don't start Step 3.
- [x] **3. `updateFromRouteConnex()` and `refreshFromRouteConnex()`**
  - **Model:** `sonnet`
  - **Effort:** `medium`
  - **Session:** `same`
  - **Resume:** `claude --ide --resume b904391f-1524-465a-86b7-0df02ed3d82a` (gandalf)
  - **Why:** Typical feature work with tests on top of Steps 1–2. The rules are fully specified in Decisions.
  - **Prompt:** Implement Step 3 of PLAN.md: `updateFromRouteConnex()` and `refreshFromRouteConnex()`. Follow AGENTS.md (Task Plan Workflow) and the step's section in PLAN.md. The rules are in PLAN.md → Decisions (Updating a Run) and `docs/features/callbacks.md` (step 5, which issue #9 will build on this method). Steps 1–2 added `RouteConnexRun`, `RouteConnexRunStatus`, `RouteConnexRunRecorder` (which already parses `data` from the API's answers) and the `RouteConnexRequestException` named constructors. Use the `package-testing` skill. Tick the step's boxes as you go, update the plan if the implementation differs from it, and ask before any unplanned change. Before changing any code, fill this entry's Resume item with `claude --ide --resume <this session's ID>` followed by this computer's hostname in parentheses. Add the step's items to `CHANGELOG.md` under `# feature/run-tracking`. Run its Validate commands, set this entry's Done to [x], then stop and give a suggested commit message. Don't start Step 4.
- [x] **4. Boost skill, README and project docs**
  - **Model:** `sonnet`
  - **Effort:** `medium`
  - **Session:** `new`
  - **Resume:** `claude --ide --resume 879cc49a-e2fa-4398-ab5b-d8a27fedba8f` (gandalf)
  - **Why:** Documentation that must match the code exactly. A fresh session reads the code as it is instead of remembering what was intended.
  - **Prompt:** Implement Step 4 of PLAN.md: Boost skill, README and project docs. Follow AGENTS.md (Task Plan Workflow) and the step's section in PLAN.md. Steps 1–3 added the `route_connex_runs` migration, `RouteConnexRunStatus`, the `RouteConnexRun` model (`app`, `updateFromRouteConnex()`, `refreshFromRouteConnex()`), `RouteConnexRunRecorder`, `RouteConnexRunCreated`, `models.run` and `runs.store_request`/`runs.store_response`, and the System endpoints now return the stored Run. Read them in `src/`, `config/`, `database/` and the tests before writing anything, and document what the code does. Use the `package-generate-skill` skill for the Boost skill. Never name consumer apps or private RouteConnex repos in the docs. Tick the step's boxes as you go, update the plan if the implementation differs from it, and ask before any unplanned change. Before changing any code, fill this entry's Resume item with `claude --ide --resume <this session's ID>` followed by this computer's hostname in parentheses. Add the step's items to `CHANGELOG.md` under `# feature/run-tracking`. Run its Validate commands, set this entry's Done to [x], then stop and give a suggested commit message. Don't start the review.
- [x] **5. Review fix: `finished_at` for a Run created finished**
  - **Model:** `sonnet`
  - **Effort:** `low`
  - **Session:** `new`
  - **Resume:** `claude --ide --resume fa17d16e-e668-47d2-9398-99a739e22653` (gandalf)
  - **Why:** A small, fully specified change in one recorder step, with a test. Step 4's session was about docs, so a fresh one is cleaner.
  - **Prompt:** Implement Step 5 of PLAN.md: Review fix: `finished_at` for a Run created finished. Follow AGENTS.md (Task Plan Workflow) and the step's section in PLAN.md. The problem is Review finding 1 in PLAN.md. Steps 1–4 added `RouteConnexRunRecorder` (`src/Runs/`), whose `attributes()` builds the stored columns, and `RouteConnexRun::updateFromRouteConnex()`, which ignores every update once the status is finished. Read them and `tests/Feature/RouteConnexRunRecorderTest.php` first. Use the `package-testing` skill. Tick the step's boxes as you go, update the plan if the implementation differs from it, and ask before any unplanned change. Before changing any code, fill this entry's Resume item with `claude --ide --resume <this session's ID>` followed by this computer's hostname in parentheses. This fixes an unreleased item, so `CHANGELOG.md` gets no new item. Run its Validate commands, set this entry's Done to [x], then stop and give a suggested commit message. Don't start Step 6.
- [x] **6. Review fix: System calls only from config Apps or the `models.app` class**
  - **Model:** `sonnet`
  - **Effort:** `medium`
  - **Session:** `same`
  - **Resume:** `claude --ide --resume fa17d16e-e668-47d2-9398-99a739e22653` (gandalf)
  - **Why:** A specified rule in `checkApp()` with a new exception, then test and doc updates across several files. It builds on Step 5's session in the same recorder.
  - **Prompt:** Implement Step 6 of PLAN.md: Review fix: System calls only from config Apps or the `models.app` class. Follow AGENTS.md (Task Plan Workflow) and the step's section in PLAN.md. The problem is Review findings 2 and 3 in PLAN.md, and the rule is in Decisions (`checkApp()`). `RouteConnexRunRecorder::checkApp()` runs before every System call, and `$run->app` finds model Apps through `models.app`. Read them, `RouteConnexConfigurationException`, and the tests that make System calls with model or plain Apps (`tests/Feature/RouteConnexRunRecorderTest.php`, and any other the suite turns up) first. Use the `package-testing` and `package-generate-skill` skills. Never name consumer apps or private RouteConnex repos in the docs. Tick the step's boxes as you go, update the plan if the implementation differs from it, and ask before any unplanned change. Before changing any code, fill this entry's Resume item with `claude --ide --resume <this session's ID>` followed by this computer's hostname in parentheses. Update the existing `CHANGELOG.md` item about Apps without a key instead of adding one. Run its Validate commands, set this entry's Done to [x], then stop and give a suggested commit message. Don't start the review.
- [x] **7. Review fix: `models.app` with a leading backslash**
  - **Model:** `sonnet`
  - **Effort:** `low`
  - **Session:** `same` (the second review's session, which found it)
  - **Resume:** `claude --ide --resume a421acdc-618f-4ed8-a311-efc1a5930eca` (gandalf)
  - **Why:** A one-line change in `checkApp()` with a test. The second review's session already holds the context.
  - **Prompt:** Implement Step 7 of PLAN.md: Review fix: `models.app` with a leading backslash. Follow AGENTS.md (Task Plan Workflow) and the step's section in PLAN.md. The problem is Review finding 7 in PLAN.md. Step 6 made `RouteConnexRunRecorder::checkApp()` (`src/Runs/`) compare the App's class with `models.app` exactly. Read it and `tests/Feature/RouteConnexRunRecorderTest.php` first. Use the `package-testing` skill. Tick the step's boxes as you go, update the plan if the implementation differs from it, and ask before any unplanned change. Before changing any code, fill this entry's Resume item with `claude --ide --resume <this session's ID>` followed by this computer's hostname in parentheses. This fixes an unreleased item, so `CHANGELOG.md` gets no new item. Run its Validate commands, set this entry's Done to [x], then stop and give a suggested commit message. Don't start Step 8.
- [x] **8. Review fix: own App models in the Boost skill and README, and concurrent Run updates for #9**
  - **Model:** `sonnet`
  - **Effort:** `low`
  - **Session:** `same`
  - **Resume:** `claude --ide --resume a421acdc-618f-4ed8-a311-efc1a5930eca` (gandalf)
  - **Why:** Small, fully specified doc edits that must match the code of Steps 6 and 7, which that session just read.
  - **Prompt:** Implement Step 8 of PLAN.md: Review fix: own App models in the Boost skill and README, and concurrent Run updates for #9. Follow AGENTS.md (Task Plan Workflow) and the step's section in PLAN.md. The problems are Review findings 5 and 6 in PLAN.md. Step 6 made System calls refuse any App that isn't a config App or exactly the `models.app` class, and `RouteConnexRun::updateFromRouteConnex()` checks the status of the model as loaded. Read `RouteConnexRunRecorder::checkApp()`, `RouteConnexRun::updateFromRouteConnex()`, the Boost skill's step 7, the README's App models section and `docs/features/callbacks.md` first. Use the `package-generate-skill` skill. Never name consumer apps or private RouteConnex repos in the docs. Tick the step's boxes as you go, update the plan if the implementation differs from it, and ask before any unplanned change. Before changing any code, fill this entry's Resume item with `claude --ide --resume <this session's ID>` followed by this computer's hostname in parentheses. The existing `CHANGELOG.md` item about the docs covers it, so add no item. Run its Validate commands, set this entry's Done to [x], then stop and give a suggested commit message. Don't start the review.

## Context

GitHub issue #7: the `RouteConnexRun` model and its migration on MySQL, PostgreSQL, MongoDB and SQLite, Runs recorded when a call starts, and a way to update them. Runs store `app_name` or `app_id` ([decision 0004](docs/decisions/0004-runs-store-app-name-or-id.md)), and MongoDB works through the consumer app's model subclass ([decision 0006](docs/decisions/0006-mongodb-through-app-subclass.md)). Design: [`docs/features/run-tracking.md`](docs/features/run-tracking.md). It depends on #6, which is merged into `release/0.x`. The issue asks for the Boost skill and the feature doc status to be updated in this task.

Later issues build on this one: #8 (purge payloads), #9 (Callbacks as events, which update Runs and fire the status events), #10 (overridable classes, which says earlier tasks bind their own classes from the start), #11 (Artisan commands) and #13 (Sync calls).

State found during planning:

- Every System call goes through `RouteConnexSystemEndpoint::call()`. It puts the Meta in `_meta_` (JSON in the query for `GET`, an array in the body otherwise), sends the request and hands `result()` the App, the Service (`POST microsoft-sharepoint/files`), the request as sent (`['query' => ..., 'body' => ...]`, `_meta_` included), the Meta and the `RouteConnexResponse`. `result()` returns the response unchanged for now. The test fixture `RecordingFilesEndpoint` overrides `result()`.
- The System endpoints are `microsoftSharepoint()->files()` (`get`, `post`), `microsoftSharepoint()->driveColumns()` (`get`) and `hpeContentManager()->records()` (`get`, `post`). All of them return `RouteConnexResponse`.
- `run()->_id_($id)->get()` (`GET run/{id}`) already exists and returns `RouteConnexResponse`. It isn't a System endpoint, so it creates no Run.
- The API's create answer carries the Run ID in `data.id`. `GET run/{id}` answers with `data.status.id`, `data.type` (`{name, system}`) and `data.response_data` (SDK README and Boost skill).
- Config Apps are `RouteConnexConfigApp` (`final readonly`, key = name). Every other `RouteConnexAppContract` is a model App: its key is `string|int|null` (`null` while unsaved), and it may or may not be an Eloquent model (the `PlainApp` fixture isn't one).
- `RouteConnex::app()` takes a name or any contract. `RouteConnex::configApp()` is protected, so a config App is reached through `RouteConnex::app($name)->getApp()`. That throws `RouteConnexConfigurationException::unknownApp()` for an unknown name.
- `RouteConnexRequestException` takes a `RouteConnexResponse` and an optional previous exception, and its message is always "The RouteConnex API answered with status N.".
- `config/route-connex-laravel.php` has `models.app` only, and no `runs` section. `database/migrations` holds only `2026_01_01_000000_create_route_connex_apps_table.php`, published through `publishesMigrations` under `route-connex-laravel-migrations`.
- `TestCase` sets `models.app` to the `MongoRouteConnexApp` fixture when `DB_CONNECTION=mongodb`. The CI `databases` job runs one database service per job, and `pdo_sqlite` is always installed, so an extra SQLite connection is available on every database job.
- The endpoint tests (`RouteConnexEndpointsTest.php`) call System endpoints with `FakeApi::json()` answers that have no `data.id`, and run without migrations.

## Decisions

- **Branch:** `feature/run-tracking` from `release/0.x`, merged back into `release/0.x`.
- **Scope split** (user's choice):
  - This task ships the **complete** `route_connex_runs` migration as designed, including `purged_at` and the `status` + `finished_at` index, so a published migration never needs a follow-up. It also ships `runs.store_request`, `runs.store_response`, `RouteConnexRunCreated` and `refreshFromRouteConnex()`.
  - **#8** adds `RouteConnexRun::purgePayloads()` and `runs.purge_after_days`. `purged_at` exists and is cast here, but nothing sets it yet.
  - **#9** adds `RouteConnexRunStatusChanged`, `RouteConnexRunFinished`, `RouteConnexRunSucceeded` and `RouteConnexRunFailed`, and fires them from Callbacks and from `refreshFromRouteConnex()`. In this task, `refreshFromRouteConnex()` fires no events.
- **Migration** `database/migrations/2026_01_01_000001_create_route_connex_runs_table.php`, as in `run-tracking.md`: `id`, `run_id` (string, indexed), `app_name` (nullable string), `app_id` (nullable string, indexed), `service` (string), `type` (nullable string), `status` (string), `meta`, `request` and `response` (nullable `json`), `finished_at` and `purged_at` (nullable timestamps), timestamps, and an index on `['status', 'finished_at']`. There are no database enums, no `CHECK` constraints and no unique keys. On MongoDB the same migration creates the collection and its indexes.
- **`RouteConnexRunStatus`** (`RouteConnex\Laravel\Enums`): a string-backed enum with the cases `Created` (`created`), `Queued`, `Running`, `Succeeded`, `DryRun` (`dry-run`), `Failed` and `Errored`. `isFinished()` is true for `succeeded`, `dry-run`, `failed` and `errored`.
- **`RouteConnexRun`** (`RouteConnex\Laravel\Models`) extends Laravel's `Model`:
  - `$table = 'route_connex_runs'`
  - fillable: `run_id`, `app_name`, `app_id`, `service`, `type`, `status`, `meta`, `request`, `response`, `finished_at`
  - casts: `status` → `RouteConnexRunStatus`, `meta`/`request`/`response` → `array`, `finished_at`/`purged_at` → `datetime`
  - On `saving`, exactly one of `app_name` and `app_id` must be set (non-empty), or it throws `RouteConnexConfigurationException` (new named constructor, e.g. `invalidRunApp()`, saying both or neither were set)
  - Its class is set in `models.run` (default `RouteConnexRun::class`). The package always uses the configured class.
- **`$run->app`** (a cached `Attribute` accessor) returns the `RouteConnexAppContract` that started the Run:
  - from `app_name`: the config App, through `RouteConnex::app($name)->getApp()`. An unknown name throws the existing `unknownApp()` exception.
  - from `app_id`: `config('route-connex-laravel.models.app')::query()->find($app_id)`, on the App model's own connection. A missing App throws `RouteConnexConfigurationException` (new named constructor, e.g. `missingRunApp()`, naming the `models.app` class and the `app_id`) (user's choice).
  - The string `app_id` has to find integer keys on PostgreSQL and ObjectId keys on MongoDB. The tests cover both.
- **`RouteConnexRunRecorder`** (`RouteConnex\Laravel\Runs`, next to the future `Callbacks\` and `Tenancy\` namespaces) stores the Run after the API call. It's resolved from the container on every call (`app(RouteConnexRunRecorder::class)`), so binding a subclass replaces it, as with `RouteConnexClientFactory`. It needs no explicit binding. Its public methods:
  - `checkApp(RouteConnexAppContract $app): void`: throws `RouteConnexConfigurationException` (new named constructor, e.g. `appWithoutKey()`, naming the class) when the App isn't a config App and its key is `null` or empty. `RouteConnexSystemEndpoint::call()` calls it **before** sending the request, so no Run is started in RouteConnex that can't be tracked (user's choice). Calls that create no Run (`about`, `test-auth`, `run/{id}`) still work with unsaved Apps.
  - **Added in review (Step 6, user's choice):** `checkApp()` also refuses an App that isn't a config App and isn't exactly the `models.app` class, with a new `RouteConnexConfigurationException` named constructor naming the App's class and `models.app`. Otherwise `$run->app` (`models.app::find($app_id)`) could return another App with the same key, and `refreshFromRouteConnex()` would use its Credentials (Review finding 2). The match is on the exact class, not `instanceof`: a subclass can change the table or the connection, so `models.app::find()` wouldn't look where it is. Plain objects and other models can still make every call that creates no Run.
  - `record(RouteConnexAppContract $app, string $service, array $request, array $meta, RouteConnexResponse $response): RouteConnexRun`, in small `protected` steps that a subclass can override one at a time, for example to fill extra columns: read `data`, the Run ID, the status and the type; build the attributes; pick the connection; save; fire `RouteConnexRunCreated`.
- **What `record()` stores:**
  - `run_id`: `data.id`, as a string. If it's missing or empty, nothing is stored and it throws `RouteConnexRequestException` with the response (user's choice). #13 (Sync calls) will change this path.
  - `status`: `data.status.id`. When the create answer has no `status` at all, it's `created`; a `status` without a known `id` is unknown. A value the enum doesn't know throws `RouteConnexRequestException` and nothing is stored (user's choice). A new RouteConnex status is a package release (a new enum case), with no migration.
  - `type`: `data.type.name`, or `null` (user's choice).
  - `app_name` (the name of a `RouteConnexConfigApp`) or `app_id` (the string key of any other App). They're told apart with `instanceof RouteConnexConfigApp`.
  - `service` and `meta`, as received.
  - `request`: `['query' => ..., 'body' => ...]` exactly as sent, `_meta_` included (user's choice). `null` when `runs.store_request` is `false`.
  - `response`: the answer's `data` object (user's choice). `null` when `runs.store_response` is `false`.
- **`RouteConnexRequestException`** gains an optional message (a `?string $message = null` constructor argument after `$previous`, so existing `new RouteConnexRequestException($response, $e)` calls keep working, and the current message stays the default) and named constructors, e.g. `noRunId(RouteConnexResponse)` and `unknownRunStatus(RouteConnexResponse, mixed $status)`, so these failures carry the response like an error answer does.
- **Connection** (as in `run-tracking.md`):
  - A Run model that sets its own connection (`getConnectionName()` on a new instance isn't `null`) always uses it.
  - Otherwise, a Run of an App that is an Eloquent model goes on that App's connection, so a Tenant's Runs stay in the Tenant's database.
  - Otherwise (a config App, or an App that isn't a model), the default connection.
  - On MongoDB, a Run subclass for a split setup must set `$connection` (as the docs' example does), or the rule would put it on the App's SQL connection.
- **Endpoints:** `RouteConnexSystemEndpoint::call()` and `result()` return `RouteConnexRun`. `result()` hands everything to the recorder. The public `get()`/`post()` of the files, drive columns and records endpoints return `RouteConnexRun` (the base class in the signature; the instance is the `models.run` class). Nothing has been released yet (`v0.1.0-rc`), so the type change is allowed. `run()->_id_()->get()`, `about` and `test-auth` keep returning `RouteConnexResponse`.
- **`RouteConnexRunCreated`** (`RouteConnex\Laravel\Events`): `SerializesModels`, with a public `RouteConnexRun $run`, fired through the `Event` facade once the Run is saved. It doesn't use `Dispatchable`, which only ships with `laravel/framework`; `illuminate/queue` is required for `SerializesModels` (user's choice, during Step 2).
- **Config:** `models.run` (Step 1), and a `runs` section with `store_request` and `store_response`, both `true` (Step 2). `purge_after_days` comes with #8.
- **Updating a Run** (user's choice: the same rule as Callbacks). `RouteConnexRun::updateFromRouteConnex(RouteConnexRunStatus $status, array $data): bool` is public, so #9's `updateRun()` step reuses it:
  - If the Run's current status is finished, the status is final. Nothing is updated and it returns `false`. A **different** finished status (`failed` after `succeeded`) also logs a warning; a late unfinished one (`running` after `succeeded`) is ignored silently.
  - Otherwise it sets `status`, `type` (`data.type.name` when present), `response` (the `data` object, unless `runs.store_response` is `false`), and `finished_at = now()` the first time a finished status arrives (the API sends no finish time). Then it saves and returns whether the status changed.
  - The caller parses the status, so each caller decides how to report an unknown one.
- **`$run->refreshFromRouteConnex(): static`**: `GET run/{run_id}` through `RouteConnex::app($this->app)`, then `updateFromRouteConnex()`. It returns `$this`, like `Model::refresh()`. A missing or unknown `data.status.id` throws `RouteConnexRequestException::unknownRunStatus()` and leaves the Run unchanged (unlike a create answer, where a missing status means `created`). API failures throw the usual package exceptions. It fires no events until #9.
- **MongoDB:** the package's code never uses `DocumentModel`. A test fixture `MongoRouteConnexRun extends RouteConnexRun` uses it, and `TestCase` sets it in `models.run` when `DB_CONNECTION=mongodb`. A second fixture with `$connection = 'mongodb'` covers a Run on MongoDB whose App is on SQLite.
- **Cross-connection tests** use an extra in-memory SQLite connection (e.g. `tenant`), migrated with `migrate --database=tenant --path=... --realpath`, so they run on every database job.
- **Status:** `docs/features/run-tracking.md` and its roadmap theme move to `in progress`. They stay there until #8 ships the purge, and become `shipped (vX.Y.Z)` at release.

## Steps

### Step 1: The `route_connex_runs` migration, `RouteConnexRunStatus` and the `RouteConnexRun` model

**Status:** done

- [x] `database/migrations/2026_01_01_000001_create_route_connex_runs_table.php`, as in Decisions
- [x] `src/Enums/RouteConnexRunStatus.php`, with `isFinished()`
- [x] `src/Models/RouteConnexRun.php`: table, fillable, casts, the `saving` check for `app_name`/`app_id`, and the `app` accessor
- [x] `src/Exceptions/RouteConnexConfigurationException.php`: `invalidRunApp()` and `missingRunApp()`
- [x] `config/route-connex-laravel.php`: `models.run`, and the `models` comment mentions the Run model
- [x] `tests/Fixtures/MongoRouteConnexRun.php`, set in `models.run` by `tests/TestCase.php` on MongoDB
- [x] Cross-connection setup: `tests/TestCase.php` defines an in-memory SQLite `tenant` connection on every database, `migrateTenantConnection()` in `tests/Pest.php` migrates it, and `tests/Fixtures/TenantRouteConnexApp.php` is an App model on it
- [x] `composer.json`: `test:types` runs with `--memory-limit=512M` (added with the user's agreement, see the notes)
- [x] Tests (`tests/Feature/DatabaseTest.php` and a new `tests/Feature/RouteConnexRunModelTest.php`), always through `config('route-connex-laravel.models.run')`:
  - the migration creates `route_connex_runs`, and the published migrations include it (`route-connex-laravel-migrations`)
  - `models.run` defaults to `RouteConnexRun` on the `route_connex_runs` table
  - `status`, `meta`, `request`, `response`, `finished_at` and `purged_at` round-trip with their casts, including nested arrays and `null`
  - `isFinished()` for every case
  - saving with both or neither of `app_name`/`app_id` throws `RouteConnexConfigurationException`
  - two Runs can share a `run_id`
  - `$run->app` returns the config App by `app_name`, and the model App by `app_id` (an integer key on SQL, including PostgreSQL, and an ObjectId on MongoDB)
  - an unknown config App or a missing model App throws `RouteConnexConfigurationException`
  - `$run->app` loads the App from the App model's own connection, including a Run on MongoDB whose App is on SQLite (on the MongoDB job)

**Notes:**

- **Type coverage memory (unplanned, agreed with the user):** after this step, `composer test:types` ran past PHP's default 128M limit in the Docker image. Memory adds up across files, so no single file was at fault; with more memory coverage is 100%. The script now passes the plugin's own `--memory-limit=512M`, which exists since `pest-plugin-type-coverage` v4.0.0, so the `prefer-lowest` lane has it too.
- **MySQL reorders JSON keys:** MySQL's `json` type stores object keys shortest first (`body` before `query`, `_meta_` before `file_name`), so a stored `request`, `response` or `meta` reads back with the same values but possibly another key order. The round-trip test compares them with `toEqual`. Step 4 should mention it where the docs describe the payload columns.
- `$run->app` reads `models.app` with a `class-string<Model&RouteConnexAppContract>` docblock, as the tests do, rather than validating the class at runtime.

**Validate:** `make test`, `make test-all`, then the minimum versions: `MYSQL_VERSION=8.0 make test-mysql`, `POSTGRES_VERSION=14 make test-pgsql`, `MONGO_VERSION=7.0 make test-mongodb`
**Commit:** `Add the RouteConnexRun model, its status enum and the route_connex_runs migration`

### Step 2: `RouteConnexRunRecorder`: System calls store and return the Run

**Status:** done

- [x] `src/Runs/RouteConnexRunRecorder.php`: `checkApp()` and `record()` with protected steps, as in Decisions
- [x] `src/Events/RouteConnexRunCreated.php`, with `SerializesModels`, fired through the `Event` facade
- [x] `composer.json`: require `illuminate/queue: ^12.0||^13.0` (agreed with the user, see the notes)
- [x] `src/Exceptions/RouteConnexRequestException.php`: optional message, `noRunId()` and `unknownRunStatus()`
- [x] `src/Exceptions/RouteConnexConfigurationException.php`: `appWithoutKey()`
- [x] `src/Endpoints/RouteConnexSystemEndpoint.php`: `checkApp()` before sending, and `call()`/`result()` return `RouteConnexRun` through the recorder
- [x] `src/Endpoints/MicrosoftSharepoint/RouteConnexFilesEndpoint.php`, `RouteConnexDriveColumnsEndpoint.php` and `src/Endpoints/HpeContentManager/RouteConnexRecordsEndpoint.php`: return `RouteConnexRun`
- [x] `src/Facades/RouteConnex.php`: check the `@method` docblocks still match (they return the endpoint groups, so nothing changed)
- [x] `config/route-connex-laravel.php`: `runs.store_request` and `runs.store_response`, with their comment
- [x] `tests/Fixtures/RecordingFilesEndpoint.php` and `tests/Feature/RouteConnexEndpointsTest.php`: follow the new return type. The System calls answer with a Run ID and run with the migrations.
- [x] Test helpers: `FakeApi::run()` answers with a Run ID, `runModel()` moved from `RouteConnexRunModelTest.php` to `tests/Pest.php` so every test file can use it, and two Run fixtures with their own connection: `TenantRouteConnexRun` (`tenant`) and `MongoConnectionRouteConnexRun` (`DocumentModel`, `mongodb`)
- [x] Tests (a new `tests/Feature/RouteConnexRunRecorderTest.php`), through the facade and `FakeApi`, on every database:
  - a System call (`GET` and `POST`) stores one Run and returns it: `run_id`, `status` (`created` when the answer has none), `type` from `data.type.name`, `service`, `meta`, `request` as sent with `_meta_`, `response` as the answer's `data`
  - a config App sets `app_name`, a model App (the shipped model and a consumer model with the trait) sets `app_id`, and a non-model App with a key sets `app_id` on the default connection
  - `RouteConnexRunCreated` fires once with the stored Run
  - `runs.store_request` and `runs.store_response` set to `false` store `null`
  - an answer without `data.id`, or with an unknown status, throws `RouteConnexRequestException` with the response, and stores nothing
  - an API error stores nothing
  - an unsaved model App throws `RouteConnexConfigurationException` before any request is sent (`FakeApi` saw no request), while `test-auth` still works with it
  - connection: a Run of a model App on the `tenant` SQLite connection is stored there; a Run model with its own connection wins; a config App's Run uses the default connection
  - a bound `RouteConnexRunRecorder` subclass overriding one step (e.g. filling an extra attribute) is used

**Notes:**

- **`illuminate/queue` (unplanned, agreed with the user):** the plan had `RouteConnexRunCreated` use `Dispatchable` and `SerializesModels`. `Dispatchable` is in `Illuminate\Foundation` (only in `laravel/framework`), and `SerializesModels` is in `illuminate/queue`, which wasn't required. The event now keeps `SerializesModels` (queued listeners restore the Run by key, as `callbacks.md` expects), `illuminate/queue` is required, and the recorder fires the event through the `Event` facade.
- **`RouteConnexRequestException`'s message** is the third constructor argument, after `$previous`, not the second as planned, so `RouteConnexClient`'s `new RouteConnexRequestException($response, $e)` keeps working. The named constructors use `message:`.
- **The recorder's protected steps** are `attributes()`, `data()`, `runId()`, `status()`, `type()`, `appAttributes()`, `newRun()`, `connection()`, `save()` and `dispatchCreated()`. A numeric `data.id` is stored as a string. Step 3 didn't reuse the recorder's status parsing: a refresh has stricter rules (no status is an error, not `created`), so the model parses the answer itself.
- **The MongoDB-only test** (a Run on MongoDB whose App is on SQLite) is skipped on the other databases, so SQL jobs report 1 skipped.
- The connection test for a model App on `tenant` sets `models.run` to the plain `RouteConnexRun`: the MongoDB fixture has no connection of its own, so it would follow the App onto SQLite, which is the documented reason a split MongoDB setup sets `$connection`.

**Validate:** `make test`, `make test-all`, then the minimum versions: `MYSQL_VERSION=8.0 make test-mysql`, `POSTGRES_VERSION=14 make test-pgsql`, `MONGO_VERSION=7.0 make test-mongodb`
**Commit:** `Store a RouteConnexRun for every System call and return it`

### Step 3: `updateFromRouteConnex()` and `refreshFromRouteConnex()`

**Status:** done

- [x] `src/Models/RouteConnexRun.php`: `updateFromRouteConnex()` and `refreshFromRouteConnex()`, as in Decisions
- [x] Test helpers: `createRun()`, `freshRun()` and `createModelApp()` moved from `RouteConnexRunModelTest.php` to `tests/Pest.php`, so the new test file can use them
- [x] Tests (a new `tests/Feature/RouteConnexRunRefreshTest.php`), on every database:
  - `refreshFromRouteConnex()` sends `GET run/{run_id}` with the Run's own App (config and model App), then updates `status`, `type`, `response` and `finished_at`, and returns the Run
  - `finished_at` is set once, when a finished status first arrives, and isn't set for unfinished ones
  - a finished Run keeps its status, type, response and `finished_at` on a later unfinished status (no warning) or a different finished status (a warning is logged)
  - `updateFromRouteConnex()` returns whether the status changed
  - `runs.store_response` set to `false` keeps `response` `null`
  - a missing or unknown status throws `RouteConnexRequestException` and leaves the stored Run unchanged
  - a Run on the `tenant` connection is updated there

**Notes:**

- The model parses the `GET run/{id}` answer itself (`data.status.id`, or a bare `data.status` string) instead of calling the recorder, because the recorder defaults a missing status to `created` and a refresh must throw. `updateFromRouteConnex()` takes the parsed `RouteConnexRunStatus` and the `data` array, so #9's Callback handler parses its own body and reuses it.
- `updateFromRouteConnex()` on an unfinished Run saves even when the status didn't change, since the type and response may have: it returns whether the *status* changed, as planned.
- A repeat of the same finished status (a duplicate Callback, say) returns `false` without a warning; only a *different* finished status warns.
- Pint's `fully_qualified_strict_types` rule imports `GuzzleHttp\Psr7\Response` in the new test file; `make lint` fixed it.

**Validate:** `make test`, `make test-all`, then the minimum versions: `MYSQL_VERSION=8.0 make test-mysql`, `POSTGRES_VERSION=14 make test-pgsql`, `MONGO_VERSION=7.0 make test-mongodb`
**Commit:** `Update Runs from RouteConnex with refreshFromRouteConnex()`

### Step 4: Boost skill, README and project docs

**Status:** done

- [x] `resources/boost/skills/route-connex-laravel-development/SKILL.md` (with the `package-generate-skill` skill): System calls return a `RouteConnexRun`, reading it (`run_id`, `status`, `meta`, `app`), `refreshFromRouteConnex()`, `RouteConnexRunCreated`, publishing the migration, `models.run`, `runs.store_*`, the MongoDB subclass, the connection rule, and binding a `RouteConnexRunRecorder` subclass
- [x] `README.md`: a Runs section (migration, reading and refreshing Runs, the event, config, MongoDB), and the Meta and Responses sections updated for System calls returning a Run
- [x] `docs/features/run-tracking.md`: Status `in progress`, plus the details settled in Decisions (what `response` and `type` hold, `checkApp()` before the call, the no-Run-ID and unknown-status exceptions, `updateFromRouteConnex()` and its rule, no status events or purge until #9 and #8, the recorder's namespace), and an "Already in the code" section that says what ships here
- [x] `docs/roadmap.md`: the `RouteConnexRun` tracking theme is `in progress`
- [x] `docs/features/callbacks.md`: `updateRun()` uses `RouteConnexRun::updateFromRouteConnex()`. `docs/features/overrides.md`: the recorder's namespace. `docs/features/sdk-layer.md`: `result()` now stores the Run. `docs/concepts.md`, only if a term changed.

**Notes:**

- The README's and the skill's Testing examples now mock a System call with a `RouteConnexRun` instead of a `RouteConnexResponse`, and the exception tables list the new cases. `docs/concepts.md` needed no change.
- The skill's steps are renumbered (5 is now Runs, so exceptions are 6 and App models 7).

**Validate:** `make test`
**Commit:** `Document RouteConnexRun tracking in the Boost skill, README and project docs`

### Step 5: Review fix: `finished_at` for a Run created finished

**Status:** done

Review finding 1: a create answer that is already finished stores `finished_at = null`, and `updateFromRouteConnex()` never sets it later.

- [x] `src/Runs/RouteConnexRunRecorder.php`: `attributes()` stores `finished_at = now()` when the stored status is finished, `null` otherwise
- [x] `docs/features/run-tracking.md`: `finished_at` is also set when the create answer is already finished
- [x] Tests (`tests/Feature/RouteConnexRunRecorderTest.php`), on every database: a create answer with each finished status stores `finished_at` (with a frozen time), and an unfinished or missing status leaves it `null`

**Validate:** `make test`, `make test-all`
**Commit:** `Set finished_at on Runs the API reports finished when they are created`

### Step 6: Review fix: System calls only from config Apps or the `models.app` class

**Status:** done

Review findings 2 and 3. The rule is in Decisions (`checkApp()`, added in review).

- [x] `src/Exceptions/RouteConnexConfigurationException.php`: a named constructor (e.g. `appNotRunApp()`) naming the App's class and the `models.app` class, saying to set the model in `models.app` before calling a System Service
- [x] `src/Runs/RouteConnexRunRecorder.php`: `checkApp()` throws it for an App that isn't a `RouteConnexConfigApp` and whose class isn't exactly `models.app`, before the key check
- [x] Tests (`tests/Feature/RouteConnexRunRecorderTest.php`, and any other test the new rule breaks):
  - a plain App, a model that isn't `models.app`, and a subclass of `models.app` are refused before any request is sent, and nothing is stored
  - a consumer model set in `models.app` stores `app_id` (the old "any App with a key" test, reworked)
  - `test-auth` still works with a plain App and with a model outside `models.app`
  - "stores the Run of a model App on that App's connection" sets `models.app` to `TenantRouteConnexApp`, and checks that `$run->app` finds it
- [x] Docs:
  - README and the Boost skill: System calls need a config App or the `models.app` class; the exceptions tables; set a Tenant's connection on the App model class (a `$connection` or `getConnectionName()`), not with `->on()` on an instance, so `$run->app` finds it (Review finding 3)
  - `docs/features/run-tracking.md` (the `checkApp()` bullet), `docs/features/apps.md` (`RouteConnex::app()` takes any contract, but System calls need a config App or `models.app`) and `docs/features/sdk-layer.md` (the configuration exception's cases)
- [x] `CHANGELOG.md`: update the item "System calls fail before sending when a model App has no key." to cover Apps outside `models.app`, instead of adding one

**Validate:** `make test`, `make test-all`
**Commit:** `Refuse System calls from Apps that Runs can't find again`

### Step 7: Review fix: `models.app` with a leading backslash

**Status:** done

Review finding 7: `checkApp()` refuses every model App when `models.app` is a class string with a leading backslash.

- [x] `src/Runs/RouteConnexRunRecorder.php`: `checkApp()` compares `$app::class` with `models.app` without its leading backslash (`ltrim($model, '\\')`), and the exception names the class without it
- [x] Tests (`tests/Feature/RouteConnexRunRecorderTest.php`), on every database: with `models.app` set to `'\\'.` the configured class, a System call from a saved instance stores `app_id`, and `$run->fresh()->app` finds the App

**Validate:** `make test`, `make test-all`
**Commit:** `Accept models.app with a leading backslash in System calls`

### Step 8: Review fix: own App models in the Boost skill and README, and concurrent Run updates for #9

**Status:** done

Review findings 5 and 6. Finding 6 gets no code change in this task (option b, chosen by the reviewer after the user asked to "fix what needs fixing"). `Model::save()` doesn't say whether a row was updated, so a conditional save would mean bypassing or copying Eloquent's `performUpdate()`, which differs between Laravel 12 and 13 and on MongoDB. The race only becomes routine with #9's Callbacks, so #9 designs the fix.

- [x] `resources/boost/skills/route-connex-laravel-development/SKILL.md` (with the `package-generate-skill` skill), step 7: `RouteConnex::app()` takes any implementation, but System calls need a config App or exactly the `models.app` class, saved; other calls work with any App. Next to the `Integration` example, set `Integration::class` in `models.app`
- [x] `README.md`, App models: the sentence about `models.app` says System calls throw `RouteConnexConfigurationException` for a model App whose class isn't exactly `models.app`, since its Runs find the App through it
- [x] `docs/features/callbacks.md`, Open questions: `updateFromRouteConnex()` decides from the status the model was loaded with, so two concurrent updates (a Callback and a refresh, or two Callbacks) can write an unfinished status over a finished one and fire the finished events twice. #9 picks the fix, e.g. an update conditional on the stored status still being unfinished

**Validate:** `make test`
**Commit:** `Document models.app for own App models and the concurrent Run update question`

## Acceptance Criteria

- [x] `php artisan vendor:publish --tag=route-connex-laravel-migrations` publishes the `route_connex_runs` migration, which runs on MySQL 8.0+, PostgreSQL 14+, MongoDB 7.0+ and SQLite.
- [x] Every System call (`files()->get/post`, `driveColumns()->get`, `records()->get/post`) stores a `RouteConnexRun` (the `models.run` class) once the API returns a Run ID, and returns it.
- [x] The Run holds `run_id`, exactly one of `app_name`/`app_id`, `service`, `type`, `status` (as `RouteConnexRunStatus`), `meta`, `request` and `response`. `runs.store_request`/`runs.store_response` turn the payloads off.
- [x] `RouteConnexRunCreated` fires once per stored Run.
- [x] A Run is stored on the Run model's own connection, else on the model App's connection, else on the default one.
- [x] `$run->app` returns the config App or the model App (integer, string or ObjectId key) and throws when it's gone.
- [x] No Run ID, an unknown status or an App without a key fail with package exceptions, and store nothing.
- [x] `$run->refreshFromRouteConnex()` updates the Run from RouteConnex, a finished status stays final, and `finished_at` is set when the Run finishes.
- [x] A `RouteConnexRun` subclass with `DocumentModel` set in `models.run` works on MongoDB, including with its App on an SQL connection.
- [x] A bound `RouteConnexRunRecorder` subclass replaces the shipped one.
- [x] `make test` and `make test-all` pass, and the tests pass at the minimum database versions.
- [x] The Boost skill, README and `docs/` describe Run tracking as implemented. `run-tracking.md` and its roadmap theme are `in progress`.
- [x] `CHANGELOG.md` lists the task's items under `# feature/run-tracking`, and `version` is `feature/run-tracking`.

## Review

Reviewed on `gandalf` in `claude --ide --resume fab77502-c630-48aa-aa61-1a9d2bea0561`, against the code on `feature/run-tracking` (`5fe77a3`), not the ticked boxes.

**Validation:** all green.

- `make test`: lint, PHPStan, type coverage 100%, 244 passed and 1 skipped (the MongoDB-only test)
- `make test-all`: SQLite, MySQL and PostgreSQL 244 passed and 1 skipped, MongoDB 245 passed
- Minimum versions: `MYSQL_VERSION=8.0 make test-mysql` and `POSTGRES_VERSION=14 make test-pgsql` 244 passed and 1 skipped, `MONGO_VERSION=7.0 make test-mongodb` 245 passed

**Checked and fine:** the migration matches Decisions (no enums, `CHECK`s or unique keys, `status` + `finished_at` index) and is published under `route-connex-laravel-migrations`. All five System endpoints return the stored Run (`RouteConnexEndpointsTest`). `checkApp()` runs before sending. The recorder's connection rule, `RouteConnexRunCreated`, `runs.store_*`, the exceptions and their messages, `updateFromRouteConnex()` and `refreshFromRouteConnex()` all match Decisions and are tested on every database. `illuminate/queue` and `Attribute::shouldCache()` work on Laravel 12 and 13. The README, Boost skill and `docs/` match the code, `CHANGELOG.md` lists the task under `# feature/run-tracking` within the item rules, and `version` is `feature/run-tracking`.

**Findings** (1 and 2 were confirmed with throwaway tests, since deleted):

1. **A Run created with a finished status never gets `finished_at` (bug).** `RouteConnexRunRecorder::attributes()` stores `data.status.id` but never sets `finished_at`. When the create answer is already finished (`dry-run`, `succeeded`, `failed` or `errored`), the Run is stored finished with `finished_at = null`. Then `updateFromRouteConnex()` returns early for every later update, because the status is final, so `finished_at` stays `null` for good. This breaks the acceptance criterion "`finished_at` is set when the Run finishes", and #8's purge (which selects on `finished_at`) would never purge these Runs. Fix: set `finished_at = now()` in `record()` when the stored status is finished, with a test.
2. **`$run->app` can return another App for a Run whose App isn't the `models.app` class (design gap).** The recorder stores `app_id` for any App with a key, including plain objects (`PlainApp`) and models that aren't set in `models.app`. `$run->app` then runs `models.app::find($app_id)`, which returns any unrelated App row with the same key: a plain App with key `1` resolves to `RouteConnexApp #1`, with that App's Credentials. `refreshFromRouteConnex()` then calls RouteConnex as that other App. `apps.md` and the skill say `RouteConnex::app()` takes "any object that implements" the contract, and nothing says such Runs can't be resolved. #9's Callbacks will also find Apps only through `models.app`. Options:
   - **a.** `checkApp()` refuses System calls from an App that is neither a `RouteConnexConfigApp` nor an instance of the `models.app` class, with a new `RouteConnexConfigurationException`. A stored Run can then always be resolved to its own App. Non-System calls (`about`, `test-auth`, `run/{id}`) keep working with any App.
   - **b.** Keep the behavior and document the limit (README, skill, `run-tracking.md`, `apps.md`): only Runs of config Apps and of the `models.app` class can be resolved and refreshed.
3. **Minor: a model App moved to another connection at runtime.** The recorder stores the Run on the App *instance's* connection (`RouteConnexApp::on('tenant')->find(1)` puts it on `tenant`), but `$run->app` looks the App up on the `models.app` *class's* connection, as Decisions say. Tenancy setups that set the connection on the class (a `$connection` property, or a trait overriding `getConnectionName()`) or switch the default connection are consistent. Only `->on()`/`setConnection()` on an instance isn't. Suggest one README sentence ("set the Tenant connection on the App model class, not with `->on()`") rather than a code change.
4. **Nit:** `run-tracking.md`'s Scope still says `refreshFromRouteConnex()` "fires the same status events as a Callback". That is the end state, and the new "Already in the code" section says the events come with #9, so no change is needed.

**Outcome (user's choices):** finding 1 → Step 5. Finding 2 → option a, Step 6. Finding 3 → a doc sentence in Step 6. Finding 4 → no change.

**Acceptance criteria:** all met except "`finished_at` is set when the Run finishes" (finding 1) and "`$run->app` returns the config App or the model App" (finding 2, for Apps outside `models.app`). Both stay unticked until fixed.

### Second review (after Steps 5 and 6)

Reviewed on `gandalf` in `claude --ide --resume a421acdc-618f-4ed8-a311-efc1a5930eca`, against the code on `feature/run-tracking` (`71dca3d`), not the ticked boxes.

**Validation:** all green.

- `make test`: lint, PHPStan, type coverage 100%, 255 passed and 1 skipped (the MongoDB-only test)
- `make test-all`: SQLite, MySQL and PostgreSQL 255 passed and 1 skipped, MongoDB 256 passed
- Minimum database versions weren't rerun: Steps 5 and 6 changed no migration or query, and the first review ran them on the same migration.

**Checked and fine:**

- Step 5: `attributes()` sets `finished_at = now()` for a finished create status and `null` otherwise. Tested for all four finished statuses (frozen time) and for `created`, `queued`, `running` and no status. A finished Run then stays final in `updateFromRouteConnex()`, so `finished_at` is set exactly once either way.
- Step 6: `checkApp()` lets config Apps through, refuses any other App whose class isn't exactly `models.app` (`appNotRunApp()`), then refuses an empty key (`appWithoutKey()`), all before the request. Tested with a plain App, another model and a subclass (no request sent, nothing stored), with an unsaved model and an empty key, and with `test-auth` still working for a plain App and a model outside `models.app`. The tenant connection test now sets `models.app` and checks `$run->app`.
- The two acceptance criteria left open by the first review are met, and are now ticked.
- README, `run-tracking.md`, `apps.md`, `sdk-layer.md` and the exceptions tables describe the new rule and the class-level Tenant connection (finding 3). `CHANGELOG.md` updated the existing item instead of adding one, within the item rules, and `version` is `feature/run-tracking`.

**Findings:**

5. **The Boost skill's own-model example now throws (docs bug).** Skill step 7 says `RouteConnex::app()` takes "any object that implements" the contract, then shows `RouteConnex::app($integration)->hpeContentManager()->records()->get()` with an `Integration` model, and never says to set it in `models.app`. An agent following the skill writes a System call that throws `appNotRunApp()`. The rule is only in step 5's Runs bullets. The README's App models section has the same example, followed by a softer "Set your model … in `models.app`, so the package can find it again later". Fix: in skill step 7, say System calls need a config App or exactly the `models.app` class, and set `Integration` in `models.app` next to the example. In the README, make that sentence say System calls throw otherwise.
6. **`updateFromRouteConnex()` decides from the in-memory status, not the stored one (race, mostly for #9).** It checks `$this->status->isFinished()` on the model as loaded, then saves only the dirty columns. If another process finishes the Run in between (a second worker's refresh now, a Callback once #9 lands), the stale model writes its unfinished status over the finished one: the stored Run ends up `running` with `finished_at` set, is no longer final, and #9 could fire `RouteConnexRunFinished` twice. Options:
   - **a.** Fix now: make the save conditional on the stored status still being unfinished (an `update()` with `whereNotIn('status', <finished>)` on the Run's key and connection, which works on every supported database including MongoDB), and return `false` when no row matched. One test per database with a Run finished behind the model's back.
   - **b.** Leave it to #9: add it to `callbacks.md`'s open questions, since Callbacks are where concurrent updates become routine.
7. **Nit: `models.app` with a leading backslash.** `checkApp()` compares `$app::class` with the config string exactly, so `'models' => ['app' => '\App\Models\Integration']` (a string, not `::class`) refuses every model App, though `$model::query()` would work. `ltrim($model, '\\')` before comparing would fix it.
8. **Nit (tests): on MongoDB, the "a subclass of `models.app`" case isn't one.** The dataset builds `class extends RouteConnexApp`, but on MongoDB `models.app` is `MongoRouteConnexApp`, so that job tests an unrelated model. The SQL jobs cover the subclass case, so no change is needed.
9. **Nit, no change suggested: a hand-built `RouteConnexConfigApp`.** `RouteConnexConfigApp::fromConfig()` is public, and `checkApp()` lets every config App through. One built with a name that isn't in config, or with other Credentials than config, stores `app_name`, and `$run->app` then throws `unknownApp()` or returns the configured App instead. Building config Apps by hand isn't documented, so this is only worth knowing for #9.

**Outcome (the user asked to "fix what needs fixing"; the reviewer chose which):** finding 5 → Step 8. Finding 6 → option b, an open question in `callbacks.md` in Step 8 (see the step for why). Finding 7 → Step 7. Findings 8 and 9 → no change.

### Third review (after Steps 7 and 8)

Reviewed on `gandalf` in `claude --ide --resume a421acdc-618f-4ed8-a311-efc1a5930eca`, against the code on `feature/run-tracking` (`0e8b40c`).

**Validation:** all green. `make test`: lint, PHPStan, type coverage 100%, 256 passed and 1 skipped. `make test-all`: SQLite, MySQL and PostgreSQL 256 passed and 1 skipped, MongoDB 257 passed.

**Checked and fine:**

- Step 7: `checkApp()` strips the leading backslash from `models.app` before the exact class comparison, and a non-string `models.app` still refuses every model App. The new test (a saved `models.app` instance with `'\\'.` its class) stores `app_id`, and `$run->app` finds the App on every database.
- Step 8: the Boost skill's step 7 says System calls need a config App or a saved instance of exactly `models.app`, and tells the reader to set `Integration::class` in `models.app` after the example. The README's App models section says the same. `callbacks.md` holds the concurrent update question for #9. Findings 5 to 7 are resolved, and findings 8 and 9 need no change.
- `CHANGELOG.md` got no new item, as both steps planned, and `version` is `feature/run-tracking`. Every acceptance criterion is met.

**Findings:** none.
