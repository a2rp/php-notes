# 065 - Open, Read, and Close Files

**Course section:** Dates and reusable application building blocks

**Prerequisites:** Chapter 064 - Work with Files in PHP

**Core idea:** File handles give you control over how a file is opened, read, and closed, which is useful for line-by-line and larger-file processing.

| [Previous: Work with Files in PHP](064-work-with-files-in-php.md) | [All chapters](../README.md) | [Next: Create and Write PHP Files](066-create-and-write-php-files.md) |
| --- | :---: | ---: |

## Open a file with `fopen`

`fopen` returns a file handle on success or `false` on failure. The mode describes what operations are allowed.

| Mode | Purpose |
| --- | --- |
| `r` | Read an existing file from the beginning |
| `r+` | Read and write an existing file |
| `w` | Write from the beginning, creating or truncating the file |
| `a` | Append to the end, creating the file if needed |
| `x` | Create a new file and fail if it already exists |
| `b` | Add to a mode for binary data, such as `rb` or `wb` |

Be especially careful with `w`: opening an existing file in this mode clears its current contents.

```php
<?php
$path = __DIR__ . "/data/notes.txt";
$handle = fopen($path, "r");

if ($handle === false) {
    echo "Could not open the file.";
} else {
    // Read from the handle here.
    fclose($handle);
}
?>
```

## Read a file line by line

Use `fgets` to read one line at a time. This can use less memory than loading a large file all at once.

```php
<?php
$handle = fopen(__DIR__ . "/data/visitors.txt", "r");

if ($handle === false) {
    throw new RuntimeException("Unable to open visitor data.");
}

try {
    while (($line = fgets($handle)) !== false) {
        echo htmlspecialchars($line, ENT_QUOTES, "UTF-8") . "<br>";
    }
} finally {
    fclose($handle);
}
?>
```

The strict `!== false` check matters because a line can contain the string `"0"`, which is false-like in PHP. Always close a successfully opened handle.

## Read a fixed number of bytes

`fread` reads up to a requested number of bytes from the current position. It is useful for binary data or bounded reads.

```php
<?php
$handle = fopen(__DIR__ . "/data/preview.txt", "rb");
if ($handle === false) {
    throw new RuntimeException("Unable to open preview.");
}

try {
    $preview = fread($handle, 512);
} finally {
    fclose($handle);
}

if ($preview === false) {
    echo "The preview could not be read.";
} else {
    echo htmlspecialchars($preview, ENT_QUOTES, "UTF-8");
}
?>
```

## Use a file handle safely

1. Choose the least powerful mode that fits the task.
2. Check the result of `fopen` before reading or writing.
3. Do not open user-selected paths without strict validation and directory boundaries.
4. Close the handle even when processing throws an exception. A `finally` block is a clear way to do this.
5. Check read and write results rather than assuming the operation succeeded.

## Solved review questions

1. **What does `fopen($path, "w")` do to an existing file?** It opens it for writing and truncates its contents.
2. **Why use `!== false` in a line-reading loop?** It distinguishes end-of-file from valid false-like line content such as `"0"`.
3. **When is `fgets` helpful?** When processing a file one line at a time, especially when the file may be large.
4. **Why close the handle in `finally`?** The file is still closed if processing exits early or throws an exception.

## Solved exercises

1. **Open a file for binary reading.**

```php
$handle = fopen($path, "rb");
```

2. **Append rather than replace.** Use mode `"a"` for a file handle, or `FILE_APPEND` with `file_put_contents`.

3. **Why check `fopen` for false?** Missing paths, permissions, and other I/O problems can prevent the open operation.

## Solved coding challenge: count non-empty lines

The solution reads line by line, counts lines that contain non-whitespace text, and closes the handle in all cases after opening it.

```php
<?php
$handle = fopen(__DIR__ . "/data/tasks.txt", "r");
if ($handle === false) {
    throw new RuntimeException("Unable to open task list.");
}

$count = 0;
try {
    while (($line = fgets($handle)) !== false) {
        if (trim($line) !== "") {
            $count++;
        }
    }
} finally {
    fclose($handle);
}

echo "Non-empty tasks: " . $count;
?>
```

| [Previous: Work with Files in PHP](064-work-with-files-in-php.md) | [All chapters](../README.md) | [Next: Create and Write PHP Files](066-create-and-write-php-files.md) |
| --- | :---: | ---: |

## References

- [fopen](https://www.php.net/manual/en/function.fopen.php)
