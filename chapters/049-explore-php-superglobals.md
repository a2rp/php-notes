# 049 - Explore PHP Superglobals

**Course section:** PHP superglobals and web requests

**Prerequisites:** Chapter 048 - Use Built-in Array Functions

**Core idea:** Access request and runtime information

| [Previous: Use Built-in Array Functions](048-use-built-in-array-functions.md) | [All chapters](../README.md) | [Next: Read Global Data with $GLOBALS](050-read-global-data-with-globals.md) |
| --- | :---: | ---: |

## Access request and runtime information

Superglobals are built-in arrays available in every scope. Common ones include `$_GET`, `$_POST`, `$_SERVER`, `$_COOKIE`, `$_FILES`, `$_SESSION`, `$_ENV`, `$_REQUEST`, and `$GLOBALS`.

```php
<?php
$method = $_SERVER["REQUEST_METHOD"] ?? "unknown";
$search = $_GET["q"] ?? "";
echo "Method: " . htmlspecialchars($method, ENT_QUOTES, 'UTF-8');
```

Their availability does not make their contents trustworthy. Query strings, form fields, cookies, headers, and uploaded files can be controlled by a client. Validate input and apply the correct output encoding.

## Choose the specific source

Prefer the specific superglobal for the data source you expect. Use `$_GET` for URL query parameters and `$_POST` for form bodies. `$_REQUEST` can combine multiple sources according to configuration, making the origin ambiguous.

Do not assume every expected key exists. Use `isset`, `array_key_exists`, or `??` as appropriate, then validate type, length, and allowed values.

## Solved review questions

1. **What makes an array a superglobal?**

   PHP makes it available in all scopes.

2. **Are values from superglobals trusted?**

   No. Client-provided values must be validated and safely handled.

3. **Why prefer `$_GET` or `$_POST` to `$_REQUEST`?**

   The specific source is explicit and avoids ambiguity about where a value came from.

## Solved exercises

1. **Read an optional query parameter named `q`.**

   `$query = $_GET["q"] ?? "";`

2. **Which superglobal contains uploaded file metadata?**

   `$_FILES`.

3. **How should a user-provided value be printed into HTML?**

   Validate it and escape it with `htmlspecialchars` for HTML text.

## Solved coding challenge

Read an optional query string and display it safely.

```php
<?php
$search = $_GET["q"] ?? "";
if (!is_string($search)) {
    $search = "";
}
echo '<p>Search: ' . htmlspecialchars($search, ENT_QUOTES, 'UTF-8') . '</p>';
```

| [Previous: Use Built-in Array Functions](048-use-built-in-array-functions.md) | [All chapters](../README.md) | [Next: Read Global Data with $GLOBALS](050-read-global-data-with-globals.md) |
| --- | :---: | ---: |


## References

- [Superglobals](https://www.php.net/manual/en/language.variables.superglobals.php)
