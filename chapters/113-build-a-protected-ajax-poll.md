# 113 - Build a Protected AJAX Poll

**Course section:** PHP and AJAX

**Prerequisites:** Chapter 112 - Build a Live Search with PHP and Fetch

**Core idea:** An AJAX poll sends a vote to PHP without a page reload, stores it safely, and returns updated results. The server must validate the choice and enforce voting rules.

| [Previous: Build a Live Search with PHP and Fetch](112-build-a-live-search-with-php-and-fetch.md) | [All chapters](../README.md) | [Next: Practice PHP with Complete Examples](114-practice-php-with-complete-examples.md) |
| --- | :---: | ---: |

## Design tables for options and votes

Use a unique constraint to enforce one vote per signed-in user for a poll. Application checks alone are not enough because two requests can arrive at nearly the same time.

```sql
CREATE TABLE poll_options (
    id INT UNSIGNED NOT NULL AUTO_INCREMENT,
    poll_id INT UNSIGNED NOT NULL,
    label VARCHAR(120) NOT NULL,
    PRIMARY KEY (id),
    UNIQUE KEY unique_poll_option (poll_id, id)
);

CREATE TABLE poll_votes (
    id INT UNSIGNED NOT NULL AUTO_INCREMENT,
    poll_id INT UNSIGNED NOT NULL,
    user_id INT UNSIGNED NOT NULL,
    option_id INT UNSIGNED NOT NULL,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (id),
    UNIQUE KEY one_vote_per_user (poll_id, user_id),
    CONSTRAINT vote_option_matches_poll
        FOREIGN KEY (poll_id, option_id)
        REFERENCES poll_options (poll_id, id)
);
```

The foreign key ensures a selected option belongs to that poll. The unique key prevents the same account from submitting two votes for it.
Use a transactional engine such as InnoDB so foreign keys and unique constraints are enforced.

## Create a CSRF token for the page

This example assumes the page already has an authenticated session and has set `$_SESSION["user_id"]` after verifying a login.

```php
<?php
session_start();
if (!isset($_SESSION["user_id"])) {
    http_response_code(401);
    exit("Sign in to vote.");
}

$_SESSION["csrf_token"] ??= bin2hex(random_bytes(32));
$csrfToken = htmlspecialchars(
    $_SESSION["csrf_token"],
    ENT_QUOTES | ENT_SUBSTITUTE,
    "UTF-8"
);
?>
<form id="poll-form" data-csrf-token="<?= $csrfToken ?>">
  <fieldset>
    <legend>Which reading format do you prefer?</legend>
    <label><input type="radio" name="option" value="1" required> Printed book</label>
    <label><input type="radio" name="option" value="2"> E-book</label>
    <label><input type="radio" name="option" value="3"> Audiobook</label>
  </fieldset>
  <button type="submit">Vote</button>
</form>
<p id="poll-status" role="status" aria-live="polite"></p>
<ul id="poll-results"></ul>
```

## Submit a vote with Fetch

```js
const form = document.querySelector("#poll-form");
const status = document.querySelector("#poll-status");
const resultsList = document.querySelector("#poll-results");

form.addEventListener("submit", async (event) => {
  event.preventDefault();
  const selected = form.querySelector('input[name="option"]:checked');
  if (!selected) {
    status.textContent = "Choose an option first.";
    return;
  }

  status.textContent = "Submitting your vote...";

  try {
    const response = await fetch("/api/polls/vote.php", {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
        Accept: "application/json",
        "X-CSRF-Token": form.dataset.csrfToken,
      },
      body: JSON.stringify({ optionId: Number(selected.value) }),
    });
    const data = await response.json();
    if (!response.ok) throw new Error(data.error ?? "Vote could not be saved.");

    resultsList.replaceChildren();
    for (const result of data.results) {
      const row = document.createElement("li");
      row.textContent = `${result.label}: ${result.votes} vote(s)`;
      resultsList.append(row);
    }
    status.textContent = "Your vote was recorded.";
  } catch (error) {
    status.textContent = error.message || "Could not submit your vote.";
  }
});
```

## Validate and store the vote in PHP

The following endpoint expects `$db` to be a configured MySQLi connection. Authentication middleware should establish the session user before this code runs.

