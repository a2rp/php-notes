# 070 - Filter and Validate PHP Input

**Course section:** Dates and reusable application building blocks

**Prerequisites:** Chapter 058 - Validate Form Input on the Server

**Core idea:** PHP filters can validate whether a value fits a type or sanitize selected characters, but validation is usually the right choice when deciding whether to accept input.

| [Previous: Keep User State with PHP Sessions](069-keep-user-state-with-php-sessions.md) | [All chapters](../README.md) | [Next: Apply Advanced PHP Filters](071-apply-advanced-php-filters.md) |
| --- | :---: | ---: |

## Validate a value with `filter_var`

`filter_var` applies a filter to a value. Validation returns the value when it passes and `false` when it fails.

```php
<?php
$rawEmail = $_POST["email"] ?? "";
$email = is_string($rawEmail) ? trim($rawEmail) : "";
$validatedEmail = filter_var($email, FILTER_VALIDATE_EMAIL);

if ($validatedEmail === false) {
    echo "Enter a valid email address.";
} else {
    echo "Email format looks valid.";
}
?>
```

Validation checks the format expected by the filter. It does not establish that an email account exists or that a URL is trustworthy.

## Validate an integer and set a range

```php
<?php
$rawAge = $_POST["age"] ?? "";
$age = is_string($rawAge) ? $rawAge : "";
$validatedAge = filter_var($age, FILTER_VALIDATE_INT, [
    "options" => ["min_range" => 13, "max_range" => 120],
]);

if ($validatedAge === false) {
    echo "Enter a whole number from 13 to 120.";
} else {
    echo "Accepted age: " . $validatedAge;
}
?>
```

Compare validation results strictly with `false`. Some valid values, including integer zero, can be false-like in a loose condition.

## Validate a URL

```php
<?php
$rawUrl = $_POST["website"] ?? "";
$url = is_string($rawUrl) ? trim($rawUrl) : "";
$validUrl = filter_var($url, FILTER_VALIDATE_URL);

if ($validUrl === false) {
    echo "Enter a complete URL.";
}
?>
```

URL validation is about syntax. An application may need additional rules, such as allowing only HTTPS, and must use separate protections before fetching a user-supplied address from the server.

## Understand sanitizing filters

Sanitizing filters transform a value, often by removing characters that do not fit a filter's rules. That can be useful for a narrowly defined format, but it can also silently change user input.

```php
<?php
$rawEmail = "  reader+php@example.com  ";
$cleaned = filter_var(trim($rawEmail), FILTER_SANITIZE_EMAIL);
$valid = filter_var($cleaned, FILTER_VALIDATE_EMAIL);
?>
```

Do not treat sanitization as proof that a value is valid. Validate the final value against the rule your application requires. For HTML output, use `htmlspecialchars` at the output point rather than trying to pre-sanitize text for every possible context.

## Read a query parameter with `filter_input`

`filter_input` reads a value from an external input source such as `INPUT_GET` or `INPUT_POST` and applies a filter.

```php
<?php
$page = filter_input(INPUT_GET, "page", FILTER_VALIDATE_INT, [
    "options" => ["min_range" => 1, "max_range" => 50],
]);

if ($page === false || $page === null) {
    $page = 1;
}
?>
```

The result can be `false` for a value that fails validation and `null` when the variable is absent. `filter_input` reads the original external input, which differs from filtering a value after application code has already changed `$_GET` or `$_POST`.

## Solved review questions

1. **What does a validation filter return when a value fails?** Usually `false`; check the filter's documented return values.
2. **Why compare with `=== false`?** Loose checks can confuse a valid false-like value, such as zero, with a failed validation.
3. **Does a sanitizing filter prove a value is acceptable?** No. It transforms data; validation checks whether the result meets a rule.
4. **Why escape with `htmlspecialchars` when displaying text?** It encodes HTML-special characters for that output context.

## Solved exercises

1. **Accept only whole numbers from 1 through 20.**

```php
$value = filter_var($raw, FILTER_VALIDATE_INT, [
    "options" => ["min_range" => 1, "max_range" => 20],
]);
```

2. **Validate an address after trimming it.**

```php
$email = trim($rawEmail);
$valid = filter_var($email, FILTER_VALIDATE_EMAIL) !== false;
```

3. **Why can trimming and validating differ from sanitizing?** Trimming removes surrounding whitespace; validation decides accept/reject; sanitizing may remove or transform other characters too.

## Solved coding challenge: safe page number

Read a page number from the query string, accept only 1 through 20, and use page 1 as the fallback.

```php
<?php
$rawPage = $_GET["page"] ?? null;
$page = is_string($rawPage)
    ? filter_var($rawPage, FILTER_VALIDATE_INT, [
        "options" => ["min_range" => 1, "max_range" => 20],
    ])
    : false;

if ($page === false) {
    $page = 1;
}

echo "Showing page " . $page;
?>
```

| [Previous: Keep User State with PHP Sessions](069-keep-user-state-with-php-sessions.md) | [All chapters](../README.md) | [Next: Apply Advanced PHP Filters](071-apply-advanced-php-filters.md) |
| --- | :---: | ---: |

## References

- [Filter functions](https://www.php.net/manual/en/book.filter.php)
