# Contributing

Thank you for considering contributing to this project! Every contribution is welcome and helps improve the quality of the project. To ensure a smooth process and maintain high code quality, please follow the steps below.

## Requirements

- PHP ~8.2.0 || ~8.3.0 || ~8.4.0 || ~8.5.0 || ~8.6.0
- Composer >= 2.0

## Preparation

```bash
# Clone repository
git clone https://github.com/konradmichalik/php-cs-fixer-preset.git
cd php-cs-fixer-preset

# Install dependencies
composer install
```

## Run linters

```bash
# All linters
composer lint

# Specific linters
composer lint:composer
composer lint:editorconfig
composer lint:php

# Fix all issues
composer fix

# Fix specific issues
composer fix:composer
composer fix:editorconfig
composer fix:php
```

## Run static code analysis

```bash
composer sca
```

## Run migrations

```bash
# Rector, dry run first
composer migration:rector -- --dry-run
composer migration
```

## Run tests

```bash
# Run the test suite
composer test

# Run with line coverage (requires Xdebug or PCOV)
composer test:coverage
```

On a freshly scaffolded package `src/` is still empty, so `composer test` fails until the first test exists.

## Submit a pull request

After completing your work, **open a pull request** and provide a description of your changes. Ideally, your PR should reference an issue that explains the problem you are addressing.

All mentioned code quality tools will run automatically on every pull request. For more details, see the relevant [workflows][1].

When behaviour changes, update the affected documentation in the same pull request.

[1]: .github/workflows