```php
<?php
session_start();
header("Content-Type: application/json; charset=utf-8");
mysqli_report(MYSQLI_REPORT_ERROR | MYSQLI_REPORT_STRICT);

function respond(array $body, int $status = 200): never
{
    http_response_code($status);
    echo json_encode($body, JSON_THROW_ON_ERROR | JSON_UNESCAPED_UNICODE);
    exit;
}

if ($_SERVER["REQUEST_METHOD"] !== "POST") {
    header("Allow: POST");
    respond(["error" => "Use POST to vote."], 405);
}

$userId = filter_var($_SESSION["user_id"] ?? null, FILTER_VALIDATE_INT);
$sessionToken = $_SESSION["csrf_token"] ?? "";
$requestToken = $_SERVER["HTTP_X_CSRF_TOKEN"] ?? "";
if ($userId === false || $userId === null || $userId < 1
    || $sessionToken === "" || !hash_equals($sessionToken, $requestToken)) {
    respond(["error" => "Your session could not be verified."], 403);
}

try {
    $input = json_decode(file_get_contents("php://input"), true, 512, JSON_THROW_ON_ERROR);
} catch (JsonException $error) {
    respond(["error" => "Send a valid JSON request."], 400);
}
if (!is_array($input)) {
    respond(["error" => "The JSON body must be an object."], 400);
}

$optionId = $input["optionId"] ?? null;
if (!is_int($optionId) || $optionId < 1) {
    respond(["error" => "Choose a valid poll option."], 422);
}

$pollId = 1;
$check = $db->prepare("SELECT id FROM poll_options WHERE id = ? AND poll_id = ?");
$check->bind_param("ii", $optionId, $pollId);
$check->execute();
if ($check->get_result()->num_rows !== 1) {
    respond(["error" => "That option does not belong to this poll."], 422);
}

try {
    $insert = $db->prepare(
        "INSERT INTO poll_votes (poll_id, user_id, option_id) VALUES (?, ?, ?)"
    );
    $insert->bind_param("iii", $pollId, $userId, $optionId);
    $insert->execute();
} catch (mysqli_sql_exception $error) {
    if ((int) $error->getCode() === 1062) {
        respond(["error" => "You have already voted in this poll."], 409);
    }
    throw $error;
}

$resultsQuery = $db->prepare(
    "SELECT o.label, COUNT(v.id) AS votes "
    . "FROM poll_options AS o "
    . "LEFT JOIN poll_votes AS v ON v.poll_id = o.poll_id AND v.option_id = o.id "
    . "WHERE o.poll_id = ? GROUP BY o.id, o.label ORDER BY o.id"
);
$resultsQuery->bind_param("i", $pollId);
$resultsQuery->execute();
respond(["results" => $resultsQuery->get_result()->fetch_all(MYSQLI_ASSOC)]);
?>
```

The database unique key is the final defense against duplicate votes. A production handler should catch unexpected database errors at its outer request boundary, log details privately, and return a generic 500 response. Add rate limits and consider how the product should handle anonymous voting.

## Solved review questions

1. **Why does a poll endpoint need server-side validation?** A visitor can modify or forge the browser request.
2. **What prevents a user voting twice in a race condition?** A database unique constraint on the poll and user pair.
3. **Why validate that the option belongs to the poll?** A valid option ID from another poll must not be accepted here.
4. **Why check a CSRF token?** It helps ensure a cookie-authenticated request was intentionally submitted from the application.
5. **Why render result labels with `textContent`?** Labels are data and must not be interpreted as HTML.

## Solved exercises

1. **The user submits option ID `-2`.** Reject it before querying the database.
2. **The same account submits twice.** The unique key rejects the second insert; return a conflict response such as 409.
3. **The option ID exists in a different poll.** Check both option ID and poll ID before recording the vote.
4. **The browser request fails.** Keep the form usable, show a clear message, and do not claim the vote succeeded.

## Solved coding challenge: submit a protected vote and display totals

The completed solution is the combination of the schema, CSRF-protected form, Fetch handler, and PHP endpoint above. It verifies the session and token, validates JSON and option ownership, relies on the database to reject duplicate votes, then queries and returns updated totals. The browser builds result rows with DOM elements and `textContent`, so poll labels are displayed safely.

| [Previous: Build a Live Search with PHP and Fetch](112-build-a-live-search-with-php-and-fetch.md) | [All chapters](../README.md) | [Next: Practice PHP with Complete Examples](114-practice-php-with-complete-examples.md) |
| --- | :---: | ---: |

## References

- [OWASP REST Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/REST_Security_Cheat_Sheet.html)
