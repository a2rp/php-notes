# 040 - Map Values with Associative Arrays

**Course section:** PHP arrays

**Prerequisites:** Chapter 039 - Use Indexed PHP Arrays

**Core idea:** Give values descriptive keys

| [Previous: Use Indexed PHP Arrays](039-use-indexed-php-arrays.md) | [All chapters](../README.md) | [Next: Create Arrays with PHP Syntax](041-create-arrays-with-php-syntax.md) |
| --- | :---: | ---: |

## Give values descriptive keys

An associative array maps string keys to values. It is useful when each value has a named meaning.

```php
<?php
$book = [
    "title" => "Small Systems",
    "author" => "N. Rao",
    "pages" => 240,
];
echo $book["title"];
```

The `=>` operator associates a key with its value. String keys are case-sensitive. Choose one naming style and keep the shape consistent across records.

## Loop over key-value pairs

```php
foreach ($book as $field => $value) {
    echo "{$field}: {$value}" . PHP_EOL;
}
```

Do not assume a requested key exists. Validate or provide a default before using optional data.

## Solved review questions

1. **Which operator links an array key and value?**

   `=>`.

2. **How do you read the title from `$book`?**

   Use `$book["title"]`.

3. **How do you access both key and value in foreach?**

   `foreach ($array as $key => $value)`.

## Solved exercises

1. **Store an email under the key `email`.**

   `$user = ["email" => "learner@example.test"];`

2. **What happens when a key is absent?**

   Reading it can produce a warning or null-like result depending on PHP version and context; check for the key or use a default intentionally.

3. **What is a good key for a product price?**

   A descriptive string such as `"price"`.

## Solved coding challenge

Print a person's name and city from an associative record, with a fallback for a missing city.

```php
<?php
$person = ["name" => "Ari"];
$name = $person["name"] ?? "Unknown";
$city = $person["city"] ?? "Not provided";
echo "{$name} lives in {$city}.";
```

| [Previous: Use Indexed PHP Arrays](039-use-indexed-php-arrays.md) | [All chapters](../README.md) | [Next: Create Arrays with PHP Syntax](041-create-arrays-with-php-syntax.md) |
| --- | :---: | ---: |


## References

- [Associative arrays](https://www.php.net/manual/en/language.types.array.php)
