# PHP Notes

A beginner-friendly PHP study course with 123 numbered chapters. It starts with syntax, variables, and control flow, then builds toward web forms, object-oriented code, databases, APIs, testing, security, and deployment.

Each chapter teaches the topic in original language and includes examples, review questions, solved exercises, and a solved coding challenge. Follow the chapters in order for a guided course, or use the chapter index to revisit a topic.

## Start here

Begin with [Chapter 001 - Follow a Practical Path into PHP](chapters/001-follow-a-practical-path-into-php.md). The lessons assume basic computer use and familiarity with simple HTML, but no previous PHP experience. [Chapter 003 - Run PHP on Your Computer](chapters/003-run-php-on-your-computer.md) introduces the local setup. Database and Composer chapters explain their additional tools when they are needed.

The notes repository contains lessons, not a ready-to-run application. Create small PHP files as you follow the examples. Keep a local copy of your practice code so you can experiment without changing the lesson files.

## What you will learn

- Write PHP scripts using variables, types, strings, arrays, conditions, loops, and functions.
- Handle web requests, validate form data, manage sessions, work with files, and exchange JSON.
- Organize code with classes, interfaces, namespaces, and Composer autoloading.
- Connect PHP to MySQL with prepared statements and transactions.
- Build small JSON endpoints and understand how browser requests work with PHP.
- Add automated tests, apply common security practices, and prepare an application for deployment.

The course focuses on learning core PHP and practical web development. It does not teach a particular framework such as Laravel or Symfony. Those can be studied after understanding the fundamentals here.

## How to study

1. Read the core idea and prerequisites at the beginning of a chapter.
2. Type each example into your own file and predict the result before running it.
3. Change values and test ordinary, empty, boundary, and invalid input.
4. Attempt the review questions, exercises, and coding challenge before reading the worked solutions.
5. Follow the Previous and Next links, and return to earlier chapters when a new idea depends on them.
6. For database lessons, use a local practice database with sample data. Never experiment against production data.
7. For Composer, testing, and deployment lessons, follow the tool requirements in the chapter and check that your installed PHP version supports the features used.

Treat request data as untrusted. Validate it for its purpose, use prepared statements for database values, and escape output for the context where it is rendered. Keep credentials and other secrets out of source files. The security and database chapters explain these practices in context.

## Local tools

Start with PHP and a code editor. A local web server is useful for chapters that use forms, sessions, cookies, or browser requests. MySQL and its PHP driver are needed for the database chapters. Composer is used in the modern PHP chapters for dependencies, autoloading, and test tools.

For local practice only, PHP's built-in development server can serve a project whose public files are in a `public` directory:

```bash
php -S localhost:8000 -t public
```

Open `http://localhost:8000` in a browser. This server is for development and learning. Use a proper production web server and hosting configuration for a public application.

## Learning path

| Stage | Chapters | Focus |
| --- | --- | --- |
| PHP foundations | 001-037 | Setup, syntax, values, decisions, loops, and functions |
| Data and request handling | 038-074 | Arrays, requests, regular expressions, forms, files, sessions, JSON, and errors |
| Object-oriented PHP | 075-088 | Classes, inheritance, interfaces, namespaces, and iterables |
| Data and browser integration | 089-115 | MySQL, XML, AJAX, worked examples, and the PHP function reference |
| Practical application development | 116-123 | Composer, modern PHP, PHPUnit, security, PDO, REST APIs, architecture, and deployment |

## Course boundaries

The 123 chapters cover the topics currently included in this study course. They build a foundation for writing and understanding PHP applications. Framework-specific development, advanced cloud infrastructure, and specialized operations tooling are separate learning paths.

## Course map

| Chapters | Learning area |
| --- | --- |
| 001-010 | PHP foundations, setup, syntax, variables, output, and data types |
| 011-021 | Strings, numbers, casting, math, and constants |
| 022-029 | Operators, conditions, `switch`, and `match` |
| 030-037 | Loops and reusable functions |
| 038-048 | Indexed, associative, and multidimensional arrays |
| 049-056 | Superglobals, web request data, and regular expressions |
| 057-061 | Forms, server-side validation, and a complete form |
| 062-074 | Dates, reusable files, file operations, uploads, cookies, sessions, filters, JSON, and exceptions |
| 075-088 | Classes, objects, inheritance, interfaces, traits, namespaces, and iterables |
| 089-102 | MySQL connections, schema, prepared queries, and safe CRUD operations |
| 103-107 | XML parsing with SimpleXML, Expat, and DOM |
| 108-113 | Asynchronous browser requests, PHP endpoints, database results, live search, and polling |
| 114-115 | Practical PHP examples and navigating the function reference |
| 116-123 | Composer, modern language features, PHPUnit, application security, PDO transactions, REST APIs, application structure, and deployment |

