# 045 - Remove Values from Arrays

**Course section:** PHP arrays

**Prerequisites:** Chapter 044 - Add Values to Arrays

**Core idea:** Remove an entry with unset

| [Previous: Add Values to Arrays](044-add-values-to-arrays.md) | [All chapters](../README.md) | [Next: Sort PHP Arrays](046-sort-php-arrays.md) |
| --- | :---: | ---: |

## Remove an entry with unset

Use `unset($array[$key])` to remove an entry by key. Removing an integer key does not automatically renumber the remaining keys.

```php
<?php
$steps = ["plan", "build", "review"];
unset($steps[1]);
print_r($steps); // keys 0 and 2 remain
```

Call `array_values($array)` when you specifically need a zero-based list afterward. Do not reindex associative maps because their descriptive keys carry meaning.

## Remove a range with array_splice

`array_splice` removes and optionally replaces a slice of an array. It changes the original array and reindexes numeric keys in the remaining list.

```php
$colors = ["red", "green", "blue"];
array_splice($colors, 1, 1);
```

Choose based on whether you are removing one keyed entry or a sequence of list values.

## Solved review questions

1. **Does unset renumber numeric keys?**

   No.

2. **How do you reindex the values as a zero-based list?**

   Use `array_values`.

3. **Which function removes a list slice and reindexes numeric keys?**

   `array_splice`.

## Solved exercises

1. **Remove key `draft` from `$status`.**

   `unset($status["draft"]);`

2. **What key remains after removing index 1 from `["a", "b", "c"]` with unset?**

   Index 2 still points to `"c"`.

3. **When should you avoid reindexing?**

   When the array's string keys are meaningful identifiers.

## Solved coding challenge

Remove unavailable product IDs and produce a clean sequential list.

```php
<?php
$productIds = [101, 0, 103, 104];
foreach ($productIds as $key => $id) {
    if ($id === 0) {
        unset($productIds[$key]);
    }
}
$productIds = array_values($productIds);
print_r($productIds);
```

| [Previous: Add Values to Arrays](044-add-values-to-arrays.md) | [All chapters](../README.md) | [Next: Sort PHP Arrays](046-sort-php-arrays.md) |
| --- | :---: | ---: |


## References

- [Array functions](https://www.php.net/manual/en/ref.array.php)
