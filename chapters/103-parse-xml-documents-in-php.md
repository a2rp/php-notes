# 103 - Parse XML Documents in PHP

**Course section:** PHP and XML

**Prerequisites:** Chapter 102 - Limit MySQL Results

**Core idea:** XML stores structured information in nested elements and attributes. PHP offers several parsers, and the best choice depends on the document size and the kind of access needed.

| [Previous: Limit MySQL Results](102-limit-mysql-results.md) | [All chapters](../README.md) | [Next: Read XML with SimpleXML](104-read-xml-with-simplexml.md) |
| --- | :---: | ---: |

## Recognize the shape of XML

```xml
<?xml version="1.0" encoding="UTF-8"?>
<library>
  <book id="bk-204">
    <title>Maps for Curious Minds</title>
    <author>Rina Das</author>
    <year>2024</year>
  </book>
  <book id="bk-205">
    <title>Rain on the Roof</title>
    <author>Omar Ali</author>
    <year>2022</year>
  </book>
</library>
```

An XML document has one root element. Elements may contain text, attributes, and child elements. The `id` value above is an attribute, while `title` is a child element.

## Choose a PHP parser

- **SimpleXML** is convenient when the document is modest in size and you want to navigate elements like object properties.
- **DOM** represents the document as a tree. It is useful when you need to find, create, change, or remove nodes.
- **XML Parser (Expat)** invokes callbacks as opening tags, text, and closing tags are encountered. It can process input in chunks and avoid building a full document tree.

Check that the PHP build has the extension your application needs. XML parsing is not the same as validating an XML document against a schema. A parser can confirm basic XML structure while application code still needs to check required fields and allowed values.

## Load an XML string and report malformed input

```php
<?php
$xmlText = <<<'XML'
<library>
  <book id="bk-204"><title>Maps for Curious Minds</title></book>
</library>
XML;

if (!extension_loaded("simplexml")) {
    throw new RuntimeException("The SimpleXML extension is required.");
}

$previousErrorMode = libxml_use_internal_errors(true);
libxml_clear_errors();

try {
    $library = simplexml_load_string(
        $xmlText,
        SimpleXMLElement::class,
        LIBXML_NONET
    );

    if ($library === false) {
        throw new InvalidArgumentException("The XML document is not well formed.");
    }

    echo count($library->book) . " book found.";
} finally {
    libxml_clear_errors();
    libxml_use_internal_errors($previousErrorMode);
}
?>
```

`LIBXML_NONET` prevents a parser from accessing network resources while loading the document. Do not enable entity substitution or external DTD loading for untrusted XML. Keep error details in server logs when needed, and show users a safe message rather than raw parser diagnostics.

## XML is not HTML

XML element names are case-sensitive, every element must be properly closed or self-closed, and elements must be nested correctly. For example, `<name>Asha</name>` is well formed, but `<name>Asha` is not. Text such as `A & B` must escape the ampersand as `A &amp; B`.

## Solved review questions

1. **What is the root element?** The single outer element that contains the rest of the document, such as `<library>`.
2. **Which parser is convenient for small read-only documents?** SimpleXML.
3. **Which parser is suited to callback-driven, chunk-at-a-time parsing?** The XML Parser (Expat) extension.
4. **Does parsing alone ensure that required business fields exist?** No. The application must validate its expected structure and values.
5. **Why avoid loading external entities from untrusted XML?** They can trigger unwanted file or network access and create security risks.

## Solved exercises

1. **Choose a parser to update an element in the middle of an XML file.** DOM is a good fit because it provides a mutable document tree.
2. **A file is 4 GB and you only need to react to each `<record>` as it arrives.** Use a streaming or callback-oriented parser rather than loading the entire document tree into memory.
3. **The document parses but has no `<book>` element.** Treat that as a schema or application validation failure and report a clear input error.

## Solved coding challenge: count books in an XML document

```php
<?php
$xmlText = <<<'XML'
<library>
  <book id="bk-301"><title>Build a Tiny Observatory</title></book>
  <book id="bk-302"><title>The Color of Clay</title></book>
  <book id="bk-303"><title>Letters from the Coast</title></book>
</library>
XML;

libxml_use_internal_errors(true);
libxml_clear_errors();
$library = simplexml_load_string($xmlText, SimpleXMLElement::class, LIBXML_NONET);

if ($library === false) {
    echo "Could not read the library document.";
} else {
    echo "Books in the document: " . count($library->book);
}

libxml_clear_errors();
libxml_use_internal_errors(false);
?>
```

The sample prints `Books in the document: 3`. In reusable application code, restore the prior libxml error mode as shown in the earlier example.

| [Previous: Limit MySQL Results](102-limit-mysql-results.md) | [All chapters](../README.md) | [Next: Read XML with SimpleXML](104-read-xml-with-simplexml.md) |
| --- | :---: | ---: |

## References

- [XML parser functions](https://www.php.net/manual/en/book.xml.php)
