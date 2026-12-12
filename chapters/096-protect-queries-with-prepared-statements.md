# 096 - Protect Queries with Prepared Statements

**Course section:** PHP and MySQL

**Prerequisites:** Chapter 095 - Add Several MySQL Records Safely

**Core idea:** Prepared statements keep SQL instructions separate from user-provided values, which prevents those values from changing the meaning of a query.

| [Previous: Add Several MySQL Records Safely](095-insert-multiple-mysql-records.md) | [All chapters](../README.md) | [Next: Read MySQL Records in PHP](097-read-mysql-records-in-php.md) |
| --- | :---: | ---: |

## Prepare and bind values

Use a `?` placeholder for each value. Bind variables with a type string, then execute the statement.

```php
<?php
$statement = $db->prepare(
    "INSERT INTO reading_items (title, author) VALUES (?, ?)"
);
$statement->bind_param("ss", $title, $author);

$title = "A Garden in Winter";
$author = "Elena Park";
$statement->execute();
?>
```

The common `bind_param()` types are `s` for text, `i` for integers, `d` for floating-point values, and `b` for binary data. The type string must have one character per placeholder.

## Compare unsafe and safe SQL

Do not splice a submitted name into a query:

```php
<?php
// Unsafe: submitted text can alter the SQL statement.
$sql = "SELECT id FROM reading_items WHERE title = '" . $_GET["title"] . "'";
?>
```

Bind it instead:

```php
<?php
$title = $_GET["title"] ?? "";
$statement = $db->prepare(
    "SELECT id, title FROM reading_items WHERE title = ?"
);
$statement->bind_param("s", $title);
$statement->execute();
?>
```

The placeholder is for a value, not for a table name, column name, or sort direction. If a user may choose a sort field, map their choice through a fixed allowlist and insert only the trusted mapped identifier into the SQL text.

## Read results from a prepared SELECT

```php
<?php
$statement = $db->prepare(
    "SELECT id, title FROM reading_items WHERE author = ?"
);
$statement->bind_param("s", $author);
$statement->execute();
$result = $statement->get_result();

while ($row = $result->fetch_assoc()) {
    echo htmlspecialchars($row["title"], ENT_QUOTES | ENT_SUBSTITUTE, "UTF-8");
}
?>
```

`get_result()` requires the MySQL Native Driver (mysqlnd) in many PHP installations. If it is unavailable, retrieve columns with `bind_result()` and `fetch()`.

## Keep connection setup safe

Enable strict MySQLi errors during development and handle exceptions at an application boundary. Keep credentials outside source control, use a least-privilege database account, and set the connection character set to `utf8mb4`.

## Solved review questions

1. **What does a placeholder represent?** One SQL value, supplied separately from the SQL text.
2. **Which type letter binds a whole number?** `i`.
3. **Can `ORDER BY ?` choose a column name?** No. A placeholder binds a value, not an identifier.
4. **Do prepared statements replace validation and authorization?** No. They protect SQL structure; applications must still validate data and check permissions.

## Solved exercises

1. **Bind a numeric row ID.** Use `WHERE id = ?` and `bind_param("i", $id)`.
2. **Search titles containing a phrase.** Add `%` to the value, then bind it: `$pattern = "%" . $term . "%";`.
3. **Let a user sort by title or newest first.** Map accepted choices to `title` or `created_at` in server-side code, reject unknown choices, and bind any filter values normally.

## Solved coding challenge: search reading items safely

```php
<?php
$term = trim($_GET["q"] ?? "");
$pattern = "%" . $term . "%";

$statement = $db->prepare(
    "SELECT id, title, author FROM reading_items WHERE title LIKE ? ORDER BY title"
);
$statement->bind_param("s", $pattern);
$statement->execute();
$result = $statement->get_result();

while ($item = $result->fetch_assoc()) {
    $title = htmlspecialchars($item["title"], ENT_QUOTES | ENT_SUBSTITUTE, "UTF-8");
    $author = htmlspecialchars($item["author"], ENT_QUOTES | ENT_SUBSTITUTE, "UTF-8");
    echo "<p>{$title} by {$author}</p>";
}
?>
```

The query is safe from SQL injection, and output escaping protects the HTML context. A production search form should also have a sensible input length limit.

| [Previous: Add Several MySQL Records Safely](095-insert-multiple-mysql-records.md) | [All chapters](../README.md) | [Next: Read MySQL Records in PHP](097-read-mysql-records-in-php.md) |
| --- | :---: | ---: |

## References

- [PDO prepared statements](https://www.php.net/manual/en/pdo.prepared-statements.php)
