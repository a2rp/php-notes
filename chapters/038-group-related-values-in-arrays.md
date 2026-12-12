# 038 - Group Related Values in Arrays

**Course section:** PHP arrays

**Prerequisites:** Chapter 037 - Create Reusable PHP Functions

**Core idea:** Store multiple values in one array

| [Previous: Create Reusable PHP Functions](037-create-reusable-php-functions.md) | [All chapters](../README.md) | [Next: Use Indexed PHP Arrays](039-use-indexed-php-arrays.md) |
| --- | :---: | ---: |

## Store multiple values in one array

A PHP array is an ordered map. It can associate keys with values, using integer or string keys. This lets one structure represent a list, a lookup table, or nested data.

```php
<?php
$colors = ["teal", "gold", "plum"];
$profile = ["name" => "Ari", "active" => true];
```

Use a list for values that belong together in order. Use an associative array when each value needs a descriptive key.

## Arrays can contain other arrays

A multidimensional array stores arrays inside an array. Each nested array can represent one row or record.

```php
$products = [
    ["name" => "Notebook", "price" => 12.5],
    ["name" => "Lamp", "price" => 24.0],
];
```

Array values can have different types, but a consistent shape makes data easier to work with. Validate input before treating external arrays as trusted records.

## Solved review questions

1. **What does a PHP array map keys to?**

   Values.

2. **Can an array key be a string?**

   Yes. Associative arrays use descriptive string keys.

3. **What is a multidimensional array?**

   An array containing other arrays.

## Solved exercises

1. **Create an array of three colors.**

   `$colors = ["teal", "gold", "plum"];`

2. **Create a map with a person's name and active status.**

   `$person = ["name" => "Ari", "active" => true];`

3. **Represent two products as rows.**

   Use a list containing two associative arrays, each with name and price keys.

## Solved coding challenge

Calculate the total price of three products from an array of records.

```php
<?php
$products = [
    ["name" => "Pen", "price" => 2.50],
    ["name" => "Book", "price" => 8.00],
    ["name" => "Folder", "price" => 3.25],
];
$total = 0;
foreach ($products as $product) {
    $total += $product["price"];
}
printf("Total: $%.2f", $total);
```

| [Previous: Create Reusable PHP Functions](037-create-reusable-php-functions.md) | [All chapters](../README.md) | [Next: Use Indexed PHP Arrays](039-use-indexed-php-arrays.md) |
| --- | :---: | ---: |


## References

- [Arrays](https://www.php.net/manual/en/language.types.array.php)
