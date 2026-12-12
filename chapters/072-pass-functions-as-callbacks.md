# 072 - Pass Functions as Callbacks

**Course section:** Dates and reusable application building blocks

**Prerequisites:** Chapter 037 - Create Reusable PHP Functions

**Core idea:** A callback is a function supplied to another function so it can run custom behavior at the right time.

| [Previous: Apply Advanced PHP Filters](071-apply-advanced-php-filters.md) | [All chapters](../README.md) | [Next: Encode and Decode JSON in PHP](073-encode-and-decode-json-in-php.md) |
| --- | :---: | ---: |

## Pass a named function as a callback

PHP functions such as `array_map`, `array_filter`, and `usort` accept callbacks.

```php
<?php
function addTax(float $price): float
{
    return $price * 1.08;
}

$prices = [10.0, 25.0, 40.0];
$withTax = array_map("addTax", $prices);
print_r($withTax);
?>
```

`array_map` calls the callback for each item and returns the transformed values.

## Use a built-in callback

```php
<?php
$names = ["Mira", "  Ravi  ", "Sam"];
$cleanNames = array_map("trim", $names);
?>
```

A string can name a function when a function with that name is available. Use callbacks you control; do not take arbitrary function names from an untrusted request and call them.

## Use an anonymous function or arrow function

```php
<?php
$prices = [12, 30, 55];
$discounted = array_map(static fn (int $price): float => $price * 0.9, $prices);

$longNames = array_filter($names, static function (string $name): bool {
    return strlen($name) >= 4;
});
?>
```

Arrow functions capture variables from the surrounding scope by value:

```php
<?php
$taxRate = 0.08;
$totals = array_map(static fn (float $price): float => $price * (1 + $taxRate), $prices);
?>
```

Use `use ($value)` with a regular closure when you want to import an outer variable. Add `&` only when modifying the captured variable is intentional.

## Sort with a comparison callback

`usort` expects a comparison callback that returns a negative number, zero, or a positive number.

```php
<?php
$products = [
    ["name" => "Notebook", "price" => 8.50],
    ["name" => "Pen", "price" => 1.25],
    ["name" => "Bag", "price" => 24.00],
];

usort($products, static fn (array $a, array $b): int => $a["price"] <=> $b["price"]);
?>
```

The spaceship operator `<=>` makes numeric or string comparisons concise. `usort` reindexes the array with numeric keys.

## Write a function that accepts a callback

```php
<?php
function transformNames(array $names, callable $transform): array
{
    return array_map($transform, $names);
}

$upperNames = transformNames(["mira", "ravi"], "strtoupper");
?>
```

The `callable` type communicates that the parameter can be a function name, closure, or another supported callable form.

## Solved review questions

1. **What is a callback?** A callable value passed to another function for later execution.
2. **What does `array_map` do with a callback?** It calls it for each input item and returns the results.
3. **What should a `usort` comparator return?** Negative for before, zero for equal, and positive for after.
4. **Why avoid callback names from request data?** A request should not control which application functions are invoked.

## Solved exercises

1. **Convert each temperature from Celsius to Fahrenheit.**

```php
$fahrenheit = array_map(static fn (float $c): float => ($c * 9 / 5) + 32, $celsiusValues);
```

2. **Keep only positive values.**

```php
$positive = array_filter($values, static fn (int $value): bool => $value > 0);
```

3. **Sort words alphabetically without case affecting the order.**

```php
usort($words, static fn (string $a, string $b): int => strcasecmp($a, $b));
```

## Solved coding challenge: build a price summary

Given product records, create display labels and sort the records from lowest to highest price.

```php
<?php
$products = [
    ["name" => "Desk lamp", "price" => 22.50],
    ["name" => "Pencil", "price" => 0.75],
    ["name" => "Folder", "price" => 3.20],
];

usort($products, static fn (array $a, array $b): int => $a["price"] <=> $b["price"]);
$labels = array_map(
    static fn (array $item): string => $item["name"] . " - $" . number_format($item["price"], 2),
    $products
);

foreach ($labels as $label) {
    echo htmlspecialchars($label, ENT_QUOTES, "UTF-8") . "<br>";
}
?>
```

| [Previous: Apply Advanced PHP Filters](071-apply-advanced-php-filters.md) | [All chapters](../README.md) | [Next: Encode and Decode JSON in PHP](073-encode-and-decode-json-in-php.md) |
| --- | :---: | ---: |

## References

- [Callable types](https://www.php.net/manual/en/language.types.callable.php)
