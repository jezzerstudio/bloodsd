# bloodsd

A tiny [sd](https://github.com/chmln/sd) clone written in [Blood](https://blood-lang.org/),
the pre-alpha systems language. Built on 2026-12-30 against **Blood
0.0.28**. Blood is early pre-alpha with no backward compatibility, so
expect this code to need changes as the language moves.

## Usage

```
bloodsd [OPTIONS] FIND REPLACE [FILE...]
  -F, --fixed   FIND is a fixed literal string, not a regex
  -i            ignore case
  --in-place    rewrite FILEs in place (default for files: print a
                -/+ preview of changed lines, change nothing)
  -h, --help    this help
  -V, --version version
```

```sh
echo 'hello 123' | bloodsd '[0-9]+' '[$0]'   # hello [123]
bloodsd -iF hello hi notes.txt               # preview only
bloodsd --in-place 'foo' 'bar' src/*.txt     # actually rewrite
```

With no FILE, reads stdin and writes the result to stdout. With FILEs
and no `--in-place`, prints a simple per-line preview (`- old` /
`+ new`) and changes nothing. `--in-place` rewrites atomically and
reports the replacement count per file on stderr.

## Pattern syntax — honest subset

Hand-rolled matcher (Blood's std has no regex module as of 0.0.28):
`.` `*` `+` `?` `[class]` `[^class]` `\d` `\w` `\s` and line anchors
`^` `$`. In regex mode the replacement supports `$0` (whole match) and
`$$` (literal dollar). Matching is byte-oriented and line-anchored;
`.` does not match newline.

## Limits

- No capture groups (so no `$1`), alternation, `{m,n}`, or
  backreferences.
- Note the flag difference from real sd: here `-i` is ignore-case and
  in-place is spelled `--in-place` only.
- Whole file is read into memory; binary files are processed as bytes
  (preview output may be unreadable for them).

## Build

```sh
blood check && blood test && blood build   # produces ./bloodsd
```

MIT licensed; see `LICENSE`.
