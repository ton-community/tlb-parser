# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/).

## [0.2.2] - 2026-12-02

### Fixed

- Parse parenthesized arithmetic on the right of multiplication, including type arguments such as `Small (2 * (m + 1))`.

## [0.2.1] - 2026-11-25

This is the first npm release since 0.1.5 and includes the changes listed under 0.2.0.

### Chore

- Automate npm publishing and GitHub releases

## [0.2.0] - 2026-01-09

### Fixed

- Fix tl-b grammar to support case from block.tlb and boc.tlb
- Fix tl-b grammar to support math expressions [issues #121](https://github.com/ton-community/tlb-parser/issues/121)
- Fix tl-b grammar use a Nat field in an expression [issues #120](https://github.com/ton-community/tlb-parser/issues/120)
- Fix tl-b grammar can use ref in expression
- Fix tl-b grammar constructor name may contain a comma

### Chore

- Upgrade ohm-js to v17.3.0
- Upgrade develop dependencies

## [0.1.5] - 2025-08-25

### Fixed

- Fix tl-b grammar to support Nat as reference

## [0.1.4] - 2025-03-28

### Chore

- Upgrade dependencies

### Fixed

- Fix tl-b grammar to support hex with underscore at end
