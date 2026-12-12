# 034 - Process Arrays with foreach

**Course section:** PHP loops and functions

**Prerequisites:** Chapter 033 - Count Repetitions with for

**Core idea:** Visit every value in an array

| [Previous: Count Repetitions with for](033-count-repetitions-with-for.md) | [All chapters](../README.md) | [Next: Stop a Loop with break](035-stop-a-loop-with-break.md) |
| --- | :---: | ---: |

## Visit every value in an array

`foreach` visits each array element without requiring a numeric index. It is usually the clearest loop for processing an entire array.

```php
<?php
$colors = ["teal", "amber", "violet"];
foreach ($colors as $color) {
    echo $color . PHP_EOL;
}
```

For associative arrays, use a key and value pair:

```php
$scores = ["Mira" => 92, "Omar" => 87];
foreach ($scores as $name => $score) {
    echo "{$name}: {$score}" . PHP_EOL;
}
```

By default, the loop variable receives a value copy. If you need to modify original elements, use a reference carefully and call `unset($value)` after the loop to avoid accidental later writes through the reference.

## Solved review questions

1. **Does foreach require numeric array keys?**

   No. It can process indexed or associative arrays.

2. **How do you receive both key and value?**

   Use `foreach ($array as $key => $value)`.

3. **Why unset a reference loop variable afterward?**

   It remains a reference to the final element and could unintentionally modify it later.

## Solved exercises

1. **Print each city in `$cities`.**

   Use `foreach ($cities as $city) { echo $city; }`.

2. **Print key and value from a price map.**

   Use `foreach ($prices as $product => $price)`.

3. **Which loop is appropriate for an associative map?**

   `foreach`.

## Solved coding challenge

Print the names of products priced below 20.

```php
<?php
$prices = ["Notebook" => 12.50, "Lamp" => 24.00, "Pen set" => 8.25];
foreach ($prices as $product => $price) {
    if ($price < 20) {
        echo "{$product}: $" . number_format($price, 2) . PHP_EOL;
    }
}
```

| [Previous: Count Repetitions with for](033-count-repetitions-with-for.md) | [All chapters](../README.md) | [Next: Stop a Loop with break](035-stop-a-loop-with-break.md) |
| --- | :---: | ---: |


## References

- [foreach](https://www.php.net/manual/en/control-structures.foreach.php)
