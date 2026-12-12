# 003 - Run PHP on Your Computer

**Course section:** PHP foundations

**Prerequisites:** Chapter 002 - Understand What PHP Does

**Core idea:** Run PHP on Your Computer is a building block in writing and running beginner PHP programs.

| [Previous: Understand What PHP Does](002-understand-what-php-does.md) | [All chapters](../README.md) | [Next: Write Basic PHP Syntax](004-write-basic-php-syntax.md) |
| --- | :---: | ---: |

## Install a PHP runtime

PHP source needs a PHP runtime to execute. Install PHP using a trusted package or development bundle for your operating system. For web work, you also need a local web server or you can use PHP's development server while learning.

Check that the command line can find PHP:

```sh
php --version
```

The version output confirms that the CLI executable is available. If the command is not found, check the installation and PATH configuration, then open a new terminal.

## Run a script from the terminal

Save this as `hello.php`:

```php
<?php
echo "PHP is running.";
```

Run it from the folder containing the file:

```sh
php hello.php
```

The command line is useful for small experiments, scripts, and debugging output.

## Start a local development server

From the project folder, run:

```sh
php -S localhost:8000
```

Then visit `http://localhost:8000/hello.php` in a browser. This built-in server is for local development and testing, not for deploying a production site.

## Solved review questions

1. **What does `php --version` check?**

   It confirms that the PHP command line runtime is installed and reports its version.

2. **How do you run a PHP script named `hello.php`?**

   Run `php hello.php` from the directory containing the file.

3. **Is PHP's built-in server intended for production hosting?**

   No. It is a convenient local development server.

## Solved exercises

1. **Write the command to start the local server on port 8000.**

   `php -S localhost:8000`.

2. **What URL opens the local server's root?**

   `http://localhost:8000/`.

3. **The terminal says `php` is not recognized. What should you check?**

   Confirm PHP is installed, confirm its executable is on PATH, and open a fresh terminal.

## Solved coding challenge

Create a script that prints the installed PHP version and the current runtime's operating-system family.

```php
<?php
echo "PHP version: " . PHP_VERSION . PHP_EOL;
echo "Operating system: " . PHP_OS_FAMILY . PHP_EOL;
```

| [Previous: Understand What PHP Does](002-understand-what-php-does.md) | [All chapters](../README.md) | [Next: Write Basic PHP Syntax](004-write-basic-php-syntax.md) |
| --- | :---: | ---: |


## References

- [Installing PHP](https://www.php.net/manual/en/install.php)
