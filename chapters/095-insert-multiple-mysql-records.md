# 095 - Add Several MySQL Records Safely

**Course section:** PHP and MySQL

**Prerequisites:** Chapter 094 - Read the ID of a New MySQL Record

**Core idea:** Reuse a prepared statement to insert a set of validated records, and wrap related inserts in a transaction when they must succeed together.

| [Previous: Read the ID of a New MySQL Record](094-read-the-id-of-a-new-mysql-record.md) | [All chapters](../README.md) | [Next: Protect Queries with Prepared Statements](096-protect-queries-with-prepared-statements.md) |
| --- | :---: | ---: |

## Insert several rows with one prepared statement

The SQL statement stays the same for every row. Bind values, execute, then update the bound variables for the next row.

```php
<?php
$items = [
    ["The Quiet Forest", "Maya Chen"],
    ["Small Systems", "Leo Martins"],
    ["A Map of Stars", "Ravi Iyer"],
];

$statement = $db->prepare(
    "INSERT INTO reading_items (title, author) VALUES (?, ?)"
);
$statement->bind_param("ss", $title, $author);

foreach ($items as [$title, $author]) {
    $statement->execute();
}

$statement->close();
?>
```

`bind_param()` binds variables by reference, so the loop can assign new values before each call to `execute()`. Keep the field list explicit so the code does not depend on table column order.

## Keep a batch all-or-nothing

If the rows form one logical operation, use a transaction. A failure can roll back the rows that were already inserted in this batch.

```php
<?php
$db->begin_transaction();

try {
    $statement = $db->prepare(
        "INSERT INTO reading_items (title, author) VALUES (?, ?)"
    );
    $statement->bind_param("ss", $title, $author);

    foreach ($items as [$title, $author]) {
        $statement->execute();
    }

    $db->commit();
    $statement->close();
} catch (mysqli_sql_exception $error) {
    $db->rollback();
    throw $error;
}
?>
```

Transactions require a transactional table engine such as InnoDB. Configure MySQLi to report errors as exceptions so failures reach the `catch` block:

```php
mysqli_report(MYSQLI_REPORT_ERROR | MYSQLI_REPORT_STRICT);
```

## Validate before inserting

Validate each record before it reaches the database. For a web form, enforce reasonable length limits, reject missing required fields, and cap the number of rows accepted in one request. Prepared statements protect SQL syntax, but they do not decide whether data is meaningful or allowed.

## Solved review questions

1. **Why prepare once and execute repeatedly?** The same SQL structure can safely accept different values without rebuilding SQL text.
2. **Why use a transaction for a related batch?** It prevents a partially completed batch from being treated as a successful whole.
3. **Does a prepared statement validate business rules?** No. Validate required fields, lengths, allowed values, and batch size separately.
4. **Why can bound variables change inside the loop?** `bind_param()` binds variables by reference.

## Solved exercises

1. **Insert three titles with one statement.** Prepare once, bind `$title` and `$author`, then call `execute()` once per pair.
2. **Undo earlier inserts if a later insert fails.** Start a transaction before the loop, commit after all executions, and roll back in the exception handler.
3. **What should an import endpoint do with 100,000 submitted rows?** Reject or process them in controlled batches instead of accepting an unbounded request.

## Solved coding challenge: add a curated reading list

```php
<?php
mysqli_report(MYSQLI_REPORT_ERROR | MYSQLI_REPORT_STRICT);

$items = [
    ["Everyday Algorithms", "Tara Singh"],
    ["Designing Small Tools", "Noah Kim"],
];

$db->begin_transaction();

try {
    $statement = $db->prepare(
        "INSERT INTO reading_items (title, author) VALUES (?, ?)"
    );
    $statement->bind_param("ss", $title, $author);

    foreach ($items as [$title, $author]) {
        if ($title === "" || $author === "") {
            throw new InvalidArgumentException("Title and author are required.");
        }
        $statement->execute();
    }

    $db->commit();
    $statement->close();
    echo "Reading list saved.";
} catch (Throwable $error) {
    $db->rollback();
    throw $error;
}
?>
```

In an application, catch the error at the request boundary, log details safely, and show the visitor a helpful message without exposing database internals.

| [Previous: Read the ID of a New MySQL Record](094-read-the-id-of-a-new-mysql-record.md) | [All chapters](../README.md) | [Next: Protect Queries with Prepared Statements](096-protect-queries-with-prepared-statements.md) |
| --- | :---: | ---: |

## References

- [PDO prepared statements](https://www.php.net/manual/en/pdo.prepared-statements.php)
