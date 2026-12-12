# 050 - Read Global Data with $GLOBALS

**Course section:** PHP superglobals and web requests

**Prerequisites:** Chapter 049 - Explore PHP Superglobals

**Core idea:** Access variables in the global symbol table

| [Previous: Explore PHP Superglobals](049-explore-php-superglobals.md) | [All chapters](../README.md) | [Next: Inspect Server Request Data](051-inspect-server-request-data.md) |
| --- | :---: | ---: |

## Access variables in the global symbol table

`$GLOBALS` is a superglobal associative array containing variables in the global scope. A function can read or change a global variable through it.

```php
<?php
$siteName = "Field Journal";
function currentSiteName(): string
{
    return $GLOBALS["siteName"];
}
echo currentSiteName();
```

Although this works, depending on a hidden global makes functions harder to understand and test. Passing a value as a parameter makes the dependency explicit.

```php
function currentSiteName(string $name): string
{
    return $name;
}
```

Use `$GLOBALS` mainly when understanding legacy code or when a global integration requires it. Avoid using it as a general data-sharing pattern.

## Solved review questions

1. **What does `$GLOBALS` contain?**

   Variables from the global scope, accessible by their names as keys.

2. **Can a function access it?**

   Yes. It is a superglobal.

3. **Why is parameter passing usually clearer?**

   It shows a function's dependencies and makes testing easier.

## Solved exercises

1. **Read global variable `$currency` through `$GLOBALS`.**

   Use `$GLOBALS["currency"]`.

2. **Change `$GLOBALS["counter"]` from a function. Is it possible?**

   Yes, but doing so creates hidden state and is usually less clear than returning a new value.

3. **Refactor a helper to receive its needed global value.**

   Add a parameter and pass the value when calling the function.

## Solved coding challenge

Demonstrate reading a global value, then show the clearer parameter-based version.

```php
<?php
$currency = "INR";
function formatLegacy(float $amount): string
{
    return $GLOBALS["currency"] . " " . number_format($amount, 2);
}
function formatAmount(string $currency, float $amount): string
{
    return $currency . " " . number_format($amount, 2);
}
echo formatLegacy(25.5) . PHP_EOL;
echo formatAmount($currency, 25.5);
```

| [Previous: Explore PHP Superglobals](049-explore-php-superglobals.md) | [All chapters](../README.md) | [Next: Inspect Server Request Data](051-inspect-server-request-data.md) |
| --- | :---: | ---: |


## References

- [$GLOBALS](https://www.php.net/manual/en/reserved.variables.globals.php)
