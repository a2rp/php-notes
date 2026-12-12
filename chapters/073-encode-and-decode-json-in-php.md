# 073 - Encode and Decode JSON in PHP

**Course section:** Dates and reusable application building blocks

**Prerequisites:** Chapter 010 - Work with PHP Data Types and Chapter 058 - Validate Form Input on the Server

**Core idea:** JSON carries structured data between systems, and PHP's JSON functions convert between JSON text and PHP values.

| [Previous: Pass Functions as Callbacks](072-pass-functions-as-callbacks.md) | [All chapters](../README.md) | [Next: Handle Exceptions in PHP](074-handle-exceptions-in-php.md) |
| --- | :---: | ---: |

## Encode a PHP value as JSON

`json_encode` converts supported PHP values to a JSON string. Associative arrays encode as JSON objects, and indexed arrays encode as JSON arrays.

```php
<?php
$profile = [
    "name" => "Asha",
    "active" => true,
    "topics" => ["php", "json"],
];

$json = json_encode($profile, JSON_PRETTY_PRINT | JSON_THROW_ON_ERROR);
echo $json;
?>
```

The `JSON_THROW_ON_ERROR` flag makes encoding errors throw a `JsonException` rather than requiring a separate error-code check.

## Decode JSON into PHP values

By default, `json_decode` creates objects for JSON objects. Pass `true` as the second argument to decode JSON objects into associative arrays.

```php
<?php
$json = '{"name":"Asha","active":true,"topics":["php","json"]}';
$data = json_decode($json, true, 512, JSON_THROW_ON_ERROR);

echo $data["name"];
?>
```

The depth argument limits nested structures. Choose a reasonable limit for your data.

## Handle invalid JSON

```php
<?php
try {
    $data = json_decode($incomingJson, true, 512, JSON_THROW_ON_ERROR);
} catch (JsonException $exception) {
    http_response_code(400);
    echo "The request body is not valid JSON.";
}
?>
```

When accepting JSON from a request, also check the content type, request size, and expected structure. Valid JSON can still contain unexpected or invalid application values.

## Return a JSON response

Send the content type before output and encode the response data.

```php
<?php
header("Content-Type: application/json; charset=utf-8");

$response = [
    "ok" => true,
    "message" => "Profile saved",
];

echo json_encode($response, JSON_THROW_ON_ERROR);
?>
```

Do not print debug messages or HTML into a JSON response. Set an appropriate HTTP status code when reporting an error.

## Validate decoded values before using them

```php
<?php
$decoded = json_decode($json, true, 512, JSON_THROW_ON_ERROR);

if (!is_array($decoded)
    || !isset($decoded["name"])
    || !is_string($decoded["name"])) {
    throw new UnexpectedValueException("Expected a name string.");
}

$name = trim($decoded["name"]);
if ($name === "") {
    throw new UnexpectedValueException("Name cannot be blank.");
}
?>
```

Decoding only establishes that the text follows JSON syntax. It does not validate your application's schema or authorize a requested action.

## Solved review questions

1. **What does `json_encode` return?** A JSON string on success, or an error result/exception depending on the options used.
2. **How do you decode JSON objects as associative arrays?** Pass `true` as the second argument to `json_decode`.
3. **What does `JSON_THROW_ON_ERROR` do?** It asks JSON encoding or decoding to report errors by throwing `JsonException`.
4. **Does valid JSON guarantee valid application data?** No. Check types, required keys, lengths, allowed values, and authorization separately.

## Solved exercises

1. **Encode a list of three strings.**

```php
$json = json_encode(["red", "green", "blue"], JSON_THROW_ON_ERROR);
```

2. **Decode a JSON object as a PHP array.**

```php
$value = json_decode($json, true, 512, JSON_THROW_ON_ERROR);
```

3. **Name one response header for JSON.** `Content-Type: application/json; charset=utf-8`.

## Solved coding challenge: task JSON endpoint

Decode a request body, validate a task title, and return a JSON response. In a real endpoint, also enforce an HTTP method, request size, authentication, and CSRF policy as appropriate.

```php
<?php
header("Content-Type: application/json; charset=utf-8");

try {
    $body = file_get_contents("php://input");
    if ($body === false || strlen($body) > 16_384) {
        throw new UnexpectedValueException("Request body is unavailable or too large.");
    }

    $input = json_decode($body, true, 32, JSON_THROW_ON_ERROR);
    if (!is_array($input) || !isset($input["title"]) || !is_string($input["title"])) {
        throw new UnexpectedValueException("A title string is required.");
    }

    $title = trim($input["title"]);
    if ($title === "" || mb_strlen($title) > 120) {
        throw new UnexpectedValueException("Title must be 1 to 120 characters.");
    }

    echo json_encode(["ok" => true, "title" => $title], JSON_THROW_ON_ERROR);
} catch (JsonException | UnexpectedValueException $exception) {
    http_response_code(400);
    echo json_encode(["ok" => false, "error" => $exception->getMessage()], JSON_THROW_ON_ERROR);
}
?>
```

| [Previous: Pass Functions as Callbacks](072-pass-functions-as-callbacks.md) | [All chapters](../README.md) | [Next: Handle Exceptions in PHP](074-handle-exceptions-in-php.md) |
| --- | :---: | ---: |

## References

- [JSON functions](https://www.php.net/manual/en/book.json.php)
