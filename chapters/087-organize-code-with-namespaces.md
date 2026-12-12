# 087 - Organize Code with Namespaces

**Course section:** Object-oriented PHP

**Prerequisites:** Chapter 063 - Reuse PHP Files with Include and Require

**Core idea:** Namespaces group related classes and functions and prevent common names from colliding across parts of an application.

| [Previous: Share State with Static Properties](086-share-state-with-static-properties.md) | [All chapters](../README.md) | [Next: Build Functions for Iterable Values](088-build-functions-for-iterable-values.md) |
| --- | :---: | ---: |

## Declare a namespace

Put the namespace declaration near the start of a PHP file, before ordinary code. A namespace name can contain nested segments separated with backslashes.

```php
<?php
namespace Garden\Catalog;

class Plant
{
    public function __construct(public string $name)
    {
    }
}
?>
```

The fully qualified class name is `Garden\Catalog\Plant`.

## Use a namespaced class

```php
<?php
require_once __DIR__ . "/src/Garden/Catalog/Plant.php";

$plant = new \Garden\Catalog\Plant("Basil");
echo $plant->name;
?>
```

The leading backslash starts from the global namespace. In a larger project, Composer's autoloader can map namespace prefixes to directories so every class does not need a manual `require`.

## Import a class with `use`

```php
<?php
use Garden\Catalog\Plant;

$plant = new Plant("Mint");
?>
```

Alias a class when a shorter or clearer local name is useful:

```php
<?php
use Garden\Catalog\Plant as CatalogPlant;

$plant = new CatalogPlant("Thyme");
?>
```

An import statement creates a local name for the class; it does not load the class file by itself.

## Avoid ambiguous names

Two libraries can each define a class named `Client`. Namespaces distinguish them:

```php
\Mail\Client::send();
\Storage\Client::save();
```

Functions and constants can also be namespaced. Fully qualified names make it clear which symbol is used.

## Solved review questions

1. **What problem do namespaces solve?** They group code and prevent naming collisions.
2. **Does `use Some\\Thing;` automatically include the file?** No. It imports a name; autoloading or an explicit include loads the definition.
3. **What does the leading backslash mean?** Resolve the name from the global namespace root.
4. **Where does a namespace declaration go?** Near the start of the file, before ordinary code.

## Solved exercises

1. **Declare a `Learning\\Notes` namespace.**

```php
namespace Learning\Notes;
```

2. **Create an object from `Learning\\Notes\\Chapter`.**

```php
$chapter = new \Learning\Notes\Chapter();
```

3. **Alias `Vendor\\Package\\Formatter` to `TextFormatter`.**

```php
use Vendor\Package\Formatter as TextFormatter;
```

## Solved coding challenge: separate catalog and checkout names

Create two classes with the same short name in different namespaces, then use clear aliases.

```php
<?php
namespace Catalog;
class Item
{
    public function __construct(public string $name) {}
}

namespace Checkout;
class Item
{
    public function __construct(public string $sku) {}
}
```

Because a PHP file should declare its namespace at the beginning and cannot freely switch unbracketed namespace styles, a clean real project puts each class in its own file. Then a consuming file can use:

```php
<?php
use Catalog\Item as CatalogItem;
use Checkout\Item as CheckoutItem;

$book = new CatalogItem("PHP Basics");
$line = new CheckoutItem("BOOK-001");
echo $book->name . " / " . $line->sku;
?>
```

The aliases make both `Item` classes clear at the call site.

| [Previous: Share State with Static Properties](086-share-state-with-static-properties.md) | [All chapters](../README.md) | [Next: Build Functions for Iterable Values](088-build-functions-for-iterable-values.md) |
| --- | :---: | ---: |

## References

- [Namespaces](https://www.php.net/manual/en/language.namespaces.php)
