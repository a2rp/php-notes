# 035 - Stop a Loop with break

**Course section:** PHP loops and functions

**Prerequisites:** Chapter 034 - Process Arrays with foreach

**Core idea:** Exit a loop early

| [Previous: Process Arrays with foreach](034-process-arrays-with-foreach.md) | [All chapters](../README.md) | [Next: Skip an Iteration with continue](036-skip-an-iteration-with-continue.md) |
| --- | :---: | ---: |

## Exit a loop early

The `break` statement exits the nearest loop or switch. It is useful when the needed item has been found or a stop condition occurs.

```php
<?php
$target = 12;
$values = [4, 8, 12, 16];
foreach ($values as $value) {
    if ($value === $target) {
        echo "Found {$target}";
        break;
    }
}
```

Code after the loop continues normally. In nested loops, `break 2` exits two levels, but named flags or extracted functions may make complex control flow easier to understand.

## Solved review questions

1. **What does break exit?**

   The nearest enclosing loop or switch.

2. **What does `break 2` do inside nested loops?**

   It exits two enclosing loop or switch levels.

3. **Does break stop the whole PHP script?**

   No. It exits the selected control structure.

## Solved exercises

1. **Stop reading an array when value 0 appears.**

   Check for strict equality with zero and call `break`.

2. **When should you avoid a numeric break level?**

   When it makes the control flow difficult to understand; use clearer structure instead.

3. **What runs after a loop is broken?**

   The next statement after that loop.

## Solved coding challenge

Find the first negative value and stop scanning the array.

```php
<?php
$values = [5, 9, -2, 7, -4];
$firstNegative = null;
foreach ($values as $value) {
    if ($value < 0) {
        $firstNegative = $value;
        break;
    }
}
echo $firstNegative ?? "No negative value";
```

| [Previous: Process Arrays with foreach](034-process-arrays-with-foreach.md) | [All chapters](../README.md) | [Next: Skip an Iteration with continue](036-skip-an-iteration-with-continue.md) |
| --- | :---: | ---: |


## References

- [break](https://www.php.net/manual/en/control-structures.break.php)
