# 091 - Create a MySQL Database

**Course section:** PHP and MySQL

**Prerequisites:** Chapter 090 - Open a MySQL Connection from PHP

**Core idea:** Create a database through a server-level MySQL connection, using a fixed trusted identifier and an account that has the required permission.

| [Previous: Open a MySQL Connection from PHP](090-open-a-mysql-connection-from-php.md) | [All chapters](../README.md) | [Next: Create a MySQL Table](092-create-a-mysql-table.md) |
| --- | :---: | ---: |

## Connect to the server without selecting a database

To create a database, connect to the MySQL server itself rather than to the database that does not yet exist.

```php
<?php
mysqli_report(MYSQLI_REPORT_ERROR | MYSQLI_REPORT_STRICT);

$server = new mysqli($host, $user, $password, "", 3306);
$server->set_charset("utf8mb4");
?>
```

Use an account authorized to create databases. In many deployments, a privileged administrator creates the database once, and the application account receives access only to that database.

## Create a database with fixed SQL

```php
<?php
$databaseName = "reading_room";
$server->query(
    "CREATE DATABASE IF NOT EXISTS reading_room " .
    "CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci"
);
?>
```

`IF NOT EXISTS` makes repeated setup less likely to fail when the database is already present. The database identifier is a fixed part of this SQL. Placeholders protect values, but SQL parameters cannot stand in for database or table identifiers.

## Select the database after creating it

```php
<?php
$server->select_db($databaseName);
$server->set_charset("utf8mb4");
?>
```

Alternatively, close the server-level connection and open a normal application connection with the configured database name. Either way, verify the connection and permissions in the target environment.

## Keep setup separate from ordinary page requests

Database creation is usually a deployment or setup task, not something a public page should attempt on every visit. Do not expose an endpoint that lets visitors choose arbitrary database names or run DDL statements.

For repeatable applications, use controlled migrations or setup scripts. A production runtime account should usually have only the permissions needed for the app's ordinary reads and writes.

## Solved review questions

1. **Why connect without selecting the new database?** It does not exist yet, so the connection must be made to the server first.
2. **Can a prepared-statement placeholder replace a database name?** No. Placeholders are for values, not SQL identifiers.
3. **Why use a fixed identifier?** It prevents request data from controlling the database name in DDL.
4. **Should a public page create databases on demand?** Generally no. Treat creation as a controlled setup or deployment task.

## Solved exercises

1. **Create a database named `reading_room` with Unicode support.** Use `CREATE DATABASE reading_room CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci` in a privileged setup context.
2. **What does `IF NOT EXISTS` do?** It allows the statement to avoid an error when a database with that name already exists.
3. **What should an application database account be allowed to do?** Only the operations required by the running app, not unrestricted server administration.

## Solved coding challenge: one-time local setup script

Create the fixed database and select it for subsequent setup operations. The credentials come from environment settings.

```php
<?php
mysqli_report(MYSQLI_REPORT_ERROR | MYSQLI_REPORT_STRICT);
$server = new mysqli(
    getenv("DB_HOST"),
    getenv("DB_ADMIN_USER"),
    getenv("DB_ADMIN_PASSWORD"),
    "",
    3306
);
$server->set_charset("utf8mb4");

$server->query(
    "CREATE DATABASE IF NOT EXISTS reading_room " .
    "CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci"
);
$server->select_db("reading_room");
echo "Setup database is ready.";
?>
```

Run this from a protected setup command with an account allowed to create the database, not from an unrestricted public route.

| [Previous: Open a MySQL Connection from PHP](090-open-a-mysql-connection-from-php.md) | [All chapters](../README.md) | [Next: Create a MySQL Table](092-create-a-mysql-table.md) |
| --- | :---: | ---: |

## References

- [MySQL CREATE DATABASE](https://dev.mysql.com/doc/refman/8.4/en/create-database.html)
