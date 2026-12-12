# 018 - Convert Values with Type Casting

**Course section:** PHP values and expressions

**Prerequisites:** Chapter 017 - Work with PHP Numbers

**Core idea:** Cast a value to a desired type

| [Previous: Work with PHP Numbers](017-work-with-php-numbers.md) | [All chapters](../README.md) | [Next: Calculate with PHP Math Functions](019-calculate-with-php-math-functions.md) |
| --- | :---: | ---: |

## Cast a value to a desired type

PHP supports casts such as `(int)`, `(float)`, `(string)`, `(bool)`, and `(array)`. A cast converts a value, but it does not prove the original input was valid.

```php
<?php
$rawCount = "12";
$count = (int) $rawCount;
$ratio = (float) "0.75";
echo $count + 2;
```

A cast from a decimal to an integer discards the fractional part rather than rounding. Use `round` when rounding is intended.

## Prefer validation before conversion

A direct cast can turn unexpected text into an unintended value. Validate at the input boundary and handle invalid data explicitly.

```php
$input = "27";
$validated = filter_var($input, FILTER_VALIDATE_INT);
if ($validated === false) {
    throw new InvalidArgumentException("Enter a whole number.");
}
```

Be mindful of strict comparison with `false`, since zero can be a valid validated integer.

## Solved review questions

1. **Does `(int) 4.9` round to five?**

   No. It converts to integer 4 by discarding the fractional part.

2. **Does casting validate user input?**

   No. Validate the accepted format and range separately.

3. **Why use `=== false` with a validator?**

   Because a valid zero may be returned, and zero is different from boolean false.

## Solved exercises

1. **Cast the string `"8"` to an integer.**

   `$count = (int) "8";`

2. **Round 4.6 to the nearest integer.**

   `round(4.6)` returns 5.

3. **Validate an integer string that may validly be zero.**

   Compare the result strictly with `false`.

## Solved coding challenge

Convert an input to an integer only after validating it, then report double the value.

```php
<?php
$raw = "21";
$value = filter_var($raw, FILTER_VALIDATE_INT);
if ($value === false) {
    echo "Please enter a whole number.";
} else {
    echo $value * 2;
}
```

| [Previous: Work with PHP Numbers](017-work-with-php-numbers.md) | [All chapters](../README.md) | [Next: Calculate with PHP Math Functions](019-calculate-with-php-math-functions.md) |
| --- | :---: | ---: |


## References

- [Type juggling](https://www.php.net/manual/en/language.types.type-juggling.php)
