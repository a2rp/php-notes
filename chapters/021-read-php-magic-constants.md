# 021 - Read PHP Magic Constants

**Course section:** PHP values and control flow

**Prerequisites:** Chapter 020 - Define PHP Constants

**Core idea:** Use predefined context values

| [Previous: Define PHP Constants](020-define-php-constants.md) | [All chapters](../README.md) | [Next: Choose PHP Operators](022-choose-php-operators.md) |
| --- | :---: | ---: |

## Use predefined context values

PHP provides magic constants that change according to where they appear. Unlike ordinary constants, their values depend on the file, line, class, method, or namespace being evaluated.

```php
<?php
echo __FILE__ . PHP_EOL;
echo __DIR__ . PHP_EOL;
echo __LINE__ . PHP_EOL;
```

`__FILE__` is the current file path, and `__DIR__` is its directory. They are useful for building paths relative to the current source file rather than relying on the process's working directory.

## Identify a class or function

`__FUNCTION__`, `__CLASS__`, `__METHOD__`, and `__NAMESPACE__` report code context. `ClassName::class` gives a class's fully qualified name without instantiating it.

```php
<?php
namespace Demo;
class Report
{
    public function showContext(): void
    {
        echo __METHOD__ . PHP_EOL;
        echo self::class;
    }
}
```

Magic constants are especially useful in diagnostics and reusable library code. Avoid showing absolute filesystem paths to untrusted visitors because they can reveal server structure.

## Solved review questions

1. **How does `__DIR__` differ from `__FILE__`?**

   `__DIR__` is the containing directory; `__FILE__` includes the current file path.

2. **Does `__LINE__` have one fixed value for the whole program?**

   No. It reflects the source line where it is used.

3. **Should full server paths be exposed in public error pages?**

   No. Keep detailed diagnostics in protected logs.

## Solved exercises

1. **Build a path to `data` beside the current script.**

   `$dataDirectory = __DIR__ . '/data';`

2. **Print the current method name from inside a class method.**

   Use `echo __METHOD__;`.

3. **Name a class without creating an object.**

   Use `SomeClass::class`.

## Solved coding challenge

Create a safe local diagnostic string without displaying it to a visitor.

```php
<?php
function diagnosticLabel(): string
{
    return basename(__FILE__) . ':' . __LINE__ . ' in ' . __FUNCTION__;
}

error_log(diagnosticLabel());
```

| [Previous: Define PHP Constants](020-define-php-constants.md) | [All chapters](../README.md) | [Next: Choose PHP Operators](022-choose-php-operators.md) |
| --- | :---: | ---: |


## References

- [Magic constants](https://www.php.net/manual/en/language.constants.magic.php)
