# 061 - Build a Complete Validated PHP Form

**Course section:** PHP forms

**Prerequisites:** Chapter 057 - Send Form Data from HTML to PHP, Chapter 058 - Validate Form Input on the Server, Chapter 059 - Require Important Form Fields, and Chapter 060 - Validate Email Addresses and Website URLs

**Core idea:** A dependable form combines accessible HTML, defensive request handling, server-side validation, safe output, and clear success or error feedback.

| [Previous: Validate Email Addresses and Website URLs](060-validate-email-addresses-and-website-urls.md) | [All chapters](../README.md) | [Next: Format Dates and Times in PHP](062-format-dates-and-times-in-php.md) |
| --- | :---: | ---: |

## Plan the complete form

This contact form collects a name, email address, optional HTTPS website, and message. It will:

1. Display labels and suitable input types.
2. Accept submissions only through POST.
3. Check a session CSRF token before processing.
4. Defensively read strings and validate required fields.
5. Keep user-entered values when showing validation errors.
6. Escape every dynamic value printed into HTML.
7. Show a success message only when all checks pass.

The sample reports success but does not send email or save data. Those actions require their own safe implementation.

## Complete single-file example

Save the following as `contact.php`. Call `session_start()` before sending any page output so PHP can create or resume the session.

```php
<?php
session_start();

if (!isset($_SESSION["contact_csrf"]) || !is_string($_SESSION["contact_csrf"])) {
    $_SESSION["contact_csrf"] = bin2hex(random_bytes(32));
}

$errors = [];
$name = "";
$email = "";
$website = "";
$message = "";
$submitted = $_SERVER["REQUEST_METHOD"] === "POST";
$success = false;

if ($submitted) {
    $rawToken = $_POST["csrf_token"] ?? "";
    $token = is_string($rawToken) ? $rawToken : "";

    if (!hash_equals($_SESSION["contact_csrf"], $token)) {
        $errors[] = "The form expired or could not be verified. Reload and try again.";
    }

    $rawName = $_POST["name"] ?? "";
    $rawEmail = $_POST["email"] ?? "";
    $rawWebsite = $_POST["website"] ?? "";
    $rawMessage = $_POST["message"] ?? "";

    $name = is_string($rawName) ? trim($rawName) : "";
    $email = is_string($rawEmail) ? trim($rawEmail) : "";
    $website = is_string($rawWebsite) ? trim($rawWebsite) : "";
    $message = is_string($rawMessage) ? trim($rawMessage) : "";

    if ($name === "") {
        $errors[] = "Enter your name.";
    } elseif (mb_strlen($name) > 80) {
        $errors[] = "Keep your name to 80 characters or fewer.";
    }

    if ($email === "") {
        $errors[] = "Enter your email address.";
    } elseif (filter_var($email, FILTER_VALIDATE_EMAIL) === false) {
        $errors[] = "Enter an email address in a valid format.";
    }

    if ($website !== "") {
        $parts = parse_url($website);
        $scheme = is_array($parts) ? strtolower($parts["scheme"] ?? "") : "";
        if (filter_var($website, FILTER_VALIDATE_URL) === false || $scheme !== "https") {
            $errors[] = "Use a complete HTTPS website address, or leave the field blank.";
        }
    }

    if ($message === "") {
        $errors[] = "Enter a message.";
    } elseif (mb_strlen($message) > 2000) {
        $errors[] = "Keep your message to 2,000 characters or fewer.";
    }

    $success = $errors === [];
}

$escape = static fn (string $value): string =>
    htmlspecialchars($value, ENT_QUOTES, "UTF-8");
?>
<!doctype html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Contact form</title>
</head>
<body>
    <main>
        <h1>Contact us</h1>

        <?php if ($errors !== []): ?>
            <div role="alert" aria-labelledby="errors-title">
                <h2 id="errors-title">Please review your submission</h2>
                <ul>
                    <?php foreach ($errors as $error): ?>
                        <li><?= $escape($error) ?></li>
                    <?php endforeach; ?>
                </ul>
            </div>
        <?php endif; ?>

        <?php if ($success): ?>
            <p role="status">Thanks, <?= $escape($name) ?>. Your message passed validation.</p>
        <?php endif; ?>

        <form action="" method="post">
            <input type="hidden" name="csrf_token" value="<?= $escape($_SESSION["contact_csrf"]) ?>">

            <p>
                <label for="name">Name</label>
                <input id="name" name="name" type="text" required maxlength="80"
                       autocomplete="name" value="<?= $escape($name) ?>">
            </p>

            <p>
                <label for="email">Email address</label>
                <input id="email" name="email" type="email" required maxlength="254"
                       autocomplete="email" value="<?= $escape($email) ?>">
            </p>

            <p>
                <label for="website">Website (optional, HTTPS only)</label>
                <input id="website" name="website" type="url"
                       value="<?= $escape($website) ?>">
            </p>

            <p>
                <label for="message">Message</label>
                <textarea id="message" name="message" required maxlength="2000"
                          rows="6"><?= $escape($message) ?></textarea>
            </p>

            <button type="submit">Send message</button>
        </form>
    </main>
</body>
</html>
```

