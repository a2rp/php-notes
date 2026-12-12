# 120 - Work with PDO and Reliable Database Transactions

**Course section:** Modern PHP and application development

**Prerequisites:** Chapter 089 - Connect PHP to a MySQL Database, Chapter 096 - Protect Queries with Prepared Statements

**Core idea:** PDO offers a consistent interface for database connections and prepared statements. Transactions group related writes so the database can commit all of them or roll them back together.

| [Previous: Protect PHP Applications](119-protect-php-applications.md) | [All chapters](../README.md) | [Next: Build a REST API with PHP](121-build-a-rest-api-with-php.md) |
| --- | :---: | ---: |

## Connect using PDO

PDO is a PHP database access interface. The database driver still matters, so confirm that the relevant extension, such as `pdo_mysql`, is enabled. Build a DSN from known configuration values and keep credentials outside source code:

```php
<?php
$host = getenv("DB_HOST") ?: "127.0.0.1";
$database = getenv("DB_NAME") ?: "reading_log";
$username = getenv("DB_USER");
$password = getenv("DB_PASSWORD");

if ($username === false || $password === false) {
    throw new RuntimeException("Database credentials are not configured.");
}

$dsn = "mysql:host={$host};dbname={$database};charset=utf8mb4";
$pdo = new PDO($dsn, $username, $password, [
    PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION,
    PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
    PDO::ATTR_EMULATE_PREPARES => false,
]);
```

Exception mode makes database failures visible to code that can handle them. Associative fetch mode returns rows keyed by column name. Disabling emulated prepares requests native prepared statements when supported by the driver. Do not reveal connection errors to public visitors.

## Insert with a prepared statement

Bind user-supplied values as parameters instead of concatenating them into SQL:

```php
<?php
$statement = $pdo->prepare(
    "INSERT INTO books (title, page_count) VALUES (:title, :page_count)"
);
$statement->execute([
    "title" => "Cloud Garden",
    "page_count" => 180,
]);

$newId = (int) $pdo->lastInsertId();
```

Placeholders represent values, not table names or SQL keywords. If a query must choose a sort column, map an allowlisted user choice to known column names and insert only the chosen trusted identifier into the SQL string.

## Select and fetch rows

Prepared statements also protect values used by a `WHERE` clause:

```php
<?php
$statement = $pdo->prepare(
    "SELECT id, title, page_count FROM books WHERE id = :id"
);
$statement->execute(["id" => $bookId]);
$book = $statement->fetch();

if ($book === false) {
    http_response_code(404);
    echo "Book not found.";
} else {
    echo htmlspecialchars($book["title"], ENT_QUOTES | ENT_SUBSTITUTE, "UTF-8");
}
```

`fetch()` returns one row or `false` when there is no matching row. Escape database text when it is rendered into HTML. Stored data is not automatically safe for every output context.

For several rows, use `fetchAll()` for a result set small enough to fit in memory, or iterate using `while ($row = $statement->fetch())` for larger results.

## Group related writes in a transaction

Use a transaction when multiple database changes must succeed or fail as one unit. This example records an order and its line item:

```php
<?php
try {
    $pdo->beginTransaction();

    $order = $pdo->prepare(
        "INSERT INTO orders (customer_id, total_cents) VALUES (:customer, :total)"
    );
    $order->execute(["customer" => $customerId, "total" => $totalCents]);
    $orderId = (int) $pdo->lastInsertId();

    $item = $pdo->prepare(
        "INSERT INTO order_items (order_id, book_id, quantity) VALUES (:order, :book, :quantity)"
    );
    $item->execute([
        "order" => $orderId,
        "book" => $bookId,
        "quantity" => $quantity,
    ]);

    $pdo->commit();
} catch (Throwable $error) {
    if ($pdo->inTransaction()) {
        $pdo->rollBack();
    }
    throw $error;
}
```

The transaction protects database consistency if a later insert fails. Catching `Throwable` here is only to roll back and rethrow. A top-level error handler should log the failure safely and return a generic message to a visitor.

Transactions require a database engine and tables that support them. Do not perform slow network requests while holding a transaction open.

## Keep database code predictable

- Use a small connection factory or a dependency-injection container so code can receive a PDO instance instead of opening a new connection everywhere.
- Use placeholders for values and allowlists for dynamic SQL identifiers.
- Select only the columns the application needs.
- Use database constraints and transactions to protect invariants.
- Avoid returning raw SQL errors or credentials in HTTP responses.
- Use a test database for automated tests.

## Solved review questions

1. **What does PDO provide?** A common PHP interface for database access through available drivers.
2. **Can a placeholder safely replace a table name?** No. Placeholders are for values. Dynamic identifiers need a strict allowlist.
3. **What does `fetch()` return when there is no row?** `false`.
4. **Why use a transaction for an order and its items?** It prevents only part of the related database write from being committed.
5. **Should a public error page show the exception message from PDO?** No. Log appropriate diagnostic details privately and return a safe response.

## Solved exercises

1. **Read the book with ID 8.** Prepare a `SELECT` with `WHERE id = :id` and execute it with `8` as the parameter.
2. **Insert a title containing an apostrophe.** Bind it as a prepared-statement value; do not manually splice it into SQL.
3. **The order insert succeeds but the item insert fails.** Roll back the open transaction and rethrow or handle the error at an appropriate boundary.
4. **Choose between `title` and `page_count` for sorting.** Map the user choice through an allowlist, then use the mapped trusted column in the query.
5. **A database row contains HTML-like text.** Escape it for HTML output at the point where it is rendered.

## Solved coding challenge: transfer books between shelves

The challenge moves one book between two shelf counters. Both updates must be valid and commit together:

```php
<?php
function moveBook(PDO $pdo, int $bookId, int $fromShelf, int $toShelf): void
{
    if ($bookId < 1 || $fromShelf < 1 || $toShelf < 1 || $fromShelf === $toShelf) {
        throw new InvalidArgumentException("Choose a book and two different shelves.");
    }

    try {
        $pdo->beginTransaction();

        $remove = $pdo->prepare(
            "UPDATE shelves SET book_count = book_count - 1 " .
            "WHERE id = :shelf AND book_count > 0"
        );
        $remove->execute(["shelf" => $fromShelf]);
        if ($remove->rowCount() !== 1) {
            throw new RuntimeException("The source shelf is empty or missing.");
        }

        $add = $pdo->prepare(
            "UPDATE shelves SET book_count = book_count + 1 WHERE id = :shelf"
        );
        $add->execute(["shelf" => $toShelf]);
        if ($add->rowCount() !== 1) {
            throw new RuntimeException("The destination shelf is missing.");
        }

        $pdo->commit();
    } catch (Throwable $error) {
        if ($pdo->inTransaction()) {
            $pdo->rollBack();
        }
        throw $error;
    }
}
```

The function validates the IDs, uses placeholders for values, checks affected rows, and rolls back both changes if either update fails. In a real schema, a dedicated book-to-shelf relation may be a better model than storing only a count.

| [Previous: Protect PHP Applications](119-protect-php-applications.md) | [All chapters](../README.md) | [Next: Build a REST API with PHP](121-build-a-rest-api-with-php.md) |
| --- | :---: | ---: |

## References

- [PDO transactions](https://www.php.net/manual/en/pdo.transactions.php)
