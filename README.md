# Staff Management System (PHP)

A PHP/MySQL staff management portal built for a developer assessment. It has separate routes for admin and staff access; the supplied schema contains users, settings, and salary logs.

![Architecture overview showing portal roles, PHP routes, and MySQL tables](docs/overview.svg)

## Local setup

1. Use a disposable local MySQL database. Review [`sql/staff-mgt-test.sql`](sql/staff-mgt-test.sql) first and load only the schema and synthetic data you intend to use.
2. Configure that local database using the variable names in [`.env.example`](.env.example). Do not reuse any values found in the tracked `.env` or repository history.
3. Install dependencies with `composer install`, enable PHP's `intl` extension, and serve the repository locally with `php -S 127.0.0.1:8000`.

[`index.php`](index.php) is the entry point and [`core/`](core/) contains the application and assets.

**Status:** Historical assessment. A clean install has not been retested. Do not host this checkout with real staff data or public demo credentials.
