# 048 - Use Built-in Array Functions

**Course section:** PHP arrays

**Prerequisites:** Chapter 047 - Work with Multidimensional Arrays

**Core idea:** Inspect arrays and find values

| [Previous: Work with Multidimensional Arrays](047-work-with-multidimensional-arrays.md) | [All chapters](../README.md) | [Next: Explore PHP Superglobals](049-explore-php-superglobals.md) |
| --- | :---: | ---: |

## Inspect arrays and find values

Common helpers include `count`, `array_keys`, `array_values`, `in_array`, and `array_search`. Use strict matching with `in_array($value, $array, true)` when type should match.

```php
<?php
$roles = ["reader", "editor"];
if (in_array("editor", $roles, true)) {
    echo "Editing is allowed";
}
```

`array_search` returns a key or false, so compare the result with `!== false`.

## Transform, filter, and reduce

`array_map` transforms each value, `array_filter` keeps values that meet a condition, and `array_reduce` combines a list into one result.

```php
$prices = [10, 15, 20];
$withTax = array_map(fn(int $price): float => $price * 1.08, $prices);
$large = array_filter($prices, fn(int $price): bool => $price >= 15);
$total = array_reduce($prices, fn(int $sum, int $price): int => $sum + $price, 0);
```

Understand whether a helper preserves keys. Reindex a filtered list with `array_values` if a sequential list is required.

## Solved review questions

1. **How do you request strict matching with `in_array`?**

   Pass `true` as the third argument.

2. **What does `array_map` do?**

   It applies a callback to values and returns a transformed array.

3. **What should you do if array_search can return key zero?**

   Compare its result strictly with `false`.

## Solved exercises

1. **Count the values in `$items`.**

   `count($items)`.

2. **Keep only positive numbers.**

   `array_filter($numbers, fn($n) => $n > 0)`.

3. **Sum values starting from zero.**

   Use `array_reduce($values, fn($sum, $value) => $sum + $value, 0)`.

## Solved coding challenge

Normalize a list of tags, remove blanks, and keep only unique non-empty tags.

```php
<?php
$tags = [" PHP ", "arrays", "", "php", "loops"];
$normalized = array_map(fn(string $tag): string => strtolower(trim($tag)), $tags);
$nonEmpty = array_filter($normalized, fn(string $tag): bool => $tag !== "");
$unique = array_values(array_unique($nonEmpty));
print_r($unique);
```

| [Previous: Work with Multidimensional Arrays](047-work-with-multidimensional-arrays.md) | [All chapters](../README.md) | [Next: Explore PHP Superglobals](049-explore-php-superglobals.md) |
| --- | :---: | ---: |


## References

- [Array functions](https://www.php.net/manual/en/ref.array.php)
