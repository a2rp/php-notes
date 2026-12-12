# 030 - Repeat Work with Loops

**Course section:** PHP conditions and repetition

**Prerequisites:** Chapter 029 - Return Values with match

**Core idea:** Let a loop repeat a block

| [Previous: Return Values with match](029-return-values-with-match.md) | [All chapters](../README.md) | [Next: Repeat while a Condition Is True](031-repeat-while-a-condition-is-true.md) |
| --- | :---: | ---: |

## Let a loop repeat a block

A loop runs a block of code repeatedly. Use a loop when you need to process several values or repeat an action until a condition changes. PHP provides `while`, `do-while`, `for`, and `foreach` loops.

```php
<?php
$values = [3, 6, 9];
foreach ($values as $value) {
    echo $value . PHP_EOL;
}
```

Choose `foreach` for each item in an array, `for` for a counted sequence, and `while` for repeating as long as a condition remains true.

## Make termination clear

A loop needs a condition or collection that eventually ends. Update the loop state so a `while` loop does not continue forever. Test boundary cases such as an empty array or a condition that is false at the beginning.

A loop can be nested, but keep nesting shallow and give each loop variable a clear name.

## Solved review questions

1. **Which loop is usually clearest for processing every array item?**

   `foreach`.

2. **What must a condition-controlled loop eventually do?**

   Its condition must become false, or the loop must exit, so execution can continue.

3. **Which loop is suited to a known count?**

   A `for` loop.

## Solved exercises

1. **Print all names in an array.**

   Use `foreach ($names as $name) { echo $name; }`.

2. **What happens when a foreach array is empty?**

   The body does not run.

3. **Why can a loop become infinite?**

   Its exit condition never becomes false and it has no other exit.

## Solved coding challenge

Calculate the sum of all numbers in an array with a loop.

```php
<?php
$values = [4, 7, 2, 9];
$total = 0;
foreach ($values as $value) {
    $total += $value;
}
echo "Total: {$total}";
```

| [Previous: Return Values with match](029-return-values-with-match.md) | [All chapters](../README.md) | [Next: Repeat while a Condition Is True](031-repeat-while-a-condition-is-true.md) |
| --- | :---: | ---: |


## References

- [Loops](https://www.php.net/manual/en/language.control-structures.php)
