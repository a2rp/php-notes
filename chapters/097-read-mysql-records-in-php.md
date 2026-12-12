# 097 - Read MySQL Records in PHP

**Course section:** PHP and MySQL

**Prerequisites:** Chapter 096 - Protect Queries with Prepared Statements

**Core idea:** Use `SELECT` to retrieve only the columns an application needs, then fetch and safely display each returned row.

| [Previous: Protect Queries with Prepared Statements](096-protect-queries-with-prepared-statements.md) | [All chapters](../README.md) | [Next: Filter MySQL Records with WHERE](098-filter-mysql-records-with-where.md) |
| --- | :---: | ---: |

## Select named columns

```php
<?php
$result = $db->query(
    "SELECT id, title, author, status FROM reading_items"
);
?>
```

Naming columns makes the data needed by the page clear and avoids transferring unrelated fields. `SELECT *` is useful for quick exploration, but is usually not the best choice for application code.

## Fetch rows one at a time

```php
<?php
$result = $db->query(
    "SELECT id, title, author FROM reading_items ORDER BY title"
);

if ($result->num_rows === 0) {
    echo "<p>No reading items have been added yet.</p>";
} else {
    while ($item = $result->fetch_assoc()) {
        $title = htmlspecialchars($item["title"], ENT_QUOTES | ENT_SUBSTITUTE, "UTF-8");
        $author = htmlspecialchars($item["author"], ENT_QUOTES | ENT_SUBSTITUTE, "UTF-8");
        echo "<article><h2>{$title}</h2><p>By {$author}</p></article>";
    }
}
?>
```

`fetch_assoc()` returns a row as an associative array, or `null` when no more rows remain. Escape database text before inserting it into HTML. A database may contain text entered by people, so it is not automatically safe HTML.

## Use prepared statements when values vary

For a query that includes a search term, ID, or other changing value, prepare the query and bind that value. Use a plain query only when the SQL is fixed and has no untrusted values.

## Solved review questions

1. **What does `SELECT id, title` return?** The requested `id` and `title` columns for matching rows.
2. **What does `fetch_assoc()` provide?** The next row as an array keyed by column names.
3. **Why escape text from the database?** Stored text can still contain markup that would be unsafe when rendered as HTML.
4. **What should an empty result show?** A clear empty-state message rather than a blank unexplained region.

## Solved exercises

1. **Read all task titles.** Query `SELECT id, title FROM tasks` and fetch each row with `fetch_assoc()`.
2. **Display an empty-state message.** Check `$result->num_rows === 0` before the loop.
3. **A visitor supplies the author filter.** Use a prepared statement and bind the submitted author as a string.

## Solved coding challenge: render a safe reading list

```php
<?php
$result = $db->query(
    "SELECT id, title, author, status FROM reading_items ORDER BY created_at DESC"
);

if ($result->num_rows === 0) {
    echo "<p>Your reading list is empty.</p>";
} else {
    echo "<ul>";
    while ($item = $result->fetch_assoc()) {
        $title = htmlspecialchars($item["title"], ENT_QUOTES | ENT_SUBSTITUTE, "UTF-8");
        $author = htmlspecialchars($item["author"], ENT_QUOTES | ENT_SUBSTITUTE, "UTF-8");
        $status = htmlspecialchars($item["status"], ENT_QUOTES | ENT_SUBSTITUTE, "UTF-8");
        echo "<li><strong>{$title}</strong> - {$author} ({$status})</li>";
    }
    echo "</ul>";
}
?>
```

If a query includes data supplied by a visitor, replace the fixed query with a prepared statement.

| [Previous: Protect Queries with Prepared Statements](096-protect-queries-with-prepared-statements.md) | [All chapters](../README.md) | [Next: Filter MySQL Records with WHERE](098-filter-mysql-records-with-where.md) |
| --- | :---: | ---: |

## References

- [PDO::query](https://www.php.net/manual/en/pdo.query.php)
