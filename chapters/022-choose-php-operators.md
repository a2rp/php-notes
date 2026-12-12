# 022 - Choose PHP Operators

**Course section:** PHP values and control flow

**Prerequisites:** Chapter 021 - Read PHP Magic Constants

**Core idea:** Operators calculate and combine values

| [Previous: Read PHP Magic Constants](021-read-php-magic-constants.md) | [All chapters](../README.md) | [Next: Make Decisions with if and else](023-make-decisions-with-if-else.md) |
| --- | :---: | ---: |

## Operators calculate and combine values

PHP operators include arithmetic (`+`, `-`, `*`, `/`, `%`, `**`), assignment (`=`, `+=`, `.=`), comparison, logical, string, array, and null-coalescing operators. The operator's meaning depends on its operands and context.

```php
<?php
$subtotal = 40;
$subtotal += 5;
$label = "Total: " . $subtotal;
$hasItems = $subtotal > 0;
echo $label;
```

Use parentheses when they make a calculation's intent clearer. PHP follows precedence rules, but readable grouping is easier to review than relying on memory.

## Choose strict comparison where possible

`==` compares after type juggling in some cases. `===` also requires matching types. `!=` and `!==` are the corresponding not-equal checks. For predictable application logic, strict comparisons are often preferable.

The null coalescing operator `??` provides a fallback when a value is missing or null. It does not replace validation for the value's format or range.

## Solved review questions

1. **Which operator concatenates strings?**

   The dot operator, `.`.

2. **How does `===` differ from `==`?**

   Strict equality requires the same type as well as an equal value.

3. **What does `??` provide?**

   A fallback when the left operand is missing or null.

## Solved exercises

1. **Increase `$count` by two using a compound assignment.**

   `$count += 2;`

2. **Check that `$answer` is integer 42.**

   `$answer === 42`.

3. **Use `"Guest"` when `$name` is null or missing.**

   `$name = $name ?? "Guest";`

## Solved coding challenge

Calculate a discounted price, use strict checks for free shipping, and format a message.

```php
<?php
$price = 80.00;
$discount = 10.00;
$finalPrice = $price - $discount;
$freeShipping = $finalPrice >= 75;
$message = "Price: $" . number_format($finalPrice, 2);
echo $message . ($freeShipping ? " - free shipping" : " - shipping applies");
```

| [Previous: Read PHP Magic Constants](021-read-php-magic-constants.md) | [All chapters](../README.md) | [Next: Make Decisions with if and else](023-make-decisions-with-if-else.md) |
| --- | :---: | ---: |


## References

- [Operators](https://www.php.net/manual/en/language.operators.php)
