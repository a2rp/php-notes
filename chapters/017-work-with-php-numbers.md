# 017 - Work with PHP Numbers

**Course section:** PHP values and expressions

**Prerequisites:** Chapter 016 - Escape Special Characters in Strings

**Core idea:** Integers and floating-point numbers

| [Previous: Escape Special Characters in Strings](016-escape-special-characters-in-strings.md) | [All chapters](../README.md) | [Next: Convert Values with Type Casting](018-convert-values-with-type-casting.md) |
| --- | :---: | ---: |

## Integers and floating-point numbers

PHP represents whole numbers as integers and numbers with fractional parts as floats. Their exact ranges depend on the platform. Floating-point values are approximations, so avoid exact equality comparisons for many decimal calculations.

```php
<?php
$seats = 42;
$unitPrice = 19.95;
$subtotal = $seats * $unitPrice;
echo $subtotal;
```

For money that needs exact decimal arithmetic, store integer minor units such as cents or use a decimal arithmetic library. Rounding a float for display does not make its internal representation exact.

## Numeric strings and validation

PHP can convert numeric strings in some arithmetic contexts. Check external values before calculating. `is_numeric` checks whether a value is a number or numeric string; it does not validate a complete business rule such as a permitted price range.

```php
$input = "125";
if (is_numeric($input)) {
    $quantity = (int) $input;
}
```

Use type declarations and explicit validation at boundaries. Avoid allowing malformed input to silently become zero.

## Solved review questions

1. **What is the type of `14.5`?**

   A float.

2. **Why can direct float equality be unreliable?**

   Many decimal fractions cannot be represented exactly in binary floating-point.

3. **Does `is_numeric` prove a value is allowed by a business rule?**

   No. It checks numeric form, not application-specific range or meaning.

## Solved exercises

1. **Store a whole-number quantity of eight.**

   `$quantity = 8;`

2. **Check that `$raw` looks numeric before conversion.**

   `if (is_numeric($raw)) { $amount = (float) $raw; }`

3. **What is a reliable simple representation for a price in cents?**

   Store an integer, such as `1299` for 12.99 units.

## Solved coding challenge

Validate a numeric quantity, require it to be positive, and calculate a total from a fixed cents price.

```php
<?php
$rawQuantity = "3";
$priceInCents = 725;
if (!ctype_digit($rawQuantity) || (int) $rawQuantity < 1) {
    throw new InvalidArgumentException("Quantity must be a positive whole number.");
}
$totalCents = (int) $rawQuantity * $priceInCents;
printf("Total: %d cents", $totalCents);
```

| [Previous: Escape Special Characters in Strings](016-escape-special-characters-in-strings.md) | [All chapters](../README.md) | [Next: Convert Values with Type Casting](018-convert-values-with-type-casting.md) |
| --- | :---: | ---: |


## References

- [Integers and floats](https://www.php.net/manual/en/language.types.integer.php)
