# 078 - Control Object Cleanup with Destructors

**Course section:** Object-oriented PHP

**Prerequisites:** Chapter 077 - Initialize Objects with Constructors

**Core idea:** PHP calls `__destruct` when an object's lifetime ends, but destructor timing is not a reliable place for important business actions.

| [Previous: Initialize Objects with Constructors](077-initialize-objects-with-constructors.md) | [All chapters](../README.md) | [Next: Control Access to Object Members](079-control-access-to-object-members.md) |
| --- | :---: | ---: |

## Define a destructor

The `__destruct` method runs when an object has no remaining references or during request shutdown.

```php
<?php
class TemporaryReport
{
    public function __construct(private string $path)
    {
        echo "Report object created." . PHP_EOL;
    }

    public function __destruct()
    {
        echo "Report object is being released." . PHP_EOL;
    }
}

$report = new TemporaryReport("/tmp/report.txt");
unset($report);
?>
```

PHP 8 constructor property promotion is used here. If the project supports earlier versions, declare the property in the class and assign it in the constructor.

## Understand object lifetime

```php
<?php
$first = new TemporaryReport("/tmp/a.txt");
$second = $first;
unset($first); // The object still has a reference in $second.
unset($second); // The object can now be destroyed.
?>
```

The destructor does not run just because one variable is unset if another variable still refers to the same object. Cyclic references and shutdown ordering can also affect when cleanup happens.

## Prefer explicit cleanup for important resources

For a file handle, an explicit `finally` block makes cleanup timing clear:

```php
<?php
$handle = fopen(__DIR__ . "/data/notes.txt", "r");
if ($handle === false) {
    throw new RuntimeException("Could not open notes.");
}

try {
    $firstLine = fgets($handle);
} finally {
    fclose($handle);
}
?>
```

Use a destructor for best-effort cleanup of an object's owned resources when appropriate. Do not rely on it to save data, send a payment, or perform another action that must happen exactly once. Call an explicit method for important behavior.

## Solved review questions

1. **What is `__destruct`?** A special method PHP calls when an object's lifetime ends or during shutdown.
2. **Does unsetting one variable always destroy its object?** No, another variable may still reference that same object.
3. **Should a destructor send an important payment?** No. Its timing is not a dependable business workflow.
4. **How should a file handle usually be closed after a read?** Explicitly in a `finally` block after opening succeeds.

## Solved exercises

1. **Add a destructor message to a class.**

```php
public function __destruct()
{
    error_log("Temporary object released.");
}
```

2. **Why might a destructor not run after `unset($a)`?** A different variable or structure may retain a reference to the same object.

3. **Where should reliable persistence happen?** In an explicit method or service whose success and failure can be handled directly.

## Solved coding challenge: track a temporary workspace

Create a temporary workspace object with an explicit `close` method and a destructor as a fallback notification. The important close behavior is called directly.

```php
<?php
class Workspace
{
    private bool $closed = false;

    public function close(): void
    {
        if ($this->closed) {
            return;
        }
        $this->closed = true;
        echo "Workspace closed explicitly." . PHP_EOL;
    }

    public function __destruct()
    {
        if (!$this->closed) {
            error_log("Workspace released without explicit close.");
        }
    }
}

$workspace = new Workspace();
try {
    // Work with temporary resources here.
} finally {
    $workspace->close();
}
?>
```

The explicit call is the reliable path. The destructor only reports that the caller missed it.

| [Previous: Initialize Objects with Constructors](077-initialize-objects-with-constructors.md) | [All chapters](../README.md) | [Next: Control Access to Object Members](079-control-access-to-object-members.md) |
| --- | :---: | ---: |

## References

- [Destructors](https://www.php.net/manual/en/language.oop5.decon.php)
