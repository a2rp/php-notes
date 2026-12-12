# 089 - Connect PHP to a MySQL Database

**Course section:** PHP and MySQL

**Prerequisites:** Chapter 010 - Work with PHP Data Types and Chapter 073 - Encode and Decode JSON in PHP

**Core idea:** PHP can exchange structured data with a MySQL server through a database extension such as MySQLi or PDO.

| [Previous: Build Functions for Iterable Values](088-build-functions-for-iterable-values.md) | [All chapters](../README.md) | [Next: Open a MySQL Connection from PHP](090-open-a-mysql-connection-from-php.md) |
| --- | :---: | ---: |

## Understand the database pieces

A database stores related records in tables. A table has columns that describe fields and rows that hold individual records. PHP sends SQL statements to a database server and receives results or status information.

This sequence uses MySQLi's object-oriented API so the examples stay consistent. PHP also supports PDO, which offers a common interface to multiple database engines. Do not mix the APIs in one connection flow.

## Plan a small reading list database

The coming chapters use a table called `reading_items` with an integer ID, a title, an author, a status, and a timestamp. The ID identifies one row. The title and author are text, while status is constrained to a known set of values.

```sql
CREATE TABLE reading_items (
    id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    title VARCHAR(160) NOT NULL,
    author VARCHAR(120) NOT NULL,
    status VARCHAR(20) NOT NULL DEFAULT 'planned',
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

## Prepare a local environment

You need a running MySQL-compatible server, a database account with only the permissions needed by the app, PHP's `mysqli` extension, and a PHP web server or local stack. Keep database passwords out of committed source files. Load credentials from environment-specific configuration.

Check whether MySQLi is available:

```php
<?php
if (!extension_loaded("mysqli")) {
    throw new RuntimeException("Enable the PHP MySQLi extension.");
}
?>
```

The database server and PHP runtime are separate services. A page that works in a static HTML preview will not execute PHP or connect to MySQL by itself.

## Know the common data flow

1. Read and validate input in PHP.
2. Use a parameterized SQL statement for values supplied at runtime.
3. Check operation results and handle expected failures.
4. Escape values for HTML when displaying them.

SQL parameters protect values from being interpreted as SQL syntax. HTML escaping protects a different output context. Apply both protections where each is needed.

## Solved review questions

1. **What is a table row?** One record containing values for the table's columns.
2. **What is the purpose of a primary key?** It uniquely identifies a row.
3. **What does MySQLi provide?** PHP functions and classes for communicating with MySQL-compatible servers.
4. **Does parameterized SQL replace HTML escaping?** No. They protect different contexts.

## Solved exercises

1. **Name two PHP database APIs.** MySQLi and PDO.
2. **Why keep a database password out of Git?** A public or shared repository could expose the credential to unauthorized readers.
3. **Which table column will uniquely identify a reading item?** The `id` primary key.

## Solved coding challenge: sketch a task table

Create a table for tasks with a unique ID, a required title, a completion flag, and a creation time.

```sql
CREATE TABLE tasks (
    id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    title VARCHAR(160) NOT NULL,
    is_complete BOOLEAN NOT NULL DEFAULT FALSE,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

The schema uses a primary key, a required text field, a default value, and a timestamp created by the database.

| [Previous: Build Functions for Iterable Values](088-build-functions-for-iterable-values.md) | [All chapters](../README.md) | [Next: Open a MySQL Connection from PHP](090-open-a-mysql-connection-from-php.md) |
| --- | :---: | ---: |

## References

- [PDO_MYSQL](https://www.php.net/manual/en/ref.pdo-mysql.php)
