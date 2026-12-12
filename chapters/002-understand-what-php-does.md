# 002 - Understand What PHP Does

**Course section:** PHP foundations

**Prerequisites:** Chapter 001 - Follow a Practical Path into PHP

**Core idea:** Understand What PHP Does is a building block in writing and running beginner PHP programs.

| [Previous: Follow a Practical Path into PHP](001-follow-a-practical-path-into-php.md) | [All chapters](../README.md) | [Next: Run PHP on Your Computer](003-run-php-on-your-computer.md) |
| --- | :---: | ---: |

## PHP runs before the browser receives a page

PHP is a server-side language. A web server can pass a requested PHP file to the PHP runtime. PHP evaluates the code and produces a response, often HTML. The browser receives the response and renders it.

A basic request has three parts:

1. A browser requests a URL.
2. The server runs the PHP file and builds a response.
3. The browser displays the returned HTML.

A visitor should not receive the original PHP source as page content. Keep secrets and server-only logic in PHP, and return only the information the page needs.

## Combine PHP and HTML

PHP can output markup with `echo`, or it can switch between PHP and HTML in a template:

```php
<?php
$pageTitle = "Trail Notes";
?>
<!doctype html>
<html lang="en">
<head><title><?= htmlspecialchars($pageTitle, ENT_QUOTES, 'UTF-8') ?></title></head>
<body>
    <h1><?= htmlspecialchars($pageTitle, ENT_QUOTES, 'UTF-8') ?></h1>
</body>
</html>
```

The `<?= ... ?>` form prints an expression. Escape dynamic text with `htmlspecialchars` when inserting it into HTML text or quoted attributes.

PHP can also produce non-HTML data, such as JSON, when a server endpoint sets the matching response header.

## Solved review questions

1. **Where is PHP evaluated in the common web setup?**

   On the server, before the response is returned to the browser.

2. **What does the browser normally receive?**

   The generated response, such as HTML, rather than the PHP source.

3. **Can PHP produce responses other than HTML?**

   Yes. It can produce JSON, plain text, files, and other response formats.

## Solved exercises

1. **Describe the three steps in a PHP page request.**

   Browser sends a request, server executes PHP, server returns a response for the browser to render.

2. **Should a database password be printed into an HTML page?**

   No. Credentials must remain server-side and must not be included in a visitor response.

3. **Which function safely encodes text for HTML output?**

   `htmlspecialchars`, with the appropriate flags and character encoding.

## Solved coding challenge

Create a tiny server-rendered greeting page with a dynamic name.

```php
<?php
$name = "Ravi";
?>
<!doctype html>
<html lang="en">
<body>
    <h1>Hello, <?= htmlspecialchars($name, ENT_QUOTES, 'UTF-8') ?>!</h1>
</body>
</html>
```

| [Previous: Follow a Practical Path into PHP](001-follow-a-practical-path-into-php.md) | [All chapters](../README.md) | [Next: Run PHP on Your Computer](003-run-php-on-your-computer.md) |
| --- | :---: | ---: |


## References

- [Introduction to PHP](https://www.php.net/manual/en/introduction.php)
