# 001 - Follow a Practical Path into PHP

**Course section:** PHP foundations

**Prerequisites:** Basic familiarity with files, folders, and using a web browser.

**Core idea:** PHP is a programming language commonly used on a server to build dynamic web pages and web applications.

| [All chapters](../README.md) | [Next: Understand What PHP Does](002-understand-what-php-does.md) |
| --- | ---: |

## What you will learn

This course starts with small PHP statements, then builds up to decisions, loops, functions, arrays, and handling web requests. You will see how PHP code runs and how its output can become part of an HTML response.

PHP is often used on the server. A browser sends a request, the server runs PHP, and the server returns a response such as HTML. The visitor normally receives that response, not the PHP source code.

## How to study each chapter

Read the explanation, type each example into a `.php` file, and run it with a local PHP installation. Compare your output with the example. Then try the solved exercises by covering the answers first and writing your own version.

For command-line examples, save a file as `hello.php` and run `php hello.php`. Web examples need a PHP-capable server. Opening a PHP file directly from disk in a browser does not execute PHP.

## First PHP example

```php
<?php
echo "Hello, PHP!";
```

The opening tag tells PHP where the code begins. `echo` writes output, and the semicolon ends this statement.

PHP can also generate HTML:

```php
<?php
$name = "Mira";
?>
<h1>Welcome, <?= htmlspecialchars($name, ENT_QUOTES, 'UTF-8') ?></h1>
```

The PHP block prepares a value, then the template emits HTML. Escaping text before placing it in HTML helps prevent the browser from treating the value as markup.

## A useful learning sequence

Start with syntax and variables. Learn values and strings before expressions and conditions. Use loops to repeat work, functions to name reusable behavior, and arrays to group related data. Later chapters show how request data arrives from forms and URLs.

## Solved review questions

1. **Where does PHP usually run in a web application?**

   On the server, before the response is sent to the browser.

2. **Does a browser execute a `.php` file opened directly from disk?**

   No. PHP needs to run through PHP itself or a PHP-capable web server.

3. **What does `echo` do?**

   It writes output, such as text or HTML, into the current response.

## Solved exercises

1. **Write a PHP statement that displays `Learning PHP`.**

   `<?php echo "Learning PHP"; ?>`

2. **What command runs `hello.php` in the terminal?**

   `php hello.php`

3. **Why should a value inserted into HTML be escaped?**

   So text supplied as data is not interpreted by the browser as HTML markup.

## Solved coding challenge

Create a small PHP page that welcomes a learner and prints the next course topic.

```php
<?php
$learner = "Sam";
$nextTopic = "PHP variables";
?>
<h1>Welcome, <?= htmlspecialchars($learner, ENT_QUOTES, 'UTF-8') ?></h1>
<p>Next, learn about <?= htmlspecialchars($nextTopic, ENT_QUOTES, 'UTF-8') ?>.</p>
```

| [All chapters](../README.md) | [Next: Understand What PHP Does](002-understand-what-php-does.md) |
| --- | ---: |

## References

- [PHP Manual](https://www.php.net/manual/en/)
