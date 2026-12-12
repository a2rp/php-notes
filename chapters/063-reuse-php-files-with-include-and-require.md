# 063 - Reuse PHP Files with Include and Require

**Course section:** Dates and reusable application building blocks

**Prerequisites:** Chapter 004 - Write Basic PHP Syntax

**Core idea:** Include files to reuse page fragments and application setup, choosing the failure behavior and file path deliberately.

| [Previous: Format Dates and Times in PHP](062-format-dates-and-times-in-php.md) | [All chapters](../README.md) | [Next: Work with Files in PHP](064-work-with-files-in-php.md) |
| --- | :---: | ---: |

## Reuse a shared page fragment

Put repeated markup in a separate file and include it where needed.

```php
<!-- includes/site-header.php -->
<header>
    <a href="/">Field Notes</a>
    <nav><a href="/about.php">About</a></nav>
</header>
```

```php
<?php include __DIR__ . "/includes/site-header.php"; ?>
<main><h1>Welcome</h1></main>
<?php include __DIR__ . "/includes/site-footer.php"; ?>
```

`__DIR__` is the directory of the current PHP file. Building paths from it is more predictable than relying on the process's current working directory.

## Choose the right include form

- `include` emits a warning if the file is missing and script execution continues.
- `require` emits an error and stops execution if the file is missing. Use it for essential setup, such as a database connection file.
- `include_once` includes a file at most once during the request.
- `require_once` requires a file at most once during the request.

```php
<?php
require_once __DIR__ . "/config/bootstrap.php";
include __DIR__ . "/includes/optional-banner.php";
?>
```

The `_once` forms help avoid redeclaring functions or classes when several files depend on the same definition. They do not replace clear dependency design.

## Pass data into an included template

An included PHP file runs in the scope where it is included, so variables already defined there are available to the template. Escape values at the output point.

```php
<?php
$pageTitle = "Workshop schedule";
$safeTitle = htmlspecialchars($pageTitle, ENT_QUOTES, "UTF-8");
include __DIR__ . "/templates/page-heading.php";
?>
```

```php
<!-- templates/page-heading.php -->
<h1><?= $safeTitle ?></h1>
```

Avoid putting secrets or executable files in a publicly downloadable folder. Keep configuration outside the public web root when the hosting setup allows it.

## Solved review questions

1. **When should you prefer `require`?** When the page cannot work without that file, such as required configuration or a class definition.
2. **What happens after a missing `include`?** PHP reports a warning and continues, although later code can still fail if it needed the file.
3. **Why use `__DIR__`?** It anchors the path to the source file's directory instead of an uncertain working directory.
4. **Does `include_once` make an untrusted file safe?** No. Only include files you control and intend to execute.

## Solved exercises

1. **Require a local configuration file exactly once.**

```php
require_once __DIR__ . "/config/app.php";
```

2. **Use a shared footer when it is optional.**

```php
include __DIR__ . "/includes/footer.php";
```

3. **Why can `include "parts/header.php"` break after moving the script?** Its relative path depends on PHP's current working directory. Anchor it with `__DIR__`.

## Solved coding challenge: reusable page shell

Create two pages that use the same header fragment and provide their own title.

```php
<?php
// about.php
$title = "About the studio";
require __DIR__ . "/templates/header.php";
?>
<main><p>We build small learning projects.</p></main>
```

```php
<?php
// templates/header.php
$safeTitle = htmlspecialchars($title, ENT_QUOTES, "UTF-8");
?>
<!doctype html>
<html lang="en">
<head><meta charset="utf-8"><title><?= $safeTitle ?></title></head>
<body><header><a href="/">Studio</a></header>
```

For another page, set a different `$title` and require the same template. A production layout should also include a closing footer and validated page content.

| [Previous: Format Dates and Times in PHP](062-format-dates-and-times-in-php.md) | [All chapters](../README.md) | [Next: Work with Files in PHP](064-work-with-files-in-php.md) |
| --- | :---: | ---: |

## References

- [include and require](https://www.php.net/manual/en/language.control-structures.php)
