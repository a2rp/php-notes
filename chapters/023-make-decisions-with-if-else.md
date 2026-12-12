# 023 - Make Decisions with if and else

**Course section:** PHP values and control flow

**Prerequisites:** Chapter 022 - Choose PHP Operators

**Core idea:** Run code only when a condition is true

| [Previous: Choose PHP Operators](022-choose-php-operators.md) | [All chapters](../README.md) | [Next: Combine Conditions with Logical Operators](024-combine-conditions-with-logical-operators.md) |
| --- | :---: | ---: |

## Run code only when a condition is true

An `if` statement evaluates a condition. If it is true, PHP runs the statements inside its block. An `else` block handles the alternative path.

```php
<?php
$stock = 3;
if ($stock > 0) {
    echo "In stock";
} else {
    echo "Out of stock";
}
```

Use braces even for a one-line block. They make the boundary visible and help prevent mistakes when more statements are added later.

## Compare values intentionally

Conditions can use comparisons such as `===`, `!==`, `<`, `<=`, `>`, and `>=`. For booleans, test the value directly when its intent is clear. Be careful with truthy and falsey values such as empty strings, zero, and null.

```php
$isMember = true;
if ($isMember === true) {
    echo "Member price applies";
}
```

## Solved review questions

1. **When does an `else` block run?**

   When the associated `if` condition is false.

2. **Why use braces for a one-statement block?**

   They make scope clear and reduce errors when the block changes.

3. **What does `===` check?**

   Both value and type.

## Solved exercises

1. **Print `Pass` when `$score` is at least 50, otherwise print `Try again`.**

   Use `if ($score >= 50) { echo "Pass"; } else { echo "Try again"; }`.

2. **Check whether an integer is negative.**

   `if ($value < 0) { ... }`.

3. **Should an empty string be assumed to equal the string `"0"`?**

   No. Compare values explicitly for the intended rule.

## Solved coding challenge

Decide whether an order qualifies for delivery based on its subtotal.

```php
<?php
$subtotal = 68.00;
if ($subtotal >= 50.00) {
    echo "Delivery is free.";
} else {
    echo "Delivery fee: $5.00";
}
```

| [Previous: Choose PHP Operators](022-choose-php-operators.md) | [All chapters](../README.md) | [Next: Combine Conditions with Logical Operators](024-combine-conditions-with-logical-operators.md) |
| --- | :---: | ---: |


## References

- [if control structure](https://www.php.net/manual/en/control-structures.if.php)
