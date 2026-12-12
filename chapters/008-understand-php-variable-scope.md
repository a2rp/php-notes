# 008 - Understand PHP Variable Scope

**Course section:** PHP foundations

**Prerequisites:** Chapter 007 - Store Values in PHP Variables

**Core idea:** Local variables belong to their function

| [Previous: Store Values in PHP Variables](007-store-values-in-php-variables.md) | [All chapters](../README.md) | [Next: Display Output with echo and print](009-display-output-with-echo-and-print.md) |
| --- | :---: | ---: |

## Local variables belong to their function

A variable created inside a function is local to that function. Code outside the function cannot read it directly.

```php
<?php
function greeting(): string
{
    $name = "Nia";
    return "Hello, {$name}";
}

echo greeting();
```

Pass values as parameters and return results. This makes a function's inputs and outputs visible and easier to test.

## Global variables and the global keyword

A variable created outside a function has global scope, but a function does not automatically access it by its plain name. The `global` keyword imports it into the function scope:

```php
<?php
$taxRate = 0.08;
function taxFor(float $amount): float
{
    global $taxRate;
    return $amount * $taxRate;
}
```

Prefer passing `$taxRate` into the function instead of relying on mutable global state. PHP also provides superglobals that are available in all scopes; validate and treat request-provided values as untrusted.

## Static local variables

A static local variable keeps its value between calls while remaining local to its function.

```php
<?php
function nextTicketNumber(): int
{
    static $number = 0;
    return ++$number;
}

echo nextTicketNumber(); // 1
echo nextTicketNumber(); // 2
```

Use this behavior only when retaining state between calls is intentional.

## Solved review questions

1. **Can code outside a function read its local variable?**

   No. The variable is limited to that function's scope.

2. **How should ordinary data be shared with a function?**

   Pass it as a parameter and return a result when needed.

3. **What does a static local variable retain?**

   Its value between calls to the same function.

## Solved exercises

1. **Make a function calculate a discount without a global variable.**

   Pass both the price and discount rate as parameters.

2. **Will a static counter reset on every function call?**

   No. Its value is retained between calls during the request.

3. **Should request input be trusted just because it is in a superglobal?**

   No. Validate it and apply context-appropriate output escaping.

## Solved coding challenge

Create a local counter and show its value across three calls.

```php
<?php
function nextStep(): int
{
    static $step = 0;
    return ++$step;
}

for ($i = 0; $i < 3; $i++) {
    echo nextStep() . PHP_EOL;
}
```

| [Previous: Store Values in PHP Variables](007-store-values-in-php-variables.md) | [All chapters](../README.md) | [Next: Display Output with echo and print](009-display-output-with-echo-and-print.md) |
| --- | :---: | ---: |


## References

- [Variable scope](https://www.php.net/manual/en/language.variables.scope.php)
