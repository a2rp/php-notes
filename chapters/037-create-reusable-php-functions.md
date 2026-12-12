# 037 - Create Reusable PHP Functions

**Course section:** PHP loops and functions

**Prerequisites:** Chapter 036 - Skip an Iteration with continue

**Core idea:** Declare and call a function

| [Previous: Skip an Iteration with continue](036-skip-an-iteration-with-continue.md) | [All chapters](../README.md) | [Next: Group Related Values in Arrays](038-group-related-values-in-arrays.md) |
| --- | :---: | ---: |

## Declare and call a function

A function names a reusable block of code. Declare it with `function`, choose a descriptive name, and call it with parentheses.

```php
<?php
function greet(string $name): string
{
    return "Hello, {$name}!";
}
echo greet("Mina");
```

Parameters receive input. A return type describes the kind of value returned. A function with no result can declare `: void`.

## Use defaults and named arguments

A parameter can have a default value. Parameters with defaults should follow required parameters. Named arguments can make calls clearer, but callers must use the declared parameter names.

```php
function welcome(string $name, string $greeting = "Welcome"): string
{
    return "{$greeting}, {$name}!";
}
echo welcome(name: "Sam", greeting: "Good morning");
```

Prefer explicit input and return values over global state. Keep one function focused on one understandable task. Validate inputs when the function's contract requires specific ranges.

## Solved review questions

1. **What does `return` do?**

   It sends a result back to the caller and ends that function call.

2. **What does a `: void` return type mean?**

   The function does not return a value.

3. **Why pass data as function parameters?**

   It makes dependencies explicit and the function easier to reuse and test.

## Solved exercises

1. **Write a function that doubles an integer.**

   `function double(int $number): int { return $number * 2; }`

2. **Give a greeting parameter a default value of `"Hello"`.**

   `function greet(string $name, string $word = "Hello"): string`.

3. **How should a function communicate a calculated result?**

   Return it to the caller.

## Solved coding challenge

Create a typed function that calculates the total after a percentage discount.

```php
<?php
function discountedTotal(float $price, float $percent): float
{
    if ($price < 0 || $percent < 0 || $percent > 100) {
        throw new InvalidArgumentException("Invalid price or discount.");
    }
    return $price * (1 - $percent / 100);
}
printf("$%.2f", discountedTotal(80.00, 15));
```

| [Previous: Skip an Iteration with continue](036-skip-an-iteration-with-continue.md) | [All chapters](../README.md) | [Next: Group Related Values in Arrays](038-group-related-values-in-arrays.md) |
| --- | :---: | ---: |


## References

- [Functions](https://www.php.net/manual/en/language.functions.php)
