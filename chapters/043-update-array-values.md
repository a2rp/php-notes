# 043 - Update Array Values

**Course section:** PHP arrays

**Prerequisites:** Chapter 042 - Read Values from Arrays

**Core idea:** Change the value stored at a key

| [Previous: Read Values from Arrays](042-read-values-from-arrays.md) | [All chapters](../README.md) | [Next: Add Values to Arrays](044-add-values-to-arrays.md) |
| --- | :---: | ---: |

## Change the value stored at a key

Assign a new value through the array key to update an existing element.

```php
<?php
$profile = ["name" => "Ira", "active" => false];
$profile["active"] = true;
$profile["name"] = "Ira Sen";
```

An array key that is not present is created when assigned. Make sure that is the intended behavior; a typo in a key can otherwise create a new entry instead of changing the expected one.

## Update nested data carefully

```php
$settings = ["display" => ["theme" => "light"]];
$settings["display"]["theme"] = "dark";
```

Use clear variable names and check that intermediate nested keys exist when dealing with external input. Do not assume submitted data has the shape your application expects.

## Solved review questions

1. **How do you change an existing associative value?**

   Assign to its key, for example `$user["active"] = true;`.

2. **What can a misspelled key do?**

   It can create a new unintended array entry.

3. **Can you update a nested value?**

   Yes, by indexing each nested array level.

## Solved exercises

1. **Change a theme from light to dark.**

   `$settings["theme"] = "dark";`

2. **Change the second indexed value to `"ready"`.**

   `$items[1] = "ready";`

3. **What should you do before updating a nested user-provided key?**

   Validate the array shape and expected key.

## Solved coding challenge

Increase each product's stock count by two.

```php
<?php
$stock = ["Pen" => 5, "Book" => 3];
foreach ($stock as $product => $count) {
    $stock[$product] = $count + 2;
}
print_r($stock);
```

| [Previous: Read Values from Arrays](042-read-values-from-arrays.md) | [All chapters](../README.md) | [Next: Add Values to Arrays](044-add-values-to-arrays.md) |
| --- | :---: | ---: |


## References

- [Array access and modification](https://www.php.net/manual/en/language.types.array.php)
