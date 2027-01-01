# Changelog

All notable changes to `libretto` are documented in this file.

## [Unreleased]

- Added GitHub Pages Fine Bookbinding site (`index.html`), looping demo video (`site/demo.mp4`), social/banner graphics, and agent skill (`skills/libretto/SKILL.md`).
- Added `AGENTS.md`, `SECURITY.md`, and `CHANGELOG.md`.

## [0.1.0]

- Pure-Blood EPUB 2.0 (`package.opf` + `toc.ncx`) and EPUB 3.0 (`content.opf` + `nav.xhtml`) builder over Blood's official `zip` package.
- Compliant first-entry `mimetype` (`zip.Method.Stored`, `application/epub+zip`), `META-INF/container.xml`, CSS, cover JPEG, and embedded assets.
- Deterministic RFC 4122 UUID v5 (`uuid5_url`), XML escaping (`xml_escape`), structural validator (`validate_epub`), and `markdown_to_epub`.
