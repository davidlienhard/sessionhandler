# davidlienhard/sessionhandler

Database-backed PHP session handler.

[![Latest Stable Version](https://img.shields.io/packagist/v/davidlienhard/sessionhandler.svg?style=flat-square)](https://packagist.org/packages/davidlienhard/sessionhandler)
[![Source Code](https://img.shields.io/badge/source-davidlienhard/sessionhandler-blue.svg?style=flat-square)](https://github.com/davidlienhard/sessionhandler)
[![Software License](https://img.shields.io/badge/license-MIT-brightgreen.svg?style=flat-square)](https://github.com/davidlienhard/sessionhandler/blob/master/LICENSE)
[![Minimum PHP Version](https://img.shields.io/badge/php-%3E%3D%208.4-8892BF.svg?style=flat-square)](https://php.net/)
[![CI Status](https://github.com/davidlienhard/sessionhandler/actions/workflows/check.yml/badge.svg)](https://github.com/davidlienhard/sessionhandler/actions/workflows/check.yml)

`davidlienhard/sessionhandler` implements PHP's `SessionHandlerInterface` and stores session data in a MySQL-compatible database through [`davidlienhard/database`](https://github.com/davidlienhard/database).

## Requirements

- PHP 8.4 or newer
- A database connection implementing `DavidLienhard\Database\DatabaseInterface`
- A `sessions` table in the database

## Installation

```bash
composer require davidlienhard/sessionhandler
```

## Database table

Create the following table:

```sql
CREATE TABLE `sessions` (
  `sessionID` varchar(100) NOT NULL,
  `sessionLastSave` int DEFAULT NULL,
  `sessionData` text,
  PRIMARY KEY (`sessionID`)
);
```

The handler uses `sessionLastSave` for garbage collection and `sessionData` for the serialized session contents.

## Example

```php
<?php declare(strict_types=1);

use DavidLienhard\Database\Mysqli;
use DavidLienhard\SessionHandler\SessionHandler;

$db = new Mysqli();
$db->connect("hostname", "username", "password", "database");

$handler = new SessionHandler($db);
session_set_save_handler($handler);
session_start();

$_SESSION["userID"] = 123;
```

Set up and register the handler before calling `session_start()`.

## Garbage collection

The handler deletes rows whose `sessionLastSave` timestamp is older than PHP's configured session lifetime. PHP controls garbage collection through `session.gc_probability`, `session.gc_divisor`, and `session.gc_maxlifetime`.

For example:

```php
ini_set("session.gc_maxlifetime", "3600");
ini_set("session.gc_probability", "1");
ini_set("session.gc_divisor", "100");
```

For a large session table, scheduling `session_gc()` or PHP's session GC explicitly may be preferable to relying only on the request-driven PHP garbage collector.

## Development

Run the repository checks with:

```bash
composer test
```

## License

The MIT License (MIT). Please see [LICENSE](https://github.com/davidlienhard/sessionhandler/blob/master/LICENSE) for more information.
