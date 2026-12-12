# 121 - Build a REST API with PHP

**Course section:** Modern PHP and application development

**Prerequisites:** Chapter 073 - Encode and Decode JSON in PHP, Chapter 109 - Handle AJAX Requests with PHP, Chapter 120 - Work with PDO and Reliable Database Transactions

**Core idea:** A JSON API exposes resources over HTTP. It should use clear routes, appropriate methods and status codes, validate request data, and return consistent JSON responses.

| [Previous: Work with PDO and Reliable Database Transactions](120-work-with-pdo-and-database-transactions.md) | [All chapters](../README.md) | [Next: Structure a PHP Application](122-structure-a-php-application.md) |
| --- | :---: | ---: |

## Think in resources and HTTP methods

A route identifies a resource. For a books collection, common operations are:

| Request | Purpose | Typical success status |
| --- | --- | --- |
| `GET /api/books` | List books | `200 OK` |
| `GET /api/books/12` | Read one book | `200 OK` |
| `POST /api/books` | Create a book | `201 Created` |
| `PATCH /api/books/12` | Change selected fields | `200 OK` or `204 No Content` |
| `DELETE /api/books/12` | Remove a book | `204 No Content` |

These are conventions. Choose behavior and document it consistently. Do not change server state through a `GET` request.

## Read the request method and path

A small learning endpoint can route requests with a `switch`. A larger application should use a router so route matching and parameter parsing are not repeated across files:

```php
<?php
$method = $_SERVER["REQUEST_METHOD"] ?? "GET";
$path = parse_url($_SERVER["REQUEST_URI"] ?? "/", PHP_URL_PATH);

if ($method === "GET" && $path === "/api/books") {
    // List books.
} elseif ($method === "POST" && $path === "/api/books") {
    // Create a book.
} else {
    http_response_code(404);
    echo "Not found";
}
```

In production, account for a base path, URL decoding, trailing slashes, and route parameters. Never use a request path to include an arbitrary file.

## Return JSON with the right status

Create a response helper so every endpoint uses the same encoding flags and content type:

```php
<?php
function sendJson(int $status, array $payload): never
{
    http_response_code($status);
    header("Content-Type: application/json; charset=utf-8");
    echo json_encode($payload, JSON_THROW_ON_ERROR | JSON_UNESCAPED_UNICODE);
    exit;
}

sendJson(200, ["data" => ["id" => 12, "title" => "Cloud Garden"]]);
```

Use a consistent response shape, such as `{"data": ...}` for success and `{"error": {"code": ..., "message": ...}}` for errors. Do not expose stack traces, SQL, or filesystem paths in an API response.

## Parse and validate a JSON request body

For a JSON `POST`, read `php://input`, decode it, check the shape, and validate each field:

```php
<?php
$contentType = $_SERVER["CONTENT_TYPE"] ?? "";
if (!str_starts_with(strtolower($contentType), "application/json")) {
    sendJson(415, ["error" => ["code" => "unsupported_media_type", "message" => "Send JSON."]]);
}

try {
    $input = json_decode(file_get_contents("php://input"), true, 512, JSON_THROW_ON_ERROR);
} catch (JsonException) {
    sendJson(400, ["error" => ["code" => "invalid_json", "message" => "The request body is not valid JSON."]]);
}

if (!is_array($input)) {
    sendJson(400, ["error" => ["code" => "invalid_body", "message" => "Send a JSON object."]]);
}

$title = $input["title"] ?? null;
$pages = filter_var($input["pages"] ?? null, FILTER_VALIDATE_INT);
if (!is_string($title) || trim($title) === "" || strlen($title) > 180
    || $pages === false || $pages < 1) {
    sendJson(422, ["error" => ["code" => "validation_failed", "message" => "Provide a title and positive page count."]]);
}
```

`400` means the request could not be parsed, `415` means the media type is unsupported, and `422` is a common choice for well-formed content that fails validation. Pick a clear policy and use it consistently.

## Create a resource safely

After validation and authorization, save values with a prepared PDO statement and return the created representation:

```php
<?php
$statement = $pdo->prepare(
    "INSERT INTO books (title, page_count) VALUES (:title, :pages)"
);
$statement->execute([
    "title" => trim($title),
    "pages" => $pages,
]);
$id = (int) $pdo->lastInsertId();

sendJson(201, ["data" => [
    "id" => $id,
    "title" => trim($title),
    "pages" => $pages,
]]);
```

For a created resource, an API may also include a `Location` header pointing to its URL. Authentication and authorization should run before a protected write.

## Handle errors and pagination deliberately

