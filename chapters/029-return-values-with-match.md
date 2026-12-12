# 029 - Return Values with match

**Course section:** PHP conditions and repetition

**Prerequisites:** Chapter 028 - Select a Case with switch

**Core idea:** Use match as an expression

| [Previous: Select a Case with switch](028-select-a-case-with-switch.md) | [All chapters](../README.md) | [Next: Repeat Work with Loops](030-repeat-work-with-loops.md) |
| --- | :---: | ---: |

## Use match as an expression

PHP 8 introduced `match`, an expression that returns a value. It compares using strict identity, does not fall through, and must cover every possible outcome or use a `default` arm.

```php
<?php
$httpCode = 404;
$message = match ($httpCode) {
    200 => "OK",
    404 => "Not found",
    500 => "Server error",
    default => "Other response",
};
echo $message;
```

Several values can share one arm with commas. Each arm is an expression, and a comma after the final arm is allowed for consistent editing.

```php
$label = match ($role) {
    "owner", "admin" => "Manage settings",
    "member" => "View workspace",
    default => "No access",
};
```

Use `match` for value selection. Use `if` when branches need several statements or more complex conditions.

## Solved review questions

1. **Which PHP version introduced `match`?**

   PHP 8.0.

2. **Does `match` compare values loosely or strictly?**

   Strictly, using identity comparison.

3. **What happens when no arm matches and there is no default?**

   PHP throws an `UnhandledMatchError`.

## Solved exercises

1. **Map both `"admin"` and `"owner"` to `"Manage"`.**

   Use `"admin", "owner" => "Manage"` in one arm.

2. **Choose `if` or `match` for several independent ranges.**

   Use `if/elseif`, because range conditions are not simple exact-value arms.

3. **Why might match be safer for integer status codes?**

   It does not treat a numeric string as identical to an integer code.

## Solved coding challenge

Convert a numeric weekday to its short name, with a fallback.

```php
<?php
$dayNumber = 3;
$day = match ($dayNumber) {
    1 => "Mon",
    2 => "Tue",
    3 => "Wed",
    4 => "Thu",
    5 => "Fri",
    6 => "Sat",
    7 => "Sun",
    default => "Invalid day",
};
echo $day;
```

| [Previous: Select a Case with switch](028-select-a-case-with-switch.md) | [All chapters](../README.md) | [Next: Repeat Work with Loops](030-repeat-work-with-loops.md) |
| --- | :---: | ---: |


## References

- [match expression](https://www.php.net/manual/en/control-structures.match.php)
