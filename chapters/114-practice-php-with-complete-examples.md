# 114 - Practice PHP with Complete Examples

**Course section:** PHP examples

**Prerequisites:** Chapter 113 - Build a Protected AJAX Poll

**Core idea:** Small, complete examples help connect PHP syntax to useful tasks. Read each example, predict its output, and then change its data to see how the result changes.

| [Previous: Build a Protected AJAX Poll](113-build-a-protected-ajax-poll.md) | [All chapters](../README.md) | [Next: Navigate the PHP Function Reference](115-navigate-the-php-function-reference.md) |
| --- | :---: | ---: |

## Print values and build a message

```php
<?php
$name = "Asha";
$booksRead = 4;
$message = "$name has read $booksRead books this month.";
echo htmlspecialchars($message, ENT_QUOTES | ENT_SUBSTITUTE, "UTF-8");
?>
```

Double-quoted strings can interpolate variables. `htmlspecialchars()` is useful when output is going into an HTML text context. For plain CLI output, use `echo $message . PHP_EOL;` instead.

## Make a decision with a condition

```php
<?php
$score = 82;

if ($score >= 90) {
    $grade = "A";
} elseif ($score >= 75) {
    $grade = "B";
} else {
    $grade = "Keep practicing";
}

echo "Grade: " . $grade;
?>
```

The first matching branch runs. Conditions are useful for deciding which message or behavior fits the current data.

## Loop through indexed and associative arrays

```php
<?php
$topics = ["variables", "arrays", "functions"];
foreach ($topics as $index => $topic) {
    echo ($index + 1) . ". " . ucfirst($topic) . PHP_EOL;
}

$profile = [
    "name" => "Asha",
    "city" => "Pune",
    "active" => true,
];

foreach ($profile as $key => $value) {
    echo $key . ": " . (is_bool($value) ? ($value ? "yes" : "no") : $value) . PHP_EOL;
}
?>
```

An indexed array is handy for an ordered list. An associative array stores values under readable keys.

## Write a function that returns a value

```php
<?php
function calculateReadingMinutes(int $pages, int $pagesPerMinute = 2): int
{
    if ($pages < 0 || $pagesPerMinute < 1) {
        throw new InvalidArgumentException("Page count must be non-negative and reading pace must be positive.");
    }

    return (int) ceil($pages / $pagesPerMinute);
}

$minutes = calculateReadingMinutes(45);
echo "Estimated time: " . $minutes . " minutes";
?>
```

A function can accept typed parameters, use a default value, and return a typed result. Throw an exception when an input violates the function's rules.

## Validate form input and escape output

```php
<?php
$email = trim($_POST["email"] ?? "");
$message = "";

if ($email === "") {
    $message = "Enter your email address.";
} elseif (filter_var($email, FILTER_VALIDATE_EMAIL) === false) {
    $message = "Enter a valid email address.";
} else {
    $message = "Thanks, we received your email.";
}

echo htmlspecialchars($message, ENT_QUOTES | ENT_SUBSTITUTE, "UTF-8");
?>
```

Validation checks whether a value is acceptable. Escaping protects the output context. They solve different problems, so do both where appropriate. A real form should also use the right request method and protect state-changing actions.

## Encode and decode JSON

```php
<?php
$account = ["name" => "Asha", "roles" => ["reader", "editor"]];
$json = json_encode($account, JSON_THROW_ON_ERROR | JSON_UNESCAPED_UNICODE);
$decoded = json_decode($json, true, 512, JSON_THROW_ON_ERROR);

echo $decoded["name"];
?>
```

JSON is a common way for PHP and browser JavaScript to exchange structured data. Treat decoded request data as untrusted input and validate its shape and values.

## Handle an expected failure

```php
<?php
try {
    $minutes = calculateReadingMinutes(120, 0);
    echo $minutes;
} catch (InvalidArgumentException $error) {
    echo "Could not estimate the reading time.";
}
?>
```

Catch exceptions when the application can recover or show a helpful response. Keep technical details in protected logs rather than exposing them to visitors.

