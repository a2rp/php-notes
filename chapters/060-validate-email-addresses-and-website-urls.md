# 060 - Validate Email Addresses and Website URLs

**Course section:** PHP forms

**Prerequisites:** Chapter 058 - Validate Form Input on the Server and Chapter 059 - Require Important Form Fields

**Core idea:** PHP filter functions can check whether an email or URL has a valid syntax, while application rules decide which addresses and schemes are acceptable.

| [Previous: Require Important Form Fields](059-require-important-form-fields.md) | [All chapters](../README.md) | [Next: Build a Complete Validated PHP Form](061-build-a-complete-validated-php-form.md) |
| --- | :---: | ---: |

## Validate an email address

Use `FILTER_VALIDATE_EMAIL` to check whether a string has a syntactically valid email address shape.

```php
<?php
$rawEmail = $_POST["email"] ?? "";
$email = is_string($rawEmail) ? trim($rawEmail) : "";

if ($email === "") {
    $errors[] = "Enter an email address.";
} elseif (filter_var($email, FILTER_VALIDATE_EMAIL) === false) {
    $errors[] = "Enter an email address in a valid format.";
}
?>
```

Compare the result with `false` because filters can return a valid value that is false-like in other situations. This check does not prove that the mailbox exists or that the person owns it. Applications that need ownership confirmation send a verification message and require the recipient to follow a one-time link.

## Validate a URL

`FILTER_VALIDATE_URL` checks URL syntax. A complete URL normally includes a scheme such as `https://`.

```php
<?php
$rawWebsite = $_POST["website"] ?? "";
$website = is_string($rawWebsite) ? trim($rawWebsite) : "";

if ($website !== "" && filter_var($website, FILTER_VALIDATE_URL) === false) {
    $errors[] = "Enter a complete website address, such as https://example.com.";
}
?>
```

For an optional URL, an empty string can be accepted while a non-empty invalid value is rejected. If the field is required, check for an empty value first and then validate its format.

## Apply a scheme rule

A syntactically valid URL may use a scheme the application does not want. If the form should accept public website links only, require HTTPS explicitly.

```php
<?php
$parts = parse_url($website);
$scheme = is_array($parts) ? strtolower($parts["scheme"] ?? "") : "";

if (filter_var($website, FILTER_VALIDATE_URL) === false || $scheme !== "https") {
    $errors[] = "Use a complete HTTPS website address.";
}
?>
```

Format validation does not mean a URL is safe to fetch from the server. If your application makes a server-side request to a submitted address, defend against server-side request forgery, private network addresses, redirects, DNS changes, and unsafe protocols. For ordinary profile links, store a validated value and render it with correct HTML escaping.

## Use HTML input types as a first layer

```html
<label for="email">Email</label>
<input id="email" name="email" type="email" required>

<label for="website">Website</label>
<input id="website" name="website" type="url">
```

These types can provide browser hints and basic interactive checks. PHP still needs to repeat every rule that matters to the application.

## Validate several contact values

```php
<?php
$errors = [];
$rawEmail = $_POST["email"] ?? "";
$rawWebsite = $_POST["website"] ?? "";
$email = is_string($rawEmail) ? trim($rawEmail) : "";
$website = is_string($rawWebsite) ? trim($rawWebsite) : "";

if ($email === "") {
    $errors[] = "Email is required.";
} elseif (filter_var($email, FILTER_VALIDATE_EMAIL) === false) {
    $errors[] = "Email must use a valid address format.";
}

if ($website !== "") {
    if (filter_var($website, FILTER_VALIDATE_URL) === false) {
        $errors[] = "Website must be a complete URL.";
    } else {
        $parts = parse_url($website);
        $scheme = is_array($parts) ? strtolower($parts["scheme"] ?? "") : "";
        if ($scheme !== "https") {
            $errors[] = "Website must use HTTPS.";
        }
    }
}
?>
```

