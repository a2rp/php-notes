# 098 - Filter MySQL Records with WHERE

**Course section:** PHP and MySQL

**Prerequisites:** Chapter 097 - Read MySQL Records in PHP

**Core idea:** A `WHERE` condition narrows a query to rows that match a rule, and prepared statements safely bind any changing values in that rule.

| [Previous: Read MySQL Records in PHP](097-read-mysql-records-in-php.md) | [All chapters](../README.md) | [Next: Sort MySQL Records with ORDER BY](099-sort-mysql-records-with-order-by.md) |
| --- | :---: | ---: |

## Match one value

```php
<?php
$status = "planned";
$statement = $db->prepare(
    "SELECT id, title FROM reading_items WHERE status = ?"
);
$statement->bind_param("s", $status);
$statement->execute();
$result = $statement->get_result();
?>
```

The condition `status = ?` limits the returned rows. The placeholder value is supplied separately, so text cannot turn into SQL syntax.

## Combine conditions

Use `AND` when every condition must be true and `OR` when at least one condition may be true.

```php
<?php
$status = "reading";
$author = "Maya Chen";
$statement = $db->prepare(
    "SELECT id, title FROM reading_items WHERE status = ? AND author = ?"
);
$statement->bind_param("ss", $status, $author);
?>
```

For a range, use comparisons such as `created_at >= ?`. For multiple known statuses, use `IN (?, ?)` and bind one value per placeholder.

## Search text with LIKE

```php
<?php
$term = trim($_GET["q"] ?? "");
$pattern = "%" . $term . "%";
$statement = $db->prepare(
    "SELECT id, title FROM reading_items WHERE title LIKE ?"
);
$statement->bind_param("s", $pattern);
?>
```

`%` matches zero or more characters. `_` matches one character. Decide whether those wildcard characters should be treated literally for your search feature. Always limit and validate request values as appropriate.

## Solved review questions

1. **What does `WHERE` do?** It filters rows according to a condition.
2. **When should values in a filter be bound?** Whenever the value changes or comes from a request, user, or other variable source.
3. **What does `%` mean in a `LIKE` pattern?** It matches any sequence of characters, including an empty sequence.
4. **How do you require two conditions to match?** Join them with `AND`.

## Solved exercises

1. **Find a row by integer ID.** Use `WHERE id = ?` and bind with type `i`.
2. **Find items written by one author that are planned.** Add `WHERE author = ? AND status = ?` and bind both strings.
3. **Search titles containing `moon`.** Bind the pattern `%moon%` to `title LIKE ?`.

## Solved coding challenge: filter available tasks

```php
<?php
$complete = 0;
$statement = $db->prepare(
    "SELECT id, title FROM tasks WHERE is_complete = ? ORDER BY created_at DESC"
);
$statement->bind_param("i", $complete);
$statement->execute();
$result = $statement->get_result();

while ($task = $result->fetch_assoc()) {
    $title = htmlspecialchars($task["title"], ENT_QUOTES | ENT_SUBSTITUTE, "UTF-8");
    echo "<p>" . $title . "</p>";
}
?>
```

The integer value is bound instead of being concatenated into SQL. Escape the task title when rendering it as HTML.

| [Previous: Read MySQL Records in PHP](097-read-mysql-records-in-php.md) | [All chapters](../README.md) | [Next: Sort MySQL Records with ORDER BY](099-sort-mysql-records-with-order-by.md) |
| --- | :---: | ---: |

## References

- [MySQL SELECT statement](https://dev.mysql.com/doc/refman/8.4/en/select.html)
