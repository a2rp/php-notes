# 075 - Model Real Things as PHP Objects

**Course section:** Object-oriented PHP

**Prerequisites:** Chapter 037 - Create Reusable PHP Functions

**Core idea:** Object-oriented programming groups related state and behavior into objects created from reusable class definitions.

| [Previous: Handle Exceptions in PHP](074-handle-exceptions-in-php.md) | [All chapters](../README.md) | [Next: Create Classes and Objects](076-create-classes-and-objects.md) |
| --- | :---: | ---: |

## Why organize code with objects?

A simple script can use variables and functions. As a program grows, an object can keep related data and operations together. A `Book` object, for example, can carry a title and page count and provide a method that formats its details.

- A **class** describes a kind of object.
- An **object** is one instance made from a class.
- A **property** stores data on an object.
- A **method** is a function declared on a class.

## Think in state and behavior

```php
<?php
class Book
{
    public string $title = "Untitled";
    public int $pages = 0;

    public function summary(): string
    {
        return $this->title . " has " . $this->pages . " pages.";
    }
}

$guide = new Book();
$guide->title = "PHP Field Guide";
$guide->pages = 180;
echo $guide->summary();
?>
```

`$this` refers to the current object inside an instance method. The arrow `->` accesses an object's property or method.

## Create multiple independent objects

```php
<?php
$first = new Book();
$first->title = "Garden Notes";
$first->pages = 96;

$second = new Book();
$second->title = "Trail Journal";
$second->pages = 144;

echo $first->summary() . PHP_EOL;
echo $second->summary();
?>
```

Each object has its own property values. Changing `$first->title` does not change `$second->title`.

## Use objects when they make a model clearer

An object is useful when a concept has data and operations that belong together. A one-use calculation may be simpler as a function. Do not create classes just to wrap every line of procedural code.

## Solved review questions

1. **What is a class?** A reusable definition for creating objects.
2. **What is an object?** A particular instance created from a class.
3. **What does `$this` mean?** The current object inside an instance method.
4. **Can two objects from the same class have different titles?** Yes, each object has its own instance properties.

## Solved exercises

1. **Add a `publisher` property to `Book`.**

```php
public string $publisher = "";
```

2. **Add a method that returns the number of pages.**

```php
public function pageCount(): int
{
    return $this->pages;
}
```

3. **What does `new Book()` do?** It creates a new object instance using the `Book` class definition.

## Solved coding challenge: library item

Create an object model for a library item with a title, a type, and a short display method.

```php
<?php
class LibraryItem
{
    public string $title = "";
    public string $type = "book";

    public function label(): string
    {
        return ucfirst($this->type) . ": " . $this->title;
    }
}

$item = new LibraryItem();
$item->title = "Rainy Day Recipes";
$item->type = "magazine";
echo htmlspecialchars($item->label(), ENT_QUOTES, "UTF-8");
?>
```

| [Previous: Handle Exceptions in PHP](074-handle-exceptions-in-php.md) | [All chapters](../README.md) | [Next: Create Classes and Objects](076-create-classes-and-objects.md) |
| --- | :---: | ---: |

## References

- [Classes and objects](https://www.php.net/manual/en/language.oop5.php)
