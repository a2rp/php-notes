# 020 - Define PHP Constants

**Course section:** PHP values and expressions

**Prerequisites:** Chapter 019 - Calculate with PHP Math Functions

**Core idea:** Store a value that should not be reassigned

| [Previous: Calculate with PHP Math Functions](019-calculate-with-php-math-functions.md) | [All chapters](../README.md) | [Next: Read PHP Magic Constants](021-read-php-magic-constants.md) |
| --- | :---: | ---: |

## Store a value that should not be reassigned

A constant is a named value that is defined once and cannot be reassigned during the script. Use `const` for a compile-time constant or `define` when runtime definition is useful.

```php
<?php
const APP_NAME = "Field Journal";
echo APP_NAME;
```

Constants are conventionally written in uppercase with underscores between words. Unlike variables, they do not begin with `$`.

## Define a constant with define

```php
define("MAX_ATTEMPTS", 4);
echo MAX_ATTEMPTS;
```

Use constants for stable configuration values, not secrets that should be committed to a public repository. Configuration containing credentials should come from a protected environment or secret store.

## Solved review questions

1. **Does a constant use a dollar sign?**

   No.

2. **Name two ways to define a global constant.**

   The `const` declaration and the `define` function.

3. **Should a production database password be committed as a PHP constant?**

   No. Keep secrets in protected runtime configuration.

## Solved exercises

1. **Declare an application name with `const`.**

   `const APP_NAME = "Field Journal";`

2. **Define a constant named `PAGE_SIZE` with value 20.**

   `define("PAGE_SIZE", 20);`

3. **Can normal code reassign a defined constant?**

   No. Its value is intended to remain fixed.

## Solved coding challenge

Define a tax rate and calculate tax for a supplied subtotal.

```php
<?php
const TAX_RATE = 0.08;
$subtotal = 125.00;
$tax = $subtotal * TAX_RATE;
printf("Tax: $%.2f", $tax);
```

| [Previous: Calculate with PHP Math Functions](019-calculate-with-php-math-functions.md) | [All chapters](../README.md) | [Next: Read PHP Magic Constants](021-read-php-magic-constants.md) |
| --- | :---: | ---: |


## References

- [Constants](https://www.php.net/manual/en/language.constants.php)
