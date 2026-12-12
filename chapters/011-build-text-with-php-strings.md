# 011 - Build Text with PHP Strings

**Course section:** PHP strings

**Prerequisites:** Chapter 010 - Work with PHP Data Types

**Core idea:** Create string values

| [Previous: Work with PHP Data Types](010-work-with-php-data-types.md) | [All chapters](../README.md) | [Next: Transform Text with String Functions](012-transform-text-with-string-functions.md) |
| --- | :---: | ---: |

## Create string values

A string is a sequence of characters. PHP supports single-quoted and double-quoted strings. Single quotes are useful for literal text; double quotes also interpret variables and some escape sequences.

```php
<?php
$single = 'A literal string';
$name = "Mina";
$double = "Hello, {$name}!";
echo $double;
```

Braces clearly mark a variable inside an interpolated string. A string can contain Unicode text, but always use a consistent encoding such as UTF-8 when reading or writing web content.

## Use heredoc and nowdoc for multiline text

Heredoc behaves like a double-quoted string and can interpolate variables. Nowdoc behaves like a single-quoted string and keeps variable text literal.

```php
<?php
$city = "Pune";
$notice = <<<TEXT
Welcome to {$city}.
Please read the signs.
TEXT;
echo $notice;
```

Use these forms when multiline text is clearer than many concatenations. They do not automatically escape HTML or SQL.

## Solved review questions

1. **Which quote style interpolates variables?**

   Double quotes and heredoc can interpolate variables.

2. **Does nowdoc interpolate variables?**

   No. It preserves variable-looking text literally.

3. **Does a PHP string automatically become safe HTML?**

   No. Escape it for the output context before placing untrusted text in a page.

## Solved exercises

1. **Create a single-quoted string containing the text `It's ready`.**

   Escape the apostrophe: `$message = 'It\'s ready';` or use double quotes.

2. **Interpolate a name in a greeting.**

   `$message = "Hello, {$name}!";`

3. **Which multiline form keeps `$name` literal?**

   Nowdoc.

## Solved coding challenge

Build a multiline welcome notice using a double-quoted heredoc.

```php
<?php
$learner = "Ari";
$track = "PHP basics";
$notice = <<<TEXT
Welcome, {$learner}!
Your learning track is {$track}.
TEXT;
echo $notice;
```

| [Previous: Work with PHP Data Types](010-work-with-php-data-types.md) | [All chapters](../README.md) | [Next: Transform Text with String Functions](012-transform-text-with-string-functions.md) |
| --- | :---: | ---: |


## References

- [Strings](https://www.php.net/manual/en/language.types.string.php)
