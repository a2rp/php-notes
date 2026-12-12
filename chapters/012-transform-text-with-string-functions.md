# 012 - Transform Text with String Functions

**Course section:** PHP strings

**Prerequisites:** Chapter 011 - Build Text with PHP Strings

**Core idea:** Measure and inspect strings

| [Previous: Build Text with PHP Strings](011-build-text-with-php-strings.md) | [All chapters](../README.md) | [Next: Modify PHP Strings Safely](013-modify-php-strings-safely.md) |
| --- | :---: | ---: |

## Measure and inspect strings

PHP provides built-in functions for common text tasks. `strlen` measures bytes, not necessarily visible characters in UTF-8 text. For Unicode character counts, use the `mbstring` extension's `mb_strlen` when installed.

```php
<?php
$code = "PHP-101";
echo strlen($code); // 7 bytes
```

Use `str_contains` to test for a substring in PHP 8 and later. Use `strpos` when you need the position, remembering that a match may occur at position zero.

```php
$path = "/guides/php";
if (str_contains($path, "php")) {
    echo "The path mentions PHP.";
}
```

## Change case and trim whitespace

`strtolower` and `strtoupper` change ASCII letter case. `trim` removes whitespace from both ends, with `ltrim` and `rtrim` for one side. For multilingual text, use the corresponding multibyte functions when appropriate.

```php
$input = "  Ready  ";
$clean = trim($input);
echo strtoupper($clean); // READY
```

Trimming is not a substitute for validating input. Decide what forms your application accepts.

## Solved review questions

1. **Does `strlen` always count Unicode characters?**

   No. It counts bytes; multibyte text may need `mb_strlen`.

2. **Why should a `strpos` result be checked with `!== false`?**

   A valid match can be at position zero, which is false-like but not the boolean `false`.

3. **What does `trim` remove by default?**

   Whitespace at the start and end of a string.

## Solved exercises

1. **Convert `"  php  "` to `"PHP"`.**

   `strtoupper(trim("  php  "))`.

2. **Check whether a label contains `"sale"` in PHP 8+.**

   `str_contains($label, "sale")`.

3. **Which function is suitable for byte length?**

   `strlen`.

## Solved coding challenge

Normalize a user-entered ASCII coupon code and report whether it is present.

```php
<?php
$input = "  spring-25  ";
$coupon = strtoupper(trim($input));
$knownCoupons = ["SPRING-25", "WELCOME-10"];
echo in_array($coupon, $knownCoupons, true) ? "Coupon found" : "Unknown coupon";
```

| [Previous: Build Text with PHP Strings](011-build-text-with-php-strings.md) | [All chapters](../README.md) | [Next: Modify PHP Strings Safely](013-modify-php-strings-safely.md) |
| --- | :---: | ---: |


## References

- [String functions](https://www.php.net/manual/en/ref.strings.php)
