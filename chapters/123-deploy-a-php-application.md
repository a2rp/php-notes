# 123 - Deploy a PHP Application

**Course section:** Modern PHP and application development

**Prerequisites:** Chapter 003 - Run PHP on Your Computer, Chapter 116 - Manage PHP Packages with Composer, Chapter 119 - Protect PHP Applications, Chapter 122 - Structure a PHP Application

**Core idea:** A reliable deployment publishes the intended code and dependencies, provides protected configuration, runs database changes safely, and verifies the application without exposing internal errors or secrets.

| [Previous: Structure a PHP Application](122-structure-a-php-application.md) | [All chapters](../README.md) |
| --- | :---: |

## Understand the production pieces

A typical PHP deployment has a web server such as Apache or Nginx, PHP running through a module or PHP-FPM, application files, a database, and configuration supplied by the hosting environment. The exact setup depends on the host, but the same principles apply:

- Serve only the `public/` directory.
- Use a supported PHP version and install required extensions.
- Keep secrets outside the repository and outside public web paths.
- Enable HTTPS and safe session cookie settings.
- Disable public error display and write useful errors to protected logs.
- Keep backups and test that restoration works.

Do not deploy a development server such as PHP's built-in server as the production web server.

## Prepare a production release

Before deployment, run the project's checks in a clean environment. A simple sequence might be:

```bash
composer validate
composer install --no-dev --prefer-dist --optimize-autoloader
composer test
```

The test command depends on the project's Composer scripts. Development dependencies are omitted from the production install. If the test suite is needed before release, run it in CI or a separate build environment before creating the production artifact.

Build from a known commit or release tag. Do not manually edit production files to fix a problem because that makes the deployed version hard to reproduce.

## Configure the web root and secrets

Configure the hosting provider's document root to the `public/` directory. Keep `src/`, `config/`, `tests/`, `.env` files, Composer files, and backups outside direct public access. Use the host's secret manager or protected environment settings for database credentials and API keys.

Check that the production PHP runtime has the needed extensions, such as PDO and the database driver. Command-line PHP and the web runtime can load different configuration, so verify the actual web runtime rather than relying only on local terminal checks.

## Configure errors and logs

Production should not display detailed errors in the browser. Configure the production runtime to disable public error display and enable protected error logging. A high-level PHP configuration includes settings such as:

```ini
display_errors = Off
log_errors = On
```

The host controls where configuration belongs and where logs are stored. Ensure application and web-server logs are not publicly readable. Avoid putting passwords, session IDs, access tokens, or full sensitive request bodies into logs.

Return a generic error response to the visitor while logging a request ID and enough protected diagnostic context for maintainers to investigate.

## Use HTTPS and secure cookies

Serve the site over HTTPS and configure cookies as `Secure`, `HttpOnly`, and with an appropriate `SameSite` policy. Configure trusted proxy headers only when the application is actually behind a known proxy. Incorrect proxy trust can make request security checks unreliable.

Redirect HTTP to HTTPS at the web server or hosting layer. Test redirects, canonical URLs, form submissions, API clients, and external callbacks after enabling HTTPS.

## Run schema changes carefully

Database migrations change the stored schema. Make them versioned and repeatable through the project's migration tool or a reviewed release process. Before a production migration:

1. Back up the database and verify that backups can be restored.
2. Test the migration against a recent staging copy or representative test data.
3. Check whether the change locks a large table or breaks compatibility with the current code.
4. Deploy in an order that supports the old and new application version where necessary.
5. Verify the application and data after the migration.

Do not run a destructive query or migration in production without a reviewed plan and a recovery path.

## Check health after deployment

After releasing, verify the homepage or a safe health endpoint, critical read and write flows, logs, database connectivity, and scheduled jobs. Health endpoints should reveal only what monitoring needs, not credentials or full server configuration.

Use a rollback plan that can restore the previous code. Database changes may not be reversible, so plan them for compatibility or prepare a tested recovery procedure.

## Use OPcache and other production settings

OPcache can improve PHP performance by caching compiled bytecode. Use the hosting provider's supported configuration and verify how it detects changed releases. During deployment, ensure old cached code cannot continue serving after a new release. Measure performance before adding other caching layers.

Keep PHP and dependencies updated through a tested maintenance process. Monitor error rates, latency, disk space, database availability, and backup status.

## Solved review questions

1. **What should the document root point to?** The application's `public/` directory.
2. **Should production show full PHP error details to visitors?** No. Log details privately and show a safe message.
3. **Where should production database credentials be stored?** In protected host or deployment environment configuration, not committed source files.
4. **Why test a database backup by restoring it?** A backup is only useful if it can actually be recovered.
5. **Can every database migration be rolled back automatically?** No. Some data or schema changes require a specific recovery plan.

## Solved exercises

1. **The production error page shows a file path and SQL message.** Disable public error display, log details privately, and return a generic response.
2. **Composer is missing a PHP extension in production.** Install the required extension in the production runtime, then verify using that runtime.
3. **The project stores secrets in a committed `.env` file.** Remove the secrets from source control, rotate exposed credentials, and use deployment-managed secret configuration.
4. **A migration drops a column.** Review the data impact, back up and test restoration, test the migration with production-like data, and plan a compatible release or recovery path.
5. **After deployment, old PHP code still appears.** Check the release process and OPcache invalidation or restart behavior configured by the host.

## Solved coding challenge: write a release checklist

For a PHP application that uses Composer, PDO, and a public web server, the solved checklist is:

1. Run formatting, static checks, and automated tests against the release commit.
2. Verify the supported PHP version and required extensions on the target host.
3. Install locked production dependencies with Composer and exclude development packages.
4. Configure the document root to `public/` and set secrets through protected deployment configuration.
5. Confirm HTTPS, secure cookies, production error settings, and protected logs.
6. Back up the database, test the migration, and apply the reviewed schema change.
7. Release code from a known artifact and run a health check plus critical user journeys.
8. Monitor errors and latency, and keep a tested rollback or recovery plan ready.

This checklist creates repeatable releases and gives the team a way to detect and recover from problems.

| [Previous: Structure a PHP Application](122-structure-a-php-application.md) | [All chapters](../README.md) |
| --- | :---: |

## References

- [PHP production deployment](https://www.php.net/manual/en/install.php)