Use status codes that describe the outcome: `401` when authentication is missing or invalid, `403` when an authenticated user lacks permission, `404` when a resource is not found, and `500` for an unexpected server failure. Log technical details privately and return a safe error object.

For list endpoints, accept bounded pagination values. Clamp or reject invalid values, and use prepared placeholders for limits where supported by the driver. Return metadata that helps clients request another page:

```json
{
  "data": [],
  "meta": { "page": 1, "perPage": 20, "total": 73 }
}
```

Do not allow an unbounded request to return the entire database table.

## Test API behavior

Test the route method, status code, response content type, JSON shape, validation failures, permission checks, and database effects. Test a missing resource and malformed JSON as well as the success case. Use a dedicated test database or a controlled fake repository.

## Solved review questions

1. **Should a `GET` route update a record?** No. Use a state-changing method such as `POST`, `PATCH`, or `DELETE`.
2. **What is a typical status when a resource is created?** `201 Created`.
3. **Where should a JSON API read a JSON body from?** `php://input`, then decode and validate it.
4. **Does valid JSON guarantee valid application data?** No. Validate its fields, types, lengths, and allowed values.
5. **Should an API send SQL error text to a client?** No. Log details privately and return a safe error response.

## Solved exercises

1. **Return a book list as JSON.** Send status 200, set the JSON content type, and encode a consistent payload such as `{"data": $books}`.
2. **A body contains malformed JSON.** Return a client error such as 400 with a generic `invalid_json` error.
3. **A title is missing from a valid JSON object.** Return a validation response such as 422 and do not write to the database.
4. **A request creates a record.** Use `POST`, validate and authorize it, save using PDO prepared parameters, and return 201 with the new record.
5. **An endpoint lists thousands of rows.** Add bounded pagination and return page metadata.

## Solved coding challenge: build a small books collection endpoint

The following endpoint shows method routing, JSON decoding, validation, prepared insertion, and a JSON response. It assumes `$pdo` is created by a shared bootstrap file:

```php
<?php
require dirname(__DIR__, 2) . "/bootstrap.php";

function sendJson(int $status, array $payload): never
{
    http_response_code($status);
    header("Content-Type: application/json; charset=utf-8");
    echo json_encode($payload, JSON_THROW_ON_ERROR | JSON_UNESCAPED_UNICODE);
    exit;
}

$method = $_SERVER["REQUEST_METHOD"] ?? "GET";
$path = parse_url($_SERVER["REQUEST_URI"] ?? "/", PHP_URL_PATH);

if ($path !== "/api/books") {
    sendJson(404, ["error" => ["code" => "not_found", "message" => "Route not found."]]);
}

if ($method === "GET") {
    $statement = $pdo->query("SELECT id, title, page_count FROM books ORDER BY id DESC LIMIT 50");
    sendJson(200, ["data" => $statement->fetchAll(), "meta" => ["limit" => 50]]);
}

if ($method === "POST") {
    try {
        $input = json_decode(file_get_contents("php://input"), true, 512, JSON_THROW_ON_ERROR);
    } catch (JsonException) {
        sendJson(400, ["error" => ["code" => "invalid_json", "message" => "Send a valid JSON body."]]);
    }

    if (!is_array($input)) {
        sendJson(400, ["error" => ["code" => "invalid_body", "message" => "Send a JSON object."]]);
    }

    $title = $input["title"] ?? null;
    $pages = filter_var($input["pages"] ?? null, FILTER_VALIDATE_INT);
    if (!is_string($title) || trim($title) === "" || strlen($title) > 180
        || $pages === false || $pages < 1) {
        sendJson(422, ["error" => ["code" => "validation_failed", "message" => "Provide a title and positive page count."]]);
    }

    $title = trim($title);
    $insert = $pdo->prepare("INSERT INTO books (title, page_count) VALUES (:title, :pages)");
    $insert->execute(["title" => $title, "pages" => $pages]);
    sendJson(201, ["data" => [
        "id" => (int) $pdo->lastInsertId(),
        "title" => $title,
        "pages" => $pages,
    ]]);
}

header("Allow: GET, POST");
sendJson(405, ["error" => ["code" => "method_not_allowed", "message" => "Use GET or POST."]]);
```

The endpoint bounds list results, validates data before insertion, uses prepared values, and responds with JSON. A real endpoint must also authenticate and authorize protected operations, apply rate limits where appropriate, and use centralized error handling.

| [Previous: Work with PDO and Reliable Database Transactions](120-work-with-pdo-and-database-transactions.md) | [All chapters](../README.md) | [Next: Structure a PHP Application](122-structure-a-php-application.md) |
| --- | :---: | ---: |

## References

- [OWASP REST Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/REST_Security_Cheat_Sheet.html)
