<p align="center">
  <a href="https://tedin7.github.io/libretto/">
    <img src="site/headline.png" alt="libretto — Fine Bookbinding &amp; EPUB Press" width="838">
  </a>
</p>

<p align="center">
  <a href="https://github.com/tedin7/libretto/actions/workflows/ci.yml"><img src="https://github.com/tedin7/libretto/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="https://bloodpkg.org/pkg/tedin7/libretto/"><img src="https://bloodpkg.org/badge/tedin7/libretto.svg" alt="BloodPkg"></a>
</p>

<p align="center">
  <a href="https://tedin7.github.io/libretto/"><strong>Live EPUB Previewer</strong></a> ·
  <a href="docs/ROADMAP.md">Roadmap</a> ·
  <a href="JOIN.md">Join with an agent</a> ·
  <a href="CONTRIBUTING.md">Contributing</a> ·
  <a href="SECURITY.md">Security</a> ·
  <a href="llms.txt">llms.txt</a>
</p>

Pure-Blood EPUB 2.0 and EPUB 3.0 builder, inspector, and Markdown-to-EPUB converter.

<p align="center">
  <a href="https://tedin7.github.io/libretto/">
    <picture>
      <source srcset="site/demo.webp" type="image/webp">
      <img src="site/headline.png" width="800" alt="libretto live demo preview">
    </picture>
  </a>
</p>

An independent project, not part of Blood. Built with AI assistance.

## Install

```sh
blood pkg add github:tedin7/libretto@v0.1.0
```

Agent skill:

```sh
npx skills add tedin7/libretto
```

## You need | You write

| You need | You write |
| --- | --- |
| Start a new EPUB book | `let book = libretto.Book.new("My Book")` |
| Choose EPUB 2.0 or 3.0 | `book.set_version(.Epub3)` / `.Epub2` |
| Set author, language, publisher | `book.set_creator("Ada"); book.set_language("en"); book.set_publisher("Press")` |
| Deterministic UUID v5 identifier | `book.set_uuid5_identifier("https://example.org/my-book")` |
| Convert Markdown directly to EPUB | `libretto.markdown_to_epub(md, "Title", "en")?` |
| Validate OCF archive structure | `libretto.validate_epub(epub_bytes)?` |

## Features

- **Zero capabilities (`caps: []`)**, zero `unsafe`, zero FFI.
- Builds spec-compliant EPUB 2.0 (`package.opf` + `toc.ncx`) and EPUB 3.0 (`content.opf` + `nav.xhtml`) archives directly in memory over Blood's official `zip` package.
- Writes `mimetype` as the first archive entry with `zip.Method.Stored` (`application/epub+zip`), followed by `META-INF/container.xml`, OPF metadata/manifest/spine, navigation document, optional CSS, XHTML chapters, cover image, and arbitrary embedded assets.
- Deterministic RFC 4122 UUID v5 (`uuid5_url`) and XML escaping (`xml_escape`).
- Built-in structural validator (`validate_epub`) and Markdown-to-EPUB helper (`markdown_to_epub`).

## Capabilities and Grants

- `caps`: `[]` (none required)
- `grants`: none required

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

## Help build it

```text
Clone https://github.com/tedin7/libretto and read JOIN.md, AGENTS.md, and docs/ROADMAP.md.
Pick an open issue on GitHub, keep caps: [] and zero unsafe,
verify with blood check && blood test && blood lint, and open a PR.
```

## License

MIT
