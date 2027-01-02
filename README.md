# Hirsel diag

`hirsel.ai/diag@1` is a pure, deterministic, zero-authority source diagnostic
rendering library for Hirsel tools, compilers, linters, and CLIs. It depends
only on toolchain `std@1` and `hirsel.ai/term@1`.

## Features

- **SourceMap & LineIndex (`source.hirsel`)**: O(log N) byte-offset to 1-based
  `(line, col)` mapping with LF (`\n`), CRLF (`\r\n`), and bare CR (`\r`)
  support, EOF and zero-length spans, empty files, multi-byte UTF-8 scalar
  columns, and panic-free clamping on out-of-bounds or non-UTF-8-boundary byte
  offsets.
- **Display Width & Sanitization (`width.hirsel`)**: Unicode 18.0.0 East Asian
  Width table matching `std`, tab-stop expansion, and optional terminal control
  / bidirectional-override sanitization.
- **Diagnostic Model (`model.hirsel`)**: `Severity` (`Bug`, `Error`, `Warning`,
  `Note`, `Help`), optional code, headline message, `Label` (`Primary` /
  `Secondary`), `notes`, `help`, and structured `Suggestion`s with
  `Applicability` and `apply_suggestion`.
- **Renderers (`render.hirsel`, `style.hirsel`, `json.hirsel`)**:
  - **Rich text** (Unicode box-drawing or pure ASCII): single-line spans,
    overlapping/adjacent labels with hanging pointers, multi-line vertical
    gutters, configurable context lines, skipped-line breaks, right-aligned
    line numbers, notes, help hints, and inline suggestion previews.
  - **ANSI styling**: pure SGR styling controlled explicitly by `ColorChoice`
    (`Never | Always`) and `Styles` with zero IO authority.
  - **Compact & Medium**: `file:line:col: severity[code]: message` (plus
    optional notes/help).
  - **Structured JSON**: deterministic compact or pretty JSON (`render_json`,
    `render_all_json`) with resolved 1-based line/column spans, labels, notes,
    help, and suggestions.

## Quick Example

```hirsel
let files = diag.source_map_single("calc.hirsel", "let a = 1\nlet b = a + \"x\"\n")
let d = diag.with_suggestion(
    diag.with_help(
        diag.with_note(
            diag.with_labels(
                diag.with_code(diag.error("mismatched types"), "E0001"),
                [
                    diag.primary(0, 22, 25, "expected `u64`, found `String`"),
                    diag.secondary(0, 8, 9, "`a` has type `u64`"),
                ],
            ),
            "expected type `u64`\n   found type `String`",
        ),
        "use an integer literal",
    ),
    diag.suggestion_with_applicability(0, 22, 25, "0", "replace with `0`", diag.MachineApplicable),
)

let text = diag.render_plain(files, d)
let colored = diag.render_ansi(files, d)
let compact = diag.render_short(files, d)
let json = diag.render_json(files, d, false)
```

## Verification

```sh
hirsel fmt --check .
hirsel check .
hirsel test . --all --rerun
hirsel pack .
```

All exports are pure (`authority: []`, `grants: []`).
