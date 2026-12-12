# 044 - Add Values to Arrays

**Course section:** PHP arrays

**Prerequisites:** Chapter 043 - Update Array Values

**Core idea:** Append an item to a list

| [Previous: Update Array Values](043-update-array-values.md) | [All chapters](../README.md) | [Next: Remove Values from Arrays](045-remove-values-from-arrays.md) |
| --- | :---: | ---: |

## Append an item to a list

Use `$array[] = $value` to append a value at the next integer key. It is concise and works well when building a list.

```php
<?php
$tasks = ["Read", "Practice"];
$tasks[] = "Review";
```

`array_push($array, $value)` can append one or more values and returns the new number of elements. For a single value, the bracket form is usually clearer.

## Add or replace an associative entry

Assign a key to add a named entry. If the key already exists, its value is replaced rather than duplicated.

```php
$profile = ["name" => "Ari"];
$profile["city"] = "Surat";
```

PHP arrays preserve insertion order. Numeric keys can be non-sequential after removals, so do not assume every list has a key equal to its position.

## Solved review questions

1. **How do you append one item to a list?**

   `$items[] = $value;`.

2. **What happens when you assign to an existing associative key?**

   Its value is replaced.

3. **Does array_push return the appended value?**

   No. It returns the new number of elements.

## Solved exercises

1. **Append `"Done"` to `$steps`.**

   `$steps[] = "Done";`

2. **Add a `city` key to `$person`.**

   `$person["city"] = "Surat";`

3. **Which syntax is simplest for appending one item?**

   `$array[] = $value;`

## Solved coding challenge

Build a shopping list by appending three requested items, then print it.

```php
<?php
$shoppingList = [];
$shoppingList[] = "Rice";
$shoppingList[] = "Tomatoes";
$shoppingList[] = "Tea";
foreach ($shoppingList as $item) {
    echo $item . PHP_EOL;
}
```

| [Previous: Update Array Values](043-update-array-values.md) | [All chapters](../README.md) | [Next: Remove Values from Arrays](045-remove-values-from-arrays.md) |
| --- | :---: | ---: |


## References

- [Array operators](https://www.php.net/manual/en/language.operators.array.php)
