---
name: libretto
description: Pure-Blood EPUB 2.0 and EPUB 3.0 builder, structural OCF validator, and Markdown-to-EPUB converter over Blood's official zip package. Writes spec-compliant Stored mimetype, META-INF/container.xml, OPF, NCX/NAV, XHTML chapters, CSS, covers, and RFC 4122 UUID v5 identifiers with caps: []. Use when packaging ebooks or validating EPUB archives in Blood.
---

# libretto

Zero-capability (`caps: []`), zero-`unsafe`, zero-FFI EPUB 2.0 / 3.0 library for Blood (depends only on official `zip`).

## Install

```sh
blood pkg add github:tedin7/libretto@v0.1.0
```

Inspect live signatures with:

```sh
blood map --sig
```

## Core API (`namespace libretto`)

| Task | Call |
| --- | --- |
| Create a book | `let book = libretto.Book.new("My Book")` |
| Select EPUB 2.0 or 3.0 | `book.set_version(.Epub3)` / `.Epub2` |
| Set metadata | `set_creator`, `set_language`, `set_subject`, `set_publisher`, `set_modified`, `set_toc_title` |
| Set identifier | `book.set_identifier(id)` or `book.set_uuid5_identifier(url)` |
| Add content & assets | `book.set_stylesheet(css)`, `book.add_chapter(ch)`, `book.add_nav_section(s)`, `book.add_asset(a)`, `book.set_cover_jpeg(bytes)` |
| Serialize EPUB archive | `book.to_epub_bytes()?` |
| Convert Markdown to EPUB | `libretto.markdown_to_epub(md, title, lang)?` |
| Validate OCF structure | `libretto.validate_epub(epub_bytes)?` |
| Helpers | `libretto.uuid5_url(name)`, `libretto.xml_escape(input)` |

### Compliance Details

- First archive entry is always `mimetype` with `zip.Method.Stored` containing `application/epub+zip`.
- `markdown_to_epub` supports headings (`#`–`######`), paragraphs, and fenced code blocks.
- `validate_epub` checks OCF archive structure (does not run full EPUBCheck XML schema validation).

## Verify Changes

```sh
blood check --all-errors
blood test
blood lint
```
