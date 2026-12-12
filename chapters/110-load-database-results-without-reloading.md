# 110 - Load Database Results without Reloading

**Course section:** PHP and AJAX

**Prerequisites:** Chapter 109 - Handle AJAX Requests with PHP

**Core idea:** PHP can query a database for a browser request and return a small JSON response, allowing the page to update only the part that needs new data.

| [Previous: Handle AJAX Requests with PHP](109-handle-ajax-requests-with-php.md) | [All chapters](../README.md) | [Next: Return XML from a PHP Endpoint](111-return-xml-from-a-php-endpoint.md) |
| --- | :---: | ---: |

## Create a database-backed endpoint

This example assumes `$db` is a configured MySQLi connection and the `reading_items` table has `id`, `title`, and `author` columns.

```php
<?php
mysqli_report(MYSQLI_REPORT_ERROR | MYSQLI_REPORT_STRICT);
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

$pattern = "%" . $term . "%";
$statement = $db->prepare(
    "SELECT id, title, author FROM reading_items "
    . "WHERE title LIKE ? OR author LIKE ? ORDER BY title LIMIT 20"
);
$statement->bind_param("ss", $pattern, $pattern);
$statement->execute();
$result = $statement->get_result();

echo json_encode(
    ["items" => $result->fetch_all(MYSQLI_ASSOC)],
    JSON_THROW_ON_ERROR | JSON_UNESCAPED_UNICODE
);
?>
```

The prepared statement keeps the search text separate from SQL. The fixed limit prevents the endpoint from returning an unbounded result set. `get_result()` requires mysqlnd; use `bind_result()` and `fetch()` if that driver is unavailable.

## Render the JSON in the page

```html
<button id="load-items" type="button">Load reading items</button>
<ul id="items" aria-live="polite"></ul>
<p id="items-status" role="status"></p>

<script>
const list = document.querySelector("#items");
const status = document.querySelector("#items-status");

document.querySelector("#load-items").addEventListener("click", async () => {
  status.textContent = "Loading items...";
  list.replaceChildren();

  try {
    const response = await fetch("/api/reading-items.php?q=", {
      headers: { Accept: "application/json" },
    });
    const data = await response.json();
    if (!response.ok) throw new Error(data.error ?? "Request failed.");

    for (const item of data.items) {
      const row = document.createElement("li");
      row.textContent = `${item.title} by ${item.author}`;
      list.append(row);
    }
    status.textContent = data.items.length ? "Items loaded." : "No items found.";
  } catch {
    status.textContent = "Could not load items. Try again.";
  }
});
</script>
```

Creating elements and assigning `textContent` prevents titles and authors from being interpreted as HTML. A loading state, empty state, and error state help users understand what happened.

## Solved review questions

1. **Why use a prepared statement for the search?** The submitted text is treated as a value rather than SQL syntax.
2. **Why add a result limit?** It bounds response size and work for a single request.
3. **Why use `textContent` in the browser?** Database text may contain markup and should be rendered as text.
4. **What should the endpoint return for a database error?** A suitable error status and a generic JSON message; log technical details privately.

## Solved exercises

1. **Search both title and author.** Use `WHERE title LIKE ? OR author LIKE ?` and bind the pattern twice.
2. **The table has no matches.** Return an empty `items` array and display an empty-state message.
3. **A database error occurs.** Avoid returning SQL or credentials. Log the exception and respond with a generic server error.

## Solved coding challenge: load tasks and show their completion state

```php
<?php
header("Content-Type: application/json; charset=utf-8");
$statement = $db->prepare(
    "SELECT id, title, is_complete FROM tasks ORDER BY created_at DESC LIMIT 25"
);
$statement->execute();
$tasks = $statement->get_result()->fetch_all(MYSQLI_ASSOC);
echo json_encode(["tasks" => $tasks], JSON_THROW_ON_ERROR | JSON_UNESCAPED_UNICODE);
?>
```

The browser can display each task with `textContent`, and use the numeric `is_complete` value to show `Complete` or `Open`. In a real endpoint, add method checks and a controlled error response as in the earlier examples.

| [Previous: Handle AJAX Requests with PHP](109-handle-ajax-requests-with-php.md) | [All chapters](../README.md) | [Next: Return XML from a PHP Endpoint](111-return-xml-from-a-php-endpoint.md) |
| --- | :---: | ---: |

## References

- [Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch)
