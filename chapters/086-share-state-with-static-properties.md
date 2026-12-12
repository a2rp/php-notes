# 086 - Share State with Static Properties

**Course section:** Object-oriented PHP

**Prerequisites:** Chapter 085 - Call Static Class Methods

**Core idea:** A static property belongs to the class and is shared by its instances rather than stored separately on each object.

| [Previous: Call Static Class Methods](085-call-static-class-methods.md) | [All chapters](../README.md) | [Next: Organize Code with Namespaces](087-organize-code-with-namespaces.md) |
| --- | :---: | ---: |

## Declare a static property

```php
<?php
class PageCounter
{
    public static int $created = 0;

    public function __construct()
    {
        self::$created++;
    }
}

new PageCounter();
new PageCounter();
echo PageCounter::$created;
?>
```

Declare the property with `static`, and access it with `ClassName::$property` from outside or `self::$property` inside the class.

## Keep shared state private

```php
<?php
class TicketNumber
{
    private static int $next = 1;

    public static function issue(): int
    {
        return self::$next++;
    }
}

echo TicketNumber::issue();
echo TicketNumber::issue();
?>
```

The class controls how the shared value changes. This is safer than exposing a public property that any caller can set to an invalid value.

## Static and instance properties are different

An instance property belongs to one object. A static property belongs to the class and is shared by all instances in the current PHP execution context.

```php
<?php
class Desk
{
    public static string $material = "wood";
    public string $color;

    public function __construct(string $color)
    {
        $this->color = $color;
    }
}

$blueDesk = new Desk("blue");
$greenDesk = new Desk("green");
?>
```

Both desks use the class material setting, but each desk has its own color. Avoid mutable static state as a substitute for clear dependencies, especially in long-running application processes and tests.

## Solved review questions

1. **Who owns a static property?** The class, not an individual instance.
2. **How do you read one outside the class?** `ClassName::$property`.
3. **How does an instance property differ?** Each object has its own value.
4. **Why can mutable static state cause problems?** Unrelated code or tests can affect the same shared value, making behavior harder to predict.

## Solved exercises

1. **Create a private static counter starting at 0.** `private static int $count = 0;`.
2. **Increment it inside the class.** Use `self::$count++` from a class method.
3. **Read an exposed public static property.** `Example::$count`.

## Solved coding challenge: count created badges

Track how many badge objects have been constructed and expose the count through a static method.

```php
<?php
class Badge
{
    private static int $createdCount = 0;

    public function __construct(public string $label)
    {
        self::$createdCount++;
    }

    public static function createdCount(): int
    {
        return self::$createdCount;
    }
}

$first = new Badge("Helper");
$second = new Badge("Mentor");
echo Badge::createdCount();
?>
```

The count belongs to the class and increases when any new `Badge` is created.

| [Previous: Call Static Class Methods](085-call-static-class-methods.md) | [All chapters](../README.md) | [Next: Organize Code with Namespaces](087-organize-code-with-namespaces.md) |
| --- | :---: | ---: |

## References

- [Static properties](https://www.php.net/manual/en/language.oop5.static.php)
