# 107 - Explore XML Trees with DOM

**Course section:** PHP and XML

**Prerequisites:** Chapter 106 - Process XML with Expat Callbacks

**Core idea:** PHP's DOM API represents XML as a document tree, which makes it possible to find nodes, inspect them, create new content, and save the updated document.

| [Previous: Process XML with Expat Callbacks](106-process-xml-with-expat-callbacks.md) | [All chapters](../README.md) | [Next: Send Asynchronous Browser Requests](108-send-asynchronous-browser-requests.md) |
| --- | :---: | ---: |

## Load an XML document into a DOM tree

```php
<?php
$xmlText = <<<'XML'
<library>
  <book id="bk-51"><title>Field Notes for Stargazers</title><year>2021</year></book>
  <book id="bk-52"><title>Making Room for Rain</title><year>2018</year></book>
</library>
XML;

$document = new DOMDocument();
$document->preserveWhiteSpace = false;
$previousErrorMode = libxml_use_internal_errors(true);
libxml_clear_errors();

try {
    $loaded = $document->loadXML($xmlText, LIBXML_NONET);
    if (!$loaded) {
        throw new InvalidArgumentException("The XML document is not well formed.");
    }
} finally {
    libxml_clear_errors();
    libxml_use_internal_errors($previousErrorMode);
}
?>
```

The `DOMDocument` object holds the tree. Avoid options that load external DTDs or substitute entities when processing untrusted XML. `LIBXML_NONET` prevents network access while loading. Apply file-size and resource limits when accepting uploaded XML.

## Find and inspect nodes

```php
<?php
$books = $document->getElementsByTagName("book");

foreach ($books as $book) {
    $titleNodes = $book->getElementsByTagName("title");
    if ($titleNodes->length === 0) {
        continue;
    }

    $title = $titleNodes->item(0)->textContent;
    $id = $book->getAttribute("id");
    echo $id . ": " . $title . PHP_EOL;
}
?>
```

The DOM tree exposes elements, attributes, and text nodes. Check whether a node exists before accessing its value, because real documents may omit optional elements.

## Select nodes with XPath

```php
<?php
$xpath = new DOMXPath($document);
$oldBooks = $xpath->query("/library/book[year < 2020]");

if ($oldBooks === false) {
    throw new RuntimeException("The XPath expression is invalid.");
}

foreach ($oldBooks as $book) {
    echo $book->getAttribute("id") . PHP_EOL;
}
?>
```

Keep XPath expressions fixed or construct them only from trusted, correctly handled values. Do not insert raw user input into an XPath expression.

## Create and append an element

Use text nodes for values. This makes the DOM API handle characters such as `<` and `&` as text instead of markup.

```php
<?php
$book = $document->createElement("book");
$book->setAttribute("id", "bk-53");

$title = $document->createElement("title");
$title->appendChild($document->createTextNode("A Map of Salt & Sky"));
$book->appendChild($title);

$year = $document->createElement("year");
$year->appendChild($document->createTextNode("2025"));
$book->appendChild($year);

$document->documentElement->appendChild($book);
$xmlOutput = $document->saveXML();
?>
```

`saveXML()` returns the serialized document as text. To save to a file, use `save()` and ensure the destination is a trusted, writable application path.

## Update or remove a node

```php
<?php
$titleNode = $document->getElementsByTagName("title")->item(0);
if ($titleNode !== null) {
    $titleNode->textContent = "A New Title";
}

$book = $document->getElementsByTagName("book")->item(1);
if ($book !== null && $book->parentNode !== null) {
    $book->parentNode->removeChild($book);
}
?>
```

Setting `textContent` replaces that node's children with text. Check both the node and its parent before removal.

## Solved review questions

1. **What does a DOM parser build?** An in-memory tree of the XML document.
2. **When is DOM more convenient than SimpleXML?** When you need to modify nodes, create elements, or use tree operations.
3. **Why create a text node for external text?** It treats the value as text and lets the serializer escape XML syntax characters.
4. **What does `saveXML()` return?** A serialized XML string, or `false` on failure.
5. **Should an XML upload be allowed to load arbitrary DTDs?** No. Avoid external DTD and entity loading for untrusted input.

## Solved exercises

1. **Read all book IDs.** Loop through `$document->getElementsByTagName("book")` and call `getAttribute("id")`.
2. **Add a publisher element with text `North & Pine`.** Create the element, append a text node with that string, and append it to the intended parent.
3. **Remove a node only if it exists.** Check that the node and its `parentNode` are not `null` before calling `removeChild()`.

## Solved coding challenge: mark a book as reviewed

```php
<?php
$xmlText = '<library><book id="bk-71"><title>Quiet Machines</title></book></library>';
$document = new DOMDocument();
if (!$document->loadXML($xmlText, LIBXML_NONET)) {
    throw new InvalidArgumentException("Invalid library XML.");
}

$book = $document->getElementsByTagName("book")->item(0);
if ($book === null) {
    throw new InvalidArgumentException("The library has no book to update.");
}

$reviewed = $document->createElement("reviewed");
$reviewed->appendChild($document->createTextNode("yes"));
$book->appendChild($reviewed);

echo $document->saveXML();
?>
```

The resulting book contains a `<reviewed>yes</reviewed>` child. The value is added as a text node, so it will be serialized safely as XML text.

| [Previous: Process XML with Expat Callbacks](106-process-xml-with-expat-callbacks.md) | [All chapters](../README.md) | [Next: Send Asynchronous Browser Requests](108-send-asynchronous-browser-requests.md) |
| --- | :---: | ---: |

## References

- [DOM extension](https://www.php.net/manual/en/book.dom.php)