## Combine the examples into a reading summary

```php
<?php
function summarizeReading(array $books): array
{
    $totalPages = 0;
    $finishedCount = 0;

    foreach ($books as $book) {
        if (!isset($book["title"], $book["pages"], $book["finished"])) {
            throw new InvalidArgumentException("Each book needs a title, page count, and finished flag.");
        }
        if (!is_int($book["pages"]) || $book["pages"] < 0 || !is_bool($book["finished"])) {
            throw new InvalidArgumentException("Book data has an invalid type or value.");
        }

        $totalPages += $book["pages"];
        if ($book["finished"]) {
            $finishedCount++;
        }
    }

    return [
        "bookCount" => count($books),
        "finishedCount" => $finishedCount,
        "totalPages" => $totalPages,
    ];
}

$books = [
    ["title" => "Cloud Garden", "pages" => 180, "finished" => true],
    ["title" => "A Door in Winter", "pages" => 240, "finished" => false],
    ["title" => "Small Blue Islands", "pages" => 96, "finished" => true],
];

$summary = summarizeReading($books);
echo "Books: " . $summary["bookCount"] . PHP_EOL;
echo "Finished: " . $summary["finishedCount"] . PHP_EOL;
echo "Pages: " . $summary["totalPages"] . PHP_EOL;
?>
```

The output is `Books: 3`, `Finished: 2`, and `Pages: 516`. The function separates calculation from presentation, making it easier to test and reuse.

## Solved review questions

1. **When should a function use `return` instead of printing directly?** When the caller needs to reuse or further process the result.
2. **What is the difference between validation and output escaping?** Validation decides whether input is acceptable; escaping makes data safe for a specific output context.
3. **How do you loop through an associative array's keys and values?** Use `foreach ($items as $key => $value)`.
4. **Why decode JSON with `JSON_THROW_ON_ERROR`?** Invalid JSON becomes an exception that the application can handle explicitly.
5. **Why avoid showing raw exception messages to visitors?** They may reveal file paths, SQL details, or other internal information.

## Solved exercises

1. **Calculate a 90-page reading estimate at three pages per minute.** Call `calculateReadingMinutes(90, 3)`; it returns `30`.
2. **Count completed items in a list.** Initialize a counter to zero and increment it for each item whose `finished` value is `true`.
3. **A submitted email is empty.** Return a validation message before attempting any email-specific action.
4. **A JSON request contains a string where an integer ID is expected.** Validate the decoded value and reject it unless it has the required integer type and range.

## Solved coding challenge: build a weekly reading report

```php
<?php
function buildWeeklyReport(array $sessions): array
{
    $minutes = 0;
    $days = [];

    foreach ($sessions as $session) {
        if (!isset($session["day"], $session["minutes"])
            || !is_string($session["day"])
            || !is_int($session["minutes"])
            || $session["minutes"] < 0) {
            throw new InvalidArgumentException("Each session needs a day and a non-negative integer duration.");
        }

        $minutes += $session["minutes"];
        $days[$session["day"]] = true;
    }

    return [
        "sessionCount" => count($sessions),
        "activeDays" => count($days),
        "totalMinutes" => $minutes,
    ];
}

$sessions = [
    ["day" => "Monday", "minutes" => 25],
    ["day" => "Monday", "minutes" => 15],
    ["day" => "Thursday", "minutes" => 30],
];

$report = buildWeeklyReport($sessions);
echo json_encode($report, JSON_THROW_ON_ERROR | JSON_PRETTY_PRINT);
?>
```

The solved output contains three sessions, two active days, and 70 total minutes. The associative `$days` array ensures a day is counted once even if it has several sessions.

| [Previous: Build a Protected AJAX Poll](113-build-a-protected-ajax-poll.md) | [All chapters](../README.md) | [Next: Navigate the PHP Function Reference](115-navigate-the-php-function-reference.md) |
| --- | :---: | ---: |

## References

- [PHP Manual](https://www.php.net/manual/en/)
