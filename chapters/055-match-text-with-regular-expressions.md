# 055 - Match Text with Regular Expressions

**Course section:** PHP pattern matching

**Prerequisites:** Chapter 054 - Read URL Query Data with GET

**Core idea:** Describe a text pattern

| [Previous: Read URL Query Data with GET](054-read-url-query-data-with-get.md) | [All chapters](../README.md) | [Next: Use PHP Regular Expression Functions](056-use-php-regular-expression-functions.md) |
| --- | :---: | ---: |

## Describe a text pattern

A regular expression is a pattern for finding or checking text. PHP's `preg_*` functions use PCRE patterns. A pattern is surrounded by delimiters, commonly forward slashes.

```php
<?php
$code = "AB-4821";
$pattern = '/^[A-Z]{2}-[0-9]{4}$/';
if (preg_match($pattern, $code) === 1) {
    echo "Code format is valid";
}
```

The anchors `^` and `$` require a match to cover the whole string. `[A-Z]` is a character class, and `{2}` requires two characters. Anchors are important when validating a complete value rather than finding a matching substring.

## Use character classes and quantifiers

A character class matches one character from a set. For example, `[0-9]` matches a digit and `[a-z]` a lowercase ASCII letter. Common shortcuts include `\d` for a digit, `\s` for whitespace, and `\w` for a word character.

Quantifiers include `*` for zero or more, `+` for one or more, `?` for optional, and `{m,n}` for a range. Parentheses group a pattern and can capture matched text. Add modifiers after the closing delimiter, such as `i` for case-insensitive matching and `u` for UTF-8 mode.

```php
$pattern = '/^[a-z0-9_-]{3,16}$/i';
```

Regular expressions can become hard to maintain. Keep patterns focused, test normal and invalid examples, and avoid overly complex backtracking patterns on long untrusted strings.

## Solved review questions

1. **What do the `^` and `$` anchors mean?**

   They require a match at the start and end of the subject, respectively.

2. **What does `+` mean in a regex quantifier?**

   One or more of the preceding pattern item.

3. **Why use anchors for full-value validation?**

   Without them, a matching substring could appear inside an otherwise invalid value.

## Solved exercises

1. **Match exactly two uppercase letters followed by four digits.**

   Use `/^[A-Z]{2}[0-9]{4}$/`.

2. **Make a pattern case-insensitive.**

   Add the `i` modifier after its closing delimiter.

3. **Should one complex regex handle every possible email rule?**

   No. Use `filter_var($email, FILTER_VALIDATE_EMAIL)` for basic email format validation and let the application verify address ownership when required.

## Solved coding challenge

Validate a simple inventory code that contains two uppercase letters, a hyphen, and four digits.

```php
<?php
$inventoryCode = "AB-4821";
$valid = preg_match('/^[A-Z]{2}-[0-9]{4}$/', $inventoryCode) === 1;
echo $valid ? "Valid code" : "Invalid code";
```

| [Previous: Read URL Query Data with GET](054-read-url-query-data-with-get.md) | [All chapters](../README.md) | [Next: Use PHP Regular Expression Functions](056-use-php-regular-expression-functions.md) |
| --- | :---: | ---: |


## References

- [PCRE regular expressions](https://www.php.net/manual/en/book.pcre.php)