## Chapter index

The complete chapter index is grouped by topic below. Each chapter is a standalone note with a link to its neighboring chapters.

## PHP foundations

- [Chapter 001 - Follow a Practical Path into PHP](chapters/001-follow-a-practical-path-into-php.md)
- [Chapter 002 - Understand What PHP Does](chapters/002-understand-what-php-does.md)
- [Chapter 003 - Run PHP on Your Computer](chapters/003-run-php-on-your-computer.md)
- [Chapter 004 - Write Basic PHP Syntax](chapters/004-write-basic-php-syntax.md)
- [Chapter 005 - Leave Useful PHP Comments](chapters/005-leave-useful-php-comments.md)
- [Chapter 006 - Write Multiline PHP Comments](chapters/006-write-multiline-php-comments.md)
- [Chapter 007 - Store Values in PHP Variables](chapters/007-store-values-in-php-variables.md)
- [Chapter 008 - Understand PHP Variable Scope](chapters/008-understand-php-variable-scope.md)
- [Chapter 009 - Display Output with echo and print](chapters/009-display-output-with-echo-and-print.md)
- [Chapter 010 - Work with PHP Data Types](chapters/010-work-with-php-data-types.md)

## Strings, numbers, and constants

- [Chapter 011 - Build Text with PHP Strings](chapters/011-build-text-with-php-strings.md)
- [Chapter 012 - Transform Text with String Functions](chapters/012-transform-text-with-string-functions.md)
- [Chapter 013 - Modify PHP Strings Safely](chapters/013-modify-php-strings-safely.md)
- [Chapter 014 - Join Strings with Concatenation](chapters/014-join-strings-with-concatenation.md)
- [Chapter 015 - Extract Parts of a String](chapters/015-extract-parts-of-a-string.md)
- [Chapter 016 - Escape Special Characters in Strings](chapters/016-escape-special-characters-in-strings.md)
- [Chapter 017 - Work with PHP Numbers](chapters/017-work-with-php-numbers.md)
- [Chapter 018 - Convert Values with Type Casting](chapters/018-convert-values-with-type-casting.md)
- [Chapter 019 - Calculate with PHP Math Functions](chapters/019-calculate-with-php-math-functions.md)
- [Chapter 020 - Define PHP Constants](chapters/020-define-php-constants.md)
- [Chapter 021 - Read PHP Magic Constants](chapters/021-read-php-magic-constants.md)

## Operators and decisions

- [Chapter 022 - Choose PHP Operators](chapters/022-choose-php-operators.md)
- [Chapter 023 - Make Decisions with if and else](chapters/023-make-decisions-with-if-else.md)
- [Chapter 024 - Combine Conditions with Logical Operators](chapters/024-combine-conditions-with-logical-operators.md)
- [Chapter 025 - Handle Multiple Branches with elseif](chapters/025-handle-multiple-branches-with-elseif.md)
- [Chapter 026 - Use PHP Conditional Shorthand](chapters/026-use-php-conditional-shorthand.md)
- [Chapter 027 - Check Conditions Within Conditions](chapters/027-check-conditions-within-conditions.md)
- [Chapter 028 - Select a Case with switch](chapters/028-select-a-case-with-switch.md)
- [Chapter 029 - Return Values with match](chapters/029-return-values-with-match.md)

## Loops and functions

- [Chapter 030 - Repeat Work with Loops](chapters/030-repeat-work-with-loops.md)
- [Chapter 031 - Repeat while a Condition Is True](chapters/031-repeat-while-a-condition-is-true.md)
- [Chapter 032 - Run a do-while Loop](chapters/032-run-a-do-while-loop.md)
- [Chapter 033 - Count Repetitions with for](chapters/033-count-repetitions-with-for.md)
- [Chapter 034 - Process Arrays with foreach](chapters/034-process-arrays-with-foreach.md)
- [Chapter 035 - Stop a Loop with break](chapters/035-stop-a-loop-with-break.md)
- [Chapter 036 - Skip an Iteration with continue](chapters/036-skip-an-iteration-with-continue.md)
- [Chapter 037 - Create Reusable PHP Functions](chapters/037-create-reusable-php-functions.md)

## Arrays

