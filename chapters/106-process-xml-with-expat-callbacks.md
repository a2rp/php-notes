# 106 - Process XML with Expat Callbacks

**Course section:** PHP and XML

**Prerequisites:** Chapter 105 - Read XML Nodes and Attributes

**Core idea:** The XML Parser extension (often called Expat) reads XML as events, so callbacks can react to opening elements, text, and closing elements without building a complete tree.

| [Previous: Read XML Nodes and Attributes](105-read-xml-nodes-and-attributes.md) | [All chapters](../README.md) | [Next: Explore XML Trees with DOM](107-explore-xml-trees-with-dom.md) |
| --- | :---: | ---: |

## Create a parser and register handlers

The start handler receives an element name and its attributes. The end handler receives the closing element name. The character handler receives text chunks, which may arrive in more than one callback.

```php
<?php
$xmlText = <<<'XML'
<library>
  <book><title>Weather on Paper</title><author>Samira Bose</author></book>
  <book><title>Repairing the Moon</title><author>Jon Bell</author></book>
</library>
XML;

$books = [];
$currentBook = null;
$currentField = null;

$parser = xml_parser_create("UTF-8");
xml_parser_set_option($parser, XML_OPTION_CASE_FOLDING, false);

xml_set_element_handler(
    $parser,
    function ($parser, string $name, array $attributes) use (&$currentBook, &$currentField): void {
        if ($name === "book") {
            $currentBook = ["title" => "", "author" => ""];
        } elseif ($currentBook !== null && in_array($name, ["title", "author"], true)) {
            $currentField = $name;
        }
    },
    function ($parser, string $name) use (&$books, &$currentBook, &$currentField): void {
        if (in_array($name, ["title", "author"], true)) {
            $currentField = null;
        } elseif ($name === "book" && $currentBook !== null) {
            $currentBook["title"] = trim($currentBook["title"]);
            $currentBook["author"] = trim($currentBook["author"]);
            $books[] = $currentBook;
            $currentBook = null;
        }
    }
);

xml_set_character_data_handler(
    $parser,
    function ($parser, string $data) use (&$currentBook, &$currentField): void {
        if ($currentBook !== null && $currentField !== null) {
            $currentBook[$currentField] .= $data;
        }
    }
);

$success = xml_parse($parser, $xmlText, true);
if (!$success) {
    $message = xml_error_string(xml_get_error_code($parser));
    $line = xml_get_current_line_number($parser);
    xml_parser_free($parser);
    throw new InvalidArgumentException("XML parse error on line {$line}: {$message}");
}
xml_parser_free($parser);

foreach ($books as $book) {
    echo $book["title"] . " by " . $book["author"] . PHP_EOL;
}
?>
```

The sample disables case folding so callback names match the lowercase XML element names. Without that setting, names are commonly delivered in uppercase. Character data can be split at any point, so the callback appends each chunk instead of assuming one callback contains all text.

## Parse a large file in chunks

For a large document, read a small block at a time and pass it to `xml_parse()`. Pass `true` for the final argument when the final chunk arrives so the parser can report unfinished markup.

```php
<?php
$stream = fopen(__DIR__ . "/data/events.xml", "rb");
if ($stream === false) {
    throw new RuntimeException("Could not open the XML input.");
}

$parser = xml_parser_create("UTF-8");
try {
    while (!feof($stream)) {
        $chunk = fread($stream, 8192);
        if ($chunk === false) {
            throw new RuntimeException("Could not read the XML input.");
        }

        $isFinal = feof($stream);
        if (!xml_parse($parser, $chunk, $isFinal)) {
            $line = xml_get_current_line_number($parser);
            $message = xml_error_string(xml_get_error_code($parser));
            throw new InvalidArgumentException("XML error at line {$line}: {$message}");
        }
    }
} finally {
    fclose($stream);
    xml_parser_free($parser);
}
?>
```

Add the needed handlers before the read loop. For very large inputs, also limit file size, processing time, and the amount of application data retained in memory.

## When to use event parsing

Use event parsing when input is large or processing can happen as each record arrives. Choose SimpleXML for convenient navigation of a modest document, or DOM when your task needs random access or tree edits.

## Solved review questions

1. **Which callbacks process element boundaries?** The start-element and end-element handlers.
2. **Why append character callback data?** A text node may be delivered in several chunks.
3. **What does the final flag in `xml_parse()` signal?** That no more input follows, allowing the parser to detect incomplete documents.
4. **Why configure case folding?** It determines whether element names delivered to handlers are changed to uppercase.

## Solved exercises

1. **Count every `<entry>` element.** Increment a counter in the start-element callback when its name is `entry`.
2. **The title text arrives in three callback calls.** Append all three pieces to the current title buffer, then trim when the title closes.
3. **An XML file cannot be opened.** Check whether `fopen()` returned `false` before reading and show a controlled error.

## Solved coding challenge: collect names from event records

```php
<?php
$xml = "<people><person><name>Ada</name></person><person><name>Lin</name></person></people>";
$names = [];
$currentNameIndex = null;
$parser = xml_parser_create("UTF-8");
xml_parser_set_option($parser, XML_OPTION_CASE_FOLDING, false);

xml_set_element_handler(
    $parser,
    function ($parser, string $name) use (&$currentNameIndex, &$names): void {
        if ($name === "name") {
            $names[] = "";
            $currentNameIndex = array_key_last($names);
        }
    },
    function ($parser, string $name) use (&$currentNameIndex, &$names): void {
        if ($name === "name") {
            $names[$currentNameIndex] = trim($names[$currentNameIndex]);
            $currentNameIndex = null;
        }
    }
);
xml_set_character_data_handler(
    $parser,
    function ($parser, string $data) use (&$currentNameIndex, &$names): void {
        if ($currentNameIndex !== null) {
            $names[$currentNameIndex] .= $data;
        }
    }
);

if (!xml_parse($parser, $xml, true)) {
    $message = xml_error_string(xml_get_error_code($parser));
    xml_parser_free($parser);
    throw new InvalidArgumentException($message);
}
xml_parser_free($parser);

echo implode(", ", $names);
?>
```

The output is `Ada, Lin`. The start event creates a string for each name, the character callback appends all text chunks, and the end event trims the finished value.

| [Previous: Read XML Nodes and Attributes](105-read-xml-nodes-and-attributes.md) | [All chapters](../README.md) | [Next: Explore XML Trees with DOM](107-explore-xml-trees-with-dom.md) |
| --- | :---: | ---: |

## References

- [XML parser functions](https://www.php.net/manual/en/book.xml.php)
