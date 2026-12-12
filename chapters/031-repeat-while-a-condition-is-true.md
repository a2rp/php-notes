# 031 - Repeat while a Condition Is True

**Course section:** PHP loops and functions

**Prerequisites:** Chapter 030 - Repeat Work with Loops

**Core idea:** Check the condition before each iteration

| [Previous: Repeat Work with Loops](030-repeat-work-with-loops.md) | [All chapters](../README.md) | [Next: Run a do-while Loop](032-run-a-do-while-loop.md) |
| --- | :---: | ---: |

## Check the condition before each iteration

A `while` loop checks its condition before running its body. If the condition is false at the start, the body runs zero times.

```php
<?php
$count = 1;
while ($count <= 3) {
    echo $count . PHP_EOL;
    $count++;
}
```

Change the state used by the condition so the loop can end. A missing update can create an infinite loop.

## Use while for condition-driven repetition

A `while` loop is useful when the number of repetitions is not known in advance, such as reading items until input ends. Always consider what happens when there is no item or the condition is initially false.

```php
$remaining = 4;
while ($remaining > 0) {
    echo "Remaining: {$remaining}" . PHP_EOL;
    $remaining--;
}
```

## Solved review questions

1. **When is the while condition checked?**

   Before every iteration.

2. **Can the body run zero times?**

   Yes, if the condition is false initially.

3. **What causes many accidental infinite loops?**

   The loop does not update its condition state and has no exit path.

## Solved exercises

1. **Count from 1 through 5.**

   Initialize at 1, loop while the count is at most 5, and increment it each iteration.

2. **What is printed if `$count = 0` and the condition is `$count > 0`?**

   Nothing from the body; the condition is false at the start.

3. **How can a loop state be changed?**

   Increment, decrement, or otherwise update the variable that the condition checks.

## Solved coding challenge

Sum integers from 1 through 10 with a while loop.

```php
<?php
$number = 1;
$total = 0;
while ($number <= 10) {
    $total += $number;
    $number++;
}
echo $total;
```

| [Previous: Repeat Work with Loops](030-repeat-work-with-loops.md) | [All chapters](../README.md) | [Next: Run a do-while Loop](032-run-a-do-while-loop.md) |
| --- | :---: | ---: |


## References

- [while loops](https://www.php.net/manual/en/control-structures.while.php)
