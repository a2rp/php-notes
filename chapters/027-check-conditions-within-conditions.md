# 027 - Check Conditions Within Conditions

**Course section:** PHP conditions and repetition

**Prerequisites:** Chapter 026 - Use PHP Conditional Shorthand

**Core idea:** Nest an if statement when a decision has stages

| [Previous: Use PHP Conditional Shorthand](026-use-php-conditional-shorthand.md) | [All chapters](../README.md) | [Next: Select a Case with switch](028-select-a-case-with-switch.md) |
| --- | :---: | ---: |

## Nest an if statement when a decision has stages

A nested conditional places an `if` inside another conditional. It can express a second decision that matters only after the first condition succeeds.

```php
<?php
$isSignedIn = true;
$hasEditorRole = false;
if ($isSignedIn) {
    if ($hasEditorRole) {
        echo "Edit page";
    } else {
        echo "View page";
    }
} else {
    echo "Sign in first";
}
```

Nested logic can become difficult to scan. If the checks are independent, combine them with logical operators. If branches return early, guard clauses can reduce indentation.

## Validate before using a value

For layered checks, reject invalid input first, then handle the valid cases. This keeps deeply nested code out of the main path.

```php
<?php
if ($quantity < 1) {
    echo "Quantity must be positive.";
} elseif ($quantity > 20) {
    echo "Quantity exceeds the limit.";
} else {
    echo "Quantity accepted.";
}
```

## Solved review questions

1. **What is a nested conditional?**

   A conditional statement placed inside another conditional block.

2. **When might nesting be appropriate?**

   When a second decision only makes sense after an outer condition succeeds.

3. **How can excessive nesting be reduced?**

   Use guard clauses, early returns, or named boolean variables where they clarify the flow.

## Solved exercises

1. **Check sign-in before checking editor role.**

   Put the role check inside the signed-in branch, or combine both requirements if they produce one result.

2. **Validate quantity between 1 and 20 inclusive.**

   Reject values below 1 or above 20, otherwise accept.

3. **What should the program do when a required condition fails?**

   Handle that path explicitly before continuing with dependent work.

## Solved coding challenge

Grant a download only to a signed-in user whose plan is active and whose file is public or user-owned.

```php
<?php
$signedIn = true;
$planActive = true;
$fileIsPublic = false;
$fileBelongsToUser = true;
if (!$signedIn) {
    echo "Sign in required";
} elseif (!$planActive) {
    echo "Renew your plan";
} elseif ($fileIsPublic || $fileBelongsToUser) {
    echo "Download allowed";
} else {
    echo "Access denied";
}
```

| [Previous: Use PHP Conditional Shorthand](026-use-php-conditional-shorthand.md) | [All chapters](../README.md) | [Next: Select a Case with switch](028-select-a-case-with-switch.md) |
| --- | :---: | ---: |


## References

- [Control structures](https://www.php.net/manual/en/language.control-structures.php)