- [Chapter 038 - Group Related Values in Arrays](chapters/038-group-related-values-in-arrays.md)
- [Chapter 039 - Use Indexed PHP Arrays](chapters/039-use-indexed-php-arrays.md)
- [Chapter 040 - Map Values with Associative Arrays](chapters/040-map-values-with-associative-arrays.md)
- [Chapter 041 - Create Arrays with PHP Syntax](chapters/041-create-arrays-with-php-syntax.md)
- [Chapter 042 - Read Values from Arrays](chapters/042-read-values-from-arrays.md)
- [Chapter 043 - Update Array Values](chapters/043-update-array-values.md)
- [Chapter 044 - Add Values to Arrays](chapters/044-add-values-to-arrays.md)
- [Chapter 045 - Remove Values from Arrays](chapters/045-remove-values-from-arrays.md)
- [Chapter 046 - Sort PHP Arrays](chapters/046-sort-php-arrays.md)
- [Chapter 047 - Work with Multidimensional Arrays](chapters/047-work-with-multidimensional-arrays.md)
- [Chapter 048 - Use Built-in Array Functions](chapters/048-use-built-in-array-functions.md)

## Superglobals and web requests

- [Chapter 049 - Explore PHP Superglobals](chapters/049-explore-php-superglobals.md)
- [Chapter 050 - Read Global Data with $GLOBALS](chapters/050-read-global-data-with-globals.md)
- [Chapter 051 - Inspect Server Request Data](chapters/051-inspect-server-request-data.md)
- [Chapter 052 - Read Input from $_REQUEST](chapters/052-read-input-from-request.md)
- [Chapter 053 - Handle Form Data with POST](chapters/053-handle-form-data-with-post.md)
- [Chapter 054 - Read URL Query Data with GET](chapters/054-read-url-query-data-with-get.md)

## Regular expressions

- [Chapter 055 - Match Text with Regular Expressions](chapters/055-match-text-with-regular-expressions.md)
- [Chapter 056 - Use PHP Regular Expression Functions](chapters/056-use-php-regular-expression-functions.md)

## Forms and validation

- [Chapter 057 - Send Form Data from HTML to PHP](chapters/057-send-form-data-from-html-to-php.md)
- [Chapter 058 - Validate Form Input on the Server](chapters/058-validate-form-input-on-the-server.md)
- [Chapter 059 - Require Important Form Fields](chapters/059-require-important-form-fields.md)
- [Chapter 060 - Validate Email Addresses and Website URLs](chapters/060-validate-email-addresses-and-website-urls.md)
- [Chapter 061 - Build a Complete Validated PHP Form](chapters/061-build-a-complete-validated-php-form.md)

## Dates, files, state, and PHP utilities

- [Chapter 062 - Format Dates and Times in PHP](chapters/062-format-dates-and-times-in-php.md)
- [Chapter 063 - Reuse PHP Files with Include and Require](chapters/063-reuse-php-files-with-include-and-require.md)
- [Chapter 064 - Work with Files in PHP](chapters/064-work-with-files-in-php.md)
- [Chapter 065 - Open, Read, and Close Files](chapters/065-open-read-and-close-files.md)
- [Chapter 066 - Create and Write PHP Files](chapters/066-create-and-write-php-files.md)
- [Chapter 067 - Accept File Uploads Safely](chapters/067-accept-file-uploads-safely.md)
- [Chapter 068 - Read and Set Browser Cookies](chapters/068-read-and-set-browser-cookies.md)
- [Chapter 069 - Keep User State with PHP Sessions](chapters/069-keep-user-state-with-php-sessions.md)
- [Chapter 070 - Filter and Validate PHP Input](chapters/070-filter-and-validate-php-input.md)
- [Chapter 071 - Apply Advanced PHP Filters](chapters/071-apply-advanced-php-filters.md)
- [Chapter 072 - Pass Functions as Callbacks](chapters/072-pass-functions-as-callbacks.md)
- [Chapter 073 - Encode and Decode JSON in PHP](chapters/073-encode-and-decode-json-in-php.md)
- [Chapter 074 - Handle Exceptions in PHP](chapters/074-handle-exceptions-in-php.md)

## Object-oriented PHP

- [Chapter 075 - Model Real Things as PHP Objects](chapters/075-model-real-things-as-php-objects.md)
- [Chapter 076 - Create Classes and Objects](chapters/076-create-classes-and-objects.md)
- [Chapter 077 - Initialize Objects with Constructors](chapters/077-initialize-objects-with-constructors.md)
- [Chapter 078 - Control Object Cleanup with Destructors](chapters/078-control-object-cleanup-with-destructors.md)
- [Chapter 079 - Control Access to Object Members](chapters/079-control-access-to-object-members.md)
- [Chapter 080 - Extend Classes with Inheritance](chapters/080-extend-classes-with-inheritance.md)
- [Chapter 081 - Define Constants in Classes](chapters/081-define-constants-in-classes.md)
- [Chapter 082 - Design Base Types with Abstract Classes](chapters/082-design-base-types-with-abstract-classes.md)
- [Chapter 083 - Require Behavior with Interfaces](chapters/083-require-behavior-with-interfaces.md)
- [Chapter 084 - Share Methods with Traits](chapters/084-share-methods-with-traits.md)
- [Chapter 085 - Call Static Class Methods](chapters/085-call-static-class-methods.md)
- [Chapter 086 - Share State with Static Properties](chapters/086-share-state-with-static-properties.md)
- [Chapter 087 - Organize Code with Namespaces](chapters/087-organize-code-with-namespaces.md)
- [Chapter 088 - Build Functions for Iterable Values](chapters/088-build-functions-for-iterable-values.md)

