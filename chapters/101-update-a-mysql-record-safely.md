# 101 - Update a MySQL Record Safely

**Course section:** PHP and MySQL

**Prerequisites:** Chapter 100 - Delete a MySQL Record Safely

**Core idea:** Change selected columns with `UPDATE`, bind every supplied value, and restrict the change to the intended rows with a clear `WHERE` condition.

| [Previous: Delete a MySQL Record Safely](100-delete-a-mysql-record-safely.md) | [All chapters](../README.md) | [Next: Limit MySQL Results](102-limit-mysql-results.md) |
| --- | :---: | ---: |

## Update one record by ID

```php
<?php
$id = filter_input(INPUT_POST, "id", FILTER_VALIDATE_INT);
$title = trim($_POST["title"] ?? "");
$author = trim($_POST["author"] ?? "");

if ($id === false || $id === null || $id < 1) {
    throw new InvalidArgumentException("A valid record ID is required.");
}
if ($title === "" || $author === "") {
    throw new InvalidArgumentException("Title and author are required.");
}

$statement = $db->prepare(
    "UPDATE reading_items SET title = ?, author = ? WHERE id = ?"
);
$statement->bind_param("ssi", $title, $author, $id);
$statement->execute();
?>
```

The order of bound values follows the order of placeholders. Here the two strings use `s`, and the integer ID uses `i`. The `WHERE id = ?` condition prevents an accidental update to every record.

## Update a controlled status

Validate values that should come from a small set of choices. Do not trust a value just because the interface uses a dropdown.

```php
<?php
$allowedStatuses = ["planned", "reading", "finished"];
$status = $_POST["status"] ?? "";
$id = filter_input(INPUT_POST, "id", FILTER_VALIDATE_INT);

if (!in_array($status, $allowedStatuses, true)) {
    throw new InvalidArgumentException("Unknown reading status.");
}

$statement = $db->prepare(
    "UPDATE reading_items SET status = ? WHERE id = ?"
);
$statement->bind_param("si", $status, $id);
$statement->execute();
?>
```

For a web application, require authorization and CSRF protection before applying an update. Prepared statements protect SQL values but do not grant permission to modify a record.

## Interpret affected rows carefully

`$statement->affected_rows` can be zero when no row matches. Depending on MySQL client settings, it can also be zero when the row already contains the requested values. If the interface must distinguish “not found” from “unchanged,” query the row or use a deliberate existence-check strategy.

## Solved review questions

1. **Why does an update need `WHERE`?** It limits the change to the intended records.
2. **How are values protected from SQL injection?** Bind them to placeholders in a prepared statement.
3. **Does `affected_rows === 0` always mean the ID is missing?** No. The values may already match the stored row.
4. **Does a valid ID prove the current user may edit that row?** No. Check authorization separately.

## Solved exercises

1. **Change task 9's title.** Prepare `UPDATE tasks SET title = ? WHERE id = ?` and bind the title as `s` and ID as `i`.
2. **Allow only `planned`, `reading`, or `finished`.** Check with strict `in_array()` before executing.
3. **The result says zero rows affected.** Report that no values changed, then check row existence if the application needs to distinguish a missing row from an unchanged row.

## Solved coding challenge: update a reading item's status

```php
<?php
$id = filter_input(INPUT_POST, "id", FILTER_VALIDATE_INT);
$status = $_POST["status"] ?? "";
$allowed = ["planned", "reading", "finished"];

if ($id === false || $id === null || $id < 1) {
    throw new InvalidArgumentException("A positive reading item ID is required.");
}
if (!in_array($status, $allowed, true)) {
    throw new InvalidArgumentException("Choose a supported status.");
}

$statement = $db->prepare(
    "UPDATE reading_items SET status = ? WHERE id = ?"
);
$statement->bind_param("si", $status, $id);
$statement->execute();

$message = $statement->affected_rows > 0
    ? "Reading status updated."
    : "No values changed. Check whether the item exists and already has this status.";

echo htmlspecialchars($message, ENT_QUOTES | ENT_SUBSTITUTE, "UTF-8");
?>
```

Add authentication, row-level authorization, and CSRF validation in the request handler before running this statement.

| [Previous: Delete a MySQL Record Safely](100-delete-a-mysql-record-safely.md) | [All chapters](../README.md) | [Next: Limit MySQL Results](102-limit-mysql-results.md) |
| --- | :---: | ---: |

## References

- [MySQL UPDATE statement](https://dev.mysql.com/doc/refman/8.4/en/update.html)
