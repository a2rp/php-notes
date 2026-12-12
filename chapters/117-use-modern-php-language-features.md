# 117 - Use Modern PHP Language Features

**Course section:** Modern PHP and application development

**Prerequisites:** Chapter 010 - Work with PHP Data Types, Chapter 076 - Create Classes and Objects, Chapter 087 - Organize Code with Namespaces

**Core idea:** Modern PHP lets code describe its accepted values more precisely, reduce repetitive object setup, and represent fixed choices clearly.

| [Previous: Manage PHP Packages with Composer](116-manage-php-packages-with-composer.md) | [All chapters](../README.md) | [Next: Test PHP Code with PHPUnit](118-test-php-code-with-phpunit.md) |
| --- | :---: | ---: |

## Add precise type declarations

Parameter and return types document what a function accepts and produces. A nullable type accepts either the declared type or `null`. A union type lists more than one allowed type:

```php
<?php
function normalizeLabel(string|int $value): string
{
    return trim((string) $value);
}

function findNickname(array $profile): ?string
{
    $nickname = $profile["nickname"] ?? null;
    return is_string($nickname) ? trim($nickname) : null;
}

echo normalizeLabel(42); // "42"
echo findNickname(["nickname" => "Mira"]) ?? "No nickname";
```

The `?string` return type means `string|null`. Check external data before passing it to typed functions because values from requests, JSON, and databases may not have the expected type.

## Give properties types and safe defaults

Typed properties make object state easier to understand. Assign a valid value before reading a typed property that has no default:

```php
<?php
final class ReadingGoal
{
    public int $targetPages;
    public ?string $note = null;

    public function __construct(int $targetPages)
    {
        if ($targetPages < 1) {
            throw new InvalidArgumentException("The goal must be positive.");
        }
        $this->targetPages = $targetPages;
    }
}
```

`?string` allows a string or `null`. A property with no default must be initialized before use, otherwise PHP reports an uninitialized property error.

## Reduce constructor repetition with promotion

Constructor property promotion declares and initializes properties in the constructor parameter list:

```php
<?php
final class Reader
{
    public function __construct(
        public readonly int $id,
        private string $name
    ) {
        if ($id < 1 || trim($name) === "") {
            throw new InvalidArgumentException("Provide a valid ID and name.");
        }
        $this->name = trim($name);
    }

    public function displayName(): string
    {
        return $this->name;
    }
}
```

The promoted properties are created from constructor parameters. `readonly` prevents reassignment after initialization. It is useful for values intended to stay stable, such as an identifier. A readonly property does not make a referenced object deeply immutable.

## Model a fixed set of choices with an enum

Enums prevent arbitrary strings from being used where only a known set of states is valid:

```php
<?php
enum ReadingStatus: string
{
    case Planned = "planned";
    case Reading = "reading";
    case Finished = "finished";
}

function statusLabel(ReadingStatus $status): string
{
    return match ($status) {
        ReadingStatus::Planned => "On the list",
        ReadingStatus::Reading => "In progress",
        ReadingStatus::Finished => "Completed",
    };
}

echo statusLabel(ReadingStatus::Reading);
```

Backed enums have a scalar value, such as a string or integer. Convert a stored value carefully with `ReadingStatus::tryFrom($value)`, which returns `null` when there is no matching case.

## Use attributes as structured metadata

Attributes attach machine-readable metadata to a class, method, or parameter. They do not execute behavior on their own. A tool or application can inspect them with reflection:

```php
<?php
#[Attribute(Attribute::TARGET_METHOD)]
final class Route
{
    public function __construct(
        public readonly string $path,
        public readonly string $method = "GET"
    ) {
    }
}

final class BookController
{
    #[Route("/books", "GET")]
    public function index(): array
    {
        return ["Cloud Garden", "A Door in Winter"];
    }
}
```

This example defines metadata only. A complete router would inspect the attribute and decide how to handle matching requests. Do not confuse attributes with comments or assume they enforce validation automatically.

## Choose a feature for a reason

Use a type when it makes a function contract clearer. Use an enum when a value must be one of a fixed set. Use a readonly property when reassignment should be prevented. Avoid making a beginner project harder by using every new feature at once.

## Solved review questions

1. **What does `?string` allow?** A string or `null`.
2. **What does `string|int` mean?** The value may be either a string or an integer.
3. **What does constructor property promotion reduce?** Repeated property declarations and assignments that would otherwise be written in the constructor.
4. **Does `readonly` make an object stored in a property deeply immutable?** No. It prevents reassignment of the property, not mutation inside a referenced object.
5. **Do PHP attributes run application behavior automatically?** No. Code must read and act on the metadata.

## Solved exercises

1. **Write a function that accepts a string or integer and returns a string.** Use `function toLabel(string|int $value): string` and convert with `(string) $value`.
2. **Represent a missing URL as a valid result.** Return `?string`, and use `null` when no URL is available.
3. **Model order states `new`, `paid`, and `sent`.** Define a backed enum with one case for each state.
4. **Prevent a user ID from changing after object creation.** Declare the promoted constructor property as `public readonly int $id`.
5. **An attribute is present on a method. Does that register a route by itself?** No. A router must inspect it and register the route.

## Solved coding challenge: create a typed reading record

```php
<?php
enum BookProgress: string
{
    case Planned = "planned";
    case Active = "active";
    case Complete = "complete";
}

final class BookRecord
{
    public function __construct(
        public readonly int $id,
        public string $title,
        public BookProgress $progress = BookProgress::Planned,
        public ?string $finishedOn = null
    ) {
        $this->title = trim($this->title);
        if ($this->id < 1 || $this->title === "") {
            throw new InvalidArgumentException("Provide a positive ID and a title.");
        }
    }

    public function complete(string $date): void
    {
        $parsed = DateTimeImmutable::createFromFormat("!Y-m-d", $date);
        if ($parsed === false || $parsed->format("Y-m-d") !== $date) {
            throw new InvalidArgumentException("Use a real date in YYYY-MM-DD format.");
        }

        $this->progress = BookProgress::Complete;
        $this->finishedOn = $date;
    }
}

$book = new BookRecord(12, "  Cloud Garden  ");
$book->complete("2026-12-06");
echo $book->title . " is " . $book->progress->value . " since " . $book->finishedOn;
```

The record uses promoted properties, an enum, a readonly ID, and a nullable completion date. The `complete()` method validates the date before changing state. Its output is `Cloud Garden is complete since 2026-12-06`.

| [Previous: Manage PHP Packages with Composer](116-manage-php-packages-with-composer.md) | [All chapters](../README.md) | [Next: Test PHP Code with PHPUnit](118-test-php-code-with-phpunit.md) |
| --- | :---: | ---: |

## References

- [PHP language reference](https://www.php.net/manual/en/language.types.php)
