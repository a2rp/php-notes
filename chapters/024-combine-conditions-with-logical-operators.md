# 024 - Combine Conditions with Logical Operators

**Course section:** PHP values and control flow

**Prerequisites:** Chapter 023 - Make Decisions with if and else

**Core idea:** Combine checks with AND and OR

| [Previous: Make Decisions with if and else](023-make-decisions-with-if-else.md) | [All chapters](../README.md) | [Next: Handle Multiple Branches with elseif](025-handle-multiple-branches-with-elseif.md) |
| --- | :---: | ---: |

## Combine checks with AND and OR

Use `&&` when every condition must be true, and `||` when at least one condition must be true. The word forms `and` and `or` exist too, but their precedence differs from the symbolic forms, so beginners should use `&&` and `||` consistently.

```php
<?php
$age = 22;
$hasTicket = true;
if ($age >= 18 && $hasTicket) {
    echo "Entry allowed";
}
```

Use parentheses to show intended grouping, especially when mixing operators.

## Negate a condition

The `!` operator reverses a boolean condition. You can also compare explicitly with `=== false` when that is clearer.

```php
$isClosed = false;
if (!$isClosed) {
    echo "The store is open.";
}
```

Keep conditions short enough to understand. If a condition becomes complex, assign meaningful boolean variables first.

## Solved review questions

1. **Which operator requires both checks to be true?**

   `&&`.

2. **Which operator succeeds when either check is true?**

   `||`.

3. **What does `!` do to a boolean expression?**

   It negates the result.

## Solved exercises

1. **Require age 18 or older and an approved account.**

   `$age >= 18 && $accountApproved`.

2. **Allow either a student or a senior discount.**

   `$isStudent || $isSenior`.

3. **Check that a value is not null.**

   `$value !== null`.

## Solved coding challenge

Grant access only when the user is active and has either an editor or an admin role.

```php
<?php
$isActive = true;
$role = "editor";
$hasAccess = $isActive && ($role === "editor" || $role === "admin");
echo $hasAccess ? "Access granted" : "Access denied";
```

| [Previous: Make Decisions with if and else](023-make-decisions-with-if-else.md) | [All chapters](../README.md) | [Next: Handle Multiple Branches with elseif](025-handle-multiple-branches-with-elseif.md) |
| --- | :---: | ---: |


## References

- [Logical operators](https://www.php.net/manual/en/language.operators.logical.php)
