# 005 - Leave Useful PHP Comments

**Course section:** PHP foundations

**Prerequisites:** Chapter 004 - Write Basic PHP Syntax

**Core idea:** Leave Useful PHP Comments is a building block in writing and running beginner PHP programs.

| [Previous: Write Basic PHP Syntax](004-write-basic-php-syntax.md) | [All chapters](../README.md) | [Next: Write Multiline PHP Comments](006-write-multiline-php-comments.md) |
| --- | :---: | ---: |

## Use single-line comments

Comments explain intent to a person reading the code. PHP ignores a single-line comment during execution. The common forms are `//` and `#`; the slash form is widely used in modern projects.

```php
<?php
// Keep the label separate so it can be changed in one place.
$label = "Available";
echo $label;
```

A comment can also follow a statement:

```php
$attemptLimit = 3; // Stop retrying after three attempts.
```

Keep comments accurate and useful. A comment that merely repeats the code can become stale without helping the reader.

## Explain the reason, not every symbol

Prefer a comment that explains a decision or constraint:

```php
// Preserve the original order because the first match is the preferred option.
$chosenOption = $options[0];
```

Avoid writing comments such as `// Add one to count` above `$count++;` unless the surrounding context makes that clarification necessary.

## Solved review questions

1. **Does PHP execute text after `//` on that line?**

   No. PHP treats it as a comment until the line ends.

2. **Name two single-line PHP comment markers.**

   `//` and `#`.

3. **What makes a comment useful?**

   It explains intent, a reason, or a constraint that is not obvious from the code.

## Solved exercises

1. **Add a comment explaining a retry limit of three.**

   `// Limit retries to avoid repeating a failing request forever.`

2. **Is `// Set $ready to true` useful above `$ready = true;`?**

   Usually not. It repeats what the statement already says.

3. **Which style is the clearest general choice for a single-line comment?**

   `// comment text`.

## Solved coding challenge

Add a useful comment and print a shipping label. The comment explains why the value is kept as a named variable.

```php
<?php
// Keep this label centralized so page copy can be updated consistently.
$shippingLabel = "Ships in 2 business days";
echo $shippingLabel;
```

| [Previous: Write Basic PHP Syntax](004-write-basic-php-syntax.md) | [All chapters](../README.md) | [Next: Write Multiline PHP Comments](006-write-multiline-php-comments.md) |
| --- | :---: | ---: |


## References

- [PHP comments](https://www.php.net/manual/en/language.basic-syntax.comments.php)
