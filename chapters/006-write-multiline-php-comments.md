# 006 - Write Multiline PHP Comments

**Course section:** PHP foundations

**Prerequisites:** Chapter 005 - Leave Useful PHP Comments

**Core idea:** Comment on a block of code

| [Previous: Leave Useful PHP Comments](005-leave-useful-php-comments.md) | [All chapters](../README.md) | [Next: Store Values in PHP Variables](007-store-values-in-php-variables.md) |
| --- | :---: | ---: |

## Comment on a block of code

A block comment begins with `/*` and ends with `*/`. PHP ignores the text inside it. Use a block comment when a short explanation genuinely needs more than one line.

```php
<?php
/*
 * The sample data is intentionally small so the calculation
 * is easy to follow while learning.
 */
$prices = [12, 18, 25];
echo count($prices);
```

A block comment can also appear within one line, but long comments are easier to read when placed above the related code. Do not nest block comments because the first closing marker ends the comment.

## Distinguish block comments from documentation

A docblock starts with `/**` and is commonly used before a function, class, or property to document its contract. Editors and documentation tools can read structured tags such as `@param` and `@return`.

```php
/** Returns the total of the supplied prices. */
function totalPrice(array $prices): int|float
{
    return array_sum($prices);
}
```

Use ordinary block comments for implementation context and docblocks for API documentation.

## Solved review questions

1. **Which markers begin and end a block comment?**

   `/*` begins it and `*/` ends it.

2. **Can block comments be nested?**

   No. PHP ends a block comment at the first `*/` marker it encounters.

3. **What is a docblock commonly used for?**

   Describing a declaration's contract in a form tools and readers can inspect.

## Solved exercises

1. **Comment out two lines temporarily.**

   Put `/*` before the first line and `*/` after the second line. Remove the comment after the temporary experiment.

2. **Which comment style belongs above a reusable function?**

   A docblock can document its parameters, return value, and behavior.

3. **Should a comment say only what a clear statement already says?**

   Usually not. Explain intent or a constraint instead.

## Solved coding challenge

Write a function with a docblock and a separate multiline note explaining a business rule.

```php
<?php
/** Returns a non-negative delivery fee. */
function deliveryFee(float $subtotal): float
{
    /* Orders of 50 or more qualify for free delivery. */
    if ($subtotal >= 50) {
        return 0.0;
    }

    return 4.99;
}

echo deliveryFee(32.00);
```

| [Previous: Leave Useful PHP Comments](005-leave-useful-php-comments.md) | [All chapters](../README.md) | [Next: Store Values in PHP Variables](007-store-values-in-php-variables.md) |
| --- | :---: | ---: |


## References

- [PHP comments](https://www.php.net/manual/en/language.basic-syntax.comments.php)
