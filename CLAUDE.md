# CLAUDE.md — swagger-php

## Project Overview

**swagger-php** (`zircote/swagger-php`) is a PHP library that generates [Swagger 1.2](https://github.com/OAI/OpenAPI-Specification/blob/main/versions/1.2.md) API documentation from PHP docblock annotations. It uses [Doctrine Annotations](https://github.com/doctrine/annotations) to parse `@SWG\*` annotations from PHP source files and outputs a Swagger-compliant JSON specification.

- **License**: Apache 2.0
- **PHP requirement**: >= 5.3.3
- **Version**: 0.9.x
- **Authors**: Robert Allen, Bob Fanger

---

## Repository Layout

```
swagger-php/
├── bin/swagger              # CLI entry point (PHAR-compatible executable)
├── Examples/                # Working examples demonstrating annotation usage
│   ├── Facet/               # Facet search API example
│   ├── Minimal/             # Minimal API example (good starting point)
│   ├── Petstore/            # Full Petstore API example (reference implementation)
│   ├── Router/              # Router integration example
│   └── Examples.md          # Example documentation
├── library/
│   └── Swagger/             # All library source code (PSR-0, namespace Swagger\)
│       ├── Swagger.php      # Main facade — entry point for scanning and output
│       ├── Parser.php       # PHP tokenizer + Doctrine annotation extractor
│       ├── Context.php      # Metadata about where an annotation was found
│       ├── Logger.php       # Singleton logger (warnings/notices)
│       ├── Annotations/     # All @SWG\* annotation classes
│       └── Processors/      # Annotation post-processors (transform raw annotations)
├── scripts/
│   ├── compile.php          # Builds swagger.phar
│   └── package.php          # Builds PEAR distribution
├── tests/
│   ├── bootstrap.php        # PHPUnit bootstrap
│   ├── SwaggerTests/        # Test suite
│   │   └── SwaggerTest.php  # Main test class
│   └── ExamplesOutput/      # Golden JSON files for example-based tests
│       ├── Facet/
│       ├── Minimal/
│       ├── Petstore/
│       └── Router/
├── composer.json
├── phpunit.xml.dist
├── swagger.phar             # Pre-built PHAR (do not edit directly)
└── VERSION
```

---

## Architecture

### Processing Pipeline

```
new Swagger($paths)
    └─ scan($path)              # Finds all *.php files recursively
        └─ Parser->parseFile()  # Tokenizes PHP, extracts doc comments
            └─ Doctrine DocParser # Parses @SWG\* annotations into objects
                └─ Processors[] # Transform/validate/nest annotation objects
                    └─ Swagger->registry / ->models  # Final structured output
                        └─ getResourceList() / getResource()  # JSON output
```

### Key Classes

| Class | Role |
|---|---|
| `Swagger\Swagger` | Facade. Accepts paths, triggers scan, exposes `getResourceList()` and `getResource()`. |
| `Swagger\Parser` | Tokenizes PHP files with `token_get_all()`, extracts doc comments, feeds them to Doctrine's `DocParser`. |
| `Swagger\Context` | Prototypical-inheritance object carrying metadata (filename, line, class, method, property) about where an annotation was found. |
| `Swagger\Logger` | Singleton. Routes `warning()` and `notice()` to a configurable callable (default: `trigger_error`). |
| `Swagger\Annotations\AbstractAnnotation` | Base for all `@SWG\*` annotations. Handles property mapping, nested annotation routing, JSON serialization. |
| `Swagger\Processors\*` | Implements `ProcessorInterface`. Each processor refines a specific annotation type. |

### Annotation Classes (`library/Swagger/Annotations/`)

All annotation classes extend `AbstractAnnotation` and are registered under the `SWG` alias:

| Annotation | Purpose |
|---|---|
| `@SWG\Resource` | Top-level API resource declaration |
| `@SWG\Api` | A path within a resource |
| `@SWG\Operation` | An HTTP operation (GET, POST, etc.) |
| `@SWG\Parameter` | An operation parameter |
| `@SWG\Model` | A data model (DTO/entity) |
| `@SWG\Property` | A property within a model |
| `@SWG\Info` | API metadata (title, description, version) |
| `@SWG\Authorization` | Authorization scheme definition |
| `@SWG\ResponseMessage` | A response status code + message |
| `@SWG\Items` | Describes array/collection element type |
| `@SWG\Partial` | Reusable annotation fragment (referenced by ID) |
| `@SWG\Produces` / `@SWG\Consumes` | MIME type declarations |

### Processor Chain (default order)

`ResourceProcessor → ApiProcessor → ModelProcessor → PropertyProcessor → ResourceProcessor → InfoProcessor → AuthorizationProcessor → NestingProcessor`

Processors are registered via `Swagger::getDefaultProcessors()` and can be overridden with `setProcessors()` or extended with `addProcessor()`.

---

## Development Workflow

### Install Dependencies

```bash
composer install
```

### Run Tests

```bash
./vendor/bin/phpunit
# or, using the dist config directly:
phpunit
```

The test suite is in `tests/SwaggerTests/`. PHPUnit is configured by `phpunit.xml.dist`.

### Run a Specific Test Group

```bash
phpunit --group examples    # Only example comparison tests
phpunit --group cli         # Only CLI tool tests
```

### Update Golden Files

When you change output format, regenerate the expected JSON in `tests/ExamplesOutput/` by running the examples and saving output, then commit the updated golden files alongside the code change.

### Build the PHAR

```bash
php scripts/compile.php
```

This produces `swagger.phar` in the project root.

### Use the CLI Tool

```bash
# Scan a directory and write JSON to an output directory
bin/swagger /path/to/api --output /tmp/swagger-output
```

---

## Coding Conventions

### PHP Style

- **PHP 5.3 compatible** — no short array syntax `[]`, no `::class`, no traits, no closures capturing `$this`.
- **Namespaces**: All library code is under the `Swagger\` namespace (e.g., `Swagger\Annotations\Model`).
- **PSR-0 autoloading**: `Swagger\Foo\Bar` maps to `library/Swagger/Foo/Bar.php`.
- Use `array()` syntax, not `[]`.
- Doc comments on all public methods and properties.
- Apache 2.0 license header in every source file.

### Annotation Conventions

- All annotations live in `library/Swagger/Annotations/` and extend `AbstractAnnotation`.
- Every annotation class must:
  - Be decorated with `@Annotation` and `@Target({"ALL"})` in its own docblock.
  - Define `protected static $mapAnnotations = array(...)` to declare which nested annotation types map to which properties.
  - Implement `validate()` returning `bool` (log warnings for missing required fields).
  - Override `jsonSerialize()` if default property export is insufficient.
- Internal/meta properties are prefixed with `_` (e.g., `$_context`, `$_partials`). These are excluded from JSON output.

### Processor Conventions

- Implement `Swagger\Processors\ProcessorInterface`.
- Processors should be stateless — operate only on the data passed to them.
- Log via `Swagger\Logger::warning()` or `Logger::notice()` rather than throwing exceptions for recoverable issues.

### Testing Conventions

- Test class: `SwaggerTests\SwaggerTest extends \PHPUnit_Framework_TestCase` in `tests/SwaggerTests/SwaggerTest.php`.
- **Example tests** are data-driven: add a new directory under `Examples/` and matching golden JSON files under `tests/ExamplesOutput/` — the `testExample()` data provider picks them up automatically.
- Use `assertOutputEqualsJson($goldenFile, $actualJson)` for JSON comparisons; it normalizes and sorts output before diffing.
- Use `$swagger->examine($phpCode)` to test annotation parsing on inline PHP strings without touching the filesystem.
- PHPUnit version: 3.x/4.x API (`PHPUnit_Framework_TestCase`, `setExpectedException()`).

---

## Key Patterns

### Adding a New Annotation

1. Create `library/Swagger/Annotations/MyAnnotation.php` extending `AbstractAnnotation`.
2. Add `@Annotation` and `@Target({"ALL"})` to the class docblock.
3. Declare public properties for each annotation attribute.
4. Populate `static $mapAnnotations` for any nested annotations.
5. Implement `validate()`.
6. Register the alias in `library/Swagger/Parser.php` where annotation aliases are loaded (look for `AnnotationRegistry::registerAlias`).
7. Add a processor in `library/Swagger/Processors/` if post-processing is needed.
8. Add example usage to an appropriate `Examples/` subdirectory.
9. Add/update golden JSON in `tests/ExamplesOutput/` and run tests.

### Adding a New Processor

1. Create `library/Swagger/Processors/MyProcessor.php` implementing `ProcessorInterface`.
2. Add it to the default chain in `Swagger::getDefaultProcessors()`.

### Modifying JSON Output

All JSON output flows through `Swagger::jsonEncode()` and the `jsonSerialize()` method on each annotation. When modifying output structure, update the corresponding golden JSON files in `tests/ExamplesOutput/`.

---

## Important Files for Navigation

| Task | File(s) |
|---|---|
| Entry point / scanning | `library/Swagger/Swagger.php` |
| PHP tokenizing & annotation extraction | `library/Swagger/Parser.php` |
| Annotation base class | `library/Swagger/Annotations/AbstractAnnotation.php` |
| CLI tool | `bin/swagger` |
| All tests | `tests/SwaggerTests/SwaggerTest.php` |
| Golden test outputs | `tests/ExamplesOutput/` |
| Full working examples | `Examples/Petstore/` |

---

## Common Gotchas

- **Only `/** ... */` doc comments are parsed** — single-line `//` and block `/* ... */` comments are ignored. The parser emits a notice if it finds a `@SWG\` annotation in a non-doc-comment.
- **Partials** (`@SWG\Partial`) allow fragmenting annotations across files but require matching IDs. Missing partial IDs produce a warning, not an exception.
- **Model inheritance** is resolved at scan time: child models automatically inherit parent properties. Properties are merged in order (child first, then parent).
- **`$_context`** is set by the parser at annotation construction time via `Parser::$context` (a static). Don't rely on it after construction.
- **Logger is a singleton** — in tests, swap the handler to capture or suppress warnings: `Logger::getInstance()->setLog(function() {})`.
- **PHP 5.3 compat**: avoid language features introduced in PHP 5.4+ (short array syntax, traits, `callable` type hint, `JsonSerializable` interface — the project manually calls `jsonSerialize()`).
