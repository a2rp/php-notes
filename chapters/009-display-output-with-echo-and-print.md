# 009 - Display Output with echo and print

**Course section:** PHP foundations

**Prerequisites:** Chapter 008 - Understand PHP Variable Scope

**Core idea:** Use echo for output

| [Previous: Understand PHP Variable Scope](008-understand-php-variable-scope.md) | [All chapters](../README.md) | [Next: Work with PHP Data Types](010-work-with-php-data-types.md) |
| --- | :---: | ---: |

## Use echo for output

`echo` outputs one or more strings and has no return value. It is the common choice for displaying output in PHP templates.

```php
<?php
$name = "Leena";
echo "Hello, ", $name, "!";
```

Concatenation with the dot operator is also common:

```php
echo "Hello, " . $name . "!";
```

Use an explicit separator when outputting multiple pieces so the result is readable.

## Use print for one string

`print` outputs one string and returns the integer `1`. That return value is rarely needed, so `echo` is often used for regular output.

```php
<?php
print "PHP can display this line.";
```

Both constructs can output HTML, but dynamic values inserted into HTML must be escaped for their context. Output is not automatically safe just because it came from a PHP variable.

## Solved review questions

1. **Which construct can output multiple comma-separated strings?**

   `echo`.

2. **What value does `print` return?**

   The integer `1`.

3. **Does `echo` automatically escape HTML?**

   No. Escape dynamic text, for example with `htmlspecialchars` for HTML text.

## Solved exercises

1. **Print a greeting with a name variable using concatenation.**

   `echo "Hello, " . $name . "!";`

2. **Which is usually simpler for ordinary output, echo or print?**

   `echo` is commonly used because its return value is not needed.

3. **Safely print a name in an HTML heading.**

   `echo '<h1>' . htmlspecialchars($name, ENT_QUOTES, 'UTF-8') . '</h1>';`

## Solved coding challenge

Print a two-line summary using both output constructs.

```php
<?php
$topic = "PHP output";
echo "Topic: ", $topic, PHP_EOL;
print "The print construct returns 1.";
```

| [Previous: Understand PHP Variable Scope](008-understand-php-variable-scope.md) | [All chapters](../README.md) | [Next: Work with PHP Data Types](010-work-with-php-data-types.md) |
| --- | :---: | ---: |


## References

- [Output](https://www.php.net/manual/en/language.basic-syntax.php)
