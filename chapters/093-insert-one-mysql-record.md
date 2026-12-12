# 093 - Insert One MySQL Record

**Course section:** PHP and MySQL

**Prerequisites:** Chapter 092 - Create a MySQL Table

**Core idea:** An `INSERT` statement adds a row, and a prepared statement safely supplies values from PHP.

| [Previous: Create a MySQL Table](092-create-a-mysql-table.md) | [All chapters](../README.md) | [Next: Read the ID of a New MySQL Record](094-read-the-id-of-a-new-mysql-record.md) |
| --- | :---: | ---: |

## Insert one reading item

Name the columns explicitly so the statement stays clear if the table gains another column.

```php
<?php
$title = "PHP by Practice";
$author = "Mira Sen";

$statement = $db->prepare(
    "INSERT INTO reading_items (title, author) VALUES (?, ?)"
);
$statement->bind_param("ss", $title, $author);
$statement->execute();

echo "Reading item saved.";
?>
```

The two `?` markers are placeholders for values. `bind_param("ss", ...)` binds two strings. Because `status` and `created_at` have defaults, the insert can omit them.

## Insert all chosen columns

```php
<?php
$title = "Query Notes";
$author = "Dev Rao";
$status = "reading";

$statement = $db->prepare(
    "INSERT INTO reading_items (title, author, status) VALUES (?, ?, ?)"
);
$statement->bind_param("sss", $title, $author, $status);
$statement->execute();
?>
```

Check `$status` against an allowlist before inserting it. A bound value is protected as data, but the database may still accept a value that violates the application's meaning.

## Understand insert failures

With strict MySQLi reporting enabled, errors can throw `mysqli_sql_exception`. Catch expected problems at an application boundary, log technical details privately, and show a safe message. Do not expose raw SQL or database credentials.

```php
<?php
try {
    $statement->execute();
} catch (mysqli_sql_exception $exception) {
    error_log($exception->getMessage());
    $message = "The item could not be saved.";
}
?>
```

## Solved review questions

1. **Why name the columns in an insert?** It documents what each value means and avoids relying on table column order.
2. **What does `?` represent in a prepared statement?** A value supplied separately from SQL syntax.
3. **What does the `s` in `bind_param("ss", ...)` mean?** The corresponding parameter is a string.
4. **Can valid bound input still violate application rules?** Yes. Validate allowed choices and business constraints too.

## Solved exercises

1. **Insert a title and author with bound values.** Prepare `INSERT INTO reading_items (title, author) VALUES (?, ?)` and bind with `"ss"`.
2. **Which bind type represents an integer?** `i`.
3. **Why avoid writing a value directly into SQL text?** Quotes or malicious input could change the SQL statement's meaning.

## Solved coding challenge: add a task

Insert a task title using a prepared statement and provide a safe success response.

```php
<?php
$rawTitle = $_POST["title"] ?? "";
$title = is_string($rawTitle) ? trim($rawTitle) : "";

if ($title === "" || mb_strlen($title) > 160) {
    $message = "Enter a task title of 1 to 160 characters.";
} else {
    $statement = $db->prepare("INSERT INTO tasks (title) VALUES (?)");
    $statement->bind_param("s", $title);
    $statement->execute();
    $message = "Task saved.";
}

echo htmlspecialchars($message, ENT_QUOTES, "UTF-8");
?>
```

For a production form, also verify the request method and CSRF token before changing data.

| [Previous: Create a MySQL Table](092-create-a-mysql-table.md) | [All chapters](../README.md) | [Next: Read the ID of a New MySQL Record](094-read-the-id-of-a-new-mysql-record.md) |
| --- | :---: | ---: |

## References

- [PDO::exec](https://www.php.net/manual/en/pdo.exec.php)
