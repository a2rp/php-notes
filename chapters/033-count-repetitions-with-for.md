# 033 - Count Repetitions with for

**Course section:** PHP loops and functions

**Prerequisites:** Chapter 032 - Run a do-while Loop

**Core idea:** Put counter setup, condition, and update together

| [Previous: Run a do-while Loop](032-run-a-do-while-loop.md) | [All chapters](../README.md) | [Next: Process Arrays with foreach](034-process-arrays-with-foreach.md) |
| --- | :---: | ---: |

## Put counter setup, condition, and update together

A `for` loop has an initialization, a condition, and an update expression. The initialization runs once; the condition is checked before each iteration; the update runs after the body.

```php
<?php
for ($index = 0; $index < 4; $index++) {
    echo "Item {$index}" . PHP_EOL;
}
```

This structure is useful when a task has a known count or needs an index. Use meaningful bounds and remember that an array with `count($items)` items uses indexes from zero through one less than the count.

## Avoid off-by-one mistakes

To visit all indexes in an array, use `$index < count($items)`, not `$index <= count($items)`. The last valid index is `count($items) - 1`.

```php
$items = ["pen", "book", "bag"];
for ($i = 0; $i < count($items); $i++) {
    echo $items[$i] . PHP_EOL;
}
```

## Solved review questions

1. **When does the for-loop update expression run?**

   After the body of each iteration.

2. **Why use `< count($items)` instead of `<= count($items)`?**

   Array indexes stop at count minus one.

3. **When is foreach usually simpler?**

   When processing each value without needing an index-based loop.

## Solved exercises

1. **Print the numbers 1 through 5.**

   Start at 1, continue while the counter is at most 5, and increment by one.

2. **How many times does a loop from `$i = 0` while `$i < 5` run?**

   Five times.

3. **Which expression increments by two?**

   Use `$i += 2` as the update expression.

## Solved coding challenge

Print a multiplication table for 7 from 1 through 10.

```php
<?php
for ($factor = 1; $factor <= 10; $factor++) {
    echo "7 x {$factor} = " . (7 * $factor) . PHP_EOL;
}
```

| [Previous: Run a do-while Loop](032-run-a-do-while-loop.md) | [All chapters](../README.md) | [Next: Process Arrays with foreach](034-process-arrays-with-foreach.md) |
| --- | :---: | ---: |


## References

- [for loops](https://www.php.net/manual/en/control-structures.for.php)
