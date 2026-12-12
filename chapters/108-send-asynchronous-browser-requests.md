# 108 - Send Asynchronous Browser Requests

**Course section:** PHP and AJAX

**Prerequisites:** Chapter 107 - Explore XML Trees with DOM

**Core idea:** A browser can request data from a PHP endpoint in the background, then update part of a page without navigating away or reloading the entire document.

| [Previous: Explore XML Trees with DOM](107-explore-xml-trees-with-dom.md) | [All chapters](../README.md) | [Next: Handle AJAX Requests with PHP](109-handle-ajax-requests-with-php.md) |
| --- | :---: | ---: |

## Understand the request and response

AJAX describes a way for browser code to communicate with a server asynchronously. It is not a PHP language feature. JavaScript sends an HTTP request, PHP handles it, and the browser processes the response. Modern applications commonly use `fetch()` and JSON.

```text
Browser JavaScript -> HTTP request -> PHP endpoint
Browser JavaScript <- HTTP response <- PHP endpoint
```

The browser and PHP code need to agree on the URL, HTTP method, input format, response format, and error behavior.

## Return JSON from a PHP endpoint

```php
<?php
header("Content-Type: application/json; charset=utf-8");

echo json_encode([
    "message" => "Your reading list is ready.",
], JSON_THROW_ON_ERROR | JSON_UNESCAPED_UNICODE);
?>
```

This endpoint responds with JSON. In a real application, validate incoming values, set suitable HTTP status codes, and do not expose stack traces or database credentials.

## Request data with Fetch

```html
<button id="load-message" type="button">Load message</button>
<p id="message" aria-live="polite">Press the button to begin.</p>

<script>
const button = document.querySelector("#load-message");
const message = document.querySelector("#message");

button.addEventListener("click", async () => {
  message.textContent = "Loading...";

  try {
    const response = await fetch("/api/message.php", {
      headers: { Accept: "application/json" },
    });

    if (!response.ok) {
      throw new Error(`Request failed with status ${response.status}`);
    }

    const data = await response.json();
    message.textContent = data.message;
  } catch (error) {
    message.textContent = "The message could not be loaded. Try again.";
  }
});
</script>
```

`fetch()` rejects for network failures, but an HTTP error such as 404 still resolves to a response. Check `response.ok` before reading successful data. Use `textContent` for text instead of inserting an untrusted string with `innerHTML`.

## Same-origin and cross-origin requests

Requests to the same site usually use the browser's same-origin rules without extra setup. A request to another origin may require that server to allow it with CORS headers. CORS is configured by the server that receives the request, not bypassed by adding a browser header.

## Solved review questions

1. **What does AJAX mean in a page?** Browser code exchanges data with a server asynchronously and updates part of the page.
2. **Does PHP send a JSON response automatically?** No. Set the content type and encode the response.
3. **Why check `response.ok`?** HTTP error responses do not automatically reject the Fetch promise.
4. **Why use `textContent` for returned text?** It displays the value as text and does not parse it as HTML markup.

## Solved exercises

1. **Show a loading message while a request is pending.** Set the status element before awaiting `fetch()`.
2. **Handle a 500 response.** Check `response.ok`, throw or return an error state, and show a friendly message.
3. **The endpoint returns an object.** Read it with `await response.json()` and access its named property.

## Solved coding challenge: load a greeting without refreshing

```html
<button id="greet" type="button">Get greeting</button>
<output id="greeting" aria-live="polite"></output>
<script>
document.querySelector("#greet").addEventListener("click", async () => {
  const output = document.querySelector("#greeting");
  output.textContent = "Loading...";

  try {
    const response = await fetch("/api/greeting.php", {
      headers: { Accept: "application/json" },
    });
    if (!response.ok) throw new Error("The server returned an error.");
    const greeting = await response.json();
    output.textContent = greeting.text;
  } catch {
    output.textContent = "The greeting is unavailable right now.";
  }
});
</script>
```

The matching PHP response can be `echo json_encode(["text" => "Hello from PHP!"]);` after setting the JSON content type.

| [Previous: Explore XML Trees with DOM](107-explore-xml-trees-with-dom.md) | [All chapters](../README.md) | [Next: Handle AJAX Requests with PHP](109-handle-ajax-requests-with-php.md) |
| --- | :---: | ---: |

## References

- [Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API)
