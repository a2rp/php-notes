# 118 - Test PHP Code with PHPUnit

**Course section:** Modern PHP and application development

**Prerequisites:** Chapter 037 - Create Reusable PHP Functions, Chapter 116 - Manage PHP Packages with Composer

**Core idea:** Automated tests run code with known inputs and check that its results match expectations, helping catch regressions when the code changes.

| [Previous: Use Modern PHP Language Features](117-use-modern-php-language-features.md) | [All chapters](../README.md) | [Next: Protect PHP Applications](119-protect-php-applications.md) |
| --- | :---: | ---: |

## What is a test?

A test prepares an input, calls the behavior being tested, and checks an expected result. A unit test focuses on a small unit such as a function. An integration test checks that several parts work together, such as a repository and a database connection.

Tests do not prove that a program has no bugs. They make important expected behavior repeatable and easier to check after a change.

## Install PHPUnit for development

Add PHPUnit as a development dependency so it is not treated as a runtime library:

```bash
composer require --dev phpunit/phpunit
```

Check the PHPUnit version requirements against the PHP version used by the project. Add a test script to the existing `composer.json`:

```json
{
  "scripts": {
    "test": "phpunit"
  }
}
```

If the file already has scripts, merge the new key into that object. Run the suite with:

```bash
composer test
```

## Write a small testable class

Keep calculation logic separate from HTTP output or database access when possible. Create `src/Reading/ReadingTime.php`:

```php
<?php
namespace App\Reading;

final class ReadingTime
{
    public function estimateMinutes(int $pages, int $pagesPerMinute = 2): int
    {
        if ($pages < 0 || $pagesPerMinute < 1) {
            throw new \InvalidArgumentException("Provide valid page and reading-rate values.");
        }

        return (int) ceil($pages / $pagesPerMinute);
    }
}
```

The class has clear inputs and output, so it can be tested without a server or database.

## Create a PHPUnit test

Create `tests/ReadingTimeTest.php`:

```php
<?php
use App\Reading\ReadingTime;
use PHPUnit\Framework\Attributes\DataProvider;
use PHPUnit\Framework\TestCase;

final class ReadingTimeTest extends TestCase
{
    public function testItRoundsUpToAWholeMinute(): void
    {
        $readingTime = new ReadingTime();

        self::assertSame(23, $readingTime->estimateMinutes(45, 2));
    }

    public function testItRejectsAnInvalidRate(): void
    {
        $readingTime = new ReadingTime();

        $this->expectException(InvalidArgumentException::class);
        $readingTime->estimateMinutes(45, 0);
    }

    #[DataProvider("pageCountCases")]
    public function testItHandlesPageCounts(int $pages, int $expected): void
    {
        self::assertSame($expected, (new ReadingTime())->estimateMinutes($pages, 2));
    }

    public static function pageCountCases(): iterable
    {
        yield "no pages" => [0, 0];
        yield "one page" => [1, 1];
        yield "even pages" => [8, 4];
    }
}
```

Each test method starts with `test` and expresses one behavior. `assertSame()` checks both value and type. An expected-exception assertion verifies that invalid input is rejected. A data provider runs the same assertion against several named examples.

## Configure autoloading and tests

The Composer configuration from Chapter 116 maps `App\\` to `src/`. Add a development autoload mapping if your tests use a namespace. PHPUnit can discover tests in `tests/` by using a small `phpunit.xml`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<phpunit bootstrap="vendor/autoload.php" colors="true">
    <testsuites>
        <testsuite name="Application tests">
            <directory>tests</directory>
        </testsuite>
    </testsuites>
</phpunit>
```

Run the test runner directly with `vendor/bin/phpunit`, or use the Composer script. Do not include real credentials or production data in a test configuration.

## Test boundaries clearly

For unit tests, supply known inputs and avoid depending on the network, current time, or a live database. For integration tests, use a separate test database with known setup and cleanup. Never let test code delete or overwrite production data.

Test normal inputs, edge cases, and invalid inputs. Prefer observable results over checking private implementation details. When a test fails, read the expected and actual values, then decide whether the code or the test expectation is wrong.

## Solved review questions

1. **What does an automated test check?** It runs behavior with controlled input and checks whether the outcome matches an expectation.
2. **Why install PHPUnit with `--dev`?** It is a development tool and is not required to serve the application's normal runtime requests.
3. **What does `assertSame(4, "4")` do?** It fails because the values have different types.
4. **Why test invalid input?** It verifies that the code rejects values that violate its contract.
5. **Should tests use a production database?** No. Use an isolated test database or a controlled substitute.

## Solved exercises

1. **Test `estimateMinutes(60, 3)`.** Assert that the result is the integer `20`.
2. **Test a zero-page book.** Assert that `estimateMinutes(0, 2)` returns `0`.
3. **Test a negative page count.** Expect `InvalidArgumentException`.
4. **Run one test method only.** Use PHPUnit's `--filter testItRoundsUpToAWholeMinute` option.
5. **A test passes on your machine but uses a production database.** Replace its configuration with a dedicated isolated test database before relying on it.

## Solved coding challenge: test a discount calculator

Implementation in `src/Store/Discount.php`:

```php
<?php
namespace App\Store;

final class Discount
{
    public function finalPrice(int $priceCents, int $percentOff): int
    {
        if ($priceCents < 0 || $percentOff < 0 || $percentOff > 100) {
            throw new \InvalidArgumentException("Price or discount is outside the accepted range.");
        }

        return (int) round($priceCents * (100 - $percentOff) / 100);
    }
}
```

Solved test in `tests/DiscountTest.php`:

```php
<?php
use App\Store\Discount;
use PHPUnit\Framework\TestCase;

final class DiscountTest extends TestCase
{
    public function testItAppliesTheDiscountInCents(): void
    {
        self::assertSame(850, (new Discount())->finalPrice(1000, 15));
    }

    public function testAFullDiscountProducesZero(): void
    {
        self::assertSame(0, (new Discount())->finalPrice(1250, 100));
    }

    public function testItRejectsDiscountsAboveOneHundredPercent(): void
    {
        $this->expectException(InvalidArgumentException::class);
        (new Discount())->finalPrice(1000, 101);
    }
}
```

The tests cover an ordinary discount, the 100 percent boundary, and invalid input. Storing money in integer cents avoids common floating-point rounding surprises.

| [Previous: Use Modern PHP Language Features](117-use-modern-php-language-features.md) | [All chapters](../README.md) | [Next: Protect PHP Applications](119-protect-php-applications.md) |
| --- | :---: | ---: |

## References

- [PHPUnit documentation](https://docs.phpunit.de/en/12.0/)
