# 015 - Extract Parts of a String

**Course section:** PHP strings

**Prerequisites:** Chapter 014 - Join Strings with Concatenation

**Core idea:** Extract a substring

| [Previous: Join Strings with Concatenation](014-join-strings-with-concatenation.md) | [All chapters](../README.md) | [Next: Escape Special Characters in Strings](016-escape-special-characters-in-strings.md) |
| --- | :---: | ---: |

## Extract a substring

Use `substr` to extract a portion of a string by byte offset. A positive offset counts from the beginning; a negative offset counts from the end. An optional length controls how many bytes to return.

```php
<?php
$code = "ITEM-4821";
echo substr($code, 5);    // 4821
echo substr($code, 0, 4); // ITEM
```

When a string contains UTF-8 text, byte offsets may split a visible character. Use multibyte functions such as `mb_substr` for character-based slicing when the extension is available.

## Find a position before slicing

`strpos` returns the byte position of the first match or `false`. Use strict comparison because zero is a valid position.

```php
$filename = "report.csv";
$dot = strpos($filename, ".");
if ($dot !== false) {
    $extension = substr($filename, $dot + 1);
}
```

Do not assume user input contains the delimiter. Check the result before slicing.

## Solved review questions

1. **What does a negative `substr` offset count from?**

   From the end of the string.

2. **Does `substr` operate in visible Unicode characters?**

   It operates on bytes. Use multibyte functions for character-aware slicing.

3. **Why compare a `strpos` result to `false` strictly?**

   A match at the first character has position zero.

## Solved exercises

1. **Get the last four bytes of `"ITEM-4821"`.**

   `substr("ITEM-4821", -4)`.

2. **Get the first four characters of an ASCII product code.**

   `substr($code, 0, 4)`.

3. **What should happen when a delimiter is absent?**

   Handle that case explicitly instead of slicing with an invalid position.

## Solved coding challenge

Extract the numeric part after a hyphen, returning an empty string when no hyphen exists.

```php
<?php
function codeNumber(string $code): string
{
    $separator = strpos($code, "-");
    return $separator === false ? "" : substr($code, $separator + 1);
}

echo codeNumber("ITEM-4821");
```

| [Previous: Join Strings with Concatenation](014-join-strings-with-concatenation.md) | [All chapters](../README.md) | [Next: Escape Special Characters in Strings](016-escape-special-characters-in-strings.md) |
| --- | :---: | ---: |


## References

- [substr](https://www.php.net/manual/en/function.substr.php)
