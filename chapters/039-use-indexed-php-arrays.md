# 039 - Use Indexed PHP Arrays

**Course section:** PHP arrays

**Prerequisites:** Chapter 038 - Group Related Values in Arrays

**Core idea:** Read an indexed array

| [Previous: Group Related Values in Arrays](038-group-related-values-in-arrays.md) | [All chapters](../README.md) | [Next: Map Values with Associative Arrays](040-map-values-with-associative-arrays.md) |
| --- | :---: | ---: |

## Read an indexed array

An indexed array is a list whose values use integer keys. PHP automatically assigns numeric indexes when values are added without explicit keys. The first automatically assigned index is usually zero.

```php
<?php
$fruits = ["pear", "mango", "plum"];
echo $fruits[0]; // pear
echo $fruits[2]; // plum
```

Use `count($fruits)` to find the number of entries. The last index is not always safely derived as count minus one when keys have been removed or customized; use `array_key_last` when needed.

## Use a list for ordered values

Indexed arrays are useful for steps, names, scores, or other sequences. Keep the meaning of each position consistent. If each position has a separate meaning, an associative array or a small object may be clearer.

## Solved review questions

1. **What key does the first automatic list value get?**

   Usually integer key 0.

2. **How do you access the third item in a zero-based list?**

   With index 2.

3. **Which function returns the number of entries?**

   `count`.

## Solved exercises

1. **Read the second item from `$cities`.**

   `$cities[1]`.

2. **How do you get the last actual array key?**

   Call `array_key_last($array)`.

3. **What should you check before accessing an optional index?**

   Use `array_key_exists` or `isset`, depending on whether a null value counts as present.

## Solved coding challenge

Print a numbered list of three learning tasks.

```php
<?php
$tasks = ["Read the example", "Type the code", "Try the exercise"];
foreach ($tasks as $index => $task) {
    echo ($index + 1) . ". {$task}" . PHP_EOL;
}
```

| [Previous: Group Related Values in Arrays](038-group-related-values-in-arrays.md) | [All chapters](../README.md) | [Next: Map Values with Associative Arrays](040-map-values-with-associative-arrays.md) |
| --- | :---: | ---: |


## References

- [Indexed arrays](https://www.php.net/manual/en/language.types.array.php)
