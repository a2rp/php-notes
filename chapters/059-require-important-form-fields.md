# 059 - Require Important Form Fields

**Course section:** PHP forms

**Prerequisites:** Chapter 058 - Validate Form Input on the Server

**Core idea:** A required field must contain a meaningful value after normalization, and the server must enforce that rule even when HTML marks the field as required.

| [Previous: Validate Form Input on the Server](058-validate-form-input-on-the-server.md) | [All chapters](../README.md) | [Next: Validate Email Addresses and Website URLs](060-validate-email-addresses-and-website-urls.md) |
| --- | :---: | ---: |

## Mark a field as required in HTML

The `required` attribute asks the browser to stop an empty form from being submitted through its regular interface.

```html
<label for="full-name">Full name</label>
<input id="full-name" name="full_name" required>

<label for="reply-email">Email address</label>
<input id="reply-email" name="reply_email" type="email" required>
```

This is helpful feedback, but it is not a security boundary. A user can send a custom HTTP request that skips browser validation entirely.

## Reject missing and whitespace-only values in PHP

`isset` only tells whether a key exists and is not `null`; it does not prove that the value contains useful text. A submitted string containing spaces is not empty until it is trimmed.

```php
<?php
$errors = [];
$rawName = $_POST["full_name"] ?? "";
$fullName = is_string($rawName) ? trim($rawName) : "";

if ($fullName === "") {
    $errors[] = "Enter your full name.";
}

if (mb_strlen($fullName) > 100) {
    $errors[] = "Your name must be 100 characters or fewer.";
}
?>
```

Check expected input types before trimming. A malicious or unusual request can submit `full_name[]=value`, making the received value an array rather than a string.

## Require a checkbox consent value

Unchecked checkboxes are omitted from the submitted form data. Check an explicit value rather than assuming the checkbox key always exists.

```html
<label>
    <input type="checkbox" name="terms_accepted" value="yes" required>
    I agree to the terms.
</label>
```

```php
<?php
$termsAccepted = ($_POST["terms_accepted"] ?? "") === "yes";

if (!$termsAccepted) {
    $errors[] = "Accept the terms before continuing.";
}
?>
```

For a high-impact agreement, record what the person agreed to and when, as appropriate for the application. A checkbox sent by the browser is still only a claim; the server's rule is the one that controls processing.

## Handle required fields as a group

```php
<?php
$errors = [];
$requiredFields = [
    "full_name" => "Full name",
    "reply_email" => "Email address",
    "message" => "Message",
];
$values = [];

foreach ($requiredFields as $key => $label) {
    $rawValue = $_POST[$key] ?? "";
    $value = is_string($rawValue) ? trim($rawValue) : "";
    $values[$key] = $value;

    if ($value === "") {
        $errors[] = $label . " is required.";
    }
}
?>
```

This pattern avoids repeating the same missing-value check. Apply field-specific checks afterward, such as an email format check or a maximum message length.

## Show a required-field error accessibly

Associate an error with its field and announce the error summary. Escape displayed values and error messages.

```php
<?php if ($errors !== []): ?>
    <div role="alert" aria-labelledby="error-heading">
        <h2 id="error-heading">Please fix these fields</h2>
        <ul>
            <?php foreach ($errors as $error): ?>
                <li><?= htmlspecialchars($error, ENT_QUOTES, "UTF-8") ?></li>
            <?php endforeach; ?>
        </ul>
    </div>
<?php endif; ?>
```

## Solved review questions

1. **Does `required` replace a PHP check?** No. It only guides browser users; the server must reject missing or invalid values too.
2. **Why trim before checking if a field is blank?** A string of spaces is technically non-empty, but usually does not count as a meaningful answer.
3. **Why check `is_string` before `trim`?** Requests can contain unexpected arrays or other shapes, and `trim` expects a string.
4. **What happens to an unchecked checkbox?** Its name is usually absent from submitted form data, so the server should treat a missing checkbox key as unchecked.

## Solved exercises

1. **Make a nickname required and limit it to 30 characters.**

```html
<input name="nickname" required maxlength="30">
```

```php
$rawNickname = $_POST["nickname"] ?? "";
$nickname = is_string($rawNickname) ? trim($rawNickname) : "";
if ($nickname === "") {
    $errors[] = "Enter a nickname.";
} elseif (mb_strlen($nickname) > 30) {
    $errors[] = "The nickname must be 30 characters or fewer.";
}
```

2. **Why is `empty("0")` sometimes surprising for required values?** PHP considers the string `"0"` empty. When zero is a valid answer, compare explicitly with `""` after trimming instead of using `empty`.

3. **Require a checked newsletter option.**

```php
if (($_POST["newsletter"] ?? "") !== "yes") {
    $errors[] = "Choose whether to receive the newsletter.";
}
```

## Solved coding challenge: required profile form

This example requires a display name and a consent checkbox. It displays the submitted name only after validation and escapes it for HTML.

```php
<?php
$errors = [];
$rawName = $_POST["display_name"] ?? "";
$displayName = is_string($rawName) ? trim($rawName) : "";
$accepted = ($_POST["terms"] ?? "") === "accepted";
$submitted = $_SERVER["REQUEST_METHOD"] === "POST";

if ($submitted) {
    if ($displayName === "") {
        $errors[] = "Display name is required.";
    }
    if (mb_strlen($displayName) > 50) {
        $errors[] = "Display name must be 50 characters or fewer.";
    }
    if (!$accepted) {
        $errors[] = "Accept the terms to continue.";
    }
}

$safeName = htmlspecialchars($displayName, ENT_QUOTES, "UTF-8");
?>
<?php foreach ($errors as $error): ?>
    <p role="alert"><?= htmlspecialchars($error, ENT_QUOTES, "UTF-8") ?></p>
<?php endforeach; ?>

<?php if ($submitted && $errors === []): ?>
    <p>Profile ready for <?= $safeName ?>.</p>
<?php endif; ?>

<form method="post" action="">
    <label for="display-name">Display name</label>
    <input id="display-name" name="display_name" required maxlength="50"
           value="<?= $safeName ?>">
    <label>
        <input type="checkbox" name="terms" value="accepted" required
               <?= $accepted ? "checked" : "" ?>>
        I accept the terms.
    </label>
    <button type="submit">Continue</button>
</form>
```

| [Previous: Validate Form Input on the Server](058-validate-form-input-on-the-server.md) | [All chapters](../README.md) | [Next: Validate Email Addresses and Website URLs](060-validate-email-addresses-and-website-urls.md) |
| --- | :---: | ---: |

## References

- [Filter functions](https://www.php.net/manual/en/book.filter.php)
