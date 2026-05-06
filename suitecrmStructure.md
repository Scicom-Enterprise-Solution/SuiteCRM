# SuiteCRM-Core: Project Structure & Architecture Guide

## The Big Picture

SuiteCRM started as a pure PHP application around 2012. Version 8+ was a **modernization effort** that bolted Angular on top of the existing PHP engine — but instead of fully separating them into two independent apps, both live in a single monorepo and are tightly coupled at multiple levels.

This is **fundamentally different** from a typical `frontend/ + backend/` two-repo setup. Understanding _why_ helps you work with the code effectively.

---

## Directory Layout Overview

```
SuiteCRM-Core/
│
├── core/
│   ├── angular/            # Angular build config base
│   ├── app/                # Angular source code (the frontend)
│   │   ├── core/           # Angular LIBRARY (shared components, services, stores)
│   │   └── shell/          # Angular APPLICATION (entry point, routing, themes)
│   ├── backend/            # PHP / Symfony source code (the backend)
│   └── modules/            # Module-specific code (Accounts, Contacts, Leads, etc.)
│
├── public/
│   ├── index.php           # PHP entry point — ALL requests start here
│   ├── dist/               # Angular build OUTPUT lives here (after ng build)
│   └── legacy/             # The OLD SuiteCRM PHP codebase (SuiteCRM v7)
│
├── config/                 # Symfony configuration (routes, services, packages)
├── vendor/                 # PHP Composer dependencies
├── node_modules/           # Node/Angular dependencies
│
├── angular.json            # Angular workspace config
├── package.json            # Node scripts (build, lint)
├── composer.json           # PHP dependencies
└── .env.local              # Local environment variables (DB, secrets)
```

---

## The Two Stacks Side by Side

| Concern           | Technology                   | Location                              |
| ----------------- | ---------------------------- | ------------------------------------- |
| Frontend UI       | Angular 18                   | `core/app/`                           |
| API Communication | GraphQL (Apollo Angular)     | `core/app/core/src/lib/services/api/` |
| Backend API       | PHP + Symfony + API Platform | `core/backend/`                       |
| Database ORM      | Doctrine (PHP)               | `core/backend/Doctrine/`              |
| Authentication    | Symfony Security + Legacy    | `core/backend/Authentication/`        |
| Legacy Engine     | Old PHP SuiteCRM v7          | `public/legacy/`                      |
| Web Server Entry  | PHP (`public/index.php`)     | `public/index.php`                    |

---

## How a Request Flows Through the System

### 1. Browser loads the app

```
Browser → http://localhost/ → Apache/Nginx → public/index.php (PHP)
```

`public/index.php` boots the **Symfony kernel**. Symfony's router checks the URL:

- If the path is `/` → `IndexController.php` serves `public/dist/index.html` (the Angular app)
- If the path is `/api/...` → GraphQL/REST API controllers handle it
- If the path is `/legacy/...` → The old SuiteCRM v7 PHP engine handles it

### 2. Angular boots in the browser

After the browser gets `index.html`, it loads the Angular JS bundles from `public/dist/`. Angular fully takes over the UI from here — routing, rendering, state management all happen in the browser.

### 3. Angular needs data → calls the PHP GraphQL API

```
Angular Component
   → Apollo Client (GraphQL)
   → HTTP POST /api/graphql
   → Symfony routes to GraphQL Controller (PHP)
   → PHP resolvers query the database via Doctrine
   → JSON response back to Angular
```

Example: When Angular loads a list of `Contacts`, it sends a GraphQL query, PHP resolves it from MySQL, and returns the data as JSON.

---

## The Tight Coupling Explained

This is the core of why the project feels different. The frontend and backend are NOT just communicating via API — they depend on each other at a deeper level:

### Coupling Point 1: Angular is served BY PHP, not separately

```php
// core/backend/Engine/Controller/IndexController.php
#[Route('/', name: 'index', methods: ["GET"])]
public function index(): Response
{
    $indexHtmlPath = $this->projectDir . '/public/dist/index.html';

    if (!is_file($indexHtmlPath)) {
        throw new RuntimeException('Please run ng build from terminal');
    }
    // Symfony serves the Angular build output directly
    return new Response(file_get_contents($indexHtmlPath));
}
```

Angular does NOT run its own server (`ng serve` standalone). In production, Angular is **compiled into static files** (`ng build` → `public/dist/`) and PHP serves those files. If you haven't run `ng build`, the app shows an error.

### Coupling Point 2: Angular build output is inside PHP's `public/` folder

```json
// angular.json
"outputPath": "public/dist/"
```

Angular deliberately builds into `public/dist/` — the same folder that PHP's web server exposes. There's no separate static file hosting. They share the same web root.

### Coupling Point 3: Metadata-driven UI — PHP controls what Angular renders

This is the deepest coupling. Angular does NOT hardcode its views. Instead, it asks PHP at runtime: _"What fields, layouts, and panels should I show for the Contacts module?"_

```
Angular App Boots
   → Calls GET /api/metadata/module/Contacts
   → PHP returns JSON: { fields: [...], panels: [...], relationships: [...] }
   → Angular dynamically builds the form/list/detail view from that JSON
```

The UI structure is defined on the PHP side in `core/backend/ViewDefinitions/` and `core/backend/Metadata/`. Angular's job is to **render whatever PHP tells it to render**, not to hardcode field names or layouts.

This means:

