# Changelog

All notable changes to `wclip` will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Fixed

- Outlook HTML: separate sections with real empty paragraphs (`<p style="margin:0">&nbsp;</p>`). The inline margins recommended before were dropped on paste, leaving no blank lines between sections.

## [0.1.0] — 2026-12-22

### Added

- Initial release. Moved from a host-specific section of the author's user-level `CLAUDE.md` into the marketplace, so every machine with `wclip` installed gets the same rules: plain text, Outlook HTML (with paragraph spacing that survives the paste), and `--ps-file` for handing scripts to RDP-only Windows hosts.
