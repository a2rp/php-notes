# 032 - Run a do-while Loop

**Course section:** PHP loops and functions

**Prerequisites:** Chapter 031 - Repeat while a Condition Is True

**Core idea:** Run the body before checking

| [Previous: Repeat while a Condition Is True](031-repeat-while-a-condition-is-true.md) | [All chapters](../README.md) | [Next: Count Repetitions with for](033-count-repetitions-with-for.md) |
| --- | :---: | ---: |

## Run the body before checking

A `do-while` loop executes its body first and checks the condition afterward. Therefore, it always runs at least once.

```php
<?php
$attempt = 1;
do {
    echo "Attempt {$attempt}" . PHP_EOL;
    $attempt++;
} while ($attempt <= 3);
```

Notice the semicolon after the closing condition. The body must update state or reach a clear exit, just like other loops.

## Choose it when one initial action is required

A do-while loop can fit a menu that must be displayed at least once before deciding whether to repeat. If zero iterations are valid, a regular `while` may express that better.

## Solved review questions

1. **How many times does a do-while body run at minimum?**

   Once.

2. **When is its condition evaluated?**

   After the body runs.

3. **What punctuation ends a do-while statement?**

   A semicolon after the while condition.

## Solved exercises

1. **Print `Ready` once even when the condition is false.**

   Put the print in the body of a do-while loop with a false condition.

2. **Which loop should you use if the body may run zero times?**

   Use a `while` loop.

3. **How do you repeat three times with a do-while?**

   Start a counter at one, print it, increment it, and continue while it is at most three.

## Solved coding challenge

Show a prompt at least once, then repeat it until the learner chooses to stop.

```php
<?php
$choices = ["continue", "continue", "stop"];
$index = 0;
do {
    $choice = $choices[$index] ?? "stop";
    echo "Choice: {$choice}" . PHP_EOL;
    $index++;
} while ($choice !== "stop");
```

| [Previous: Repeat while a Condition Is True](031-repeat-while-a-condition-is-true.md) | [All chapters](../README.md) | [Next: Count Repetitions with for](033-count-repetitions-with-for.md) |
| --- | :---: | ---: |


## References

- [do-while loops](https://www.php.net/manual/en/control-structures.do.while.php)
