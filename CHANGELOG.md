# Change Log

All notable changes to the Backend Themes extension are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.1.0] - 2026-12-30
 
### Added

- Source Control graph colors (`scmGraph.*`) for every theme.

### Fixed

- Java classes and built-in types (such as TypeScript `string` and Python `str`) now use the type color instead of the keyword color.
- `new`, `typeof`, `instanceof`, C# `await` and Python `and`/`or`/`not` now use the keyword color.
- Files modified in git are shown in amber instead of the accent color.

## [1.0.1] - 2026-12-25

### Fixed

- High Contrast Light operator colors now respect the L\* >= 18 floor.
- High Contrast themes set the missing border colors and a selection foreground.

## [1.0.0] - 2026-08-16

### Added

- Initial release
- 48 themes across 8 frameworks (Django, FastAPI, Rails, Laravel, Symfony, Spring, NestJS, .NET), each in light, dark, pastel light/dark and high contrast light/dark.
- Syntax palettes keep every pair of token colours distinguishable under normal,
  protanopic and deuteranopic vision; light themes hold perceptual lightness
  floors (L\* >= 28, >= 18 for high contrast) so no colour collapses toward black.
- High contrast variants register as native `hc-light` / `hc-black` and meet
  WCAG AAA (7:1).
- Attributes follow the variable colour, avoiding a functions-vs-attributes
  collision.

[Unreleased]: https://github.com/StraightRight/backend-themes/compare/v1.1.0...HEAD
[1.1.0]: https://github.com/StraightRight/backend-themes/releases/tag/v1.1.0
[1.0.1]: https://github.com/StraightRight/backend-themes/releases/tag/v1.0.1
[1.0.0]: https://github.com/StraightRight/backend-themes/releases/tag/v1.0.0
