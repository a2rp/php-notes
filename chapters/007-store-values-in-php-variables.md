# 007 - Store Values in PHP Variables

**Course section:** PHP foundations

**Prerequisites:** Chapter 006 - Write Multiline PHP Comments

**Core idea:** Create a variable

| [Previous: Write Multiline PHP Comments](006-write-multiline-php-comments.md) | [All chapters](../README.md) | [Next: Understand PHP Variable Scope](008-understand-php-variable-scope.md) |
| --- | :---: | ---: |

## Create a variable

A PHP variable begins with `$`, followed by a name. Assign a value with `=`. PHP infers a value's type at runtime, while optional type declarations can add checks to function inputs and outputs.

```php
<?php
$memberName = "Asha";
$visitCount = 4;
$hasMembership = true;
```

Variable names are case-sensitive and should begin with a letter or underscore after the dollar sign. Prefer names that describe the value, such as `$unitPrice` and `$isAvailable`.

## Reassign and interpolate values

A variable can be assigned a new value. Use double-quoted strings to interpolate variables, or concatenate with the dot operator.

```php
<?php
$firstName = "Asha";
$firstName = "Asha R.";
$greeting = "Hello, {$firstName}!";
echo $greeting;
```

Curly braces make the variable boundary clear when adjacent text could look like part of its name. Single-quoted strings do not interpolate variables.

## Keep data separate from presentation

Use variables to give values meaningful names and avoid repeating literals. Escape untrusted text for the context where it will be displayed, such as HTML.

## Solved review questions

1. **What character starts a PHP variable?**

   The dollar sign, `$`.

2. **Are variable names case-sensitive?**

   Yes. `$name` and `$Name` are distinct variables.

3. **How do you interpolate a variable clearly inside double quotes?**

   Use braces, for example `"Hello, {$name}!"`.

## Solved exercises

1. **Create a variable for a book title.**

   `$bookTitle = "The Quiet Forest";`

2. **Join a name and a greeting with concatenation.**

   `$message = "Welcome, " . $name . "!";`

3. **Does a single-quoted string interpolate `$name`?**

   No. It treats the variable text literally.

## Solved coding challenge

Store a product name and price, then print a sentence using interpolation.

```php
<?php
$productName = "Desk Lamp";
$price = 24.50;
printf("%s costs $%.2f.", $productName, $price);
```

| [Previous: Write Multiline PHP Comments](006-write-multiline-php-comments.md) | [All chapters](../README.md) | [Next: Understand PHP Variable Scope](008-understand-php-variable-scope.md) |
| --- | :---: | ---: |


## References

- [Variables](https://www.php.net/manual/en/language.variables.basics.php)
