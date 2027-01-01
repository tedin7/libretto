# Security Policy

`libretto` is a pure-Blood, zero-capability (`caps: []`), zero-`unsafe`, zero-FFI EPUB 2.0 and EPUB 3.0 builder and structural OCF validator.

## Scope & Guarantees

- **Zero capabilities:** `package.blood` declares `caps: []` and depends only on Blood's official `zip` package.
- **XML escaping:** Metadata, titles, and Markdown text are escaped with `xml_escape` before insertion into OPF, NCX, NAV, or XHTML documents.
- **In-memory archive construction:** Operates entirely in memory without reading or writing local files.
- **Scope note:** `validate_epub` performs structural OCF checks (not full EPUBCheck XML schema validation).

## Reporting a Vulnerability

Please report security issues privately via GitHub Security Advisories at:
https://github.com/tedin7/libretto/security/advisories/new
