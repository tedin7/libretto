# libretto

[![BloodPkg](https://bloodpkg.org/badge/tedin7/libretto.svg)](https://bloodpkg.org/pkg/tedin7/libretto/)

[![CI](https://github.com/tedin7/libretto/actions/workflows/ci.yml/badge.svg)](https://github.com/tedin7/libretto/actions/workflows/ci.yml) &nbsp; [Roadmap](docs/ROADMAP.md) · [Join with an agent](JOIN.md) · [Contributing](CONTRIBUTING.md) · [llms.txt](llms.txt)

Pure-Blood EPUB 2.0 and EPUB 3.0 builder, inspector, and Markdown-to-EPUB converter.

An independent project, not part of Blood. Built with AI assistance.

## Features

- **Zero capabilities (`caps: []`)**, zero `unsafe`, zero FFI.
- Builds spec-compliant EPUB 2.0 (`package.opf` + `toc.ncx`) and EPUB 3.0 (`content.opf` + `nav.xhtml`) archives directly in memory over Blood's official `zip` package.
- Writes `mimetype` as the first archive entry with `zip.Method.Stored` (`application/epub+zip`), followed by `META-INF/container.xml`, OPF metadata/manifest/spine, navigation document, optional CSS, XHTML chapters, cover image, and arbitrary embedded assets.
- Deterministic RFC 4122 UUID v5 (`uuid5_url`) and XML escaping (`xml_escape`).
- Built-in structural validator (`validate_epub`) and Markdown-to-EPUB helper (`markdown_to_epub`).

## Capabilities and Grants

- `caps`: `[]` (none required)
- `grants`: none required

## Installation

```sh
blood pkg add github:tedin7/libretto@v0.1.0
```

## Quickstart

```blood
let book = libretto.Book.new("My Book")
book.set_creator("Author Name")
book.set_language("en")
book.add_chapter(libretto.Chapter {
    id: "ch1",
    href: "ch1.xhtml",
    title: "Chapter 1",
    xhtml: "<?xml version=\"1.0\"?><html xmlns=\"http://www.w3.org/1999/xhtml\"><body><h1>Chapter 1</h1><p>Hello!</p></body></html>",
    in_toc: true,
})
let epub_bytes = book.to_epub_bytes()?
```

## Limits

- In-memory builder and structural OCF validator; does not run full EPUBCheck XML schema validation or render/reflow EPUB pages.
- `markdown_to_epub` supports headings (`#`–`######`), paragraphs, and fenced code blocks.

## License

MIT
