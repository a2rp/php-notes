# 109 - Handle AJAX Requests with PHP

**Course section:** PHP and AJAX

**Prerequisites:** Chapter 108 - Send Asynchronous Browser Requests

**Core idea:** A PHP endpoint reads an HTTP request, validates its method and input, performs the requested work, and returns a clear response with the right status and content type.

| [Previous: Send Asynchronous Browser Requests](108-send-asynchronous-browser-requests.md) | [All chapters](../README.md) | [Next: Load Database Results without Reloading](110-load-database-results-without-reloading.md) |
| --- | :---: | ---: |

## Return consistent JSON responses

An endpoint should make success and failure easy for JavaScript to recognize. Use an HTTP status code as well as a response body.

```php
<?php
function sendJson(array $payload, int $status = 200): never
{
    http_response_code($status);
    header("Content-Type: application/json; charset=utf-8");
    echo json_encode($payload, JSON_THROW_ON_ERROR | JSON_UNESCAPED_UNICODE);
    exit;
}

if ($_SERVER["REQUEST_METHOD"] !== "GET") {
    header("Allow: GET");
    sendJson(["error" => "Use a GET request."], 405);
}

sendJson(["message" => "The PHP endpoint handled your request."]);
?>
```

The `never` return type is available in PHP 8.1 and later. If supporting an earlier PHP version, remove the return type.

## Read and validate query parameters

```php
<?php
$query = trim($_GET["q"] ?? "");

if ($query === "") {
    sendJson(["error" => "Enter a search term."], 400);
}
if (mb_strlen($query) > 80) {
    sendJson(["error" => "Search terms must be 80 characters or fewer."], 422);
}

sendJson(["query" => $query]);
?>
```

Client-side checks improve the experience, but the server must validate again because requests can be sent without the page's JavaScript.

## Read a JSON request body

For a POST request with a JSON body, read `php://input`, decode the JSON, validate the expected fields, then respond with JSON.

```php
<?php
if ($_SERVER["REQUEST_METHOD"] !== "POST") {
    header("Allow: POST");
    sendJson(["error" => "Use a POST request."], 405);
}

try {
    $input = json_decode(
        file_get_contents("php://input"),
        true,
        512,
        JSON_THROW_ON_ERROR
    );
} catch (JsonException $error) {
    sendJson(["error" => "The request body must contain valid JSON."], 400);
}

if (!is_array($input) || !isset($input["name"]) || !is_string($input["name"])) {
    sendJson(["error" => "A name string is required."], 422);
}
?>
```

For state-changing requests, also authenticate and authorize the user, validate a CSRF token when cookie-based sessions are used, and apply domain rules before writing data.

## Use Fetch to send JSON

```js
const response = await fetch("/api/profile.php", {
  method: "POST",
  headers: {
    "Content-Type": "application/json",
    Accept: "application/json",
  },
  body: JSON.stringify({ name: "Asha" }),
});

const result = await response.json();
if (!response.ok) {
  throw new Error(result.error ?? "The request failed.");
}
```

## Solved review questions

1. **Where does a GET query parameter appear in PHP?** In `$_GET`.
2. **Where can PHP read a JSON POST body?** From `php://input`.
3. **Why return 405 for the wrong method?** It tells the client that this endpoint does not accept that HTTP method.
4. **Can JavaScript validation replace PHP validation?** No. Clients can be bypassed.
5. **What protects a cookie-authenticated write endpoint from cross-site request forgery?** A verified CSRF token, along with suitable cookie settings and authorization.

## Solved exercises

1. **A required search term is missing.** Return a 400 or 422 response with a short JSON error.
2. **Malformed JSON reaches the endpoint.** Catch `JsonException` and respond with status 400.
3. **A client sends GET to a POST-only endpoint.** Return 405 and include `Allow: POST`.

## Solved coding challenge: greet a validated name

```php
<?php
header("Content-Type: application/json; charset=utf-8");

if ($_SERVER["REQUEST_METHOD"] !== "GET") {
    http_response_code(405);
    header("Allow: GET");
    echo json_encode(["error" => "Use GET."], JSON_THROW_ON_ERROR);
    exit;
}

$name = trim($_GET["name"] ?? "");
if ($name === "" || mb_strlen($name) > 60) {
    http_response_code(422);
    echo json_encode(["error" => "Provide a name up to 60 characters."], JSON_THROW_ON_ERROR);
    exit;
}

echo json_encode(
    ["message" => "Hello, " . $name . "!"],
    JSON_THROW_ON_ERROR | JSON_UNESCAPED_UNICODE
);
?>
```

The browser should still place `message` into the page with `textContent`, not `innerHTML`.

| [Previous: Send Asynchronous Browser Requests](108-send-asynchronous-browser-requests.md) | [All chapters](../README.md) | [Next: Load Database Results without Reloading](110-load-database-results-without-reloading.md) |
| --- | :---: | ---: |

## References

- [Handling external variables](https://www.php.net/manual/en/language.variables.external.php)
