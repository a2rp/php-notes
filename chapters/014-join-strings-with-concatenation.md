# 014 - Join Strings with Concatenation

**Course section:** PHP strings

**Prerequisites:** Chapter 013 - Modify PHP Strings Safely

**Core idea:** Join strings with the dot operator

| [Previous: Modify PHP Strings Safely](013-modify-php-strings-safely.md) | [All chapters](../README.md) | [Next: Extract Parts of a String](015-extract-parts-of-a-string.md) |
| --- | :---: | ---: |

## Join strings with the dot operator

PHP uses `.` to concatenate strings. The dot-equals operator `.=` appends text to an existing variable.

```php
<?php
$first = "Ada";
$last = "Lovelace";
$fullName = $first . " " . $last;
echo $fullName;
```

Add spaces and punctuation explicitly. Concatenation joins exactly the values you provide; it does not insert separators automatically.

## Append text in stages

```php
<?php
$message = "Order";
$message .= " #";
$message .= "A104";
echo $message;
```

For a short template, interpolation can be more readable. For a list of many pieces, `implode` can join an array with a chosen separator. Choose the form that makes the output easiest to inspect.

## Solved review questions

1. **Which operator concatenates two strings in PHP?**

   The dot operator, `.`.

2. **What does `.=` do?**

   It appends the right-hand text to the current string variable.

3. **Does concatenation add spaces automatically?**

   No. Add a space explicitly when needed.

## Solved exercises

1. **Join `"Open"` and `"Bench"` with one space.**

   `$name = "Open" . " " . "Bench";`

2. **Append `"!"` to `$message`.**

   `$message .= "!";`

3. **Join array words with commas.**

   `implode(", ", $words)`.

## Solved coding challenge

Build a readable address line from separate values, omitting an optional second line when it is blank.

```php
<?php
$street = "14 Lake Road";
$unit = "";
$city = "Jaipur";
$parts = [$street];
if ($unit !== "") {
    $parts[] = $unit;
}
$parts[] = $city;
echo implode(", ", $parts);
```

| [Previous: Modify PHP Strings Safely](013-modify-php-strings-safely.md) | [All chapters](../README.md) | [Next: Extract Parts of a String](015-extract-parts-of-a-string.md) |
| --- | :---: | ---: |


## References

- [String operators](https://www.php.net/manual/en/language.operators.string.php)
