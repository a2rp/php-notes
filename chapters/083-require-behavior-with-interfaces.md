# 083 - Require Behavior with Interfaces

**Course section:** Object-oriented PHP

**Prerequisites:** Chapter 082 - Design Base Types with Abstract Classes

**Core idea:** An interface defines methods a class promises to provide, allowing different classes to be used through the same contract.

| [Previous: Design Base Types with Abstract Classes](082-design-base-types-with-abstract-classes.md) | [All chapters](../README.md) | [Next: Share Methods with Traits](084-share-methods-with-traits.md) |
| --- | :---: | ---: |

## Declare and implement an interface

An interface describes public behavior but does not provide instance properties or method bodies in the usual contract methods.

```php
<?php
interface Exportable
{
    public function export(): string;
}

class PlainTextExport implements Exportable
{
    public function __construct(private string $text)
    {
    }

    public function export(): string
    {
        return $this->text;
    }
}
?>
```

A class that implements an interface must provide its required methods with compatible signatures and public visibility.

## Implement more than one interface

PHP supports single class inheritance, but a class can implement multiple interfaces.

```php
<?php
interface Printable
{
    public function printPreview(): string;
}

class InvoiceExport implements Exportable, Printable
{
    public function export(): string
    {
        return "invoice-data";
    }

    public function printPreview(): string
    {
        return "Invoice preview";
    }
}
?>
```

Interfaces let code depend on what an object can do instead of requiring one specific concrete class.

## Type-hint a contract

```php
<?php
function sendToArchive(Exportable $document): void
{
    $content = $document->export();
    // Store $content in the archive service.
}
?>
```

Any object implementing `Exportable` can be passed, including future classes that were not known when `sendToArchive` was written.

## Solved review questions

1. **What does an interface describe?** A contract of public methods a class promises to implement.
2. **Can a class implement multiple interfaces?** Yes.
3. **Why type-hint an interface instead of a concrete class?** It allows different implementations to be used through one shared contract.
4. **Can a class omit a required interface method and remain concrete?** No. It must implement the methods or itself be abstract.

## Solved exercises

1. **Declare a `Cacheable` interface with a `cacheKey` method.**

```php
interface Cacheable
{
    public function cacheKey(): string;
}
```

2. **Allow a function to accept any object with a `cacheKey`.** Type-hint `Cacheable` in its parameter.

```php
function remember(Cacheable $value): string
{
    return $value->cacheKey();
}
```

3. **Can an interface force an implementing class's method to be private?** No. Required interface methods are public.

## Solved coding challenge: notification channel contract

Define one contract and implement email and in-app channels with different delivery behavior.

```php
<?php
interface NotificationChannel
{
    public function deliver(string $recipient, string $message): string;
}

class EmailChannel implements NotificationChannel
{
    public function deliver(string $recipient, string $message): string
    {
        return "Email queued for " . $recipient . ": " . $message;
    }
}

class InAppChannel implements NotificationChannel
{
    public function deliver(string $recipient, string $message): string
    {
        return "In-app notice for " . $recipient . ": " . $message;
    }
}

function notify(NotificationChannel $channel, string $recipient, string $message): string
{
    return $channel->deliver($recipient, $message);
}

$result = notify(new InAppChannel(), "member-42", "Your reading list is ready.");
echo htmlspecialchars($result, ENT_QUOTES, "UTF-8");
?>
```

| [Previous: Design Base Types with Abstract Classes](082-design-base-types-with-abstract-classes.md) | [All chapters](../README.md) | [Next: Share Methods with Traits](084-share-methods-with-traits.md) |
| --- | :---: | ---: |

## References

- [Object interfaces](https://www.php.net/manual/en/language.oop5.interfaces.php)
