# Conversion test fixtures

## `optional_records.xls`

An Excel 2001 BIFF8 workbook from [Calamine's test suite][calamine-fixture],
redistributed under the [MIT license](calamine-LICENSE-MIT.md). The original
Calamine fixture tests optional records (Calamine issue #581).

The `Orig Sched` sheet contains three shared-formula groups. Four cells inside the M10:M36 range store
literal values (M22:M25), not formulas. The legacy XLS
regression tests convert the file to XLSX and verify the formula text at the
actual cell addresses, for both the first cell and followers in each group.
The expected formulas were checked against a LibreOffice conversion.

[calamine-fixture]: https://github.com/tafia/calamine/blob/v0.39.0/tests/optional_records.xls
