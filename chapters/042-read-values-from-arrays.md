# 042 - Read Values from Arrays

**Course section:** PHP arrays

**Prerequisites:** Chapter 041 - Create Arrays with PHP Syntax

**Core idea:** Read an array value by key

| [Previous: Create Arrays with PHP Syntax](041-create-arrays-with-php-syntax.md) | [All chapters](../README.md) | [Next: Update Array Values](043-update-array-values.md) |
| --- | :---: | ---: |

## Read an array value by key

Use square brackets with a key to access an array element. An indexed list uses an integer key; an associative array uses a string key.

```php
<?php
$colors = ["blue", "green"];
$profile = ["name" => "Sana"];
echo $colors[1];
echo $profile["name"];
```

Check optional keys before reading them. `isset($array[$key])` returns false when the key is missing or its value is null. `array_key_exists($key, $array)` returns true for a present key even when its value is null.

## Use defaults deliberately

The null coalescing operator can provide a fallback:

```php
$language = $settings["language"] ?? "en";
```

When iterating, `foreach` reads every entry without requiring you to know the keys in advance.

## Solved review questions

1. **What does `isset` return for a present key with a null value?**

   False.

2. **Which function distinguishes a missing key from a present null value?**

   `array_key_exists`.

3. **How can you give a missing setting a default?**

   Use `$settings["key"] ?? $default`.

## Solved exercises

1. **Read `"email"` from an associative array.**

   `$user["email"]` after checking the key when it is optional.

2. **Use `"en"` when the `language` key is missing or null.**

   `$language = $settings["language"] ?? "en";`

3. **Check whether key `status` exists even if it may be null.**

   `array_key_exists("status", $record)`.

## Solved coding challenge

Safely read a nested city value with a default.

```php
<?php
$user = ["address" => ["city" => "Kochi"]];
$city = $user["address"]["city"] ?? "City not provided";
echo $city;
```

| [Previous: Create Arrays with PHP Syntax](041-create-arrays-with-php-syntax.md) | [All chapters](../README.md) | [Next: Update Array Values](043-update-array-values.md) |
| --- | :---: | ---: |


## References

- [Array access](https://www.php.net/manual/en/language.types.array.php)