## Understand the safety decisions

- The HTML `required`, `maxlength`, and input types help regular browser users. PHP repeats the important checks because requests can bypass those attributes.
- `is_string` protects string operations from unexpected array-shaped form data.
- `filter_var` checks email and URL syntax. It does not prove mailbox ownership or make a URL safe for server-side fetching.
- `htmlspecialchars` encodes submitted values for HTML output. It is used for both text content and quoted attribute values.
- `random_bytes` creates an unpredictable token, and `hash_equals` compares it safely. CSRF protection is relevant when a request performs an action on behalf of a signed-in user. A real application should also configure sessions and cookies securely.
- A valid submission is not yet persisted. Add a database write with parameterized queries or a controlled mail workflow only after validation succeeds.

## Solved review questions

1. **Why do both HTML and PHP have required checks?** HTML provides quick browser feedback; PHP enforces the application's rule for every request.
2. **Why keep the entered values after an error?** People can correct only the fields that need attention instead of filling the whole form again.
3. **Why escape a value that already passed validation?** Valid text can still contain HTML-special characters. Validation does not encode output.
4. **What does this example do after a successful submission?** It reports that validation passed. It does not store or send the message.
5. **What is the purpose of the CSRF token?** It helps the server verify that a state-changing submission came from a form associated with the user's session.

## Solved exercises

1. **Add a 100-character limit to the name.** Add `maxlength="100"` in HTML and check `mb_strlen($name) > 100` on the server.
2. **Make the website mandatory.** Add `required` to the website input, then add a PHP blank-value error before the URL and HTTPS checks.
3. **Keep an error message safe.** Render it with `<?= $escape($error) ?>`, not raw `<?= $error ?>`.

## Solved coding challenge: booking request

Extend the pattern into a workshop booking form with a required attendee name, email, and session choice. The server must allow only known sessions.

```php
<?php
$sessions = ["morning", "afternoon"];
$rawSession = $_POST["session"] ?? "";
$session = is_string($rawSession) ? $rawSession : "";
$rawName = $_POST["attendee"] ?? "";
$attendee = is_string($rawName) ? trim($rawName) : "";
$rawEmail = $_POST["email"] ?? "";
$email = is_string($rawEmail) ? trim($rawEmail) : "";
$errors = [];

if ($_SERVER["REQUEST_METHOD"] === "POST") {
    if ($attendee === "") {
        $errors[] = "Attendee name is required.";
    }
    if (filter_var($email, FILTER_VALIDATE_EMAIL) === false) {
        $errors[] = "Enter a valid email address.";
    }
    if (!in_array($session, $sessions, true)) {
        $errors[] = "Choose an available session.";
    }
}

$safe = static fn (string $value): string =>
    htmlspecialchars($value, ENT_QUOTES, "UTF-8");
?>
<form method="post" action="">
    <label for="attendee">Attendee</label>
    <input id="attendee" name="attendee" required value="<?= $safe($attendee) ?>">

    <label for="email">Email</label>
    <input id="email" name="email" type="email" required value="<?= $safe($email) ?>">

    <label for="session">Session</label>
    <select id="session" name="session" required>
        <option value="">Choose a session</option>
        <?php foreach ($sessions as $option): ?>
            <option value="<?= $safe($option) ?>" <?= $session === $option ? "selected" : "" ?>>
                <?= ucfirst($safe($option)) ?>
            </option>
        <?php endforeach; ?>
    </select>

    <button type="submit">Request a place</button>
</form>
<?php foreach ($errors as $error): ?>
    <p role="alert"><?= $safe($error) ?></p>
<?php endforeach; ?>
<?php if ($_SERVER["REQUEST_METHOD"] === "POST" && $errors === []): ?>
    <p role="status">Booking request checked for <?= $safe($attendee) ?>.</p>
<?php endif; ?>
```

This solution validates the selected session against a server-side allowlist instead of trusting the options visible in the browser.

| [Previous: Validate Email Addresses and Website URLs](060-validate-email-addresses-and-website-urls.md) | [All chapters](../README.md) | [Next: Format Dates and Times in PHP](062-format-dates-and-times-in-php.md) |
| --- | :---: | ---: |

## References

- [PHP form validation](https://www.php.net/manual/en/filter.examples.validation.php)
