# 052 - Read Input from $_REQUEST

**Course section:** PHP superglobals and web requests

**Prerequisites:** Chapter 051 - Inspect Server Request Data

**Core idea:** Understand the combined request array

| [Previous: Inspect Server Request Data](051-inspect-server-request-data.md) | [All chapters](../README.md) | [Next: Handle Form Data with POST](053-handle-form-data-with-post.md) |
| --- | :---: | ---: |

## Understand the combined request array

`$_REQUEST` can contain data from GET, POST, and cookie sources, depending on PHP configuration. Because the same key may appear in more than one source, its origin and precedence can be unclear.

```php
<?php
$value = $_REQUEST["filter"] ?? "";
```

For new code, prefer `$_GET` or `$_POST` based on the expected request method. This makes the data source explicit and helps avoid accepting an unintended value from a cookie or another source.

## Validate and escape the value

Treat values as untrusted, even if they came from a form. Check that the value has the expected type, validate its allowed format, and escape it for the output context.

```php
$filter = $_GET["filter"] ?? "all";
if (!is_string($filter) || !in_array($filter, ["all", "open", "closed"], true)) {
    $filter = "all";
}
```

## Solved review questions

1. **Which sources can contribute to `$_REQUEST`?**

   Commonly GET, POST, and cookies, according to configuration.

2. **Why is a value in `$_REQUEST` ambiguous?**

   The same key may originate from different request sources.

3. **Which array should a page use for URL query input?**

   `$_GET`.

## Solved exercises

1. **Use a GET-only `category` parameter with a fallback.**

   `$category = $_GET["category"] ?? "all";`

2. **Is a value from `$_REQUEST` automatically safe for HTML output?**

   No. Validate and escape it.

3. **What is the more explicit alternative for a POST form field?**

   Read it from `$_POST`.

## Solved coding challenge

Accept only a known filter using the explicit GET source.

```php
<?php
$filter = $_GET["filter"] ?? "all";
$filters = ["all", "open", "closed"];
if (!is_string($filter) || !in_array($filter, $filters, true)) {
    $filter = "all";
}
echo "Selected filter: " . htmlspecialchars($filter, ENT_QUOTES, 'UTF-8');
```

| [Previous: Inspect Server Request Data](051-inspect-server-request-data.md) | [All chapters](../README.md) | [Next: Handle Form Data with POST](053-handle-form-data-with-post.md) |
| --- | :---: | ---: |


## References

- [$_REQUEST](https://www.php.net/manual/en/reserved.variables.request.php)
