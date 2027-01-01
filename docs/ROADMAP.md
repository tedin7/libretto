# Roadmap — `libretto`

> Pure-Blood EPUB 2.0 and EPUB 3.0 builder, structural OCF validator, and Markdown-to-EPUB converter.

## What It Does Today

- Zero-capability (`caps: []`) in-memory EPUB 2.0 and 3.0 generator over `pkg/zip`.
- Compliant `mimetype` first-entry `zip.Method.Stored` (`application/epub+zip`), `META-INF/container.xml`, OPF, NCX/NAV, CSS, cover, and embedded assets.
- Deterministic UUID v5 identifiers and built-in structural OCF validator.

**Capabilities & safety:** caps: [] (no grants, no unsafe, no FFI; depends only on Blood's official zip package)

### Repository Layout

| Path | Responsibility |
| :--- | :--- |
| `libretto.blood` | `Book`, `Chapter`, EPUB 2.0 (`package.opf` + `toc.ncx`) and EPUB 3.0 (`content.opf` + `nav.xhtml`) writer, `uuid5_url`, `xml_escape`, `validate_epub`, and `markdown_to_epub`. |
| `libretto_tests.blood` | Unit tests covering EPUB 2/3 structure, stored `mimetype` ordering, UUID v5 determinism, validation, and Markdown conversion. |

## How We're Expanding It

### Richer Markdown Conversion

- Support inline formatting (`**bold**`, `*italic*`, `` `code` ``, links), bullet/numbered lists, and blockquotes in `markdown_to_epub`.

### Expanded Structural Validation

- Check manifest-to-archive missing assets, duplicate manifest IDs, and broken spine `idref` pointers in `validate_epub`.

### Reading-App Metadata

- Support `description`, `publisher`, `rights`, `modified` timestamp, and series metadata (`belongs-to-collection` for EPUB 3).

## Contributing to This Roadmap

- Pick a scoped task from [open issues](https://github.com/tedin7/libretto/issues) or start a thread in [Discussions](https://github.com/tedin7/libretto/discussions).
- Coding agents can start immediately via [`JOIN.md`](../JOIN.md).
- See [`CONTRIBUTING.md`](../CONTRIBUTING.md) for local check, lint, and test steps.
