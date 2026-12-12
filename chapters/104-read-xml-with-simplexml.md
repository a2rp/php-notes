# 104 - Read XML with SimpleXML

**Course section:** PHP and XML

**Prerequisites:** Chapter 103 - Parse XML Documents in PHP

**Core idea:** SimpleXML turns a well-formed XML document into an object that you can navigate with property access and loops.

| [Previous: Parse XML Documents in PHP](103-parse-xml-documents-in-php.md) | [All chapters](../README.md) | [Next: Read XML Nodes and Attributes](105-read-xml-nodes-and-attributes.md) |
| --- | :---: | ---: |

## Read XML from a string

```php
<?php
$xmlText = <<<'XML'
<catalog>
  <item><name>Notebook</name><price>4.50</price></item>
  <item><name>Desk lamp</name><price>18.99</price></item>
</catalog>
XML;

$catalog = simplexml_load_string($xmlText, SimpleXMLElement::class, LIBXML_NONET);
if ($catalog === false) {
    throw new InvalidArgumentException("Could not parse the catalog XML.");
}

echo (string) $catalog->item[0]->name;
?>
```

Use a string when XML already came from a known source in your program. The explicit cast converts a SimpleXML text node to a regular PHP string.

## Read a trusted XML file

```php
<?php
$path = __DIR__ . "/data/catalog.xml";

if (!is_readable($path)) {
    throw new RuntimeException("The catalog file cannot be read.");
}

$catalog = simplexml_load_file($path, SimpleXMLElement::class, LIBXML_NONET);
if ($catalog === false) {
    throw new RuntimeException("The catalog file contains invalid XML.");
}

foreach ($catalog->item as $item) {
    $name = (string) $item->name;
    $price = (float) $item->price;
    echo $name . ": $" . number_format($price, 2) . PHP_EOL;
}
?>
```

Keep the file path under application control. Do not let a request parameter select an arbitrary server path. Validate expected elements and convert data to the type your application needs.

## Loop over repeated elements

If an XML element appears multiple times, SimpleXML exposes those nodes in an iterable list. Use `foreach` to process each node. Indexing such as `$catalog->item[0]` gets the first repeated element.

When you print XML text in an HTML page, escape it with `htmlspecialchars()` using the correct output encoding. XML escaping and HTML output escaping solve different problems.

## Solved review questions

1. **How do you access a child named `name` under an item?** Use `$item->name`.
2. **How do you visit every repeated `<item>`?** Loop through `$catalog->item` with `foreach`.
3. **Why cast a text node to string?** It gives a plain PHP string for comparisons, validation, or display.
4. **Should a visitor control the path passed to `simplexml_load_file()`?** No. Use a trusted path or strictly constrain the allowed location.

## Solved exercises

1. **Print the first item's title.** Use `(string) $catalog->item[0]->name`.
2. **Count catalog items.** Use `count($catalog->item)` after checking that parsing succeeded.
3. **Show item names in HTML.** Cast the node to a string and escape with `htmlspecialchars($name, ENT_QUOTES | ENT_SUBSTITUTE, "UTF-8")`.

## Solved coding challenge: total the XML order

```php
<?php
$xmlText = <<<'XML'
<order>
  <line><label>Pencil set</label><quantity>2</quantity><unitPrice>3.25</unitPrice></line>
  <line><label>Sketch pad</label><quantity>1</quantity><unitPrice>8.50</unitPrice></line>
</order>
XML;

$order = simplexml_load_string($xmlText, SimpleXMLElement::class, LIBXML_NONET);
if ($order === false) {
    throw new InvalidArgumentException("The order XML is invalid.");
}

$total = 0.0;
foreach ($order->line as $line) {
    $quantity = filter_var((string) $line->quantity, FILTER_VALIDATE_INT);
    $unitPrice = filter_var((string) $line->unitPrice, FILTER_VALIDATE_FLOAT);
    if ($quantity === false || $quantity < 0 || $unitPrice === false || $unitPrice < 0) {
        throw new InvalidArgumentException("An order line has invalid numbers.");
    }
    $total += $quantity * $unitPrice;
}

echo "Order total: $" . number_format($total, 2);
?>
```

The result is `$15.00`. The values are checked before arithmetic rather than assuming every XML document has valid numbers.

| [Previous: Parse XML Documents in PHP](103-parse-xml-documents-in-php.md) | [All chapters](../README.md) | [Next: Read XML Nodes and Attributes](105-read-xml-nodes-and-attributes.md) |
| --- | :---: | ---: |

## References

- [SimpleXML](https://www.php.net/manual/en/book.simplexml.php)
