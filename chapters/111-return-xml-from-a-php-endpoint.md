# 111 - Return XML from a PHP Endpoint

**Course section:** PHP and AJAX

**Prerequisites:** Chapter 110 - Load Database Results without Reloading

**Core idea:** A PHP endpoint can return XML as an HTTP response, and browser JavaScript can parse the response into a document for targeted updates.

| [Previous: Load Database Results without Reloading](110-load-database-results-without-reloading.md) | [All chapters](../README.md) | [Next: Build a Live Search with PHP and Fetch](112-build-a-live-search-with-php-and-fetch.md) |
| --- | :---: | ---: |

## Build XML with DOM

Use a document builder and text nodes instead of combining raw strings. Text such as `Rain & Rivers` will be escaped correctly in the serialized XML.

```php
<?php
header("Content-Type: application/xml; charset=utf-8");

$document = new DOMDocument("1.0", "UTF-8");
$feed = $document->createElement("readingFeed");
$document->appendChild($feed);

$items = [
    ["title" => "Rain & Rivers", "author" => "Mira Sen"],
    ["title" => "The Glass Orchard", "author" => "Theo Park"],
];

foreach ($items as $item) {
    $entry = $document->createElement("entry");

    foreach (["title", "author"] as $field) {
        $element = $document->createElement($field);
        $element->appendChild($document->createTextNode($item[$field]));
        $entry->appendChild($element);
    }

    $feed->appendChild($entry);
}

echo $document->saveXML();
?>
```

The response has an XML content type. If a request fails, return a suitable HTTP status and a documented error format. Do not expose internal exception details to a visitor.

## Fetch and parse XML in the browser

```js
const response = await fetch("/api/reading-feed.php", {
  headers: { Accept: "application/xml" },
});
if (!response.ok) throw new Error("The feed could not be loaded.");

const xmlText = await response.text();
const xmlDocument = new DOMParser().parseFromString(xmlText, "application/xml");
if (xmlDocument.querySelector("parsererror")) {
  throw new Error("The server returned invalid XML.");
}

const list = document.querySelector("#reading-feed");
list.replaceChildren();
for (const entry of xmlDocument.querySelectorAll("readingFeed > entry")) {
  const title = entry.querySelector("title")?.textContent ?? "Untitled";
  const author = entry.querySelector("author")?.textContent ?? "Unknown author";
  const row = document.createElement("li");
  row.textContent = `${title} by ${author}`;
  list.append(row);
}
```

Read the response as text before using `DOMParser`. Assign extracted values with `textContent` so XML values are displayed as text instead of executable HTML.

## When to use XML responses

XML can be useful when a client or existing service expects a defined XML structure. JSON is often simpler for a new browser interface. Whatever format you choose, document the response shape and return consistent errors.

## Solved review questions

1. **Which content type identifies an XML response?** `application/xml; charset=utf-8`.
2. **Why build XML with DOM text nodes?** The serializer correctly escapes text values and keeps data separate from markup.
3. **How does Fetch read an XML response for `DOMParser`?** Call `response.text()` and pass that string to `parseFromString()`.
4. **Why check for a parser error in the browser?** A successful HTTP response can still contain malformed XML.

## Solved exercises

1. **Return two `<entry>` elements.** Create one element per record and append each to the root element.
2. **A title contains an ampersand.** Add it as a text node; DOM serializes it as `&amp;`.
3. **The request returns a 500 page in HTML.** Check `response.ok` before parsing as XML and show a controlled error state.

## Solved coding challenge: create and display a small XML feed

PHP endpoint:

```php
<?php
header("Content-Type: application/xml; charset=utf-8");
$document = new DOMDocument("1.0", "UTF-8");
$root = $document->createElement("status");
$document->appendChild($root);
$message = $document->createElement("message");
$message->appendChild($document->createTextNode("The archive is ready."));
$root->appendChild($message);
echo $document->saveXML();
?>
```

Browser code:

```js
const response = await fetch("/api/status.xml.php");
if (!response.ok) throw new Error("Status request failed.");
const parsed = new DOMParser().parseFromString(await response.text(), "application/xml");
const message = parsed.querySelector("status > message")?.textContent;
document.querySelector("#status").textContent = message ?? "No status provided.";
```

This keeps the PHP response, XML parsing, and safe text rendering in separate steps.

| [Previous: Load Database Results without Reloading](110-load-database-results-without-reloading.md) | [All chapters](../README.md) | [Next: Build a Live Search with PHP and Fetch](112-build-a-live-search-with-php-and-fetch.md) |
| --- | :---: | ---: |

## References

- [XMLWriter](https://www.php.net/manual/en/book.xmlwriter.php)
