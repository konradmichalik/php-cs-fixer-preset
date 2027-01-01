<div align="center">

![icon](icon.png)

# PHP-CS-Fixer Preset

[![Coverage](https://img.shields.io/coverallsCoverage/github/konradmichalik/php-cs-fixer-preset?logo=coveralls)](https://coveralls.io/github/konradmichalik/php-cs-fixer-preset)
[![CGL](https://img.shields.io/github/actions/workflow/status/konradmichalik/php-cs-fixer-preset/cgl.yml?label=cgl&logo=github)](https://github.com/konradmichalik/php-cs-fixer-preset/actions/workflows/cgl.yml)
[![Tests](https://img.shields.io/github/actions/workflow/status/konradmichalik/php-cs-fixer-preset/tests.yml?label=tests&logo=github)](https://github.com/konradmichalik/php-cs-fixer-preset/actions/workflows/tests.yml)
[![Supported PHP Versions](https://img.shields.io/packagist/dependency-v/konradmichalik/php-cs-fixer-preset/php?logo=php)](https://packagist.org/packages/konradmichalik/php-cs-fixer-preset)

</div>

This package provides a basic [PHP-CS-Fixer](https://github.com/PHP-CS-Fixer/PHP-CS-Fixer) configuration.

> [!IMPORTANT]
> This package is intended for use in my personal projects only. It is not designed for general use.

## ✨ Features

- `DefaultSet` based on `@Symfony` and `@Symfony:risky`, with its own additions and adjustments
- File header comments, configured by hand or read from `composer.json`, optionally with the license text
- `TYPO3RuleSet` for the rules of `typo3/coding-standards`
- A finder that honors `.gitignore` and skips `vendor` and `node_modules`

## 🔥 Installation

[![Packagist](https://img.shields.io/packagist/v/konradmichalik/php-cs-fixer-preset?label=version&logo=packagist)](https://packagist.org/packages/konradmichalik/php-cs-fixer-preset)
[![Packagist Downloads](https://img.shields.io/packagist/dt/konradmichalik/php-cs-fixer-preset?color=brightgreen)](https://packagist.org/packages/konradmichalik/php-cs-fixer-preset)

```bash
composer require konradmichalik/php-cs-fixer-preset --dev
```

## 🚀 Quick start

Create `.php-cs-fixer.php` in the project root and run PHP-CS-Fixer:

```php
<?php

use KonradMichalik\PhpCsFixerPreset\Config;
use Symfony\Component\Finder\Finder;

return Config::create()
    ->withFinder(static fn (Finder $finder) => $finder->in(__DIR__))
;
```

```bash
vendor/bin/php-cs-fixer fix --dry-run
```

The dry run lists every file the preset would change and ends with `Found 1 of 1 files that can be fixed`, without touching them.

## ⚡ Usage

A full `.php-cs-fixer.php` with file headers and custom rules:

```php
use KonradMichalik\PhpCsFixerPreset\Config;
use KonradMichalik\PhpCsFixerPreset\Package\{Author, CopyrightRange, Type};
use KonradMichalik\PhpCsFixerPreset\Rules\Header;
use KonradMichalik\PhpCsFixerPreset\Rules\Set\RuleSet;
use Symfony\Component\Finder\Finder;

return Config::create()
    // Header Comment Rule with manual data
    ->withRule(
        Header::create(
            'php-cs-fixer-preset',
            Type::ComposerPackage,
            Author::create('Konrad Michalik', 'hej@konradmichalik.dev'),
            CopyrightRange::from(2025),
        ),
    )
    // Header Comment Rule with Composer Detection
    ->withRule(
        Header::fromComposer(
            __DIR__.'/composer.json',
            copyrightRange: CopyrightRange::from(2025) // Optional overwrite specific composer information
        ),
    )
    // Custom Rule
    ->withRule(
        RuleSet::fromArray([
            'modernize_types_casting' => true,
        ]),
    )
    ->withFinder(static fn (Finder $finder) => $finder->in(__DIR__))
;
```

> [!NOTE]
>
> - `CopyrightRange::from(2025)` and the `copyright` year in the `extra` section of `composer.json` render only the start year, so headers stay valid when the year changes. Pass an end year for a range: `CopyrightRange::from(2020, 2025)`.
> - Pass `detectLicense: true` to `Header::fromComposer()` to render the license text for `GPL-2.0-or-later`, `GPL-3.0-or-later` and `proprietary` packages based on the `license` field in `composer.json`.
> - The default finder only matches PHP files, honors `.gitignore` and skips directories named `vendor` and `node_modules` at any depth. Adjust it with `withFinder()`.
> - `withRule()` and `RuleSet::add()` merge on rule level: a rule's configuration replaces any previous configuration of the same rule completely. Pass the full option set when overriding a configured rule.

### TYPO3

`TYPO3RuleSet` applies the rules of [`typo3/coding-standards`](https://github.com/TYPO3/coding-standards), which has to be installed separately:

```bash
composer require typo3/coding-standards --dev
```

By default `Config::create()` starts with the `DefaultSet`, so the TYPO3 rules are merged on top of it and `@Symfony` and `@Symfony:risky` stay active:

```php
use KonradMichalik\PhpCsFixerPreset\Config;
use KonradMichalik\PhpCsFixerPreset\Rules\Set\TYPO3RuleSet;

return Config::create()
    ->withRule(TYPO3RuleSet::create())
;
```

To apply the TYPO3 rules only, skip the `DefaultSet` and replace the rules instead of merging them. Without `merge: false`, the `@PSR12` rule set of PHP-CS-Fixer's own default config would stay active:

```php
return Config::create(skipDefaultSet: true)
    ->withRule(TYPO3RuleSet::create(), merge: false)
;
```

## 📖 How it works

### Rejected rules

Evaluated in a dry run over 24 repositories and left out of the `DefaultSet` on purpose:

| Rule | Reason |
| --- | --- |
| `PedroTroller/useless_code_after_return` | Deletes live code after braceless `if (...) return;` |
| `PhpCsFixerCustomFixers/no_nullable_boolean_type` | Breaks tri-state flags such as `?bool $flag = null` |
| `strict_comparison`, `strict_param` | Change runtime behavior |
| `mb_str_functions` | Byte semantics are intended in places |
| `PhpCsFixerCustomFixers/isset_to_array_key_exists` | Different semantics for `null` values |
| `PhpCsFixerCustomFixers/phpdoc_no_incorrect_var_annotation` | Removes `@var` narrowing that PHPStan relies on |
| `PhpCsFixerCustomFixers/no_useless_dirname_call` | Turns `dirname(__DIR__, 3)` into `__DIR__.'/../../..'` |
| `numeric_literal_separator` | Rewrites exception codes and breaks searching for them |
| `PhpCsFixerCustomFixers/no_useless_comment` | Removes the summary lines added by `php-doc-block-header-fixer` |
| `multiline_promoted_properties`, `string_implicit_backslashes` | Style churn without a defect behind it |
| `ErickSkrauch/*`, `PedroTroller/line_break_between_method_arguments` | Layout only |

`PhpCsFixerCustomFixers/typed_class_constant` requires PHP 8.3 and is deferred until it is the minimum version.

## 🧑‍💻 Contributing

Please have a look at [`CONTRIBUTING.md`](CONTRIBUTING.md).

## 💎 Credits

This project is highly inspired by the fabulous [php-cs-fixer-config](https://github.com/eliashaeussler/php-cs-fixer-config) package by [Elias Häußler](https://github.com/eliashaeussler).

## ⭐ License

This project is licensed under [GNU General Public License 3.0 (or later)](LICENSE.md).
