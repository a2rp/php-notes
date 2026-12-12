# 082 - Design Base Types with Abstract Classes

**Course section:** Object-oriented PHP

**Prerequisites:** Chapter 080 - Extend Classes with Inheritance

**Core idea:** An abstract class defines shared behavior and may require child classes to implement specific methods.

| [Previous: Define Constants in Classes](081-define-constants-in-classes.md) | [All chapters](../README.md) | [Next: Require Behavior with Interfaces](083-require-behavior-with-interfaces.md) |
| --- | :---: | ---: |

## Declare an abstract class

An abstract class cannot be instantiated directly. It is a base for concrete child classes.

```php
<?php
abstract class Report
{
    public function __construct(protected string $title)
    {
    }

    abstract public function render(): string;

    public function heading(): string
    {
        return "Report: " . $this->title;
    }
}
?>
```

The class contains a concrete `heading` method and an abstract `render` method whose implementation is required from a non-abstract child.

## Implement required methods in a child

```php
<?php
class TextReport extends Report
{
    public function render(): string
    {
        return $this->heading() . "\nSummary goes here.";
    }
}

$report = new TextReport("Monthly reading");
echo $report->render();
?>
```

The child method's visibility must be at least as accessible as the abstract declaration. Its parameter and return types must be compatible.

## Share a common contract plus implementation

An abstract class is useful when related classes share state or a meaningful common implementation. Use an interface when unrelated classes need to promise the same behavior without sharing a base implementation.

```php
abstract class Notification
{
    public function __construct(protected string $recipient)
    {
    }

    abstract public function send(string $message): bool;

    protected function validRecipient(): bool
    {
        return trim($this->recipient) !== "";
    }
}
```

## Solved review questions

1. **Can you create `new Report()`?** No. An abstract class cannot be instantiated.
2. **What must a concrete child do with an abstract method?** Implement it with a compatible signature.
3. **Can an abstract class contain normal methods?** Yes. It can provide shared implementation and state.
4. **When might an interface be a better fit?** When classes need the same contract but do not share a meaningful parent type or implementation.

## Solved exercises

1. **Declare an abstract method for calculating a total.**

```php
abstract public function total(): float;
```

2. **Why can `abstract class Animal` not be instantiated?** It represents an incomplete base definition, not a complete concrete object.

3. **Can an abstract child leave a parent's abstract method unimplemented?** Yes, if the child is also declared abstract. A concrete descendant must implement it.

## Solved coding challenge: shape area

Use an abstract `Shape` parent with a required `area` method and a shared label method.

```php
<?php
abstract class Shape
{
    public function __construct(protected string $name)
    {
    }

    abstract public function area(): float;

    public function summary(): string
    {
        return $this->name . " area: " . number_format($this->area(), 2);
    }
}

class Rectangle extends Shape
{
    public function __construct(private float $width, private float $height)
    {
        parent::__construct("Rectangle");
    }

    public function area(): float
    {
        return $this->width * $this->height;
    }
}

$shape = new Rectangle(4, 3.5);
echo htmlspecialchars($shape->summary(), ENT_QUOTES, "UTF-8");
?>
```

| [Previous: Define Constants in Classes](081-define-constants-in-classes.md) | [All chapters](../README.md) | [Next: Require Behavior with Interfaces](083-require-behavior-with-interfaces.md) |
| --- | :---: | ---: |

## References

- [Abstraction](https://www.php.net/manual/en/language.oop5.abstract.php)
