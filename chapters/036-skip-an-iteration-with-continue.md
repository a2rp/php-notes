# 036 - Skip an Iteration with continue

**Course section:** PHP loops and functions

**Prerequisites:** Chapter 035 - Stop a Loop with break

**Core idea:** Skip the rest of the current iteration

| [Previous: Stop a Loop with break](035-stop-a-loop-with-break.md) | [All chapters](../README.md) | [Next: Create Reusable PHP Functions](037-create-reusable-php-functions.md) |
| --- | :---: | ---: |

## Skip the rest of the current iteration

`continue` stops the current iteration and starts the next one. It does not end the loop.

```php
<?php
for ($number = 1; $number <= 6; $number++) {
    if ($number % 2 === 0) {
        continue;
    }
    echo $number . PHP_EOL;
}
```

This prints odd numbers. Place the condition carefully so necessary updates still happen. In a `for` loop, the update expression runs after continue; in a `while` loop, manually update state before continuing when needed.

## Use continue to handle rejected items

A guard at the top of a loop can make the main work easier to read. Do not skip validation or cleanup that must happen for every item.

## Solved review questions

1. **Does continue end the loop?**

   No. It skips to the next iteration.

2. **What prints in the example?**

   1, 3, and 5.

3. **What should you watch for in a while loop?**

   Ensure the loop state is updated before a continue, or the same condition may repeat forever.

## Solved exercises

1. **Skip numbers divisible by 3.**

   Continue when `$number % 3 === 0`.

2. **Does continue skip all future iterations?**

   No, only the rest of the current iteration.

3. **Which statement exits the loop completely?**

   `break`.

## Solved coding challenge

Print only positive values from a mixed list.

```php
<?php
$values = [4, -1, 0, 7, -3, 2];
foreach ($values as $value) {
    if ($value <= 0) {
        continue;
    }
    echo $value . PHP_EOL;
}
```

| [Previous: Stop a Loop with break](035-stop-a-loop-with-break.md) | [All chapters](../README.md) | [Next: Create Reusable PHP Functions](037-create-reusable-php-functions.md) |
| --- | :---: | ---: |


## References

- [continue](https://www.php.net/manual/en/control-structures.continue.php)
