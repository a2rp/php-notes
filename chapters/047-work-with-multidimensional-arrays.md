# 047 - Work with Multidimensional Arrays

**Course section:** PHP arrays

**Prerequisites:** Chapter 046 - Sort PHP Arrays

**Core idea:** Store records as nested arrays

| [Previous: Sort PHP Arrays](046-sort-php-arrays.md) | [All chapters](../README.md) | [Next: Use Built-in Array Functions](048-use-built-in-array-functions.md) |
| --- | :---: | ---: |

## Store records as nested arrays

A multidimensional array contains another array as an element. A common pattern is a list of associative records.

```php
<?php
$students = [
    ["name" => "Mira", "score" => 91],
    ["name" => "Dev", "score" => 84],
];
echo $students[0]["name"];
```

The first index selects a row; the second selects a field. Keep each row's shape consistent so loops can safely read the same keys.

## Loop through rows and fields

```php
foreach ($students as $student) {
    echo $student["name"] . ": " . $student["score"] . PHP_EOL;
}
```

Check external data before accessing nested keys. Use null coalescing for an optional field, but validate required fields and expected types separately.

## Solved review questions

1. **What does `$students[0]["name"]` access?**

   The name field in the first student record.

2. **Why should every row have a consistent shape?**

   Loops can then read fields reliably without special cases for every row.

3. **Can an array contain an associative array?**

   Yes. That is a common way to represent a list of records.

## Solved exercises

1. **Read the price of the first product.**

   `$products[0]["price"]`.

2. **Print the name of each student.**

   Loop with `foreach ($students as $student)` and print `$student["name"]`.

3. **How can an optional nested field have a fallback?**

   Use `$record["address"]["city"] ?? "Unknown"`.

## Solved coding challenge

Find the average score from a list of student records.

```php
<?php
$students = [
    ["name" => "Mira", "score" => 91],
    ["name" => "Dev", "score" => 84],
    ["name" => "Noah", "score" => 95],
];
$total = 0;
foreach ($students as $student) {
    $total += $student["score"];
}
$average = count($students) === 0 ? 0 : $total / count($students);
echo number_format($average, 1);
```

| [Previous: Sort PHP Arrays](046-sort-php-arrays.md) | [All chapters](../README.md) | [Next: Use Built-in Array Functions](048-use-built-in-array-functions.md) |
| --- | :---: | ---: |


## References

- [Multidimensional arrays](https://www.php.net/manual/en/language.types.array.php)
