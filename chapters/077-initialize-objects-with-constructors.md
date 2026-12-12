# 077 - Initialize Objects with Constructors

**Course section:** Object-oriented PHP

**Prerequisites:** Chapter 076 - Create Classes and Objects

**Core idea:** The `__construct` method runs when an object is created and can require the values needed to put it into a useful starting state.

| [Previous: Create Classes and Objects](076-create-classes-and-objects.md) | [All chapters](../README.md) | [Next: Control Object Cleanup with Destructors](078-control-object-cleanup-with-destructors.md) |
| --- | :---: | ---: |

## Define a constructor

PHP calls `__construct` automatically when `new` creates an object.

```php
<?php
class Course
{
    public string $title;
    public int $lessonCount;

    public function __construct(string $title, int $lessonCount)
    {
        $this->title = $title;
        $this->lessonCount = $lessonCount;
    }
}

$course = new Course("PHP Foundations", 24);
echo $course->title;
?>
```

The constructor parameters provide the values, and `$this->` stores them on this particular object.

## Provide useful defaults

Optional parameters can let callers omit values when a sensible default exists.

```php
<?php
class Notice
{
    public string $text;
    public string $tone;

    public function __construct(string $text, string $tone = "info")
    {
        $this->text = $text;
        $this->tone = $tone;
    }
}

$welcome = new Notice("Welcome");
$warning = new Notice("Check the date", "warning");
?>
```

Defaults should represent a valid, understandable state. Do not use a default to hide a required value that callers must provide.

## Validate constructor input

Constructors are a useful place to reject values that would make every object invalid.

```php
<?php
class SeatReservation
{
    public string $guest;
    public int $seatNumber;

    public function __construct(string $guest, int $seatNumber)
    {
        $guest = trim($guest);
        if ($guest === "") {
            throw new InvalidArgumentException("Guest name is required.");
        }
        if ($seatNumber < 1) {
            throw new InvalidArgumentException("Seat number must be positive.");
        }

        $this->guest = $guest;
        $this->seatNumber = $seatNumber;
    }
}
?>
```

Throwing an exception makes the failure explicit. Callers can catch it when they can recover.

## Use constructor property promotion

Modern PHP can declare and assign properties directly in constructor parameters. This is called constructor property promotion.

```php
<?php
class Member
{
    public function __construct(
        public string $name,
        public string $email
    ) {
    }
}
?>
```

Property promotion requires PHP 8.0 or later. The expanded property-and-assignment style works on older supported versions and can be easier to understand at first.

## Solved review questions

1. **When does `__construct` run?** Automatically when PHP creates an instance with `new`.
2. **Can a class have several constructors with different names?** PHP uses one `__construct` method; use optional parameters or named factory methods for alternate construction paths.
3. **Why validate constructor arguments?** It prevents creating an object with a state the class cannot safely use.
4. **What PHP version introduced property promotion?** PHP 8.0.

## Solved exercises

1. **Require a label and allow an optional color.** Declare `__construct(string $label, string $color = "blue")` and assign both properties.
2. **Reject a blank course title.** Trim it, compare with `""`, and throw `InvalidArgumentException` before storing it.
3. **Create a course with 12 lessons.**

```php
$course = new Course("HTML Basics", 12);
```

## Solved coding challenge: validated product object

```php
<?php
class ProductCard
{
    public string $name;
    public float $price;

    public function __construct(string $name, float $price)
    {
        $name = trim($name);
        if ($name === "") {
            throw new InvalidArgumentException("Product name is required.");
        }
        if ($price < 0) {
            throw new InvalidArgumentException("Price cannot be negative.");
        }

        $this->name = $name;
        $this->price = $price;
    }

    public function label(): string
    {
        return $this->name . " - $" . number_format($this->price, 2);
    }
}

$card = new ProductCard("Field Notebook", 7.5);
echo htmlspecialchars($card->label(), ENT_QUOTES, "UTF-8");
?>
```

| [Previous: Create Classes and Objects](076-create-classes-and-objects.md) | [All chapters](../README.md) | [Next: Control Object Cleanup with Destructors](078-control-object-cleanup-with-destructors.md) |
| --- | :---: | ---: |

## References

- [Constructors and destructors](https://www.php.net/manual/en/language.oop5.decon.php)
