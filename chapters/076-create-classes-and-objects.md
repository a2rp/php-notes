# 076 - Create Classes and Objects

**Course section:** Object-oriented PHP

**Prerequisites:** Chapter 075 - Model Real Things as PHP Objects

**Core idea:** Declare a class with typed properties and methods, then create and work with instances using `new` and the object operator.

| [Previous: Model Real Things as PHP Objects](075-model-real-things-as-php-objects.md) | [All chapters](../README.md) | [Next: Initialize Objects with Constructors](077-initialize-objects-with-constructors.md) |
| --- | :---: | ---: |

## Declare a class

A class body can declare properties and methods. Typed properties document the expected value type and help PHP catch invalid assignments.

```php
<?php
class Recipe
{
    public string $name = "Untitled";
    public int $minutes = 0;

    public function description(): string
    {
        return $this->name . " takes " . $this->minutes . " minutes.";
    }
}
?>
```

## Create and use objects

```php
<?php
$soup = new Recipe();
$soup->name = "Lentil soup";
$soup->minutes = 35;

echo $soup->description();
?>
```

Use `->` with an object. Use `$this->` from inside an instance method to access the current object's properties and methods.

## Create independent instances

```php
<?php
$soup = new Recipe();
$soup->name = "Lentil soup";

$bread = new Recipe();
$bread->name = "Oat bread";
$bread->minutes = 55;

echo $soup->name . PHP_EOL;
echo $bread->name . PHP_EOL;
?>
```

Each `new` expression creates a separate object with its own property values.

## Understand object assignment

Assigning an object variable to another variable copies the object handle, so both variables refer to the same object instance.

```php
<?php
$first = new Recipe();
$copy = $first;
$copy->name = "Changed through second variable";

echo $first->name;
?>
```

The output reflects the changed name because `$first` and `$copy` refer to the same object. Clone an object when a separate shallow copy is needed:

```php
$separate = clone $first;
```

Cloning is shallow by default. If an object contains other objects, those nested object references are not automatically deep-copied.

## Solved review questions

1. **What does `new Recipe()` do?** It creates a `Recipe` object instance.
2. **What operator accesses an object member?** The arrow operator `->`.
3. **What does `$this` refer to?** The instance whose method is currently running.
4. **Does assigning an object variable create an independent copy?** No, both variables refer to the same object unless you clone it.

## Solved exercises

1. **Add an integer servings property.**

```php
public int $servings = 1;
```

2. **Add a method that doubles the minutes.**

```php
public function doubleTime(): int
{
    return $this->minutes * 2;
}
```

3. **Make a separate shallow copy of `$soup`.**

```php
$anotherSoup = clone $soup;
```

## Solved coding challenge: create a shelf of books

Create two book objects, format a label from each, and print the labels safely.

```php
<?php
class ShelfBook
{
    public string $title = "";
    public string $author = "";

    public function label(): string
    {
        return $this->title . " by " . $this->author;
    }
}

$books = [];
$books[] = new ShelfBook();
$books[0]->title = "Small Garden Journal";
$books[0]->author = "Mira Sen";
$books[] = new ShelfBook();
$books[1]->title = "Learning PHP";
$books[1]->author = "Dev Rao";

foreach ($books as $book) {
    echo htmlspecialchars($book->label(), ENT_QUOTES, "UTF-8") . "<br>";
}
?>
```

| [Previous: Model Real Things as PHP Objects](075-model-real-things-as-php-objects.md) | [All chapters](../README.md) | [Next: Initialize Objects with Constructors](077-initialize-objects-with-constructors.md) |
| --- | :---: | ---: |

## References

- [Classes and objects](https://www.php.net/manual/en/language.oop5.php)
