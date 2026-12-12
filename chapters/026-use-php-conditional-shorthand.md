# 026 - Use PHP Conditional Shorthand

**Course section:** PHP conditions and repetition

**Prerequisites:** Chapter 025 - Handle Multiple Branches with elseif

**Core idea:** Choose a value with the ternary operator

| [Previous: Handle Multiple Branches with elseif](025-handle-multiple-branches-with-elseif.md) | [All chapters](../README.md) | [Next: Check Conditions Within Conditions](027-check-conditions-within-conditions.md) |
| --- | :---: | ---: |

## Choose a value with the ternary operator

The ternary operator is a compact conditional expression: `condition ? valueIfTrue : valueIfFalse`. Use it when the two outcomes are short and easy to read.

```php
<?php
$score = 76;
$result = $score >= 50 ? "Pass" : "Try again";
echo $result;
```

Avoid chaining several ternaries. A regular `if/elseif/else` is clearer when the decision has multiple steps.

## Use null coalescing for missing values

The `??` operator returns the left value if it exists and is not null; otherwise, it returns the fallback. It is useful when a key may be absent.

```php
<?php
$displayName = $_GET["name"] ?? "Guest";
```

This only supplies a default. It does not validate or escape the incoming value. Use the null coalescing assignment `??=` to assign a fallback only when a variable is missing or null.

The Elvis form `condition ?: fallback` uses PHP truthiness, so values such as empty string and zero may trigger the fallback. Choose it only when that behavior is intended.

## Solved review questions

1. **What values does a ternary expression require?**

   A condition, a true result, and a false result.

2. **Does `??` validate request input?**

   No. It only handles missing or null values.

3. **How can `?:` differ from `??` for an empty string?**

   `?:` treats an empty string as false-like and uses its fallback; `??` keeps the empty string because it is not null.

## Solved exercises

1. **Return `"Adult"` if age is at least 18, else `"Minor"`.**

   `$label = $age >= 18 ? "Adult" : "Minor";`

2. **Use `"Guest"` if `$name` is missing or null.**

   `$name = $name ?? "Guest";`

3. **Which construct is clearer for four branches?**

   Use `if/elseif/else` or a suitable `match`, not nested ternaries.

## Solved coding challenge

Use a fallback for a possibly absent label, then choose a status message.

```php
<?php
$label = $_GET["label"] ?? "Visitor";
$isOpen = true;
$status = $isOpen ? "open" : "closed";
echo htmlspecialchars($label, ENT_QUOTES, 'UTF-8') . " - {$status}";
```

| [Previous: Handle Multiple Branches with elseif](025-handle-multiple-branches-with-elseif.md) | [All chapters](../README.md) | [Next: Check Conditions Within Conditions](027-check-conditions-within-conditions.md) |
| --- | :---: | ---: |


## References

- [Ternary operator](https://www.php.net/manual/en/language.operators.comparison.php#language.operators.comparison.ternary)
