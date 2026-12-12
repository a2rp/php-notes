# 054 - Read URL Query Data with GET

**Course section:** PHP superglobals and web requests

**Prerequisites:** Chapter 053 - Handle Form Data with POST

**Core idea:** Read query parameters from a URL

| [Previous: Handle Form Data with POST](053-handle-form-data-with-post.md) | [All chapters](../README.md) | [Next: Match Text with Regular Expressions](055-match-text-with-regular-expressions.md) |
| --- | :---: | ---: |

## Read query parameters from a URL

A GET request can carry named query parameters after a question mark. PHP exposes them in `$_GET`.

```text
/search.php?q=php&page=2
```

```php
<?php
$query = $_GET["q"] ?? "";
$page = $_GET["page"] ?? "1";
```

Query values are strings or arrays depending on the request shape. Validate types and allowed ranges. Use GET for retrieval and shareable filters, not for sensitive data or state-changing actions.

## Encode query values when building links

Use `http_build_query` to create a properly encoded query string from an array. Escape the final URL appropriately when placing it in an HTML attribute.

```php
$params = ["q" => "php basics", "page" => 2];
$queryString = http_build_query($params);
```

GET URLs can appear in browser history, server logs, and referrer data. Do not place passwords or private tokens in query strings.

## Solved review questions

1. **Which PHP superglobal contains query parameters?**

   `$_GET`.

2. **What does `http_build_query` do?**

   It encodes an array of parameters into a query string.

3. **Why should sensitive data not be placed in a URL?**

   URLs can be stored in history, logs, and referrer information.

## Solved exercises

1. **Read a `page` query value with default `1`.**

   `$page = $_GET["page"] ?? "1";`

2. **Build a query string for `q = "php basics"`.**

   Use `http_build_query(["q" => "php basics"])`.

3. **Should a GET link delete an account?**

   No. State-changing actions need an appropriate protected method and authorization.

## Solved coding challenge

Read a page number, accept only a positive integer, and safely show it.

```php
<?php
$rawPage = $_GET["page"] ?? "1";
$page = filter_var($rawPage, FILTER_VALIDATE_INT, [
    "options" => ["min_range" => 1],
]);
if ($page === false) {
    $page = 1;
}
echo "Page " . $page;
```

| [Previous: Handle Form Data with POST](053-handle-form-data-with-post.md) | [All chapters](../README.md) | [Next: Match Text with Regular Expressions](055-match-text-with-regular-expressions.md) |
| --- | :---: | ---: |


## References

- [$_GET](https://www.php.net/manual/en/reserved.variables.get.php)
