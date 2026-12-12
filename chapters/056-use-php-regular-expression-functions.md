# 056 - Use PHP Regular Expression Functions

**Course section:** PHP pattern matching

**Prerequisites:** Chapter 055 - Match Text with Regular Expressions

**Core idea:** Use PHP's `preg_*` functions to find, capture, replace, and split text by regular-expression patterns.

| [Previous: Match Text with Regular Expressions](055-match-text-with-regular-expressions.md) | [All chapters](../README.md) | [Next: Send Form Data from HTML to PHP](057-send-form-data-from-html-to-php.md) |
| --- | :---: | ---: |

## Match and capture text with preg_match

`preg_match` checks whether a pattern matches once. It returns 1 for a match, 0 for no match, and false when the pattern cannot be processed. An optional matches array receives the full match and captured groups.

```php
<?php
$date = "2026-12-06";
$result = preg_match('/^(?<year>\d{4})-(?<month>\d{2})-(?<day>\d{2})$/', $date, $matches);
if ($result === false) {
    throw new RuntimeException("Invalid regular expression.");
}
if ($result === 1) {
    echo $matches["year"] . " / " . $matches["month"] . " / " . $matches["day"];
}
```

## Find, replace, and split with patterns

`preg_match_all` collects every match. `preg_replace` replaces matching text. `preg_split` divides a string where a pattern matches. `preg_quote` escapes a literal string so it can safely be inserted as part of a pattern.

```php
$text = "Order 25 ships in 3 days";
preg_match_all('/\d+/', $text, $numbers);
$masked = preg_replace('/\d/', '*', $text);
$words = preg_split('/\s+/', trim($text));
```

Check function results where failure is possible. `preg_replace` can return null for a pattern error. For user-provided literal search text, use `preg_quote` rather than treating it as regex syntax.

## Validate with the right tool

Regex is useful for concise format rules, but it is not a full parser for every data format. Prefer purpose-built validation functions when available, such as `filter_var` for basic email address syntax. A pattern match does not prove that an email inbox exists or that a date is a real calendar date.

## Solved review questions

1. **What can `preg_match` return?**

   1 for a match, 0 for no match, and false for an error.

2. **Which function finds all occurrences?**

   `preg_match_all`.

3. **Why use `preg_quote`?**

   It escapes regex metacharacters in literal text before that text is added to a pattern.

## Solved exercises

1. **Replace every digit in a string with an asterisk.**

   `preg_replace('/\\d/', '*', $text)`.

2. **Split text on one or more whitespace characters.**

   `preg_split('/\\s+/', trim($text))`.

3. **How do you distinguish no match from a regex error?**

   Compare the return value strictly: zero means no match and false means an error.

## Solved coding challenge

Extract all numbers from a message and print how many were found.

```php
<?php
$message = "Room 12 has 4 chairs and 2 desks.";
$result = preg_match_all('/\\d+/', $message, $matches);
if ($result === false) {
    throw new RuntimeException("Could not process the pattern.");
}
echo "Numbers found: {$result}" . PHP_EOL;
echo implode(", ", $matches[0]);
```

| [Previous: Match Text with Regular Expressions](055-match-text-with-regular-expressions.md) | [All chapters](../README.md) | [Next: Send Form Data from HTML to PHP](057-send-form-data-from-html-to-php.md) |
| --- | :---: | ---: |

## References

- [preg_match](https://www.php.net/manual/en/function.preg-match.php)
