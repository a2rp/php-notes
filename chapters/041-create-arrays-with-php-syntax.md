# 041 - Create Arrays with PHP Syntax

**Course section:** PHP arrays

**Prerequisites:** Chapter 040 - Map Values with Associative Arrays

**Core idea:** Prefer the short array syntax

| [Previous: Map Values with Associative Arrays](040-map-values-with-associative-arrays.md) | [All chapters](../README.md) | [Next: Read Values from Arrays](042-read-values-from-arrays.md) |
| --- | :---: | ---: |

## Prefer the short array syntax

The short syntax `[]` creates an array and is the standard style in modern PHP. The older `array(...)` form remains valid and may appear in older code.

```php
<?php
$empty = [];
$days = ["Mon", "Tue", "Wed"];
$settings = ["theme" => "dark", "alerts" => true];
```

A trailing comma after the final element is allowed and makes adding another line easier. Multiline arrays are easier to review when each entry is on its own line.

## Build nested arrays

```php
$team = [
    "name" => "North",
    "members" => ["Ari", "Noah"],
];
```

Use consistent keys and types when arrays represent repeated records. For larger structured data, a class can express the model more clearly.

## Solved review questions

1. **Which syntax is standard for new PHP arrays?**

   Square brackets, such as `[]`.

2. **Can an array be empty?**

   Yes: `$items = [];`.

3. **Can arrays be nested?**

   Yes. An array value can itself be an array.

## Solved exercises

1. **Create an empty array of messages.**

   `$messages = [];`

2. **Create an array with `title` and `year` keys.**

   `$film = ["title" => "Riverlight", "year" => 2024];`

3. **Add a trailing comma to a multiline array. Is it valid?**

   Yes, PHP allows a trailing comma after the final element.

## Solved coding challenge

Create a small schedule containing two days, each with a list of activities, and print the activities.

```php
<?php
$schedule = [
    "Monday" => ["Read", "Practice"],
    "Tuesday" => ["Review", "Build"],
];
foreach ($schedule as $day => $activities) {
    echo $day . ": " . implode(", ", $activities) . PHP_EOL;
}
```

| [Previous: Map Values with Associative Arrays](040-map-values-with-associative-arrays.md) | [All chapters](../README.md) | [Next: Read Values from Arrays](042-read-values-from-arrays.md) |
| --- | :---: | ---: |


## References

- [Array syntax](https://www.php.net/manual/en/language.types.array.php)
