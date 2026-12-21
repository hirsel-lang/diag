# Third-Party Notices

This package incorporates design patterns, test fixtures, and data derived from the following third-party projects:

## codespan-reporting

Diagnostic layout algorithms and golden test fixtures are adapted from
[codespan-reporting](https://github.com/brendanzab/codespan), licensed under the
Apache License, Version 2.0. `laws/codespan_snapshot_rows.hirsel` holds the 92
`codespan-reporting/tests/snapshots/term__*.snap` bodies verbatim and
`laws/codespan_snapshots.hirsel` ports their inputs from `tests/term.rs`, both at
revision b56329354ce0ecbe4afe7c85f7b76417678a5ef8.

Copyright 2018-2026 Brendan Zabarauskas and contributors.
Licensed under the Apache License, Version 2.0 (http://www.apache.org/licenses/LICENSE-2.0).

## Unicode Character Database (East Asian Width)

The display-width table in `width.hirsel` is generated from Unicode 18.0.0
`EastAsianWidth.txt` (matching Hirsel's `std` Unicode version) and is subject
to the Unicode License v3 (https://www.unicode.org/license.txt).
