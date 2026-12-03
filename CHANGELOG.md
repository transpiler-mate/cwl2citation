<!--
Copyright 2026 Terradue

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
-->

# Changelog

All notable changes to this archetype will be documented in this file.

The format is based on Keep a Changelog, and this project adheres to Semantic Versioning for template releases.

## [Unreleased]

### Added

### Changed

### Deprecated

### Removed

### Fixed

### Security

## [0.2.0] - 2026-12-03

### Changed

- Bump the package minor version from 0.1.1 to 0.2.0.
- Require Python 3.11 or newer, remove the Python 3.10 classifier, and add the Python 3.15 classifier.
- Set the Hatch test matrix and package workflow Python matrix to Python 3.11–3.15.
- Remove the local editable `transpiler-mate-api` override from `[tool.uv.sources]`.
- Document Python version support in the README and documentation landing page with notices for version 0.2.0.

## [0.1.1] - 2026-09-28

### Changed

- Improved type annotations and internal code quality by addressing mypy, Ruff, and Bandit findings, without changing public APIs or runtime behavior.

## [0.1.0] - 2026-09-18

### Added

- Bootstrap from the Transpiler-Mate plugin project template.
- Generate CFF, BibTeX, RIS, CSL-JSON, and CSL-styled text from CWL software metadata.
- Support format selection, styles/locales, DOI and publication overrides.
- Validate CFF/CSL schemas and protect existing outputs.

[Unreleased]: https://github.com/Transpiler-Mate/cwl2citation/compare/v0.2.0...develop
[0.2.0]: https://github.com/Transpiler-Mate/cwl2citation/compare/v0.1.1...v0.2.0
[0.1.1]: https://github.com/Transpiler-Mate/cwl2citation/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/Transpiler-Mate/cwl2citation/releases/tag/v0.1.0
