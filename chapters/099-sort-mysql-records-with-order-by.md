# 099 - Sort MySQL Records with ORDER BY

**Course section:** PHP and MySQL

**Prerequisites:** Chapter 098 - Filter MySQL Records with WHERE

**Core idea:** `ORDER BY` sorts query results by one or more columns, while dynamic column names and directions must come from a trusted allowlist.

| [Previous: Filter MySQL Records with WHERE](098-filter-mysql-records-with-where.md) | [All chapters](../README.md) | [Next: Delete a MySQL Record Safely](100-delete-a-mysql-record-safely.md) |
| --- | :---: | ---: |

## Sort by a fixed column

```php
<?php
$result = $db->query(
    "SELECT id, title, author FROM reading_items ORDER BY title ASC"
);
?>
```

`ASC` sorts from low to high, such as A to Z. `DESC` sorts from high to low, such as newest dates first. If rows share the same sort value, add a second column to make the order predictable:

```sql
SELECT id, title FROM reading_items ORDER BY author ASC, title ASC
```

## Safely allow a visitor to choose the sort

A placeholder cannot represent a column name or the `ASC` keyword. Translate a user-facing choice through fixed server-side values:

```php
<?php
$sortChoices = [
    "title" => "title",
    "author" => "author",
    "newest" => "created_at",
];

$requestedSort = $_GET["sort"] ?? "newest";
$sortColumn = $sortChoices[$requestedSort] ?? "created_at";

$requestedDirection = strtoupper($_GET["direction"] ?? "DESC");
$sortDirection = in_array($requestedDirection, ["ASC", "DESC"], true)
    ? $requestedDirection
    : "DESC";

$sql = "SELECT id, title, author FROM reading_items ORDER BY "
    . $sortColumn . " " . $sortDirection;
$result = $db->query($sql);
?>
```

Only constants selected from the allowlists enter the SQL structure. Continue to bind all filter values in a prepared statement if the query also has a user-provided `WHERE` value.

## Solved review questions

1. **What is the default sort direction?** If omitted, databases commonly use ascending order; write the direction explicitly for clarity.
2. **Can a placeholder bind `created_at` as a column?** No. Placeholders bind values only.
3. **How should the direction be validated?** Accept only the exact allowed options `ASC` and `DESC`.
4. **Why add a second sort column?** It gives a consistent order when the first sort values are equal.

## Solved exercises

1. **Show newest records first.** Use `ORDER BY created_at DESC`.
2. **Sort by author, then title.** Use `ORDER BY author ASC, title ASC`.
3. **Accept a requested column.** Map a small set of input keys to fixed SQL column names and use a safe default for unknown keys.

## Solved coding challenge: choose a safe reading-list order

```php
<?php
$columns = [
    "title" => "title",
    "author" => "author",
    "recent" => "created_at",
];

$key = $_GET["order"] ?? "recent";
$column = $columns[$key] ?? "created_at";
$direction = strtoupper($_GET["direction"] ?? "DESC");
if (!in_array($direction, ["ASC", "DESC"], true)) {
    $direction = "DESC";
}

$sql = "SELECT id, title, author FROM reading_items ORDER BY "
    . $column . " " . $direction;
$result = $db->query($sql);
?>
```

The query concatenates only allowlisted SQL identifiers and direction keywords, never raw request text. If adding a search filter, bind the search term with a prepared statement.

| [Previous: Filter MySQL Records with WHERE](098-filter-mysql-records-with-where.md) | [All chapters](../README.md) | [Next: Delete a MySQL Record Safely](100-delete-a-mysql-record-safely.md) |
| --- | :---: | ---: |

## References

- [MySQL ORDER BY](https://dev.mysql.com/doc/refman/8.4/en/order-by-optimization.html)
