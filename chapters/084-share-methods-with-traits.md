# 084 - Share Methods with Traits

**Course section:** Object-oriented PHP

**Prerequisites:** Chapter 083 - Require Behavior with Interfaces

**Core idea:** A trait packages reusable methods that can be inserted into multiple classes without creating a parent-child relationship.

| [Previous: Require Behavior with Interfaces](083-require-behavior-with-interfaces.md) | [All chapters](../README.md) | [Next: Call Static Class Methods](085-call-static-class-methods.md) |
| --- | :---: | ---: |

## Define and use a trait

```php
<?php
trait HasCreatedAt
{
    private ?DateTimeImmutable $createdAt = null;

    public function markCreated(): void
    {
        $this->createdAt = new DateTimeImmutable();
    }

    public function createdAt(): ?DateTimeImmutable
    {
        return $this->createdAt;
    }
}

class Article
{
    use HasCreatedAt;

    public function __construct(public string $title)
    {
        $this->markCreated();
    }
}
?>
```

The trait's methods and property become part of the class that uses it. A trait is not an object that can be instantiated by itself.

## Reuse one trait across unrelated classes

```php
<?php
class Comment
{
    use HasCreatedAt;

    public function __construct(public string $body)
    {
        $this->markCreated();
    }
}
?>
```

An article and comment can share the created-time behavior without claiming that one is a kind of the other.

## Resolve a method name conflict

When two traits define the same method, use `insteadof` to choose one implementation and `as` to alias another.

```php
<?php
trait ShortLabel
{
    public function label(): string { return "Short"; }
}

trait DetailedLabel
{
    public function label(): string { return "Detailed"; }
}

class CatalogEntry
{
    use ShortLabel, DetailedLabel {
        ShortLabel::label insteadof DetailedLabel;
        DetailedLabel::label as detailedLabel;
    }
}

$entry = new CatalogEntry();
echo $entry->label() . " / " . $entry->detailedLabel();
?>
```

Use traits for focused behavior. Too many traits or hidden trait dependencies can make a class harder to understand, so prefer explicit collaborators when behavior needs substantial state or services.

## Solved review questions

1. **Can a trait be instantiated?** No. A class uses it to compose its behavior.
2. **Does using a trait create inheritance?** No. It inserts trait members into the consuming class.
3. **How do you resolve a same-named method conflict?** Use `insteadof` to select an implementation and optionally `as` to alias another.
4. **When is a trait a poor choice?** When shared behavior has complex dependencies or should be represented by an explicit service object.

## Solved exercises

1. **Create a trait with a `slug` method.**

```php
trait HasSlug
{
    public function slug(string $value): string
    {
        return strtolower(str_replace(" ", "-", trim($value)));
    }
}
```

2. **Use two traits with a method conflict.** Select one with `TraitA::method insteadof TraitB`.

3. **Should a trait perform database queries on its own?** Usually avoid hidden database dependencies; pass behavior through a service or explicit method where dependencies are visible.

## Solved coding challenge: timestamped notes

Create reusable timestamp behavior for both a note and an event.

```php
<?php
trait TracksCreation
{
    private DateTimeImmutable $createdAt;

    public function recordCreation(): void
    {
        $this->createdAt = new DateTimeImmutable("now", new DateTimeZone("UTC"));
    }

    public function creationLabel(): string
    {
        return $this->createdAt->format("Y-m-d H:i T");
    }
}

class Note
{
    use TracksCreation;
    public function __construct(public string $text) { $this->recordCreation(); }
}

class Event
{
    use TracksCreation;
    public function __construct(public string $title) { $this->recordCreation(); }
}

$note = new Note("Review PHP traits");
echo htmlspecialchars($note->creationLabel(), ENT_QUOTES, "UTF-8");
?>
```

| [Previous: Require Behavior with Interfaces](083-require-behavior-with-interfaces.md) | [All chapters](../README.md) | [Next: Call Static Class Methods](085-call-static-class-methods.md) |
| --- | :---: | ---: |

## References

- [Traits](https://www.php.net/manual/en/language.oop5.traits.php)
