# 069 - Keep User State with PHP Sessions

**Course section:** Dates and reusable application building blocks

**Prerequisites:** Chapter 068 - Read and Set Browser Cookies

**Core idea:** A session keeps related server-side state across requests while the browser carries a session identifier in a cookie.

| [Previous: Read and Set Browser Cookies](068-read-and-set-browser-cookies.md) | [All chapters](../README.md) | [Next: Filter and Validate PHP Input](070-filter-and-validate-php-input.md) |
| --- | :---: | ---: |

## Start or resume a session

Call `session_start()` before sending page output. PHP reads the session identifier from the browser and makes the session values available in `$_SESSION`.

```php
<?php
session_start();

$_SESSION["visit_count"] = ($_SESSION["visit_count"] ?? 0) + 1;
echo "Visits in this session: " . (int) $_SESSION["visit_count"];
?>
```

The browser usually stores only a session identifier; session data is stored server-side. Do not assume every hosting environment stores sessions in the same place or keeps them forever.

## Configure the session cookie securely

Set cookie options before starting a session, and use HTTPS in production.

```php
<?php
session_set_cookie_params([
    "lifetime" => 0,
    "path" => "/",
    "secure" => true,
    "httponly" => true,
    "samesite" => "Lax",
]);
session_start();
?>
```

Configuration may belong in shared bootstrap code so every page uses the same settings. `secure` cookies require HTTPS. Avoid emitting output before the session is started.

## Store and read session values

```php
<?php
session_start();

$_SESSION["cart_count"] = 3;
$cartCount = $_SESSION["cart_count"] ?? 0;
echo "Items: " . (int) $cartCount;
?>
```

Keep session data small and server-side. Validate values as you would other data. Do not use a session flag as a substitute for checking authorization on each protected operation.

## Regenerate the identifier after sign-in

After successfully authenticating a user, regenerate the session identifier to reduce session fixation risk, then store the user's server-side identity.

```php
<?php
session_start();

// Run only after credentials have been verified.
session_regenerate_id(true);
$_SESSION["user_id"] = $authenticatedUserId;
?>
```

On each protected request, verify the stored user identity and required permissions. Clear authentication state during sign-out.

## Clear a session during sign-out

```php
<?php
session_start();
$_SESSION = [];

if (ini_get("session.use_cookies")) {
    $params = session_get_cookie_params();
    setcookie(session_name(), "", [
        "expires" => time() - 42000,
        "path" => $params["path"],
        "domain" => $params["domain"],
        "secure" => $params["secure"],
        "httponly" => $params["httponly"],
        "samesite" => $params["samesite"] ?? "Lax",
    ]);
}

session_destroy();
?>
```

Deleting session data and deleting the browser's session cookie are related but distinct operations. A complete sign-out handles both.

## Solved review questions

1. **Where is ordinary session data stored?** On the server, while the browser generally sends a session identifier.
2. **Why start the session before HTML output?** Session handling may need to read or send HTTP headers.
3. **When should the session ID be regenerated?** After authentication or another privilege change.
4. **Does hiding a button protect a restricted action?** No. The server must check authentication and authorization when the action is requested.

## Solved exercises

1. **Store a preferred language.** Set `$_SESSION["language"] = "en"` after checking the chosen code against an allowlist.
2. **Read a cart count safely.** Use `$count = (int) ($_SESSION["cart_count"] ?? 0);` and apply the application's allowed range.
3. **Why call `session_regenerate_id(true)` after sign-in?** It replaces the pre-authentication identifier and deletes the old session record.

## Solved coding challenge: simple visit counter

```php
<?php
session_start();
$count = $_SESSION["page_views"] ?? 0;
if (!is_int($count) || $count < 0) {
    $count = 0;
}
$count++;
$_SESSION["page_views"] = $count;
?>
<p>This session has viewed <?= $count ?> pages.</p>
<form method="post">
    <button type="submit" name="reset" value="1">Reset this counter</button>
</form>
<?php
if ($_SERVER["REQUEST_METHOD"] === "POST" && ($_POST["reset"] ?? "") === "1") {
    $_SESSION["page_views"] = 0;
    echo "<p>Counter reset. Reload to see the new value.</p>";
}
?>
```

This learning example demonstrates session state only. For a production state-changing form, add CSRF protection and perform the reset before page output so redirect or header behavior remains available.

| [Previous: Read and Set Browser Cookies](068-read-and-set-browser-cookies.md) | [All chapters](../README.md) | [Next: Filter and Validate PHP Input](070-filter-and-validate-php-input.md) |
| --- | :---: | ---: |

## References

- [Sessions](https://www.php.net/manual/en/book.session.php)
