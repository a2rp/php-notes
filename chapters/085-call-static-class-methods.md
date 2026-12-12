# 085 - Call Static Class Methods

**Course section:** Object-oriented PHP

**Prerequisites:** Chapter 081 - Define Constants in Classes

**Core idea:** A static method belongs to a class rather than one object instance, so it can be called with `ClassName::method()`.

| [Previous: Share Methods with Traits](084-share-methods-with-traits.md) | [All chapters](../README.md) | [Next: Share State with Static Properties](086-share-state-with-static-properties.md) |
| --- | :---: | ---: |

## Declare and call a static method

```php
<?php
class UnitConverter
{
    public static function kilometersToMiles(float $kilometers): float
    {
        return $kilometers * 0.621371;
    }
}

$miles = UnitConverter::kilometersToMiles(10);
echo number_format($miles, 2);
?>
```

The `::` operator is the scope resolution operator. A static method can be called without creating an object.

## Do not use instance state in a static method

A static method has no current object, so `$this` is unavailable. Use static methods for behavior that does not need per-object state.

```php
<?php
class TextTools
{
    public static function initials(string $name): string
    {
        $parts = preg_split("/\\s+/", trim($name), -1, PREG_SPLIT_NO_EMPTY);
        $letters = array_map(static fn (string $part): string => strtoupper($part[0]), $parts ?: []);
        return implode("", $letters);
    }
}

echo TextTools::initials("Mira Sen");
?>
```

If a method needs the values stored on one object, make it an instance method instead.

## Call another static method

Use `self::` for a helper on the same class. Use `static::` when subclasses should be able to override the selected method through late static binding.

```php
<?php
class Greeting
{
    protected static function salutation(): string
    {
        return "Hello";
    }

    public static function greet(string $name): string
    {
        return static::salutation() . ", " . $name . "!";
    }
}
?>
```

## Solved review questions

1. **How do you call a static method?** With `ClassName::method()`.
2. **Can a static method use `$this`?** No, it is not running on a particular object.
3. **When is an instance method a better choice?** When behavior reads or changes a particular object's state.
4. **What is `static::` useful for?** Late static binding when a subclass override should be selected.

## Solved exercises

1. **Create a static method that doubles a value.**

```php
public static function double(float $value): float
{
    return $value * 2;
}
```

2. **Call it on a class named `MathTools`.** `MathTools::double(4)`.

3. **Why should an order's `total()` usually be an instance method?** It depends on the products and quantities stored on a particular order object.

## Solved coding challenge: format a distance

Create a stateless formatter that converts a distance to kilometers or miles.

```php
<?php
class DistanceFormatter
{
    public static function kilometers(float $distanceInMiles): float
    {
        return $distanceInMiles * 1.609344;
    }

    public static function miles(float $distanceInKilometers): float
    {
        return $distanceInKilometers / 1.609344;
    }

    public static function label(float $value, string $unit): string
    {
        if (!in_array($unit, ["km", "mi"], true)) {
            throw new InvalidArgumentException("Unit must be km or mi.");
        }
        return number_format($value, 2) . " " . $unit;
    }
}

$km = DistanceFormatter::kilometers(5);
echo htmlspecialchars(DistanceFormatter::label($km, "km"), ENT_QUOTES, "UTF-8");
?>
```

| [Previous: Share Methods with Traits](084-share-methods-with-traits.md) | [All chapters](../README.md) | [Next: Share State with Static Properties](086-share-state-with-static-properties.md) |
| --- | :---: | ---: |

## References

- [Static methods](https://www.php.net/manual/en/language.oop5.static.php)
