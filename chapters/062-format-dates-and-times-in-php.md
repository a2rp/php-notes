# 062 - Format Dates and Times in PHP

**Course section:** Dates and application building blocks

**Prerequisites:** Chapter 010 - Work with PHP Data Types

**Core idea:** PHP can format the current time, represent a timestamp, and work with date-time objects, but the application's timezone must be chosen deliberately.

| [Previous: Build a Complete Validated PHP Form](061-build-a-complete-validated-php-form.md) | [All chapters](../README.md) | [Next: Reuse PHP Files with Include and Require](063-reuse-php-files-with-include-and-require.md) |
| --- | :---: | ---: |

## Set the timezone before formatting

PHP needs a timezone to interpret and display local dates. Set it explicitly instead of relying on the machine's default.

```php
<?php
date_default_timezone_set("Asia/Kolkata");
echo date("Y-m-d H:i:s");
?>
```

For globally shared records, applications commonly store times in UTC and convert them for display in the visitor's timezone. `Asia/Kolkata` is useful for an India-based local display, while `UTC` is a common storage choice.

## Format a date with `date`

The format string uses tokens. For example, `Y` is a four-digit year, `m` is a zero-padded month, `d` is a zero-padded day, `H` is a 24-hour hour, `i` is minutes, and `s` is seconds.

```php
<?php
$today = date("Y-m-d");
$readable = date("l, F j, Y");
$clock = date("g:i A");
echo $today . "\n" . $readable . " at " . $clock;
?>
```

Be careful: uppercase `M` is a short month name while lowercase `m` is a numeric month. Uppercase `H` uses a 24-hour clock while lowercase `h` uses a 12-hour clock.

## Use a Unix timestamp

A Unix timestamp is a count of seconds relative to the Unix epoch. `time()` returns the current timestamp, and `date()` can format it.

```php
<?php
$now = time();
$tomorrow = $now + 24 * 60 * 60;
echo date("Y-m-d", $now) . "\n";
echo date("Y-m-d", $tomorrow);
?>
```

Adding exactly 86,400 seconds is a simple demonstration, but calendar days can have different lengths in timezones with daylight-saving transitions. Prefer date-time objects for calendar arithmetic.

## Prefer `DateTimeImmutable` for date calculations

Immutable objects return a new value when changed, which makes calculations easier to reason about.

```php
<?php
$timezone = new DateTimeZone("UTC");
$start = new DateTimeImmutable("2026-12-06 09:00:00", $timezone);
$nextWeek = $start->modify("+1 week");

echo $start->format("Y-m-d H:i T") . "\n";
echo $nextWeek->format("Y-m-d H:i T");
?>
```

Parse a known input format with `DateTimeImmutable::createFromFormat` and check for failure before using the result:

```php
<?php
$date = DateTimeImmutable::createFromFormat("!d/m/Y", "06/12/2026");

if ($date === false) {
    echo "The date could not be parsed.";
} else {
    echo $date->format("F j, Y");
}
?>
```

For strict validation, also inspect `DateTimeImmutable::getLastErrors()` because a parser may normalize some invalid calendar values.

## Solved review questions

1. **Why set the timezone?** It makes date formatting predictable and avoids depending on server defaults.
2. **What does `Y-m-d` produce?** A date like `2026-12-06`, with a four-digit year and zero-padded month and day.
3. **Why is adding 86,400 seconds not always the right way to get tomorrow?** Local calendar days can be shorter or longer around timezone clock changes.
4. **What is useful about `DateTimeImmutable`?** Modifying it returns a new object and leaves the original date intact.

## Solved exercises

1. **Show a year-month label.** Use `date("F Y")` or `$dateTime->format("F Y")`.
2. **Create a UTC date object.**

```php
$utc = new DateTimeImmutable("now", new DateTimeZone("UTC"));
```

3. **Add three calendar days to a date.**

```php
$later = $start->modify("+3 days");
```

## Solved coding challenge: event schedule label

Format an event time in UTC and also show its local date in Kolkata.

```php
<?php
$eventUtc = new DateTimeImmutable("2026-12-20 14:30:00", new DateTimeZone("UTC"));
$kolkataTime = $eventUtc->setTimezone(new DateTimeZone("Asia/Kolkata"));

echo "UTC: " . $eventUtc->format("D, d M Y H:i T") . PHP_EOL;
echo "Kolkata: " . $kolkataTime->format("l, F j, Y g:i A T");
?>
```

| [Previous: Build a Complete Validated PHP Form](061-build-a-complete-validated-php-form.md) | [All chapters](../README.md) | [Next: Reuse PHP Files with Include and Require](063-reuse-php-files-with-include-and-require.md) |
| --- | :---: | ---: |

## References

- [Date and time functions](https://www.php.net/manual/en/book.datetime.php)
