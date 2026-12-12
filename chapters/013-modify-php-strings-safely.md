# 013 - Modify PHP Strings Safely

**Course section:** PHP strings

**Prerequisites:** Chapter 012 - Transform Text with String Functions

**Core idea:** Replace part of a string

| [Previous: Transform Text with String Functions](012-transform-text-with-string-functions.md) | [All chapters](../README.md) | [Next: Join Strings with Concatenation](014-join-strings-with-concatenation.md) |
| --- | :---: | ---: |

## Replace part of a string

Use `str_replace` when the text to replace is known. It returns a new string and leaves the original variable unchanged unless you assign the result.

```php
<?php
$sentence = "Tea is ready";
$updated = str_replace("Tea", "Coffee", $sentence);
echo $updated; // Coffee is ready
```

Search and replacement can also use arrays of values. For patterns, use regular-expression functions such as `preg_replace`, covered later in this course.

## Remove or normalize selected characters

You can replace a known character, trim outside whitespace, or normalize repeated spaces. Be careful not to change data in a way that loses meaning. For example, do not silently strip punctuation from a person's name or an address.

```php
$phone = "555.010.2020";
$plainPhone = str_replace(".", "", $phone);
```

String replacement is not context-aware escaping. When outputting text in HTML, use `htmlspecialchars`; for SQL, use prepared statements rather than replacing quotes by hand.

## Solved review questions

1. **Does `str_replace` mutate its input string?**

   No. It returns the changed string; assign the result if you want to keep it.

2. **Should SQL input be made safe by replacing quote characters?**

   No. Use a parameterized query.

3. **Which function escapes text for HTML?**

   `htmlspecialchars` with suitable flags and encoding.

## Solved exercises

1. **Replace `"blue"` with `"green"` in a label.**

   `$label = str_replace("blue", "green", $label);`

2. **Remove dots from a phone string.**

   `$digits = str_replace(".", "", $phone);`

3. **What should you use to escape HTML text?**

   `htmlspecialchars`, not a homemade replacement rule.

## Solved coding challenge

Convert a dash-separated product code to a space-separated display label.

```php
<?php
$productCode = "desk-lamp-small";
$displayLabel = str_replace("-", " ", $productCode);
echo ucwords($displayLabel);
```

| [Previous: Transform Text with String Functions](012-transform-text-with-string-functions.md) | [All chapters](../README.md) | [Next: Join Strings with Concatenation](014-join-strings-with-concatenation.md) |
| --- | :---: | ---: |


## References

- [String functions](https://www.php.net/manual/en/ref.strings.php)