## PHP and MySQL

- [Chapter 089 - Connect PHP to a MySQL Database](chapters/089-connect-php-to-a-mysql-database.md)
- [Chapter 090 - Open a MySQL Connection from PHP](chapters/090-open-a-mysql-connection-from-php.md)
- [Chapter 091 - Create a MySQL Database](chapters/091-create-a-mysql-database.md)
- [Chapter 092 - Create a MySQL Table](chapters/092-create-a-mysql-table.md)
- [Chapter 093 - Insert One MySQL Record](chapters/093-insert-one-mysql-record.md)
- [Chapter 094 - Read the ID of a New MySQL Record](chapters/094-read-the-id-of-a-new-mysql-record.md)
- [Chapter 095 - Add Several MySQL Records Safely](chapters/095-insert-multiple-mysql-records.md)
- [Chapter 096 - Protect Queries with Prepared Statements](chapters/096-protect-queries-with-prepared-statements.md)
- [Chapter 097 - Read MySQL Records in PHP](chapters/097-read-mysql-records-in-php.md)
- [Chapter 098 - Filter MySQL Records with WHERE](chapters/098-filter-mysql-records-with-where.md)
- [Chapter 099 - Sort MySQL Records with ORDER BY](chapters/099-sort-mysql-records-with-order-by.md)
- [Chapter 100 - Delete a MySQL Record Safely](chapters/100-delete-a-mysql-record-safely.md)
- [Chapter 101 - Update a MySQL Record Safely](chapters/101-update-a-mysql-record-safely.md)
- [Chapter 102 - Limit MySQL Results](chapters/102-limit-mysql-results.md)

## PHP and XML

- [Chapter 103 - Parse XML Documents in PHP](chapters/103-parse-xml-documents-in-php.md)
- [Chapter 104 - Read XML with SimpleXML](chapters/104-read-xml-with-simplexml.md)
- [Chapter 105 - Read XML Nodes and Attributes](chapters/105-read-xml-nodes-and-attributes.md)
- [Chapter 106 - Process XML with Expat Callbacks](chapters/106-process-xml-with-expat-callbacks.md)
- [Chapter 107 - Explore XML Trees with DOM](chapters/107-explore-xml-trees-with-dom.md)

## PHP and AJAX

- [Chapter 108 - Send Asynchronous Browser Requests](chapters/108-send-asynchronous-browser-requests.md)
- [Chapter 109 - Handle AJAX Requests with PHP](chapters/109-handle-ajax-requests-with-php.md)
- [Chapter 110 - Load Database Results without Reloading](chapters/110-load-database-results-without-reloading.md)
- [Chapter 111 - Return XML from a PHP Endpoint](chapters/111-return-xml-from-a-php-endpoint.md)
- [Chapter 112 - Build a Live Search with PHP and Fetch](chapters/112-build-a-live-search-with-php-and-fetch.md)
- [Chapter 113 - Build a Protected AJAX Poll](chapters/113-build-a-protected-ajax-poll.md)

## PHP examples

- [Chapter 114 - Practice PHP with Complete Examples](chapters/114-practice-php-with-complete-examples.md)

## PHP references

- [Chapter 115 - Navigate the PHP Function Reference](chapters/115-navigate-the-php-function-reference.md)

## Modern PHP and application development

- [Chapter 116 - Manage PHP Packages with Composer](chapters/116-manage-php-packages-with-composer.md)
- [Chapter 117 - Use Modern PHP Language Features](chapters/117-use-modern-php-language-features.md)
- [Chapter 118 - Test PHP Code with PHPUnit](chapters/118-test-php-code-with-phpunit.md)
- [Chapter 119 - Protect PHP Applications](chapters/119-protect-php-applications.md)
- [Chapter 120 - Work with PDO and Reliable Database Transactions](chapters/120-work-with-pdo-and-database-transactions.md)
- [Chapter 121 - Build a REST API with PHP](chapters/121-build-a-rest-api-with-php.md)
- [Chapter 122 - Structure a PHP Application](chapters/122-structure-a-php-application.md)
- [Chapter 123 - Deploy a PHP Application](chapters/123-deploy-a-php-application.md)

## License

These notes are available under the [MIT License](LICENSE).
