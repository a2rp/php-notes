# 088 - Build Functions for Iterable Values

**Course section:** Object-oriented PHP

**Prerequisites:** Chapter 034 - Process Arrays with foreach and Chapter 072 - Pass Functions as Callbacks

**Core idea:** The `iterable` type accepts arrays and objects that implement `Traversable`, allowing one function to process many kinds of sequences.

| [Previous: Organize Code with Namespaces](087-organize-code-with-namespaces.md) | [All chapters](../README.md) | [Next: Connect PHP to a MySQL Database](089-connect-php-to-a-mysql-database.md) |
| --- | :---: | ---: |

## Use `iterable` as a type

PHP's `iterable` pseudo-type can be used for parameters, return types, and properties. It means an array or a `Traversable` object.

```php
<?php
function totalPrices(iterable $prices): float
{
    $total = 0.0;
    foreach ($prices as $price) {
        $total += (float) $price;
    }
    return $total;
}

echo totalPrices([4.50, 8.25, 2.00]);
?>
```

The same function can accept an array or a generator because both can be iterated with `foreach`.

## Create a generator with `yield`

A generator produces values one at a time instead of building a complete array first.

```php
<?php
function evenNumbers(int $limit): Generator
{
    for ($number = 0; $number <= $limit; $number += 2) {
        yield $number;
    }
}

foreach (evenNumbers(10) as $number) {
    echo $number . " ";
}
?>
```

A generator function returns a `Generator` object when called. Its body runs as the caller requests values. Generators are useful for large or computed sequences, but a consumed generator is not automatically rewindable like an array.

## Implement `IteratorAggregate`

A collection can expose its iteration behavior by implementing `IteratorAggregate` and returning a `Traversable` value.

```php
<?php
class ReadingQueue implements IteratorAggregate
{
    public function __construct(private array $titles)
    {
    }

    public function getIterator(): Traversable
    {
        yield from $this->titles;
    }
}

$queue = new ReadingQueue(["PHP Basics", "Objects", "JSON"]);
foreach ($queue as $title) {
    echo htmlspecialchars($title, ENT_QUOTES, "UTF-8") . "<br>";
}
?>
```

`yield from` forwards values from another iterable. `IteratorAggregate` is often simpler than implementing every iterator method manually.

## Validate iterable members

The `iterable` type says the value can be traversed, not that each member has the expected type.

```php
<?php
function averageScores(iterable $scores): ?float
{
    $total = 0.0;
    $count = 0;

    foreach ($scores as $score) {
        if (!is_int($score) && !is_float($score)) {
            throw new InvalidArgumentException("Every score must be numeric.");
        }
        $total += $score;
        $count++;
    }

    return $count === 0 ? null : $total / $count;
}
?>
```

An empty iterable has no average, so this example returns `null`. Choose a return behavior that makes sense for your application.

## Solved review questions

1. **What values does `iterable` accept?** Arrays and objects implementing `Traversable`.
2. **What does `yield` do?** It produces a value from a generator and suspends the function until another value is requested.
3. **Does `iterable` ensure every element is a string?** No. Validate the elements separately or document and enforce the expected shape.
4. **What interface can a collection implement to provide an iterator?** `IteratorAggregate`.

## Solved exercises

1. **Write a function that counts iterable values.**

```php
function countItems(iterable $items): int
{
    $count = 0;
    foreach ($items as $_item) $count++;
    return $count;
}
```

2. **Generate numbers from 1 to 3.**

```php
function smallSequence(): Generator
{
    yield 1;
    yield 2;
    yield 3;
}
```

3. **Why might you prefer an array for a small reusable list?** It is simple to inspect and iterate more than once, whereas a generator is often consumed as values are requested.

## Solved coding challenge: summarize a stream of scores

Accept any iterable of numeric scores and return count, minimum, maximum, and average. Return `null` for an empty input.

```php
<?php
function summarizeScores(iterable $scores): ?array
{
    $count = 0;
    $total = 0.0;
    $minimum = null;
    $maximum = null;

    foreach ($scores as $score) {
        if (!is_int($score) && !is_float($score)) {
            throw new InvalidArgumentException("Scores must be numbers.");
        }

        $count++;
        $total += $score;
        $minimum = $minimum === null ? $score : min($minimum, $score);
        $maximum = $maximum === null ? $score : max($maximum, $score);
    }

    if ($count === 0) {
        return null;
    }

    return [
        "count" => $count,
        "minimum" => $minimum,
        "maximum" => $maximum,
        "average" => $total / $count,
    ];
}

$summary = summarizeScores([78, 92, 85]);
print_r($summary);
?>
```

The function also accepts a generator such as `evenNumbers(10)` as long as its yielded values satisfy the numeric rule.

| [Previous: Organize Code with Namespaces](087-organize-code-with-namespaces.md) | [All chapters](../README.md) | [Next: Connect PHP to a MySQL Database](089-connect-php-to-a-mysql-database.md) |
| --- | :---: | ---: |

## References

- [Iterable pseudo-type](https://www.php.net/manual/en/language.types.iterable.php)
