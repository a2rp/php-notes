# 064 - Work with Files in PHP

**Course section:** Dates and reusable application building blocks

**Prerequisites:** Chapter 063 - Reuse PHP Files with Include and Require

**Core idea:** PHP can inspect and manipulate files on the server, so use controlled paths, check permissions, and handle failures explicitly.

| [Previous: Reuse PHP Files with Include and Require](063-reuse-php-files-with-include-and-require.md) | [All chapters](../README.md) | [Next: Open, Read, and Close Files](065-open-read-and-close-files.md) |
| --- | :---: | ---: |

## Understand server-side file paths

PHP reads files from the server's filesystem, not directly from the visitor's computer. Build paths from a known directory, and do not let raw request input choose arbitrary paths.

```php
<?php
$dataDirectory = __DIR__ . "/data";
$notesPath = $dataDirectory . "/notes.txt";
?>
```

Keep user uploads and writable data separate from PHP code. Configure permissions so the web process can access only the directories it needs.

## Check a file before using it

```php
<?php
$path = __DIR__ . "/data/notes.txt";

if (!file_exists($path)) {
    echo "The notes file does not exist.";
} elseif (!is_file($path)) {
    echo "The path is not a regular file.";
} elseif (!is_readable($path)) {
    echo "The file cannot be read.";
} else {
    echo "Bytes: " . filesize($path);
}
?>
```

Filesystem checks can become outdated between the check and the later operation. Always handle failure from the operation itself as well.

## Read a small text file

For a small file, `file_get_contents` reads the contents into one string. Check its result because `false` indicates failure.

```php
<?php
$path = __DIR__ . "/data/welcome.txt";
$contents = @file_get_contents($path);

if ($contents === false) {
    echo "Could not read the welcome file.";
} else {
    echo nl2br(htmlspecialchars($contents, ENT_QUOTES, "UTF-8"));
}
?>
```

The `@` operator suppresses a warning; use it only when the code immediately handles failure and you have a deliberate reason to suppress expected diagnostics. During development, visible errors are usually more useful.

## Write only to a controlled location

`file_put_contents` can create a file or replace its contents. Append with `FILE_APPEND` when that behavior is intended.

```php
<?php
$logPath = __DIR__ . "/data/activity.log";
$line = date("c") . " - page viewed\n";
$bytesWritten = file_put_contents($logPath, $line, FILE_APPEND | LOCK_EX);

if ($bytesWritten === false) {
    echo "The log could not be written.";
}
?>
```

Never build a filesystem path by concatenating an unchecked filename from a request. Validate identifiers against an allowlist and keep write permissions narrow.

## Solved review questions

1. **Does PHP read a visitor's local file using `file_get_contents("notes.txt")`?** No. That path refers to the server's filesystem.
2. **Why use `__DIR__`?** It provides a stable base path tied to the PHP source file.
3. **Is `file_exists` enough to guarantee a read succeeds?** No. Permissions or filesystem state can change; handle the actual read result.
4. **Why avoid user-controlled file paths?** An attacker could try to access or overwrite files outside the intended data directory.

## Solved exercises

1. **Check whether a path is a readable regular file.**

```php
if (is_file($path) && is_readable($path)) {
    // Attempt the read and still check its result.
}
```

2. **Append one line to a local log and lock while writing.** Use `file_put_contents($logPath, $line, FILE_APPEND | LOCK_EX)` and compare the result with `false`.

3. **Why escape file contents before showing them in an HTML page?** A text file may contain markup. `htmlspecialchars` renders it as text rather than executable HTML.

## Solved coding challenge: safe text preview

Build a page that reads one fixed server-side file and displays a safe preview.

```php
<?php
$path = __DIR__ . "/data/announcement.txt";
$content = is_file($path) && is_readable($path)
    ? file_get_contents($path)
    : false;
?>
<h1>Announcement</h1>
<?php if ($content === false): ?>
    <p>The announcement is currently unavailable.</p>
<?php else: ?>
    <pre><?= htmlspecialchars($content, ENT_QUOTES, "UTF-8") ?></pre>
<?php endif; ?>
```

| [Previous: Reuse PHP Files with Include and Require](063-reuse-php-files-with-include-and-require.md) | [All chapters](../README.md) | [Next: Open, Read, and Close Files](065-open-read-and-close-files.md) |
| --- | :---: | ---: |

## References

- [Filesystem functions](https://www.php.net/manual/en/book.filesystem.php)
