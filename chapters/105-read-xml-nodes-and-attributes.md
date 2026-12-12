# 105 - Read XML Nodes and Attributes

**Course section:** PHP and XML

**Prerequisites:** Chapter 104 - Read XML with SimpleXML

**Core idea:** SimpleXML lets you read element text, attributes, repeated child nodes, and selected nodes with XPath.

| [Previous: Read XML with SimpleXML](104-read-xml-with-simplexml.md) | [All chapters](../README.md) | [Next: Process XML with Expat Callbacks](106-process-xml-with-expat-callbacks.md) |
| --- | :---: | ---: |

## Read element text and attributes

```php
<?php
$xmlText = <<<'XML'
<shelf>
  <book code="b-41" language="en">
    <title>Cloud Atlas for Beginners</title>
    <price currency="USD">12.75</price>
  </book>
</shelf>
XML;

$shelf = simplexml_load_string($xmlText, SimpleXMLElement::class, LIBXML_NONET);
if ($shelf === false) {
    throw new InvalidArgumentException("Invalid shelf XML.");
}

$book = $shelf->book;
$code = (string) $book["code"];
$language = (string) $book["language"];
$title = (string) $book->title;
$price = (float) $book->price;
$currency = (string) $book->price["currency"];
?>
```

Use property access for child elements and array-style access for attributes. Cast values to regular PHP types before comparing or calculating with them.

## Read repeated children

```php
<?php
foreach ($shelf->book as $book) {
    echo (string) $book->title . PHP_EOL;
}
?>
```

An element can have several children with the same name. Iterating over the SimpleXML node list processes each one.

## Find nodes with XPath

```php
<?php
$matches = $shelf->xpath("/shelf/book[price > 10]");

if ($matches === false) {
    throw new RuntimeException("The XPath expression could not be evaluated.");
}

foreach ($matches as $book) {
    echo (string) $book->title . PHP_EOL;
}
?>
```

XPath selects nodes using a path and conditions. It is useful when the tree is deeper than a few direct property accesses. Treat XPath expressions as code: do not concatenate untrusted input into an expression. Select nodes first, then compare a bound or validated value in PHP.

For XML using namespaces, register a prefix with `registerXPathNamespace()` before running an XPath expression that uses that prefix.

## Handle missing values

XML may omit an optional element or attribute. Check for its presence before relying on it. Required values should produce a validation error when missing; optional ones can use an explicit default. Do not assume a missing value and an empty string mean the same thing in every data format.

## Solved review questions

1. **How do you get an element's text?** Read the child property, then cast it, such as `(string) $book->title`.
2. **How do you get the `code` attribute?** Use `(string) $book["code"]`.
3. **What can XPath select?** Elements and other nodes that match a path and optional conditions.
4. **What does `xpath()` return when no nodes match?** An empty array. It returns `false` if evaluation fails.
5. **Should user input be concatenated into an XPath expression?** No. Keep the expression fixed and compare validated values in program logic.

## Solved exercises

1. **Read the currency from a `<price currency="USD">` node.** Use `(string) $book->price["currency"]`.
2. **List every title.** Loop through `$shelf->book` and cast each `$book->title` to string.
3. **Find books whose language is `en`.** Use XPath `/shelf/book[@language = 'en']`, or iterate and compare the attribute in PHP.

## Solved coding challenge: list books above a price threshold

```php
<?php
$xmlText = <<<'XML'
<shelf>
  <book code="b-11"><title>Paper Bridges</title><price>8.50</price></book>
  <book code="b-12"><title>Learning the Tides</title><price>15.00</price></book>
  <book code="b-13"><title>Patterns in Stone</title><price>21.25</price></book>
</shelf>
XML;

$shelf = simplexml_load_string($xmlText, SimpleXMLElement::class, LIBXML_NONET);
if ($shelf === false) {
    throw new InvalidArgumentException("Invalid shelf XML.");
}

$minimum = 12.0;
foreach ($shelf->book as $book) {
    $price = filter_var((string) $book->price, FILTER_VALIDATE_FLOAT);
    if ($price !== false && $price >= $minimum) {
        $code = htmlspecialchars((string) $book["code"], ENT_QUOTES | ENT_SUBSTITUTE, "UTF-8");
        $title = htmlspecialchars((string) $book->title, ENT_QUOTES | ENT_SUBSTITUTE, "UTF-8");
        echo "<p>{$code}: {$title}</p>";
    }
}
?>
```

This prints the two books priced at 15.00 and 21.25. Text is escaped for its HTML output context.

| [Previous: Read XML with SimpleXML](104-read-xml-with-simplexml.md) | [All chapters](../README.md) | [Next: Process XML with Expat Callbacks](106-process-xml-with-expat-callbacks.md) |
| --- | :---: | ---: |

## References

- [SimpleXML elements](https://www.php.net/manual/en/simplexml.examples-basic.php)
