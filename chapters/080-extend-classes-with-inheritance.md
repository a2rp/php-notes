# 080 - Extend Classes with Inheritance

**Course section:** Object-oriented PHP

**Prerequisites:** Chapter 079 - Control Access to Object Members

**Core idea:** A child class can reuse and specialize a parent class, while public and protected behavior remains available according to visibility rules.

| [Previous: Control Access to Object Members](079-control-access-to-object-members.md) | [All chapters](../README.md) | [Next: Define Constants in Classes](081-define-constants-in-classes.md) |
| --- | :---: | ---: |

## Extend a parent class

Use `extends` when one class is a more specific kind of another and the relationship makes sense for the domain.

```php
<?php
class ContentItem
{
    public function __construct(protected string $title)
    {
    }

    public function label(): string
    {
        return $this->title;
    }
}

class VideoItem extends ContentItem
{
    public function __construct(string $title, private int $durationSeconds)
    {
        parent::__construct($title);
    }

    public function label(): string
    {
        return parent::label() . " (" . $this->durationSeconds . " seconds)";
    }
}
?>
```

If a child class declares its own constructor, PHP does not automatically call the parent's constructor. Call `parent::__construct(...)` when the parent needs initialization.

## Override a method

A child can provide its own implementation of an inherited method, as `VideoItem` does with `label`. Keep method signatures compatible with the parent method.

```php
<?php
$item = new VideoItem("Mountain walk", 420);
echo $item->label();
?>
```

The object can be used where a `ContentItem` is expected because it is a subtype of `ContentItem`.

## Check an object's class relationship

```php
<?php
if ($item instanceof ContentItem) {
    echo "This is a content item.";
}
?>
```

Use inheritance for a real "is a" relationship. If two classes merely share a small behavior, an interface or trait may be a clearer choice.

## Solved review questions

1. **What does `extends` declare?** A child class that inherits from a parent class.
2. **Does a child-defined constructor automatically run the parent constructor?** No. Call `parent::__construct()` when needed.
3. **What does overriding a method do?** It replaces the inherited implementation for instances of the child class.
4. **What does `instanceof` check?** Whether an object belongs to a class or implements an interface in the tested type relationship.

## Solved exercises

1. **Create a `PodcastEpisode` class that extends `ContentItem`.**

```php
class PodcastEpisode extends ContentItem
{
    public function __construct(string $title, private string $host)
    {
        parent::__construct($title);
    }
}
```

2. **Use the parent label in an override.** Return `parent::label() . " - extra detail"` from the child's method.

3. **Why should a class not inherit only to reuse one unrelated method?** It creates a misleading type relationship and couples the classes unnecessarily.

## Solved coding challenge: printed and digital books

Model shared book information once and add a format-specific detail in each child class.

```php
<?php
class BookRecord
{
    public function __construct(protected string $title, protected string $author)
    {
    }

    public function description(): string
    {
        return $this->title . " by " . $this->author;
    }
}

class DigitalBook extends BookRecord
{
    public function __construct(string $title, string $author, private int $fileSizeKb)
    {
        parent::__construct($title, $author);
    }

    public function description(): string
    {
        return parent::description() . " - " . $this->fileSizeKb . " KB download";
    }
}

$book = new DigitalBook("Quiet Rivers", "A. Sen", 840);
echo htmlspecialchars($book->description(), ENT_QUOTES, "UTF-8");
?>
```

| [Previous: Control Access to Object Members](079-control-access-to-object-members.md) | [All chapters](../README.md) | [Next: Define Constants in Classes](081-define-constants-in-classes.md) |
| --- | :---: | ---: |

## References

- [Object inheritance](https://www.php.net/manual/en/language.oop5.inheritance.php)