- You can add a new field to a module in PHP → Angular picks it up automatically with no Angular changes
- You can change layout panels on the PHP side → Angular re-renders accordingly
- Angular components are generic renderers, not module-specific widgets

### Coupling Point 4: Authentication is shared session state

```
User logs in via Angular login form
   → Angular POSTs credentials to /api/login
   → Symfony authenticates, creates a PHP session
   → That same PHP session is used for legacy PHP pages too
```

The session is bridged between Symfony and the old SuiteCRM v7 `public/legacy/` engine via `core/backend/Authentication/LegacyHandler/Authentication.php`. You log in once and both the modern Angular UI and legacy PHP pages share the same login state.

### Coupling Point 5: Legacy PHP engine is still doing real work

`public/legacy/` is not dead code. It contains the original SuiteCRM v7 PHP application. The modern Symfony backend wraps around it — many operations (calculations, workflows, email sending, etc.) are delegated to the legacy engine via **LegacyHandler** classes:

```
core/backend/*/LegacyHandler/*.php
```

These handlers boot the old PHP app in-process and delegate work to it, then return results back to the Symfony layer. Angular never knows this is happening.

---

## Angular Internal Architecture

Angular itself has a specific layered structure inside `core/app/`:

```
core/app/
├── core/           ← Angular LIBRARY (reusable, not a runnable app)
│   └── src/lib/
│       ├── components/     # Generic UI components (buttons, panels, grids)
│       ├── fields/         # Dynamic field renderers (text, date, dropdown, etc.)
│       ├── views/          # Generic view shells (list-view, detail-view, edit-view)
│       ├── store/          # NgRx-like state stores (record, metadata, navigation, etc.)
│       └── services/       # API services, auth, language, formatters
│
└── shell/          ← Angular APPLICATION (the actual runnable app)
    └── src/
        ├── app/            # App module, routing
        └── themes/         # CSS/SCSS themes
```

- The `core` library is built as a reusable Angular package (`ng-package.json`)
- The `shell` is the host application that imports and wires up `core`
- This uses **Module Federation** (`@angular-architects/module-federation`) so extensions can be loaded lazily at runtime

---

## The Module System

CRM "modules" (Accounts, Contacts, Leads, etc.) are defined in `core/modules/`:

```
core/modules/
├── Accounts/
├── Contacts/
├── Leads/
├── Opportunities/
...
```

Each module can have:

- PHP metadata definitions (fields, relationships, views)
- Angular-specific overrides or extensions

Angular's routing is **generic** — there's no `ContactsComponent` or `AccountsListComponent` hardcoded. Instead routes look like:

```
/module/Contacts/list   → generic ListViewComponent (asks PHP for Contacts metadata)
/module/Accounts/detail → generic DetailViewComponent (asks PHP for Accounts metadata)
```

---

## Development Workflow

Because of this architecture, you need TWO things running in dev:

### Step 1: Start PHP server

```bash
# Using Symfony CLI
symfony server:start

# OR using PHP built-in
php -S localhost:8080 public/index.php
```

### Step 2: Start Angular dev server (with proxy to PHP)

```bash
yarn start
# OR
ng serve
```

The Angular dev server runs on port 4200 and uses `proxy.conf.env.json` to forward `/api/*` calls to the PHP server:

```json
// proxy.conf.env.json
{
  "/api/*": {
    "target": "http://<api_host>:<api_port>",
    "secure": false,
    "changeOrigin": true
  }
}
```

This is the same pattern you used before — two separate ports in dev, proxied together. The only difference: in production they merge into one (PHP serves Angular's built files directly).

### For production build:

```bash
# Build Angular into public/dist/
ng build core --configuration production
ng build shell --configuration production

# PHP/Symfony handles everything from here
```

---

## Why This Architecture Exists

| Reason                          | Explanation                                                                                                                                   |
| ------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| **Legacy preservation**         | SuiteCRM v7 had years of business logic in PHP. Rewriting it all was not feasible.                                                            |
| **Incremental migration**       | New features use Angular + Symfony. Old features still run in the legacy PHP engine.                                                          |
| **Metadata-driven flexibility** | CRM systems need highly configurable UIs. Driving Angular from PHP metadata means admins can customize layouts without touching Angular code. |
| **Module system compatibility** | The old SuiteCRM module installer still works because the legacy engine is intact inside `public/legacy/`.                                    |
| **Single deployment unit**      | Enterprise customers deploying on traditional LAMP stacks can deploy one folder, not coordinate two separate apps.                            |

---

## Key Files to Know

| File                                                           | Purpose                                                  |
| -------------------------------------------------------------- | -------------------------------------------------------- |
| `public/index.php`                                             | PHP entry point for all requests                         |
| `core/backend/Engine/Controller/IndexController.php`           | Serves Angular's `index.html` for the root route         |
| `core/backend/Metadata/`                                       | PHP defines what fields/views Angular should render      |
| `core/backend/Authentication/LegacyHandler/Authentication.php` | Bridges Symfony auth with legacy PHP session             |
| `core/app/core/src/lib/services/api/graphql-api/`              | Angular's GraphQL API calls to PHP                       |
| `core/app/core/src/lib/store/`                                 | Angular state management (metadata, records, user, etc.) |
| `angular.json`                                                 | Angular build config — note `outputPath: "public/dist/"` |
| `proxy.conf.env.json`                                          | Dev proxy: forwards Angular's `/api/*` to PHP server     |
| `.env.local`                                                   | Database URL and app secrets                             |
| `config/routes.yaml`                                           | Symfony route definitions pointing to PHP controllers    |
