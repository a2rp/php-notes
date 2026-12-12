# 025 - Handle Multiple Branches with elseif

**Course section:** PHP values and control flow

**Prerequisites:** Chapter 024 - Combine Conditions with Logical Operators

**Core idea:** Test several exclusive cases

| [Previous: Combine Conditions with Logical Operators](024-combine-conditions-with-logical-operators.md) | [All chapters](../README.md) | [Next: Use PHP Conditional Shorthand](026-use-php-conditional-shorthand.md) |
| --- | :---: | ---: |

## Test several exclusive cases

Use `elseif` when a decision has more than two possible paths. PHP checks branches from top to bottom and runs the first matching body. Put the most specific or highest-priority cases in the correct order.

```php
<?php
$score = 84;
if ($score >= 90) {
    $grade = "A";
} elseif ($score >= 75) {
    $grade = "B";
} elseif ($score >= 60) {
    $grade = "C";
} else {
    $grade = "Needs practice";
}
echo $grade;
```

Conditions should be mutually understood so earlier branches do not accidentally capture a later case. Validate the input range before deciding its category.

## Use a final else for the fallback

An `else` branch is optional. Add it when every unmatched value needs a clear outcome. If no branch matches and there is no `else`, the code after the conditional continues normally.

## Solved review questions

1. **Which branch runs if multiple elseif conditions are true?**

   The first matching branch from top to bottom.

2. **Why does order matter?**

   An earlier broad condition can prevent a later case from being reached.

3. **Is a final `else` required?**

   No, but it is useful when unmatched input needs an explicit fallback.

## Solved exercises

1. **Categorize 0-12 as child, 13-19 as teen, and 20+ as adult.**

   Test `$age <= 12`, then `$age <= 19`, otherwise adult, after validating that age is non-negative.

2. **Which case handles score 80 in the example?**

   Grade B, because it is at least 75 but less than 90.

3. **Where should a general `$score >= 60` condition go?**

   After the more specific higher-score conditions.

## Solved coding challenge

Assign a shipping band based on package weight.

```php
<?php
$weight = 7.5;
if ($weight <= 1) {
    $band = "Letter";
} elseif ($weight <= 5) {
    $band = "Small parcel";
} elseif ($weight <= 10) {
    $band = "Large parcel";
} else {
    $band = "Freight";
}
echo $band;
```

| [Previous: Combine Conditions with Logical Operators](024-combine-conditions-with-logical-operators.md) | [All chapters](../README.md) | [Next: Use PHP Conditional Shorthand](026-use-php-conditional-shorthand.md) |
| --- | :---: | ---: |


## References

- [if control structure](https://www.php.net/manual/en/control-structures.if.php)
