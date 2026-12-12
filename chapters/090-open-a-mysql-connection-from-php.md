# 090 - Open a MySQL Connection from PHP

**Course section:** PHP and MySQL

**Prerequisites:** Chapter 089 - Connect PHP to a MySQL Database

**Core idea:** Create a MySQLi connection with environment-specific credentials, configure its character set, and handle connection failures without exposing secrets.

| [Previous: Connect PHP to a MySQL Database](089-connect-php-to-a-mysql-database.md) | [All chapters](../README.md) | [Next: Create a MySQL Database](091-create-a-mysql-database.md) |
| --- | :---: | ---: |

## Connect with MySQLi

The `mysqli` class opens a connection to a MySQL server. The constructor accepts the host, username, password, database name, and optional port or socket.

```php
<?php
mysqli_report(MYSQLI_REPORT_ERROR | MYSQLI_REPORT_STRICT);

$db = new mysqli(
    getenv("DB_HOST") ?: "127.0.0.1",
    getenv("DB_USER") ?: "app_user",
    getenv("DB_PASSWORD") ?: "",
    getenv("DB_NAME") ?: "reading_room",
    (int) (getenv("DB_PORT") ?: 3306)
);

$db->set_charset("utf8mb4");
?>
```

`utf8mb4` supports the full Unicode range, including many emoji and less common scripts.

## Keep credentials outside source code

Environment variables let each environment provide its own values without committing them to Git.

```php
<?php
$host = getenv("DB_HOST");
$user = getenv("DB_USER");
$password = getenv("DB_PASSWORD");
$database = getenv("DB_NAME");

if (!$host || !$user || $password === false || !$database) {
    throw new RuntimeException("Database configuration is incomplete.");
}
?>
```

Use a dedicated database account with only the permissions the application requires. A local development account should not be reused as a production credential.

## Handle a connection failure

With strict reporting enabled, MySQLi operations can throw `mysqli_sql_exception`.

```php
<?php
mysqli_report(MYSQLI_REPORT_ERROR | MYSQLI_REPORT_STRICT);

try {
    $db = new mysqli($host, $user, $password, $database, 3306);
    $db->set_charset("utf8mb4");
} catch (mysqli_sql_exception $exception) {
    error_log("Database connection failed: " . $exception->getMessage());
    http_response_code(500);
    exit("The service is temporarily unavailable.");
}
?>
```

Log technical details privately. Do not send database hostnames, usernames, passwords, or raw SQL errors to visitors.

## Reuse a connection from a protected bootstrap file

```php
<?php
// config/database.php
mysqli_report(MYSQLI_REPORT_ERROR | MYSQLI_REPORT_STRICT);
$db = new mysqli($host, $user, $password, $database, 3306);
$db->set_charset("utf8mb4");
```

```php
<?php
require __DIR__ . "/config/database.php";
// Use $db for this request.
?>
```

Keep configuration files out of direct public access where possible, and avoid printing output from a connection bootstrap file.

## Solved review questions

1. **Why call `set_charset("utf8mb4")`?** It configures the connection for broad Unicode support.
2. **Where should production credentials live?** In deployment configuration or a secret manager, not committed source code.
3. **Why not print an exception message to the browser?** It may reveal sensitive infrastructure details.
4. **What does strict MySQLi reporting do?** It makes database failures raise exceptions that can be handled in a `try`/`catch` flow.

## Solved exercises

1. **Connect to a local database on port 3307.** Pass `3307` as the fifth constructor argument.
2. **Set a connection to Unicode.** Call `$db->set_charset("utf8mb4")` after connecting.
3. **Name one safer credential practice.** Use environment-provided secrets and a least-privilege account.

## Solved coding challenge: reusable connection function

```php
<?php
function openDatabase(): mysqli
{
    mysqli_report(MYSQLI_REPORT_ERROR | MYSQLI_REPORT_STRICT);

    $host = getenv("DB_HOST");
    $user = getenv("DB_USER");
    $password = getenv("DB_PASSWORD");
    $name = getenv("DB_NAME");

    if ($host === false || $user === false || $password === false || $name === false) {
        throw new RuntimeException("Database settings are missing.");
    }

    $connection = new mysqli($host, $user, $password, $name, 3306);
    $connection->set_charset("utf8mb4");
    return $connection;
}

try {
    $db = openDatabase();
} catch (mysqli_sql_exception $exception) {
    error_log($exception->getMessage());
    http_response_code(500);
    exit("Database is unavailable.");
}
?>
```

| [Previous: Connect PHP to a MySQL Database](089-connect-php-to-a-mysql-database.md) | [All chapters](../README.md) | [Next: Create a MySQL Database](091-create-a-mysql-database.md) |
| --- | :---: | ---: |

## References

- [PDO connections](https://www.php.net/manual/en/pdo.connections.php)
