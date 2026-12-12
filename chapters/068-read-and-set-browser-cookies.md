# 068 - Read and Set Browser Cookies

**Course section:** Dates and reusable application building blocks

**Prerequisites:** Chapter 049 - Explore PHP Superglobals

**Core idea:** Cookies are small values the browser stores and sends back on later requests, so set their scope and security options carefully.

| [Previous: Accept File Uploads Safely](067-accept-file-uploads-safely.md) | [All chapters](../README.md) | [Next: Keep User State with PHP Sessions](069-keep-user-state-with-php-sessions.md) |
| --- | :---: | ---: |

## Set a cookie before sending page output

`setcookie` adds a response header. Call it before HTML, whitespace, or other output is sent.

```php
<?php
$expiresAt = time() + 30 * 24 * 60 * 60;

setcookie("display_mode", "dark", [
    "expires" => $expiresAt,
    "path" => "/",
    "secure" => true,
    "httponly" => true,
    "samesite" => "Lax",
]);
?>
```

The browser stores the cookie after receiving the response and sends it on a later matching request. Do not expect `$_COOKIE` to contain the new value during the same request.

Use `secure => true` on HTTPS sites. For local HTTP development, plan a separate local setting rather than disabling secure cookies in production.

## Read cookie data as untrusted input

```php
<?php
$mode = $_COOKIE["display_mode"] ?? "light";
if (!is_string($mode) || !in_array($mode, ["light", "dark"], true)) {
    $mode = "light";
}

echo htmlspecialchars($mode, ENT_QUOTES, "UTF-8");
?>
```

Visitors can edit or remove cookies. Never trust a cookie as proof of authorization, and do not put passwords, session secrets, or private information in a readable cookie.

## Delete a cookie with matching scope

To delete a cookie, send it again with an expiration time in the past and compatible path/domain options.

```php
<?php
setcookie("display_mode", "", [
    "expires" => time() - 3600,
    "path" => "/",
    "secure" => true,
    "httponly" => true,
    "samesite" => "Lax",
]);
?>
```

If the original cookie was set for a different path or domain, the deletion response must target that same scope.

## Understand cookie options

- `expires` is an expiration timestamp. Without it, a cookie is generally a session cookie.
- `path` limits which request paths receive it.
- `secure` sends it only over HTTPS.
- `httponly` prevents JavaScript from reading it through `document.cookie`.
- `samesite` controls some cross-site sending behavior. `Lax` is a common choice for ordinary site cookies.

These options reduce risk but do not replace authorization checks, HTTPS, or sound session design.

## Solved review questions

1. **Why must `setcookie` run before output?** It sets an HTTP response header, and headers cannot reliably be changed after output begins.
2. **When does PHP receive a newly set cookie?** On a later request after the browser has stored and sent it back.
3. **What does `HttpOnly` do?** It prevents client-side JavaScript from reading the cookie through the browser cookie API.
4. **Can a cookie safely prove that a user is an administrator?** No. Cookie values are client-controlled and must not replace server-side authorization.

## Solved exercises

1. **Set a short-lived preference for one hour.** Set `expires` to `time() + 3600` and include an appropriate path and security options.
2. **Read a language preference with a safe fallback.** Check that it is a string and is one of an allowlist such as `en`, `hi`, or `fr`.
3. **Delete a cookie.** Send the same cookie name with an expiration in the past and the original path/domain scope.

## Solved coding challenge: remember a theme

Allow only two theme choices and set a preference cookie. The form submission is POST, and the chosen value is validated against an allowlist.

```php
<?php
$themes = ["light", "dark"];
$theme = $_COOKIE["theme"] ?? "light";
if (!is_string($theme) || !in_array($theme, $themes, true)) {
    $theme = "light";
}

if ($_SERVER["REQUEST_METHOD"] === "POST") {
    $requested = $_POST["theme"] ?? "";
    if (is_string($requested) && in_array($requested, $themes, true)) {
        setcookie("theme", $requested, [
            "expires" => time() + 90 * 24 * 60 * 60,
            "path" => "/",
            "secure" => true,
            "httponly" => true,
            "samesite" => "Lax",
        ]);
        $theme = $requested;
    }
}
?>
<p>Current theme: <?= htmlspecialchars($theme, ENT_QUOTES, "UTF-8") ?></p>
<form method="post">
    <button name="theme" value="light" type="submit">Light</button>
    <button name="theme" value="dark" type="submit">Dark</button>
</form>
```

The displayed value above is the validated selection for this response. The browser cookie will be available to PHP on the next request.

| [Previous: Accept File Uploads Safely](067-accept-file-uploads-safely.md) | [All chapters](../README.md) | [Next: Keep User State with PHP Sessions](069-keep-user-state-with-php-sessions.md) |
| --- | :---: | ---: |

## References

- [setcookie](https://www.php.net/manual/en/function.setcookie.php)
