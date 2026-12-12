# 028 - Select a Case with switch

**Course section:** PHP conditions and repetition

**Prerequisites:** Chapter 027 - Check Conditions Within Conditions

**Core idea:** Match one value against several cases

| [Previous: Check Conditions Within Conditions](027-check-conditions-within-conditions.md) | [All chapters](../README.md) | [Next: Return Values with match](029-return-values-with-match.md) |
| --- | :---: | ---: |

## Match one value against several cases

A `switch` statement compares one expression with multiple case labels. It is useful for a small set of known choices such as a menu command.

```php
<?php
$command = "help";
switch ($command) {
    case "start":
        echo "Starting";
        break;
    case "help":
        echo "Showing help";
        break;
    default:
        echo "Unknown command";
}
```

A `break` exits the switch. Without it, execution continues into the next case. The `default` branch handles values without a matching case.

## Be aware of comparison behavior

Traditional PHP switch uses loose comparison. If type-sensitive matching matters, use `match` or explicit strict comparisons. Avoid relying on surprising type conversions in user-facing decisions.

## Solved review questions

1. **What does `break` do inside a switch?**

   It exits the switch statement.

2. **What is the role of `default`?**

   It handles a value not matched by the listed cases.

3. **Is traditional switch comparison strict?**

   No. It uses loose comparison.

## Solved exercises

1. **Add a case for `"stop"`.**

   Add `case "stop": echo "Stopping"; break;`.

2. **What can happen if a case has no break?**

   Execution can fall through into subsequent case bodies.

3. **Which alternative requires strict identity matching?**

   PHP's `match` expression.

## Solved coding challenge

Map a short shipping code to a readable label.

```php
<?php
$code = "EXP";
switch ($code) {
    case "STD":
        $label = "Standard";
        break;
    case "EXP":
        $label = "Express";
        break;
    case "PUP":
        $label = "Pickup";
        break;
    default:
        $label = "Unknown method";
}
echo $label;
```

| [Previous: Check Conditions Within Conditions](027-check-conditions-within-conditions.md) | [All chapters](../README.md) | [Next: Return Values with match](029-return-values-with-match.md) |
| --- | :---: | ---: |


## References

- [switch](https://www.php.net/manual/en/control-structures.switch.php)
