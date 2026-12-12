# 051 - Inspect Server Request Data

**Course section:** PHP superglobals and web requests

**Prerequisites:** Chapter 050 - Read Global Data with $GLOBALS

**Core idea:** Read server and request metadata

| [Previous: Read Global Data with $GLOBALS](050-read-global-data-with-globals.md) | [All chapters](../README.md) | [Next: Read Input from $_REQUEST](052-read-input-from-request.md) |
| --- | :---: | ---: |

## Read server and request metadata

`$_SERVER` contains information about the current request and server environment. Common entries include `REQUEST_METHOD`, `SCRIPT_NAME`, `SERVER_PROTOCOL`, and headers represented with keys such as `HTTP_USER_AGENT`.

```php
<?php
$method = $_SERVER["REQUEST_METHOD"] ?? "unknown";
$script = $_SERVER["SCRIPT_NAME"] ?? "";
echo "Method: " . htmlspecialchars($method, ENT_QUOTES, 'UTF-8') . PHP_EOL;
echo "Script: " . htmlspecialchars($script, ENT_QUOTES, 'UTF-8');
```

Entries vary by server setup and request. Check before reading them. Some values, especially client headers and host information, may come from the request and can be forged. Do not treat them as authentication proof.

## Use request method intentionally

A page can branch on `REQUEST_METHOD`, commonly `GET` or `POST`. Use the method to decide how to process the request, then validate the actual input separately.

## Solved review questions

1. **Where can you read the HTTP request method?**

   `$_SERVER["REQUEST_METHOD"]`, if provided by the server.

2. **Is the user-agent header reliable identity data?**

   No. A client can supply or change it.

3. **Why use a fallback when reading a server key?**

   Keys can be absent or vary with server configuration.

## Solved exercises

1. **Read the script name with an empty fallback.**

   `$script = $_SERVER["SCRIPT_NAME"] ?? "";`

2. **Check whether a request is POST.**

   `($_SERVER["REQUEST_METHOD"] ?? "") === "POST"`.

3. **Should a host header be trusted to build a security-sensitive URL?**

   No. Validate against configured allowed hosts.

## Solved coding challenge

Display the request method safely and handle an unknown method.

```php
<?php
$method = $_SERVER["REQUEST_METHOD"] ?? "unknown";
$allowed = ["GET", "POST"];
if (!in_array($method, $allowed, true)) {
    $method = "unknown";
}
echo htmlspecialchars($method, ENT_QUOTES, 'UTF-8');
```

| [Previous: Read Global Data with $GLOBALS](050-read-global-data-with-globals.md) | [All chapters](../README.md) | [Next: Read Input from $_REQUEST](052-read-input-from-request.md) |
| --- | :---: | ---: |


## References

- [$_SERVER](https://www.php.net/manual/en/reserved.variables.server.php)