If the value is optional, it is important to distinguish a blank field from an invalid nonblank value. If it is required, report a required-field error for blank input.

## Solved review questions

1. **Does `FILTER_VALIDATE_EMAIL` prove the mailbox exists?** No. It checks syntax, not delivery or mailbox ownership.
2. **Why might `example.com` fail URL validation?** It has no scheme. A full value such as `https://example.com` is a URL.
3. **Why check the scheme separately?** A URL can be syntactically valid but still use a protocol the application does not permit.
4. **Does a valid URL automatically make it safe for the server to fetch?** No. Server-side fetching has additional network security risks.

## Solved exercises

1. **Accept an optional email, but reject a malformed non-empty value.**

```php
if ($email !== "" && filter_var($email, FILTER_VALIDATE_EMAIL) === false) {
    $errors[] = "Enter a valid email address or leave this field blank.";
}
```

2. **Make a URL field required and require HTTPS.**

```php
$parts = $website === "" ? false : parse_url($website);
$scheme = is_array($parts) ? strtolower($parts["scheme"] ?? "") : "";
if ($website === "" || filter_var($website, FILTER_VALIDATE_URL) === false || $scheme !== "https") {
    $errors[] = "Enter a complete HTTPS URL.";
}
```

3. **What is missing from `ash@example.com` if it is intended to be a website?** It is an email-like string rather than a full URL. A website link should include a host and scheme, for example `https://example.com`.

## Solved coding challenge: contact details check

This challenge accepts a required name and email plus an optional HTTPS website. Every submitted field is checked for a string type, validated on the server, and escaped before output.

```php
<?php
$errors = [];
$rawName = $_POST["name"] ?? "";
$rawEmail = $_POST["email"] ?? "";
$rawWebsite = $_POST["website"] ?? "";
$name = is_string($rawName) ? trim($rawName) : "";
$email = is_string($rawEmail) ? trim($rawEmail) : "";
$website = is_string($rawWebsite) ? trim($rawWebsite) : "";
$submitted = $_SERVER["REQUEST_METHOD"] === "POST";

if ($submitted) {
    if ($name === "") {
        $errors[] = "Name is required.";
    }

    if ($email === "") {
        $errors[] = "Email is required.";
    } elseif (filter_var($email, FILTER_VALIDATE_EMAIL) === false) {
        $errors[] = "Enter a valid email address.";
    }

    if ($website !== "") {
        $parts = parse_url($website);
        $scheme = is_array($parts) ? strtolower($parts["scheme"] ?? "") : "";
        if (filter_var($website, FILTER_VALIDATE_URL) === false || $scheme !== "https") {
            $errors[] = "Website must be a valid HTTPS URL.";
        }
    }
}

$escape = static fn (string $value): string =>
    htmlspecialchars($value, ENT_QUOTES, "UTF-8");
?>
<?php foreach ($errors as $error): ?>
    <p role="alert"><?= $escape($error) ?></p>
<?php endforeach; ?>

<?php if ($submitted && $errors === []): ?>
    <p>Contact details passed validation for <?= $escape($name) ?>.</p>
<?php endif; ?>

<form method="post" action="">
    <label for="name">Name</label>
    <input id="name" name="name" required value="<?= $escape($name) ?>">

    <label for="email">Email</label>
    <input id="email" name="email" type="email" required value="<?= $escape($email) ?>">

    <label for="website">Website (optional, HTTPS only)</label>
    <input id="website" name="website" type="url" value="<?= $escape($website) ?>">

    <button type="submit">Check details</button>
</form>
```

| [Previous: Require Important Form Fields](059-require-important-form-fields.md) | [All chapters](../README.md) | [Next: Build a Complete Validated PHP Form](061-build-a-complete-validated-php-form.md) |
| --- | :---: | ---: |

## References

- [FILTER_VALIDATE_EMAIL](https://www.php.net/manual/en/filter.filters.validate.php)
