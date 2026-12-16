# viqet

viqet validates image metadata for exposure read and reports problems in a stable, sortable format.

Exposure read checks for image metadata (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/viqet/releases) and [wiki](https://github.com/tahuq/viqet/wiki)

## Quick start

```sh
python -m viqet sample.exif
```

From code:

```python
from main import run

code = run(["--stop", "sample.exif"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Edge cases drive this project. Example one: resizing tools often drop metadata silently. Example two: EXIF orientation means stored pixels may be rotated relative to display.

## Setup

```sh
pip install git+https://github.com/tahuq/viqet
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- GPS coordinates in EXIF are rationals in degrees, minutes and seconds.
- EXIF date-times have no time zone unless the offset tags are present.
- XMP and IPTC can hold conflicting values for the same field.
- Metadata can leak location and device details when images are shared.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N tags |

## Not supported

No automatic repair of broken tags; they are listed instead.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Large inputs?**
It reads tags incrementally, so memory use stays low.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Resizing tools often drop metadata silently. EXIF orientation means stored pixels may be rotated relative to display. GPS coordinates in EXIF are rationals in degrees, minutes and seconds. EXIF date-times have no time zone unless the offset tags are present. XMP and IPTC can hold conflicting values for the same field. Metadata can leak location and device details when images are shared.

## Example run

```
[OK] viqet tag=1 resizing tools often drop metadata silently
[OK] viqet tag=2 EXIF orientation means stored pixels may be rotated relative
[WARN] viqet tag=3 GPS coordinates in EXIF are rationals in degrees, minutes an
[FIXABLE] viqet tag=4 EXIF date-times have no time zone unless the offset tags are
[OK] viqet tag=5 XMP and IPTC can hold conflicting values for the same field
[FIXABLE] viqet tag=6 metadata can leak location and device details when images ar
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Everything is a command-line option. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

viqet only handles exposure read for image metadata. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
