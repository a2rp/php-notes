# 115 - Navigate the PHP Function Reference

**Course section:** PHP references

**Prerequisites:** Chapter 114 - Practice PHP with Complete Examples

**Core idea:** PHP has built-in functions for common tasks, and optional extensions add more. Learn to choose a function by category, read its signature, check its requirements, and test its return value.

| [Previous: Practice PHP with Complete Examples](114-practice-php-with-complete-examples.md) | [All chapters](../README.md) |
| --- | :---: |

## Find a function by the job it does

PHP functions are organized into groups. When you need an operation, start from the data or task rather than guessing a function name.

| Task | Useful function examples |
| --- | --- |
| Clean or inspect text | `trim()`, `strlen()`, `str_replace()`, `explode()` |
| Work with a list | `count()`, `array_map()`, `array_filter()`, `sort()` |
| Format numbers | `round()`, `number_format()`, `max()`, `min()` |
| Work with date values | `DateTimeImmutable`, `format()`, `DateTimeImmutable::createFromFormat()` |
| Validate and transform values | `filter_var()`, `intval()`, `is_array()` |
| Exchange structured data | `json_encode()`, `json_decode()` |
| Work with files | `file_get_contents()`, `file_put_contents()`, `is_readable()` |
| Work with database connections | MySQLi methods such as `prepare()`, `bind_param()`, and `execute()` |

Some functions are part of core PHP. Others are available only when their extension is installed and enabled.

## Read a function signature

When looking up a function, check its parameter order, which parameters are optional, accepted types, return type, possible exceptions, PHP version, and extension requirements. A signature might look like this:

```php
str_replace(string|array $search, string|array $replace, string|array $subject): string|array
```

The colon introduces the return type. A return value may be `false`, `null`, or an empty array in some cases, so check the documented result instead of assuming every call returns usable data.

## Use text and array helpers

```php
<?php
$rawTags = " php, arrays, functions ";
$tags = array_map("trim", explode(",", $rawTags));
$tags = array_filter($tags, static fn (string $tag): bool => $tag !== "");

echo count($tags) . PHP_EOL;
echo implode(" | ", $tags) . PHP_EOL;
?>
```

The example splits a comma-separated string, trims its parts, removes empty values, counts the remaining tags, and joins them for display. Do not use `strlen()` when your requirement is a count of Unicode characters. Use `mb_strlen()` when the Multibyte String extension is available and character count matters.

## Format dates and numbers intentionally

```php
<?php
$meeting = new DateTimeImmutable("2026-12-06T09:30:00+05:30");
echo $meeting->format("D, j M Y H:i") . PHP_EOL;

$amount = 1284.5;
echo number_format($amount, 2, ".", ",");
?>
```

Use an explicit timezone when parsing or displaying dates across regions. `number_format()` returns display text, so do not use its formatted result for later arithmetic.

## Check whether a function or extension is available

```php
<?php
if (function_exists("mb_strlen")) {
    echo mb_strlen("café", "UTF-8");
} else {
    echo "The Multibyte String extension is not enabled.";
}

if (!extension_loaded("mysqli")) {
    throw new RuntimeException("Enable MySQLi before using the database feature.");
}
?>
```

For command-line PHP, `php -m` lists enabled modules. A web server can use a different PHP installation and configuration from the command line, so check the runtime that actually runs the application. Avoid exposing a public `phpinfo()` page because it can reveal server configuration.

## Prefer clear function calls over dynamic names

Do not let a request choose an arbitrary PHP function name to call. Map allowed choices to known behavior:

```php
<?php
$formatters = [
    "short" => static fn (DateTimeImmutable $date): string => $date->format("Y-m-d"),
    "long" => static fn (DateTimeImmutable $date): string => $date->format("l, F j, Y"),
];

$choice = $_GET["format"] ?? "short";
$formatter = $formatters[$choice] ?? $formatters["short"];
echo $formatter(new DateTimeImmutable("2026-12-06"));
?>
```

The allowlist keeps behavior explicit and prevents untrusted input from being treated as a callable name.

## Solved review questions

1. **What should you check before calling a function you have not used before?** Its parameter types and order, optional arguments, return values, errors, version, and extension requirements.
2. **What does `count()` return for an array?** The number of elements at the top level.
3. **Is the output of `number_format()` a number for calculations?** No. It is formatted text for display.
4. **How can code check whether an optional function exists?** Use `function_exists()`.
5. **Can the web server and command line load different extensions?** Yes. They may use different PHP builds or configuration files.

## Solved exercises

1. **Remove whitespace around a submitted label.** Use `trim($label)` and validate that the result is not empty.
2. **Count the values in an array.** Use `count($values)`.
3. **Format 2500 as `2,500.00`.** Use `number_format(2500, 2, ".", ",")`.
4. **Check if the image extension is available.** Use `extension_loaded("gd")` before calling GD functions.

## Solved coding challenge: prepare a profile summary safely

```php
<?php
function makeProfileSummary(array $profile): array
{
    $name = trim($profile["name"] ?? "");
    $skills = $profile["skills"] ?? [];

    if ($name === "" || !is_array($skills)) {
        throw new InvalidArgumentException("Provide a name and a list of skills.");
    }

    $cleanSkills = array_values(array_unique(array_filter(
        array_map(
            static fn ($skill): string => is_string($skill) ? trim($skill) : "",
            $skills
        ),
        static fn (string $skill): bool => $skill !== ""
    )));

    return [
        "name" => $name,
        "skillCount" => count($cleanSkills),
        "skills" => $cleanSkills,
        "createdOn" => (new DateTimeImmutable("now", new DateTimeZone("UTC")))->format("Y-m-d"),
    ];
}

$summary = makeProfileSummary([
    "name" => "  Asha  ",
    "skills" => ["PHP", " arrays ", "PHP", "", 42],
]);

echo json_encode($summary, JSON_THROW_ON_ERROR | JSON_PRETTY_PRINT);
?>
```

The solution uses `trim()`, `array_map()`, `array_filter()`, `array_unique()`, `array_values()`, and `count()` for separate tasks. It ignores invalid non-string skill values, removes blank and repeated skills, and produces a stable UTC date before encoding the result as JSON.

| [Previous: Practice PHP with Complete Examples](114-practice-php-with-complete-examples.md) | [All chapters](../README.md) |
| --- | :---: |

## References

- [PHP function reference](https://www.php.net/manual/en/funcref.php)
