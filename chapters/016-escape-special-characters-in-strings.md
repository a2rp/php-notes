# 016 - Escape Special Characters in Strings

**Course section:** PHP values and expressions

**Prerequisites:** Chapter 015 - Extract Parts of a String

**Core idea:** Escape characters inside string literals

| [Previous: Extract Parts of a String](015-extract-parts-of-a-string.md) | [All chapters](../README.md) | [Next: Work with PHP Numbers](017-work-with-php-numbers.md) |
| --- | :---: | ---: |

## Escape characters inside string literals

A backslash can introduce an escape sequence in a double-quoted string, such as `\n` for a newline and `\t` for a tab. In a single-quoted string, only the escaped quote and backslash have special meaning.

```php
<?php
$lines = "First line\nSecond line";
$quote = 'It\'s ready';
echo $lines . PHP_EOL . $quote;
```

Use `PHP_EOL` when building command-line output that should use the operating system's line ending. HTML normally uses tags such as `<br>` for visual line breaks rather than relying on raw newline characters.

## Escape output for its destination

Escaping a PHP string literal and escaping output are different jobs. For HTML text, use `htmlspecialchars($value, ENT_QUOTES, 'UTF-8')`. For a URL, encode the correct URL component. For SQL, use prepared statements. A string should be encoded for the context where it will be used.

```php
$suppliedName = "<script>alert(1)</script>";
echo htmlspecialchars($suppliedName, ENT_QUOTES, 'UTF-8');
```

Do not use `addslashes` as a general security solution.

## Solved review questions

1. **What does `\n` represent in a double-quoted string?**

   A newline character.

2. **What is the difference between a PHP literal escape and HTML escaping?**

   A literal escape controls how source text forms a string; HTML escaping encodes data for safe HTML output.

3. **Should `addslashes` be used to protect SQL queries?**

   No. Use prepared statements with bound parameters.

## Solved exercises

1. **Make two lines in terminal output.**

   Use `"first\nsecond"` or concatenate with `PHP_EOL`.

2. **Safely display a user-provided value as HTML text.**

   Call `htmlspecialchars($value, ENT_QUOTES, 'UTF-8')`.

3. **How should a value be added to SQL?**

   Bind it as a parameter in a prepared statement.

## Solved coding challenge

Display a name in a heading and preserve a newline in terminal output.

```php
<?php
$name = "Riya <Coder>";
echo "Name: " . $name . PHP_EOL;
echo '<h1>' . htmlspecialchars($name, ENT_QUOTES, 'UTF-8') . '</h1>';
```

| [Previous: Extract Parts of a String](015-extract-parts-of-a-string.md) | [All chapters](../README.md) | [Next: Work with PHP Numbers](017-work-with-php-numbers.md) |
| --- | :---: | ---: |


## References

- [String syntax](https://www.php.net/manual/en/language.types.string.php)
