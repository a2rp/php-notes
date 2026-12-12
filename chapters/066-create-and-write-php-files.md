# 066 - Create and Write PHP Files

**Course section:** Dates and reusable application building blocks

**Prerequisites:** Chapter 065 - Open, Read, and Close Files

**Core idea:** PHP can create or update server-side files, but the write mode and destination determine whether existing content is preserved or replaced.

| [Previous: Open, Read, and Close Files](065-open-read-and-close-files.md) | [All chapters](../README.md) | [Next: Accept File Uploads Safely](067-accept-file-uploads-safely.md) |
| --- | :---: | ---: |

## Create or replace a small file

`file_put_contents` writes a string to a file. Without a flag, it replaces existing contents and creates the file if it does not exist.

```php
<?php
$path = __DIR__ . "/data/summary.txt";
$result = file_put_contents($path, "Weekly summary\n");

if ($result === false) {
    echo "Could not write the summary.";
} else {
    echo "Bytes written: " . $result;
}
?>
```

The destination directory must already exist and be writable. Make sure the application has only the write permissions it needs.

## Append instead of replacing

Use `FILE_APPEND` to add data after the existing content. `LOCK_EX` requests an exclusive lock while PHP writes.

```php
<?php
$path = __DIR__ . "/data/activity.log";
$entry = date("c") . " - report created\n";
$result = file_put_contents($path, $entry, FILE_APPEND | LOCK_EX);

if ($result === false) {
    error_log("Could not append to activity log.");
}
?>
```

A file lock can coordinate cooperating writers, but it is not a complete logging system or a substitute for a database when you need robust concurrent records.

## Choose a file handle mode

```php
<?php
$path = __DIR__ . "/data/first-run.txt";
$handle = fopen($path, "x"); // create only if it does not already exist

if ($handle === false) {
    echo "The file already exists or could not be created.";
} else {
    try {
        $written = fwrite($handle, "Created once\n");
        if ($written === false) {
            throw new RuntimeException("Write failed.");
        }
    } finally {
        fclose($handle);
    }
}
?>
```

Modes `w` and `w+` truncate an existing file. Mode `a` appends. Mode `x` refuses to overwrite an existing path. Pick the behavior intentionally.

## Do not turn request values into arbitrary filenames

Unsafe pattern:

```php
$path = __DIR__ . "/data/" . $_POST["filename"];
```

Instead, map a small validated identifier to a known path:

```php
<?php
$knownFiles = [
    "draft" => __DIR__ . "/data/draft.txt",
    "notes" => __DIR__ . "/data/notes.txt",
];
$key = $_POST["document"] ?? "";

if (!is_string($key) || !array_key_exists($key, $knownFiles)) {
    throw new InvalidArgumentException("Unknown document.");
}

$path = $knownFiles[$key];
?>
```

The example deliberately maps accepted names to fixed locations instead of trusting path fragments from a request.

## Solved review questions

1. **How do you append with `file_put_contents`?** Pass `FILE_APPEND`, optionally combined with `LOCK_EX`.
2. **Which mode avoids overwriting an existing file?** `x` creates a new file and fails when the path already exists.
3. **What does mode `w` do?** It creates the file or truncates an existing file before writing.
4. **Why not let a visitor submit a filename directly?** Path input could be manipulated to target unintended files.

## Solved exercises

1. **Write a line and report failure.**

```php
$written = file_put_contents($path, "Saved\n", FILE_APPEND | LOCK_EX);
if ($written === false) {
    throw new RuntimeException("Unable to save.");
}
```

2. **Create a file only if it is new.** Open it with `fopen($path, "x")` and handle a `false` result.

3. **Why is `is_writable($path)` not a replacement for checking the write result?** Filesystem state can change between the check and the write, and other failures may occur.

## Solved coding challenge: append a visitor note

Accept a short note, reject blank or oversized text, and append it to one fixed file. The value is never used as a path.

```php
<?php
$errors = [];
$rawNote = $_POST["note"] ?? "";
$note = is_string($rawNote) ? trim($rawNote) : "";
$saved = false;

if ($_SERVER["REQUEST_METHOD"] === "POST") {
    if ($note === "") {
        $errors[] = "Enter a note.";
    } elseif (mb_strlen($note) > 300) {
        $errors[] = "Keep the note to 300 characters or fewer.";
    } else {
        $path = __DIR__ . "/data/visitor-notes.txt";
        $line = date("c") . "\t" . str_replace(["\r", "\n"], " ", $note) . PHP_EOL;
        $saved = file_put_contents($path, $line, FILE_APPEND | LOCK_EX) !== false;
        if (!$saved) {
            $errors[] = "The note could not be saved.";
        }
    }
}
?>
<form method="post">
    <label for="note">Short note</label>
    <textarea id="note" name="note" maxlength="300" required></textarea>
    <button type="submit">Save note</button>
</form>
<?php if ($saved): ?><p role="status">Note saved.</p><?php endif; ?>
<?php foreach ($errors as $error): ?>
    <p role="alert"><?= htmlspecialchars($error, ENT_QUOTES, "UTF-8") ?></p>
<?php endforeach; ?>
```

For a production application, add CSRF protection and consider a database instead of a plain text file for user-generated records.

| [Previous: Open, Read, and Close Files](065-open-read-and-close-files.md) | [All chapters](../README.md) | [Next: Accept File Uploads Safely](067-accept-file-uploads-safely.md) |
| --- | :---: | ---: |

## References

- [file_put_contents](https://www.php.net/manual/en/function.file-put-contents.php)
