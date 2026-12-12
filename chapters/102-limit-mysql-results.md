# 102 - Limit MySQL Results

**Course section:** PHP and MySQL

**Prerequisites:** Chapter 101 - Update a MySQL Record Safely

**Core idea:** `LIMIT` caps the number of rows returned, and combining it with an offset creates pages of results.

| [Previous: Update a MySQL Record Safely](101-update-a-mysql-record-safely.md) | [All chapters](../README.md) | [Next: Parse XML Documents in PHP](103-parse-xml-documents-in-php.md) |
| --- | :---: | ---: |

## Return only a few rows

```sql
SELECT id, title, author
FROM reading_items
ORDER BY created_at DESC
LIMIT 5;
```

A stable `ORDER BY` matters. Without it, a database does not promise which matching rows will appear first. `LIMIT 5` asks for at most five rows.

## Add pagination with an offset

For page one with ten results per page, start at offset zero. Page two starts at offset ten.

```sql
SELECT id, title, author
FROM reading_items
ORDER BY created_at DESC, id DESC
LIMIT 10 OFFSET 10;
```

The `id` tie-breaker makes ordering more predictable when two items have the same timestamp.

## Validate page values and bind them

```php
<?php
$perPage = 10;
$requestedPage = filter_input(INPUT_GET, "page", FILTER_VALIDATE_INT);
$page = ($requestedPage !== false && $requestedPage !== null && $requestedPage > 0)
    ? $requestedPage
    : 1;

$offset = ($page - 1) * $perPage;
$statement = $db->prepare(
    "SELECT id, title, author FROM reading_items "
    . "ORDER BY created_at DESC, id DESC LIMIT ? OFFSET ?"
);
$statement->bind_param("ii", $perPage, $offset);
$statement->execute();
$result = $statement->get_result();
?>
```

Limit the maximum page size and guard against extreme page numbers in a production app. If the app calculates a page count, get the total separately with `SELECT COUNT(*) FROM reading_items` and compute `ceil($total / $perPage)`.

## Consider larger datasets

Large offsets may make the database scan and skip many rows. For a very large or frequently changing dataset, cursor-based pagination can use the last seen sort key, such as `(created_at, id)`, instead of an ever-growing offset.

## Solved review questions

1. **What does `LIMIT 5` do?** It returns no more than five result rows.
2. **What is an offset?** The number of ordered rows to skip before returning the page.
3. **Why should pagination include an order?** Without an explicit order, the row sequence is not guaranteed.
4. **Can page size be accepted without validation?** No. Enforce a positive value and a reasonable maximum.

## Solved exercises

1. **Show the first 20 reading items.** Use `ORDER BY created_at DESC LIMIT 20`.
2. **Show 10 items on page 4.** The offset is `(4 - 1) * 10 = 30`; use `LIMIT 10 OFFSET 30`.
3. **A visitor requests 1,000,000 rows per page.** Ignore or reject that value and enforce a small configured page size.

## Solved coding challenge: show a page of tasks

```php
<?php
$perPage = 8;
$rawPage = filter_input(INPUT_GET, "page", FILTER_VALIDATE_INT);
$page = ($rawPage !== false && $rawPage !== null && $rawPage > 0)
    ? min($rawPage, 10000)
    : 1;
$offset = ($page - 1) * $perPage;

$statement = $db->prepare(
    "SELECT id, title, is_complete FROM tasks "
    . "ORDER BY created_at DESC, id DESC LIMIT ? OFFSET ?"
);
$statement->bind_param("ii", $perPage, $offset);
$statement->execute();
$result = $statement->get_result();

while ($task = $result->fetch_assoc()) {
    $title = htmlspecialchars($task["title"], ENT_QUOTES | ENT_SUBSTITUTE, "UTF-8");
    $state = ((int) $task["is_complete"] === 1) ? "complete" : "open";
    echo "<p>{$title} - {$state}</p>";
}
?>
```

The page number is validated and capped, page size is fixed by the app, and both numeric pagination values are bound as integers.

| [Previous: Update a MySQL Record Safely](101-update-a-mysql-record-safely.md) | [All chapters](../README.md) | [Next: Parse XML Documents in PHP](103-parse-xml-documents-in-php.md) |
| --- | :---: | ---: |

## References

- [MySQL LIMIT clause](https://dev.mysql.com/doc/refman/8.4/en/select.html)
