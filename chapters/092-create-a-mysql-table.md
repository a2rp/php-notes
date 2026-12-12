# 092 - Create a MySQL Table

**Course section:** PHP and MySQL

**Prerequisites:** Chapter 091 - Create a MySQL Database

**Core idea:** A table defines the columns and constraints that shape the records an application can store.

| [Previous: Create a MySQL Database](091-create-a-mysql-database.md) | [All chapters](../README.md) | [Next: Insert One MySQL Record](093-insert-one-mysql-record.md) |
| --- | :---: | ---: |

## Create the reading list table

Connect to the `reading_room` database first, then run a fixed `CREATE TABLE` statement.

```php
<?php
$sql = "CREATE TABLE IF NOT EXISTS reading_items (
    id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    title VARCHAR(160) NOT NULL,
    author VARCHAR(120) NOT NULL,
    status VARCHAR(20) NOT NULL DEFAULT 'planned',
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci";

$db->query($sql);
?>
```

- `INT UNSIGNED` stores a non-negative integer ID.
- `AUTO_INCREMENT` lets MySQL assign the next ID.
- `PRIMARY KEY` makes the ID unique and non-null.
- `VARCHAR(n)` stores text up to the chosen length.
- `NOT NULL` requires a value.
- `DEFAULT` supplies a value when an insert omits that column.
- `TIMESTAMP` records when the row was created.

## Choose table structure deliberately

Keep one fact in one appropriate column. Use a suitable maximum length, make required fields `NOT NULL`, and define keys for identifying and relating records. The schema should reflect the rules of your application rather than accept every possible value.

For a fixed set of states, you can use a database enum or use a text column and enforce an allowlist in application code. The sample uses `VARCHAR` so the PHP examples can show application validation.

## Make setup repeatable

`IF NOT EXISTS` allows the statement to be run when the table is already present, but it does not update an existing table's schema. Use migrations for controlled schema changes after the first setup.

## Solved review questions

1. **What does a primary key do?** It uniquely identifies a row in the table.
2. **What does `NOT NULL` enforce?** A value must be supplied, unless a default applies.
3. **What does `AUTO_INCREMENT` do?** MySQL assigns a new numeric value as rows are inserted.
4. **Does `CREATE TABLE IF NOT EXISTS` migrate an old table?** No. It avoids recreating an existing table but does not alter its structure.

## Solved exercises

1. **Add a required author field.** Use `author VARCHAR(120) NOT NULL`.
2. **Set a default status of `planned`.** Use `status VARCHAR(20) NOT NULL DEFAULT 'planned'`.
3. **Why use InnoDB?** It supports transactions and foreign-key constraints, which are useful for reliable relational data.

## Solved coding challenge: task table

Create a table that stores task titles, a completion state, and a creation time.

```php
<?php
$db->query("CREATE TABLE IF NOT EXISTS tasks (
    id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    title VARCHAR(160) NOT NULL,
    is_complete TINYINT(1) NOT NULL DEFAULT 0,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4");
?>
```

Use a schema migration if you later need to add columns or constraints to a table that already contains data.

| [Previous: Create a MySQL Database](091-create-a-mysql-database.md) | [All chapters](../README.md) | [Next: Insert One MySQL Record](093-insert-one-mysql-record.md) |
| --- | :---: | ---: |

## References

- [MySQL CREATE TABLE](https://dev.mysql.com/doc/refman/8.4/en/create-table.html)
