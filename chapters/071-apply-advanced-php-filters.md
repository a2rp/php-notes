# 071 - Apply Advanced PHP Filters

**Course section:** Dates and reusable application building blocks

**Prerequisites:** Chapter 070 - Filter and Validate PHP Input

**Core idea:** PHP can apply a set of filters to several fields at once, but each field still needs rules that match the application's meaning.

| [Previous: Filter and Validate PHP Input](070-filter-and-validate-php-input.md) | [All chapters](../README.md) | [Next: Pass Functions as Callbacks](072-pass-functions-as-callbacks.md) |
| --- | :---: | ---: |

## Validate several fields with `filter_var_array`

Define one filter specification per expected key. Use validation filters where the application needs an accept-or-reject result.

```php
<?php
$input = [
    "email" => "learner@example.com",
    "age" => "22",
    "website" => "https://example.com",
];

$rules = [
    "email" => FILTER_VALIDATE_EMAIL,
    "age" => [
        "filter" => FILTER_VALIDATE_INT,
        "options" => ["min_range" => 13, "max_range" => 120],
    ],
    "website" => FILTER_VALIDATE_URL,
];

$validated = filter_var_array($input, $rules);
?>
```

Inspect each result for failure before using it:

```php
<?php
if ($validated["email"] === false) {
    $errors[] = "Email format is invalid.";
}
if ($validated["age"] === false) {
    $errors[] = "Age must be from 13 to 120.";
}
if ($validated["website"] === false) {
    $errors[] = "Website URL is invalid.";
}
?>
```

Missing keys can produce `null` values depending on the filter options and `add_empty` behavior. Decide whether each field is required, and handle missing values separately from invalid values.

## Filter external request fields together

`filter_input_array` applies a filter definition to values from a request source such as `INPUT_POST`.

```php
<?php
$rules = [
    "age" => [
        "filter" => FILTER_VALIDATE_INT,
        "options" => ["min_range" => 1, "max_range" => 120],
    ],
    "email" => FILTER_VALIDATE_EMAIL,
];

$filtered = filter_input_array(INPUT_POST, $rules);
?>
```

It reads the original external request values. Check for `null` when the source or variable is unavailable, and check individual values for `false` when validation fails.

## Require arrays for multi-value fields

Checkbox groups often submit arrays. Validate each member rather than treating the array as one string.

```php
<?php
$rawTopics = $_POST["topics"] ?? [];
$allowedTopics = ["php", "html", "sql"];
$selectedTopics = [];

if (!is_array($rawTopics)) {
    $errors[] = "Choose topics using the form controls.";
} else {
    foreach ($rawTopics as $topic) {
        if (is_string($topic) && in_array($topic, $allowedTopics, true)) {
            $selectedTopics[] = $topic;
        }
    }
}
?>
```

An allowlist is usually clearer for a small set of permitted choices. PHP filters support array-related flags for specific cases, but no flag replaces checking allowed values.

## Use a callback filter for a custom transformation

`FILTER_CALLBACK` runs a callback that you supply. It can perform a specific transformation, but it does not automatically validate the result.

```php
<?php
$trimmed = filter_var("  project note  ", FILTER_CALLBACK, [
    "options" => "trim",
]);
echo $trimmed; // project note
?>
```

If you use a callback to normalize a value, validate the normalized result afterward:

```php
<?php
$slug = filter_var("  PHP Basics!  ", FILTER_CALLBACK, [
    "options" => static fn (string $value): string => strtolower(trim($value)),
]);

if (!preg_match("/^[a-z0-9 -]+$/", $slug)) {
    $errors[] = "Slug contains unsupported characters.";
}
?>
```

For context-specific output, still escape at the point where the value is displayed.

## Solved review questions

1. **What does `filter_var_array` simplify?** Applying a set of filter definitions to matching keys in an input array.
2. **Can a single filter array express all business rules?** No. Required fields, allowed choices, relationships between fields, and application-specific rules may need explicit checks.
3. **What does `FILTER_CALLBACK` guarantee?** Only that the specified callback is invoked; your code decides whether the result is valid.
4. **Why distinguish `null` and `false` results?** They can represent missing input and failed validation respectively, so the right error depends on which occurred.

## Solved exercises

1. **Validate an integer score between 0 and 100 in an array.**

```php
$rules = ["score" => [
    "filter" => FILTER_VALIDATE_INT,
    "options" => ["min_range" => 0, "max_range" => 100],
]];
```

2. **Why check every submitted topic against an allowlist?** The browser's checkbox options can be changed by the requester.

3. **Trim a string with a callback and then validate it.** Use `FILTER_CALLBACK` with `trim`, then apply the relevant validation rule to the returned string.

## Solved coding challenge: validate a workshop request

Validate name, email, and attendee count. Use `filter_var_array` for field rules, then handle missing required fields and safe output explicitly.

```php
<?php
$raw = [
    "name" => $_POST["name"] ?? null,
    "email" => $_POST["email"] ?? null,
    "attendees" => $_POST["attendees"] ?? null,
];
$normalized = [
    "name" => is_string($raw["name"]) ? trim($raw["name"]) : "",
    "email" => is_string($raw["email"]) ? trim($raw["email"]) : "",
    "attendees" => is_string($raw["attendees"]) ? $raw["attendees"] : "",
];
$validated = filter_var_array($normalized, [
    "email" => FILTER_VALIDATE_EMAIL,
    "attendees" => [
        "filter" => FILTER_VALIDATE_INT,
        "options" => ["min_range" => 1, "max_range" => 8],
    ],
]);
$errors = [];

if ($normalized["name"] === "") $errors[] = "Name is required.";
if ($validated["email"] === false) $errors[] = "Enter a valid email.";
if ($validated["attendees"] === false) $errors[] = "Choose 1 to 8 attendees.";

$safeName = htmlspecialchars($normalized["name"], ENT_QUOTES, "UTF-8");
?>
<?php foreach ($errors as $error): ?>
    <p role="alert"><?= htmlspecialchars($error, ENT_QUOTES, "UTF-8") ?></p>
<?php endforeach; ?>
<?php if ($errors === []): ?>
    <p>Request checked for <?= $safeName ?>.</p>
<?php endif; ?>
```

| [Previous: Filter and Validate PHP Input](070-filter-and-validate-php-input.md) | [All chapters](../README.md) | [Next: Pass Functions as Callbacks](072-pass-functions-as-callbacks.md) |
| --- | :---: | ---: |

## References

- [Filter extension](https://www.php.net/manual/en/book.filter.php)
