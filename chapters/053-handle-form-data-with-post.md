# 053 - Handle Form Data with POST

**Course section:** PHP superglobals and web requests

**Prerequisites:** Chapter 052 - Read Input from $_REQUEST

**Core idea:** Send form data in the request body

| [Previous: Read Input from $_REQUEST](052-read-input-from-request.md) | [All chapters](../README.md) | [Next: Read URL Query Data with GET](054-read-url-query-data-with-get.md) |
| --- | :---: | ---: |

## Send form data in the request body

An HTML form with `method="post"` sends its fields in the request body. PHP exposes parsed form fields through `$_POST` when the request uses a supported form encoding.

```html
<form method="post" action="save.php">
    <label for="display-name">Display name</label>
    <input id="display-name" name="display_name" required>
    <button type="submit">Save</button>
</form>
```

The field's `name` becomes its key in `$_POST`. The label's `for` must match the input's `id` for accessible association.

## Validate before using submitted data

Check the request method, check that keys exist, and validate types and business rules. `filter_input` can help validate common formats, while application-specific rules still need explicit checks.

```php
<?php
if (($_SERVER["REQUEST_METHOD"] ?? "GET") === "POST") {
    $name = $_POST["display_name"] ?? "";
    if (!is_string($name) || trim($name) === "") {
        $error = "Enter a display name.";
    } else {
        $name = trim($name);
    }
}
```

POST does not itself encrypt data or protect against cross-site request forgery. Use HTTPS for sensitive traffic, CSRF tokens for state-changing forms, and server-side authorization.

## Solved review questions

1. **Where does PHP read regular POST form fields?**

   From `$_POST`.

2. **Does POST automatically make submitted data safe?**

   No. Validate input and escape output.

3. **Does POST encrypt a request?**

   No. HTTPS provides transport encryption.

## Solved exercises

1. **Read a field named `email` with an empty fallback.**

   `$email = $_POST["email"] ?? "";`

2. **Why check `REQUEST_METHOD`?**

   To ensure the request is using the method expected by the handler.

3. **Name one defense for a state-changing form against CSRF.**

   A server-validated CSRF token.

## Solved coding challenge

Validate a posted quantity as a positive integer and display a safe result.

```php
<?php
$quantity = null;
$error = null;
if (($_SERVER["REQUEST_METHOD"] ?? "GET") === "POST") {
    $quantity = filter_input(INPUT_POST, "quantity", FILTER_VALIDATE_INT);
    if ($quantity === false || $quantity === null || $quantity < 1) {
        $error = "Enter a positive whole number.";
    }
}
if ($error !== null) {
    echo htmlspecialchars($error, ENT_QUOTES, 'UTF-8');
} elseif ($quantity !== null) {
    echo "Quantity accepted: " . $quantity;
}
```

| [Previous: Read Input from $_REQUEST](052-read-input-from-request.md) | [All chapters](../README.md) | [Next: Read URL Query Data with GET](054-read-url-query-data-with-get.md) |
| --- | :---: | ---: |


## References

- [$_POST](https://www.php.net/manual/en/reserved.variables.post.php)
