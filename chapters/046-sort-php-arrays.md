# 046 - Sort PHP Arrays

**Course section:** PHP arrays

**Prerequisites:** Chapter 045 - Remove Values from Arrays

**Core idea:** Sort a list of values

| [Previous: Remove Values from Arrays](045-remove-values-from-arrays.md) | [All chapters](../README.md) | [Next: Work with Multidimensional Arrays](047-work-with-multidimensional-arrays.md) |
| --- | :---: | ---: |

## Sort a list of values

`sort` orders values ascending and reindexes numeric keys. `rsort` orders descending and also reindexes. For numeric data, choose a numeric sort flag when values may otherwise be compared as strings.

```php
<?php
$scores = [42, 7, 105];
sort($scores, SORT_NUMERIC);
print_r($scores); // 7, 42, 105
```

## Preserve associative keys

Use `asort` or `arsort` to sort by values while keeping key associations. Use `ksort` or `krsort` to sort by keys.

```php
$prices = ["Pen" => 2.5, "Book" => 8.0, "Bag" => 25.0];
asort($prices, SORT_NUMERIC);
```

For records sorted by a field, use `usort` with a comparator. It reindexes the outer list, so use a key-preserving sort function when those keys are important.

## Solved review questions

1. **Which function sorts ascending and reindexes a list?**

   `sort`.

2. **Which function sorts associative values while keeping keys?**

   `asort`.

3. **Which function sorts using a custom comparator?**

   `usort`.

## Solved exercises

1. **Sort numbers in descending order.**

   `rsort($numbers, SORT_NUMERIC);`

2. **Sort a price map by its values without losing product names.**

   `asort($prices, SORT_NUMERIC);`

3. **Sort names by their keys.**

   Use `ksort($names);`.

## Solved coding challenge

Sort product records from lowest to highest price.

```php
<?php
$products = [
    ["name" => "Lamp", "price" => 24],
    ["name" => "Pen", "price" => 2],
    ["name" => "Book", "price" => 8],
];
usort($products, fn(array $a, array $b): int => $a["price"] <=> $b["price"]);
foreach ($products as $product) {
    echo $product["name"] . PHP_EOL;
}
```

| [Previous: Remove Values from Arrays](045-remove-values-from-arrays.md) | [All chapters](../README.md) | [Next: Work with Multidimensional Arrays](047-work-with-multidimensional-arrays.md) |
| --- | :---: | ---: |


## References

- [Sorting arrays](https://www.php.net/manual/en/array.sorting.php)
