# 058 - Validate Form Input on the Server

**Course section:** PHP forms

**Prerequisites:** Chapter 057 - Send Form Data from HTML to PHP

**Core idea:** Validate each submitted value on the server before trusting it, saving it, or using it to change application state.

| [Previous: Send Form Data from HTML to PHP](057-send-form-data-from-html-to-php.md) | [All chapters](../README.md) | [Next: Require Important Form Fields](059-require-important-form-fields.md) |
| --- | :---: | ---: |

## What validation means

Validation checks whether input is acceptable for the task. A contact form might require a name, check that an email has a valid shape, and limit a message to a reasonable length. Validation should happen on the server because visitors can bypass or edit browser-side controls.

Validation and escaping solve different problems:

- **Validation** decides whether data is acceptable for an operation.
- **Escaping** encodes data for a particular output context, such as HTML.
- **Sanitizing** transforms data, often by removing or changing characters. Do not silently sanitize values in a way that changes their meaning.

## Follow a validation workflow

1. Confirm the request is a POST submission.
2. Read expected keys defensively and normalize simple strings.
3. Check required fields, allowed values, types, and length limits.
4. Keep clear error messages for the person filling out the form.
5. Continue only when every required check passes.
6. Escape values when rendering them in HTML, even after validation.

## Validate a name and a message

```php
<?php
$errors = [];
$name = "";
$message = "";

if ($_SERVER["REQUEST_METHOD"] === "POST") {
    $nameValue = $_POST["name"] ?? "";
    $messageValue = $_POST["message"] ?? "";

    $name = is_string($nameValue) ? trim($nameValue) : "";
    $message = is_string($messageValue) ? trim($messageValue) : "";

    if ($name === "") {
        $errors[] = "Enter your name.";
    } elseif (mb_strlen($name) > 80) {
        $errors[] = "Keep the name to 80 characters or fewer.";
    }

    if ($message === "") {
        $errors[] = "Enter a message.";
    } elseif (mb_strlen($message) > 2000) {
        $errors[] = "Keep the message to 2,000 characters or fewer.";
    }

    if ($errors === []) {
        // Continue with an accepted name and message.
    }
}
?>
```

The `is_string` checks matter because a request can send unexpected shapes such as `name[]=value`. The `mb_strlen` function counts multibyte text more accurately than byte length. If the `mbstring` extension is not installed, use a suitable documented fallback for the application's requirements.

## Validate a choice against an allowlist

Never assume a select menu or hidden field can only send the options shown in the page. Check submitted choices against values the server permits.

```php
<?php
$allowedTopics = ["html", "php", "sql"];
$topicValue = $_POST["topic"] ?? "";
$topic = is_string($topicValue) ? $topicValue : "";

if (!in_array($topic, $allowedTopics, true)) {
    $errors[] = "Choose a supported topic.";
}
?>
```

The third `in_array` argument enables strict comparison, so the value and its type must match.

## Show errors and preserve user input safely

Escape both error messages and submitted values when placing them in HTML. An accepted name can still contain characters such as `<` and `&` that need HTML encoding.

```php
<?php foreach ($errors as $error): ?>
    <p class="error"><?= htmlspecialchars($error, ENT_QUOTES, "UTF-8") ?></p>
<?php endforeach; ?>

<label for="name">Name</label>
<input
    id="name"
    name="name"
    value="<?= htmlspecialchars($name, ENT_QUOTES, "UTF-8") ?>"
>
```

Do not print raw submitted text into a page. Escaping for HTML does not automatically make a value safe for SQL, JavaScript, shell commands, or a URL. Use the protection intended for each destination.

## Browser checks help, but do not replace server checks

HTML can give quick feedback:

```html
<input name="name" required maxlength="80">
<textarea name="message" required maxlength="2000"></textarea>
```

These attributes improve the experience in browsers, but a custom request can omit them. Keep the matching server-side checks.

## Solved review questions

1. **Why validate on the server?** A client can disable browser checks and send a request directly, so the server must make the final decision.
2. **Are validation and escaping the same?** No. Validation checks acceptability; escaping safely represents data in a particular output context.
3. **Why use strict `in_array`?** It avoids accepting a value that compares equal only after PHP changes or coerces its type.
4. **Should a form's `maxlength` be the only length check?** No. Enforce the limit again in PHP.

## Solved exercises

1. **Reject a title longer than 120 characters.**

```php
if (mb_strlen($title) > 120) {
    $errors[] = "Keep the title to 120 characters or fewer.";
}
```

2. **Why is `$_POST["name"]` not always safe to pass to `trim`?** A crafted request can send an array. First verify it is a string, then trim it.

```php
$rawName = $_POST["name"] ?? "";
$name = is_string($rawName) ? trim($rawName) : "";
```

3. **Escape a value for an HTML attribute.**

```php
value="<?= htmlspecialchars($name, ENT_QUOTES, "UTF-8") ?>"
```

## Solved coding challenge: validated feedback

The solution checks the request, accepts only string fields, applies required and length rules, and renders feedback with HTML escaping. A valid submission is acknowledged; persistence can be added later.

```php
<?php
$errors = [];
$name = "";
$feedback = "";
$success = false;

if ($_SERVER["REQUEST_METHOD"] === "POST") {
    $rawName = $_POST["name"] ?? "";
    $rawFeedback = $_POST["feedback"] ?? "";
    $name = is_string($rawName) ? trim($rawName) : "";
    $feedback = is_string($rawFeedback) ? trim($rawFeedback) : "";

    if ($name === "") {
        $errors[] = "Your name is required.";
    } elseif (mb_strlen($name) > 80) {
        $errors[] = "Your name must be 80 characters or fewer.";
    }

    if ($feedback === "") {
        $errors[] = "Feedback is required.";
    } elseif (mb_strlen($feedback) > 1000) {
        $errors[] = "Feedback must be 1,000 characters or fewer.";
    }

    $success = $errors === [];
}

$escape = static fn (string $value): string =>
    htmlspecialchars($value, ENT_QUOTES, "UTF-8");
?>
<?php foreach ($errors as $error): ?>
    <p role="alert"><?= $escape($error) ?></p>
<?php endforeach; ?>

<?php if ($success): ?>
    <p>Thanks, <?= $escape($name) ?>. Your feedback passed validation.</p>
<?php endif; ?>

<form method="post" action="">
    <label for="name">Name</label>
    <input id="name" name="name" required maxlength="80"
           value="<?= $escape($name) ?>">

    <label for="feedback">Feedback</label>
    <textarea id="feedback" name="feedback" required maxlength="1000"><?= $escape($feedback) ?></textarea>

    <button type="submit">Send feedback</button>
</form>
```

In a real application, add CSRF protection for state-changing requests and store accepted feedback using a database API with parameterized queries.

| [Previous: Send Form Data from HTML to PHP](057-send-form-data-from-html-to-php.md) | [All chapters](../README.md) | [Next: Require Important Form Fields](059-require-important-form-fields.md) |
| --- | :---: | ---: |

## References

- [Input validation](https://www.php.net/manual/en/filter.examples.validation.php)
