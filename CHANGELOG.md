# Changelog

## 1.2.0 - 2026-09-11

### Added

- Added a `--phpcs` option that verifies the result of a run with the WordPress Coding Standards `WordPress.WP.I18n` sniff, accepting only the replacement text domain.
- Added support for enabling the same verification through the `phpcs` key in the `composer.json` configuration.
- Added a `test-phpcs` Composer script that runs the test fixtures with verification enabled.
- Added a Composer `suggest` entry for `wp-coding-standards/wpcs`, which is required for the new option.

### Changed

- Verification runs against the output directory when `--output` is used, and otherwise against `--dir`.
- The command now exits with the phpcs exit code when verification is enabled, so failures surface in CI.
- The command now stops with an explanatory install message when `squizlabs/php_codesniffer` or `wp-coding-standards/wpcs` is missing.

### Dependencies

- No Composer dependency changes in this release. The `require` and `require-dev` constraints are unchanged since 1.1.0, and the repository does not track a `composer.lock` file.

## 1.1.0 - 2026-09-11

### Added

- Added AST-based parsing and replacement for PHP and JavaScript source files.
- Added support for replacing translation domains in `block.json` files.
- Added output-directory support so source files can be preserved while replacements are written separately.
- Added handling and test coverage for fully qualified and namespaced translation function calls.
- Added fixtures covering escaped localized strings and custom namespaced functions.

### Changed

- Updated the command-line test workflow to use separate input and output directories.
- Documented the PHP-Parser limitation around resolving unqualified functions inside namespaces.
- This project is distributed as a Composer CLI package, so it has no WordPress plugin header or `readme.txt` stable tag to update. Composer derives the published package version from the Git tag.

### Dependencies

The Composer lockfile was introduced and now records these exact versions:

- `mck89/peast` `v1.18.0`: adds ES2026 parsing and an ES2027 parser with explicit resource management support. [Release notes](https://github.com/mck89/peast/releases/tag/v1.18.0)
- `nikic/php-parser` `v5.8.0`: fixes formatting-preserving pretty-printing and comment handling, and adjusts constant-expression evaluation and `void` parameter parsing. [Release notes](https://github.com/nikic/PHP-Parser/releases/tag/v5.8.0)
- `pronamic/wp-coding-standards` `v2.5.0`: raises the minimum supported WordPress version to 6.7 and PHP version to 8.3. [Release notes](https://github.com/pronamic/wp-coding-standards/releases/tag/v2.5.0)
- `automattic/vipwpcs` `3.0.1`: aligns VIP coding standards with updated PHP_CodeSniffer requirements and removes obsolete restricted-function checks. [Release notes](https://github.com/Automattic/VIP-Coding-Standards/releases/tag/3.0.1)
- `dealerdirect/phpcodesniffer-composer-installer` `v1.2.1`: fixes installation with `open_basedir` restrictions and includes maintenance updates. [Release notes](https://github.com/PHPCSStandards/composer-installer/releases/tag/v1.2.1)
- `phpcompatibility/php-compatibility` `9.3.5`: provides the locked PHP compatibility sniff set used by the WordPress coding standards toolchain. [Release notes](https://github.com/PHPCompatibility/PHPCompatibility/releases/tag/9.3.5)
- `phpcompatibility/phpcompatibility-paragonie` `1.3.4`: provides PHP compatibility checks for Paragonie polyfills. [Release notes](https://github.com/PHPCompatibility/PHPCompatibilityParagonie/releases/tag/1.3.4)
- `phpcompatibility/phpcompatibility-wp` `2.1.8`: maintenance release with schema tags and general housekeeping for WordPress compatibility checks. [Release notes](https://github.com/PHPCompatibility/PHPCompatibilityWP/releases/tag/2.1.8)
- `phpcsstandards/phpcsextra` `1.5.0`: adds attribute, exit/die, and first-class-callable sniffs and raises minimum PHPCS and PHPCSUtils requirements. [Release notes](https://github.com/PHPCSStandards/PHPCSExtra/releases/tag/1.5.0)
- `phpcsstandards/phpcsutils` `1.2.2`: adds PHPCS back-compatibility for newer token behavior and improves defensive parsing utilities. [Release notes](https://github.com/PHPCSStandards/PHPCSUtils/releases/tag/1.2.2)
- `sirbrillig/phpcs-variable-analysis` `v2.13.0`: updates compatibility for PHP_CodeSniffer 4.0. [Release notes](https://github.com/sirbrillig/phpcs-variable-analysis/releases/tag/v2.13.0)
- `squizlabs/php_codesniffer` `3.13.5`: adds PHP 8.5 runtime compatibility and fixes tokenizer issues and deprecation warnings. [Release notes](https://github.com/PHPCSStandards/PHP_CodeSniffer/releases/tag/3.13.5)
- `wp-coding-standards/wpcs` `3.3.0`: adds modern PHP and WordPress compatibility improvements, including PHP 8.5 test coverage and updated sniff behavior. [Release notes](https://github.com/WordPress/WordPress-Coding-Standards/releases/tag/3.3.0)

The npm dependency `@wordpress/i18n` is locked at `6.28.0` in `package-lock.json`. [Package release](https://github.com/WordPress/gutenberg/releases/tag/@wordpress%2Fi18n%406.28.0)
