# 112 - Build a Live Search with PHP and Fetch

**Course section:** PHP and AJAX

**Prerequisites:** Chapter 111 - Return XML from a PHP Endpoint

**Core idea:** A live search waits briefly while a person types, requests matching records from PHP, and updates accessible results without reloading the page.

| [Previous: Return XML from a PHP Endpoint](111-return-xml-from-a-php-endpoint.md) | [All chapters](../README.md) | [Next: Build a Protected AJAX Poll](113-build-a-protected-ajax-poll.md) |
| --- | :---: | ---: |

## Make a search endpoint

Assume `$db` is a configured MySQLi connection and `reading_items` contains `title` and `author` columns. Return JSON data rather than prebuilt HTML.

```php
<?php
header("Content-Type: application/json; charset=utf-8");

if ($_SERVER["REQUEST_METHOD"] !== "GET") {
    http_response_code(405);
    header("Allow: GET");
    echo json_encode(["error" => "Use GET."], JSON_THROW_ON_ERROR);
    exit;
}

$term = trim($_GET["q"] ?? "");
if (mb_strlen($term) > 80) {
    http_response_code(422);
    echo json_encode(["error" => "Search text is too long."], JSON_THROW_ON_ERROR);
    exit;
}

if (mb_strlen($term) < 2) {
    echo json_encode(["items" => []], JSON_THROW_ON_ERROR);
    exit;
}

$pattern = "%" . $term . "%";
$statement = $db->prepare(
    "SELECT id, title, author FROM reading_items "
    . "WHERE title LIKE ? OR author LIKE ? ORDER BY title LIMIT 10"
);
$statement->bind_param("ss", $pattern, $pattern);
$statement->execute();
$items = $statement->get_result()->fetch_all(MYSQLI_ASSOC);

echo json_encode(["items" => $items], JSON_THROW_ON_ERROR | JSON_UNESCAPED_UNICODE);
?>
```

This keeps SQL values parameterized and limits the response. If `%` and `_` should be treated as ordinary characters instead of `LIKE` wildcards, escape them using a deliberate SQL `ESCAPE` rule.

## Debounce browser requests

Debouncing waits until typing pauses before sending a request. An abort controller can cancel a request that is no longer needed.

```html
<label for="book-search">Search books</label>
<input id="book-search" type="search" autocomplete="off" aria-controls="search-results">
<p id="search-status" role="status" aria-live="polite"></p>
<ul id="search-results"></ul>

<script>
const input = document.querySelector("#book-search");
const results = document.querySelector("#search-results");
const status = document.querySelector("#search-status");
let timer;
let controller;
let requestNumber = 0;

input.addEventListener("input", () => {
  clearTimeout(timer);
  controller?.abort();
  const currentRequest = ++requestNumber;
  const term = input.value.trim();

  if (term.length < 2) {
    results.replaceChildren();
    status.textContent = "Type at least two characters.";
    return;
  }

  status.textContent = "Waiting for input...";
  timer = setTimeout(async () => {
    controller = new AbortController();
    status.textContent = "Searching...";

    try {
      const params = new URLSearchParams({ q: term });
      const response = await fetch(`/api/search-items.php?${params}`, {
        signal: controller.signal,
        headers: { Accept: "application/json" },
      });
      const data = await response.json();
      if (!response.ok) throw new Error(data.error ?? "Search failed.");
      if (currentRequest !== requestNumber) return;

      results.replaceChildren();
      for (const item of data.items) {
        const row = document.createElement("li");
        row.textContent = `${item.title} by ${item.author}`;
        results.append(row);
      }
      status.textContent = data.items.length
        ? `${data.items.length} result(s) found.`
        : "No matches found.";
    } catch (error) {
      if (error.name === "AbortError" || currentRequest !== requestNumber) return;
      results.replaceChildren();
      status.textContent = "Search is unavailable. Try again.";
    }
  }, 250);
});
</script>
```

The request counter prevents an older response from replacing newer results. The status text supports people using assistive technology, and `textContent` treats returned values as text.

## Solved review questions

1. **Why debounce a live search?** It avoids making a request for every keystroke.
2. **Why abort the previous request?** Its result is no longer useful after a newer search begins.
3. **Why keep a request counter as well?** It protects the display from stale responses that finish out of order.
4. **Why should the server enforce the minimum length and maximum size?** Browser checks can be bypassed.

## Solved exercises

1. **Wait 300 milliseconds before searching.** Pass `300` as the timeout to `setTimeout()` after clearing the previous timer.
2. **Display no results.** Clear old list items and set the status to `No matches found.`
3. **A result title contains `<script>`.** Set it through `textContent`; do not assign it to `innerHTML`.

## Solved coding challenge: search the reading shelf

The endpoint and browser code above form the completed solution: the PHP handler validates the query, uses a prepared `LIKE` statement, and returns a maximum of ten items. The page debounces typing, cancels stale requests, reports loading, empty, and error states, and renders each result as text.

| [Previous: Return XML from a PHP Endpoint](111-return-xml-from-a-php-endpoint.md) | [All chapters](../README.md) | [Next: Build a Protected AJAX Poll](113-build-a-protected-ajax-poll.md) |
| --- | :---: | ---: |

## References

- [Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch)
