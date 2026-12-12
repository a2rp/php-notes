# 019 - Calculate with PHP Math Functions

**Course section:** PHP values and expressions

**Prerequisites:** Chapter 018 - Convert Values with Type Casting

**Core idea:** Use common math functions

| [Previous: Convert Values with Type Casting](018-convert-values-with-type-casting.md) | [All chapters](../README.md) | [Next: Define PHP Constants](020-define-php-constants.md) |
| --- | :---: | ---: |

## Use common math functions

PHP includes functions such as `abs`, `min`, `max`, `round`, `ceil`, `floor`, `sqrt`, and `pow`. Their inputs and results may be integers or floats depending on the operation.

```php
<?php
echo abs(-9);        // 9
echo max(4, 11, 7);  // 11
echo round(5.678, 2); // 5.68
```

`floor` rounds downward and `ceil` rounds upward. These are different from integer casting, which truncates toward zero.

## Work within valid ranges

Some operations need valid input. For example, the square root of a negative real number is not a real-number result. Validate domain requirements before calculating. For random values, use `random_int` for security-sensitive integers and `rand` only for non-security demonstrations.

```php
$radius = 3;
$circumference = 2 * pi() * $radius;
```

Use parentheses to make formula order clear and test edge cases such as zero and negative values.

## Solved review questions

1. **Which function returns the absolute value?**

   `abs`.

2. **How does `ceil(2.1)` differ from `floor(2.1)`?**

   `ceil` gives 3 and `floor` gives 2.

3. **Which function is appropriate for unpredictable security tokens?**

   Use a cryptographically secure approach such as `random_bytes`, not a basic random number generator.

## Solved exercises

1. **Round 8.276 to two decimal places.**

   `round(8.276, 2)` returns 8.28.

2. **Find the larger of 4 and 19.**

   `max(4, 19)` returns 19.

3. **Calculate the area of a circle of radius 2.**

   `pi() * 2 ** 2`.

## Solved coding challenge

Calculate a rectangular garden's area and perimeter from validated non-negative dimensions.

```php
<?php
$width = 8.5;
$height = 4.0;
if ($width < 0 || $height < 0) {
    throw new InvalidArgumentException("Dimensions cannot be negative.");
}
echo "Area: " . ($width * $height) . PHP_EOL;
echo "Perimeter: " . (2 * ($width + $height));
```

| [Previous: Convert Values with Type Casting](018-convert-values-with-type-casting.md) | [All chapters](../README.md) | [Next: Define PHP Constants](020-define-php-constants.md) |
| --- | :---: | ---: |


## References

- [Math functions](https://www.php.net/manual/en/ref.math.php)
