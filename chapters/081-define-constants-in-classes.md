# 081 - Define Constants in Classes

**Course section:** Object-oriented PHP

**Prerequisites:** Chapter 076 - Create Classes and Objects

**Core idea:** A class constant stores a fixed value associated with the class rather than with an individual object.

| [Previous: Extend Classes with Inheritance](080-extend-classes-with-inheritance.md) | [All chapters](../README.md) | [Next: Design Base Types with Abstract Classes](082-design-base-types-with-abstract-classes.md) |
| --- | :---: | ---: |

## Declare and read a class constant

Use `const` inside a class. Access it with the scope resolution operator `::`.

```php
<?php
class Compass
{
    public const NORTH = "N";
    public const EAST = "E";
}

echo Compass::NORTH;
?>
```

Constants do not use a dollar sign and cannot be reassigned during normal execution.

## Give constants visibility

```php
<?php
class ShippingRules
{
    public const STANDARD_DAYS = 5;
    protected const EXPRESS_DAYS = 2;
    private const MAX_BOXES = 12;
}
?>
```

Constant visibility lets a class keep internal values hidden while exposing stable values that callers need. Explicitly include `public`, `protected`, or `private` for clarity.

## Access a constant from a class method

Use `self::` to refer to a constant declared on the current class.

```php
<?php
class Temperature
{
    public const FREEZING_C = 0;

    public static function isFreezing(int $celsius): bool
    {
        return $celsius <= self::FREEZING_C;
    }
}

var_dump(Temperature::isFreezing(-2));
?>
```

`self::` is resolved to the class where the method is defined. `static::` uses late static binding and can refer to a child class's overridden constant. That distinction matters only when designing inheritance behavior.

## Choose constants for stable configuration

Use constants for fixed values that are part of a class's meaning. Use an instance property for values that differ per object, and use external configuration for values that change between environments.

## Solved review questions

1. **How is a class constant accessed?** With `ClassName::CONSTANT_NAME` or from a class method with `self::CONSTANT_NAME`.
2. **Does a constant have a `$` prefix?** No.
3. **Can an instance constant vary per object?** No. Use an instance property for per-object values.
4. **What does constant visibility control?** Which code can access the constant.

## Solved exercises

1. **Define a public constant for a maximum of 8 seats.**

```php
public const MAX_SEATS = 8;
```

2. **Access it from the class named `Workshop`.**

```php
Workshop::MAX_SEATS
```

3. **Why is a database password usually not a class constant?** It is environment-specific secret configuration and should be kept outside source code.

## Solved coding challenge: order status labels

```php
<?php
class OrderStatus
{
    public const NEW = "new";
    public const PAID = "paid";
    public const SHIPPED = "shipped";

    public static function isKnown(string $status): bool
    {
        return in_array($status, [self::NEW, self::PAID, self::SHIPPED], true);
    }
}

$status = "paid";
echo OrderStatus::isKnown($status) ? "Known status" : "Unknown status";
?>
```

| [Previous: Extend Classes with Inheritance](080-extend-classes-with-inheritance.md) | [All chapters](../README.md) | [Next: Design Base Types with Abstract Classes](082-design-base-types-with-abstract-classes.md) |
| --- | :---: | ---: |

## References

- [Class constants](https://www.php.net/manual/en/language.oop5.constants.php)
