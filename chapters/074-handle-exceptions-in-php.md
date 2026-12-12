# 074 - Handle Exceptions in PHP

**Course section:** Dates and reusable application building blocks

**Prerequisites:** Chapter 037 - Create Reusable PHP Functions and Chapter 073 - Encode and Decode JSON in PHP

**Core idea:** Exceptions let code report an exceptional failure and pass control to a handler that can recover, respond clearly, or stop safely.

| [Previous: Encode and Decode JSON in PHP](073-encode-and-decode-json-in-php.md) | [All chapters](../README.md) | [Next: Model Real Things as PHP Objects](075-model-real-things-as-php-objects.md) |
| --- | :---: | ---: |

## Throw and catch an exception

Use `throw` when an operation cannot continue under its current conditions. A matching `catch` block handles the exception.

```php
<?php
function divide(float $numerator, float $denominator): float
{
    if ($denominator === 0.0) {
        throw new InvalidArgumentException("The denominator cannot be zero.");
    }

    return $numerator / $denominator;
}

try {
    echo divide(12, 0);
} catch (InvalidArgumentException $exception) {
    echo "Please enter a non-zero denominator.";
}
?>
```

PHP's built-in exception classes include `InvalidArgumentException`, `RuntimeException`, `UnexpectedValueException`, and `JsonException`. Choose a type that describes the problem, or create an application-specific exception when it improves clarity.

## Catch more than one exception type

Catch specific exceptions when different failures need different responses. Multiple types can share one handler when the response is the same.

```php
<?php
try {
    $data = json_decode($json, true, 512, JSON_THROW_ON_ERROR);
    if (!is_array($data)) {
        throw new UnexpectedValueException("Expected a JSON object.");
    }
} catch (JsonException | UnexpectedValueException $exception) {
    echo "The supplied data could not be processed.";
}
?>
```

Avoid showing internal exception details to visitors. They may include paths, SQL details, or other implementation information. Log useful details privately and return a safe message.

## Use `finally` for cleanup

The `finally` block runs after the `try` or `catch`, whether or not an exception was thrown. It is useful for cleanup such as closing a resource.

```php
<?php
$handle = fopen(__DIR__ . "/data/records.txt", "r");
if ($handle === false) {
    throw new RuntimeException("Could not open records.");
}

try {
    $firstLine = fgets($handle);
    if ($firstLine === false) {
        throw new UnexpectedValueException("The file is empty.");
    }
} finally {
    fclose($handle);
}
?>
```

For resources that support it, `try`-with-resources patterns can also help. PHP objects can implement `__destruct`, but explicit `finally` cleanup makes the intent visible.

## Create a small custom exception

```php
<?php
class InsufficientCreditException extends RuntimeException
{
}

function spendCredits(int $balance, int $amount): int
{
    if ($amount < 1) {
        throw new InvalidArgumentException("Amount must be positive.");
    }
    if ($amount > $balance) {
        throw new InsufficientCreditException("Not enough credits.");
    }

    return $balance - $amount;
}
?>
```

Then handle a domain-specific condition separately:

```php
<?php
try {
    $remaining = spendCredits(4, 7);
} catch (InsufficientCreditException $exception) {
    echo "Add credits before continuing.";
} catch (InvalidArgumentException $exception) {
    echo "Check the requested amount.";
}
?>
```

## Understand exceptions and errors

Exceptions are throwable objects that application code can throw and catch. PHP also reports errors for programming and runtime problems. The `Throwable` interface is a common parent for both `Exception` and PHP `Error` objects, but catching every `Throwable` can hide defects. Catch the specific failures you can handle, and let unexpected programming faults reach your error logging and monitoring.

## Solved review questions

1. **What does `throw` do?** It raises an exception and transfers control to a matching handler up the call stack.
2. **When does `finally` run?** After the `try` or `catch` flow, including when an exception is thrown, unless execution is terminated abruptly.
3. **Should raw exception messages be shown to visitors?** Usually no. Log details privately and display a safe message.
4. **Why catch a specific exception type?** It makes the recovery behavior precise and avoids hiding unrelated failures.

## Solved exercises

1. **Throw when a quantity is less than one.**

```php
if ($quantity < 1) {
    throw new InvalidArgumentException("Quantity must be positive.");
}
```

2. **Catch a missing-file runtime problem.**

```php
try {
    // Perform the operation that can fail.
} catch (RuntimeException $exception) {
    // Log details and show a safe recovery message.
}
```

3. **Name a cleanup operation suitable for `finally`.** Closing an opened file handle, releasing a lock, or cleaning up a temporary resource.

## Solved coding challenge: safe JSON request handling

Decode and check a JSON request, returning a safe JSON error response to the client and logging internal details on the server.

```php
<?php
header("Content-Type: application/json; charset=utf-8");

try {
    $body = file_get_contents("php://input");
    if ($body === false || $body === "") {
        throw new UnexpectedValueException("Request body is empty.");
    }

    $payload = json_decode($body, true, 32, JSON_THROW_ON_ERROR);
    if (!is_array($payload) || !isset($payload["action"]) || !is_string($payload["action"])) {
        throw new UnexpectedValueException("Expected an action string.");
    }

    if (!in_array($payload["action"], ["preview", "save"], true)) {
        throw new InvalidArgumentException("Unsupported action.");
    }

    echo json_encode(["ok" => true, "action" => $payload["action"]], JSON_THROW_ON_ERROR);
} catch (JsonException | UnexpectedValueException | InvalidArgumentException $exception) {
    error_log($exception->__toString());
    http_response_code(400);
    echo json_encode([
        "ok" => false,
        "error" => "The request could not be processed.",
    ], JSON_THROW_ON_ERROR);
}
?>
```

The client receives a generic error while server logs retain debugging information. A production endpoint must also authenticate the requester and authorize the requested action.

| [Previous: Encode and Decode JSON in PHP](073-encode-and-decode-json-in-php.md) | [All chapters](../README.md) | [Next: Model Real Things as PHP Objects](075-model-real-things-as-php-objects.md) |
| --- | :---: | ---: |

## References

- [Exceptions](https://www.php.net/manual/en/language.exceptions.php)
