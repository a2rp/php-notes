# 116 - Manage PHP Packages with Composer

**Course section:** Modern PHP and application development

**Prerequisites:** Chapter 087 - Organize Code with Namespaces, Chapter 063 - Reuse PHP Files with Include and Require

**Core idea:** Composer installs PHP libraries, records dependency requirements, and can load your own namespaced classes automatically.

| [Previous: Navigate the PHP Function Reference](115-navigate-the-php-function-reference.md) | [All chapters](../README.md) | [Next: Use Modern PHP Language Features](117-use-modern-php-language-features.md) |
| --- | :---: | ---: |

## Why use a package manager?

A project often needs code maintained by other people, such as a mailer or a test tool. Composer reads a project's dependency list, downloads compatible packages, and creates an autoloader. This avoids manually copying library files or writing a long chain of `require` statements.

Composer is a command-line tool. Install it for your operating system, then check that both commands work in a terminal:

```text
php --version
composer --version
```

The PHP command used by Composer should have the extensions your project needs. If a package cannot be installed, read the error because it often explains a missing PHP version or extension requirement.

## Create a project manifest

The `composer.json` file describes the project and its dependencies. Start a project with `composer init`, or write a small manifest yourself:

```json
{
  "name": "a2rp/reading-log",
  "description": "A small PHP reading log",
  "type": "project",
  "require": {
    "php": ">=8.2"
  },
  "autoload": {
    "psr-4": {
      "App\\": "src/"
    }
  }
}
```

The package name uses a vendor and project name. `require` states a PHP version requirement. The `autoload` mapping says that classes in the `App` namespace live under `src/`. JSON keys and backslashes must be written with valid JSON escaping.

Validate the manifest and install its dependencies with:

```bash
composer validate
composer install
```

`composer install` reads `composer.lock` when it exists. If there is no lock file yet, Composer resolves allowed versions and creates one.

## Understand the lock file

`composer.json` describes acceptable version ranges. `composer.lock` records the exact resolved package versions for this project. Commit both files for an application so another developer or deployment can install the same dependency versions with `composer install`.

Use `composer require vendor/package` to add a runtime package. Use `composer require --dev vendor/package` for a development-only tool, such as a test runner. Use `composer update` deliberately when you want Composer to resolve newer versions allowed by the manifest. Review and test the lock file changes before committing them.

Do not edit files inside `vendor/` by hand. Composer manages that directory. Usually, add `vendor/` to `.gitignore` and recreate it with `composer install` on each machine.

## Load a namespaced class with PSR-4

With the mapping above, create `src/Reading/Book.php`:

```php
<?php
namespace App\Reading;

final class Book
{
    public function __construct(
        private string $title,
        private int $pages
    ) {
        if (trim($this->title) === "" || $this->pages < 1) {
            throw new \InvalidArgumentException("Provide a title and a positive page count.");
        }
    }

    public function summary(): string
    {
        return $this->title . " has " . $this->pages . " pages.";
    }
}
```

Create `public/index.php`:

```php
<?php
require dirname(__DIR__) . "/vendor/autoload.php";

use App\Reading\Book;

$book = new Book("Cloud Garden", 180);
echo htmlspecialchars($book->summary(), ENT_QUOTES | ENT_SUBSTITUTE, "UTF-8");
```

The autoloader translates `App\Reading\Book` to `src/Reading/Book.php`. After changing autoload settings, run `composer dump-autoload` to regenerate Composer's class map and loader files.

## Add a library

For example, add a package using its published Composer name:

```bash
composer require monolog/monolog
```

Composer updates the manifest and lock file, then makes the package available through `vendor/autoload.php`. Read a package's own documentation for its supported PHP versions and correct usage. Avoid installing a package solely because it is popular. Check that it solves a real project need and is maintained well enough for your use.

## Add project commands

Composer scripts can provide memorable shortcuts for commands your project uses:

```json
{
  "scripts": {
    "check-manifest": "composer validate"
  }
}
```

Run the script with:

```bash
composer check-manifest
```

When editing an existing manifest, merge the `scripts` key into it instead of replacing its other settings.

## Solved review questions

1. **What does Composer do?** It resolves and installs PHP dependencies and generates an autoloader.
2. **What is the difference between `composer.json` and `composer.lock`?** The manifest declares allowed dependency requirements. The lock file records the exact versions resolved for the project.
3. **Which command installs the locked versions?** `composer install`.
4. **Should `vendor/` usually be committed for an application?** No. Commit the manifest and lock file, then install dependencies with Composer.
5. **What does a PSR-4 mapping connect?** A namespace prefix to a directory where matching class files are stored.

## Solved exercises

1. **Add a runtime package named `vendor/tool`.** Run `composer require vendor/tool` from the project directory.
2. **Add a test runner used only during development.** Run `composer require --dev phpunit/phpunit` and review the PHP version requirements before installing.
3. **Add a class `App\Catalog\Item` in `src/Catalog/Item.php`.** Use the `App\\` to `src/` PSR-4 mapping and declare `namespace App\Catalog;` in the file.
4. **A teammate needs the same dependency versions.** Commit `composer.json` and `composer.lock`, then have them run `composer install`.
5. **You change the PSR-4 mapping and the class is not found.** Check the namespace and file path, then run `composer dump-autoload`.

## Solved coding challenge: make an autoloaded reading catalog

Use the manifest's `App\\` mapping and create `src/Reading/Catalog.php`:

```php
<?php
namespace App\Reading;

final class Catalog
{
    /** @var list<Book> */
    private array $books = [];

    public function add(Book $book): void
    {
        $this->books[] = $book;
    }

    /** @return list<string> */
    public function summaries(): array
    {
        return array_map(
            static fn (Book $book): string => $book->summary(),
            $this->books
        );
    }
}
```

Then use the catalog from `public/index.php`:

```php
<?php
require dirname(__DIR__) . "/vendor/autoload.php";

use App\Reading\Book;
use App\Reading\Catalog;

$catalog = new Catalog();
$catalog->add(new Book("Cloud Garden", 180));
$catalog->add(new Book("A Door in Winter", 240));

foreach ($catalog->summaries() as $summary) {
    echo htmlspecialchars($summary, ENT_QUOTES | ENT_SUBSTITUTE, "UTF-8") . "<br>";
}
```

The autoloader finds both classes from their namespace and path. The output contains one escaped summary per book. To run this example, put the `Book` class from this chapter in `src/Reading/Book.php` and run `composer install` first.

| [Previous: Navigate the PHP Function Reference](115-navigate-the-php-function-reference.md) | [All chapters](../README.md) | [Next: Use Modern PHP Language Features](117-use-modern-php-language-features.md) |
| --- | :---: | ---: |

## References

- [Composer documentation](https://getcomposer.org/doc/)
