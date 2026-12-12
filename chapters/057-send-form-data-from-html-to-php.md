# 057 - Send Form Data from HTML to PHP

**Course section:** PHP forms

**Prerequisites:** Chapter 053 - Handle Form Data with POST and Chapter 054 - Read URL Query Data with GET

**Core idea:** An HTML form collects named values, then its method and action determine how the browser sends those values to a PHP page.

| [Previous: Use PHP Regular Expression Functions](056-use-php-regular-expression-functions.md) | [All chapters](../README.md) | [Next: Validate Form Input on the Server](058-validate-form-input-on-the-server.md) |
| --- | :---: | ---: |

## Connect a form to PHP

A form is a group of controls that collects information. When the visitor submits it, the browser sends successful controls to a server. A control needs a `name` to be included in the request. Its `id` is mainly used to connect a label to the control.

```html
<form action="process-message.php" method="post">
    <label for="visitor-name">Your name</label>
    <input id="visitor-name" name="visitor_name" type="text">

    <label for="message">Message</label>
    <textarea id="message" name="message" rows="4"></textarea>

    <button type="submit">Send message</button>
</form>
```

- `action` names the URL that receives the submission. If omitted, the browser submits to the current URL.
- `method="get"` puts values into the URL query string. It is useful for searches and filters that can be bookmarked.
- `method="post"` sends values in the request body. It is common for creating or changing data.
- `name` is the key PHP reads. An `id` alone does not submit a value.
- `label` text should describe the purpose of its control.

POST does not encrypt data. Use HTTPS for data in transit, and never treat a request method as access control.

## Read submitted fields in PHP

For a POST form, PHP places parsed fields in `$_POST`. Check the request method before processing, and use the same names as the form controls.

```php
<?php
if ($_SERVER["REQUEST_METHOD"] === "POST") {
    $visitorName = trim($_POST["visitor_name"] ?? "");
    $message = trim($_POST["message"] ?? "");

    echo "Name: " . htmlspecialchars($visitorName, ENT_QUOTES, "UTF-8");
    echo "<br>Message: " . htmlspecialchars($message, ENT_QUOTES, "UTF-8");
}
?>
```

The `??` operator supplies an empty string when a key is missing. `trim` removes surrounding whitespace. `htmlspecialchars` encodes special characters before inserting the text into HTML, reducing the risk of markup injection.

## Choose controls and understand submitted values

Text-like controls usually submit strings. A checkbox submits its value only when checked. Give checkboxes a clear value so PHP can tell what was selected.

```html
<label>
    <input type="checkbox" name="topics[]" value="php">
    PHP
</label>
<label>
    <input type="checkbox" name="topics[]" value="html">
    HTML
</label>
```

The square brackets in `topics[]` ask PHP to collect selected options as an array:

```php
<?php
$topics = $_POST["topics"] ?? [];

if (!is_array($topics)) {
    $topics = [];
}

foreach ($topics as $topic) {
    echo htmlspecialchars($topic, ENT_QUOTES, "UTF-8") . "<br>";
}
?>
```

Other useful controls include `email`, `number`, `date`, `radio`, `select`, and `textarea`. Browser controls help people enter data, but the server must still validate every submitted value.

## Send a search with GET

Use GET when the submitted values describe a request that should be safe to repeat and easy to bookmark.

```html
<form action="search.php" method="get">
    <label for="term">Search articles</label>
    <input id="term" name="q" type="search">
    <button type="submit">Search</button>
</form>
```

For a search term of `php forms`, the browser may request a URL like `search.php?q=php+forms`. PHP reads it from `$_GET["q"]`. Do not put passwords, private tokens, or sensitive personal information in a URL.

## Prevent common form mistakes

- Always add a `name` to every field whose value should be sent.
- Match each `label`'s `for` value to its control's `id`.
- Set the submit button's type to `submit`; use `type="button"` for a button that should not submit the form.
- Use POST for state-changing submissions and GET for searches or filters.
- Treat all browser-submitted values as untrusted, including hidden fields and values from select menus.
- Escape values when showing them in HTML, and validate them before using them.

## Solved review questions

1. **What does the `name` attribute do?** It supplies the request key for a submitted control. PHP can read it as `$_POST["visitor_name"]` or `$_GET["q"]`, depending on the method.
2. **When is GET a good choice?** For a search or filter whose values can appear in the URL and whose result can be safely requested again.
3. **Does POST make a password private?** No. HTTPS protects data in transit. POST only changes how the browser sends the request data.
4. **Why should PHP validate values if an input has `type="email"`?** Client-side checks can be bypassed, so the server must independently check the received value.

## Solved exercises

1. **Add a message subject field.**

```html
<label for="subject">Subject</label>
<input id="subject" name="subject" type="text">
```

2. **Read the subject safely in PHP.**

```php
$subject = trim($_POST["subject"] ?? "");
echo htmlspecialchars($subject, ENT_QUOTES, "UTF-8");
```

3. **Why will this control not arrive in `$_POST`: `<input id="city">`?** It has no `name`. Add `name="city"` to submit a value.

## Solved coding challenge: topic request form

Create a form that sends a name and one of two topics to the same PHP page. This solution reads only a POST request and escapes values before displaying them.

```php
<?php
$name = "";
$topic = "";
$submitted = $_SERVER["REQUEST_METHOD"] === "POST";

if ($submitted) {
    $name = trim($_POST["name"] ?? "");
    $topic = $_POST["topic"] ?? "";
}

$safeName = htmlspecialchars($name, ENT_QUOTES, "UTF-8");
$safeTopic = htmlspecialchars($topic, ENT_QUOTES, "UTF-8");
?>
<form method="post" action="">
    <label for="name">Your name</label>
    <input id="name" name="name" value="<?= $safeName ?>">

    <label for="topic">Choose a topic</label>
    <select id="topic" name="topic">
        <option value="html">HTML</option>
        <option value="php">PHP</option>
    </select>

    <button type="submit">Send</button>
</form>
<?php if ($submitted): ?>
    <p>Request received for <?= $safeName ?>: <?= $safeTopic ?></p>
<?php endif; ?>
```

For a production form, validate that the submitted topic is one of the allowed choices, preserve the selected option when redisplaying the form, and add CSRF protection before performing a state-changing action.

| [Previous: Use PHP Regular Expression Functions](056-use-php-regular-expression-functions.md) | [All chapters](../README.md) | [Next: Validate Form Input on the Server](058-validate-form-input-on-the-server.md) |
| --- | :---: | ---: |

## References

- [Handling external variables](https://www.php.net/manual/en/language.variables.external.php)
