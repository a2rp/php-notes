# 004 - Write Basic PHP Syntax

**Course section:** PHP foundations

**Prerequisites:** Chapter 003 - Run PHP on Your Computer

**Core idea:** Write Basic PHP Syntax is a building block in writing and running beginner PHP programs.

| [Previous: Run PHP on Your Computer](003-run-php-on-your-computer.md) | [All chapters](../README.md) | [Next: Leave Useful PHP Comments](005-leave-useful-php-comments.md) |
| --- | :---: | ---: |

## Mark PHP code with tags

The standard opening tag is `<?php`. It tells the PHP runtime where PHP code starts. A PHP-only file can omit the closing `?>` tag, which avoids accidentally sending whitespace after the code.

```php
<?php
$message = "A statement ends here";
echo $message;
```

A semicolon ends most PHP statements. Braces group the body of control structures and functions.

## Add PHP to an HTML template

A PHP file can contain both HTML and PHP:

```php
<?php
$heading = "A small page";
?>
<h1><?= htmlspecialchars($heading, ENT_QUOTES, 'UTF-8') ?></h1>
```

The short echo tag `<?= expression ?>` prints the expression. It is useful in templates, especially when the value is escaped for its output context.

## Names and case

PHP variable names begin with `$` and are case-sensitive: `$total` and `$Total` are different variables. Use consistent naming such as `$itemCount`. PHP keywords and built-in constructs are generally case-insensitive, but write them in their conventional lowercase form for readability.

## Solved review questions

1. **What is the standard PHP opening tag?**

   `<?php`.

2. **What punctuation commonly ends a PHP statement?**

   A semicolon.

3. **Are `$score` and `$Score` the same variable?**

   No. PHP variable names are case-sensitive.

## Solved exercises

1. **Complete the output statement:** `echo "Ready"`.

   `echo "Ready";`

2. **Why is it common to omit `?>` at the end of a PHP-only file?**

   It avoids accidental trailing whitespace or output after the PHP code.

3. **Print a variable inside HTML safely.**

   Use `<?= htmlspecialchars($value, ENT_QUOTES, 'UTF-8') ?>` in the appropriate HTML context.

## Solved coding challenge

Write a PHP-only script that stores a course name and prints it with a sentence.

```php
<?php
$courseName = "PHP foundations";
echo "I am studying " . $courseName . ".";
```

| [Previous: Run PHP on Your Computer](003-run-php-on-your-computer.md) | [All chapters](../README.md) | [Next: Leave Useful PHP Comments](005-leave-useful-php-comments.md) |
| --- | :---: | ---: |


## References

- [PHP tags and basic syntax](https://www.php.net/manual/en/language.basic-syntax.php)
