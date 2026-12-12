# 010 - Work with PHP Data Types

**Course section:** PHP foundations

**Prerequisites:** Chapter 009 - Display Output with echo and print

**Core idea:** Recognize common value types

| [Previous: Display Output with echo and print](009-display-output-with-echo-and-print.md) | [All chapters](../README.md) | [Next: Build Text with PHP Strings](011-build-text-with-php-strings.md) |
| --- | :---: | ---: |

## Recognize common value types

PHP values have types. Common types include integers, floats, strings, booleans, arrays, objects, `null`, and resources. PHP can infer a variable's type from its value.

```php
<?php
$count = 12;              // int
$temperature = 18.5;      // float
$label = "Open";          // string
$isReady = true;          // bool
$tags = ["php", "web"];  // array
$notSet = null;           // null
```

A resource represents an external resource handle returned by certain PHP functions. Most beginner application code works primarily with strings, numbers, booleans, arrays, objects, and null.

## Inspect and compare types

Use `get_debug_type` to inspect a value's type in modern PHP, or `var_dump` to display both type and value.

```php
<?php
$value = 42;
echo get_debug_type($value); // int
var_dump($value);            // int(42)
```

PHP supports type declarations on parameters, return values, and properties. Use strict comparisons such as `===` when both value and type should match. Loose comparisons can perform conversions that are surprising.

## Null is a value of its own

`null` means a value is absent or intentionally empty. A missing array key and a key whose value is null are not exactly the same situation, so use functions such as `array_key_exists` when that distinction matters.

## Solved review questions

1. **What type is the value `true`?**

   Boolean, also called `bool`.

2. **What does `var_dump` show?**

   It displays a value along with its type and structure.

3. **When is `===` useful?**

   When a comparison should require both matching value and matching type.

## Solved exercises

1. **Give a float value for a product price.**

   `$price = 19.95;`

2. **Set an optional middle name to no value.**

   `$middleName = null;`

3. **How do you check that a value is both integer 5 and not string "5"?**

   Use `$value === 5`.

## Solved coding challenge

Create values of four different types and print each value's debug type.

```php
<?php
$values = ["PHP", 2026, 3.5, false];
foreach ($values as $value) {
    echo get_debug_type($value) . PHP_EOL;
}
```

| [Previous: Display Output with echo and print](009-display-output-with-echo-and-print.md) | [All chapters](../README.md) | [Next: Build Text with PHP Strings](011-build-text-with-php-strings.md) |
| --- | :---: | ---: |


## References

- [PHP types](https://www.php.net/manual/en/language.types.php)
