# 100 - Delete a MySQL Record Safely

**Course section:** PHP and MySQL

**Prerequisites:** Chapter 099 - Sort MySQL Records with ORDER BY

**Core idea:** Delete only the intended row with a prepared statement and a specific condition, then use the affected-row count to understand the result.

| [Previous: Sort MySQL Records with ORDER BY](099-sort-mysql-records-with-order-by.md) | [All chapters](../README.md) | [Next: Update a MySQL Record Safely](101-update-a-mysql-record-safely.md) |
| --- | :---: | ---: |

## Delete one row by its ID

```php
<?php
$id = filter_input(INPUT_POST, "id", FILTER_VALIDATE_INT);

if ($id === false || $id === null || $id < 1) {
    throw new InvalidArgumentException("A valid record ID is required.");
}

$statement = $db->prepare("DELETE FROM reading_items WHERE id = ?");
$statement->bind_param("i", $id);
$statement->execute();

if ($statement->affected_rows === 1) {
    echo "Reading item deleted.";
} else {
    echo "No reading item was deleted.";
}
?>
```

The `WHERE` condition is essential. A `DELETE FROM reading_items` statement without `WHERE` removes every row in that table. Test destructive queries with a `SELECT` using the same condition before running the delete.

## Protect delete actions in a web application

Use a POST request for a destructive action, verify a CSRF token, and check that the signed-in user is authorized to remove the selected row. A hidden ID field is still user input and must be validated. Consider a soft-delete column when a product needs restore or audit history.

## Solved review questions

1. **What happens when `DELETE` has no `WHERE` clause?** Every row in the target table is removed.
2. **Why prepare a delete query?** It keeps the supplied ID separate from SQL instructions.
3. **What does `affected_rows` report?** The number of rows changed by the statement.
4. **Is an ID from a form trusted?** No. Validate it and authorize the requested action.

## Solved exercises

1. **Delete task 12 only.** Prepare `DELETE FROM tasks WHERE id = ?` and bind integer `12`.
2. **No matching ID exists.** The delete succeeds as a statement but changes zero rows; show an accurate message.
3. **A link points to `/delete?id=12`.** Do not delete on a GET request; use a protected POST action with CSRF checking.

## Solved coding challenge: remove a task by ID

```php
<?php
$taskId = filter_input(INPUT_POST, "task_id", FILTER_VALIDATE_INT);

if ($taskId === false || $taskId === null || $taskId < 1) {
    throw new InvalidArgumentException("A positive task ID is required.");
}

$statement = $db->prepare("DELETE FROM tasks WHERE id = ?");
$statement->bind_param("i", $taskId);
$statement->execute();

$message = $statement->affected_rows === 1
    ? "Task removed."
    : "The task was not found.";

echo htmlspecialchars($message, ENT_QUOTES | ENT_SUBSTITUTE, "UTF-8");
?>
```

Before using this in a real application, add authentication, authorization, and CSRF validation to the POST handler.

| [Previous: Sort MySQL Records with ORDER BY](099-sort-mysql-records-with-order-by.md) | [All chapters](../README.md) | [Next: Update a MySQL Record Safely](101-update-a-mysql-record-safely.md) |
| --- | :---: | ---: |

## References

- [MySQL DELETE statement](https://dev.mysql.com/doc/refman/8.4/en/delete.html)
