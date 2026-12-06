# Sangkolo Garden

Sangkolo Garden tracks planting batches from the nursery to harvest. Batch records connect growth stages and production locations with maintenance notes and harvest entries.

- Create batches in the nursery and record changes in growth stage.
- Transplant batches to production locations and keep a maintenance journal for each batch.
- Record harvests against their originating batches so the earlier history remains traceable.

The app uses Laravel, Inertia, React, and Vite. The main workflows live in [`app/Http/Controllers/`](app/Http/Controllers/) and [`resources/js/Pages/`](resources/js/Pages/).

## Local development

Use PHP 8.2 or newer, Composer, and Node.js. The example environment uses SQLite.

```sh
composer install
npm ci
cp .env.example .env
php artisan key:generate
touch database/database.sqlite
php artisan migrate
```

Run `php artisan serve` and `npm run dev` in separate terminals, then register a local account. Use `npm run build` to compile the frontend assets.
