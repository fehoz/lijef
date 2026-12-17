# lijef

This repository holds lijef, a dependency-free TypeScript helper that makes alt report on Markdown files predictable.

lijef: compact md utility for alt report (typescript)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about alt report
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/lijef/releases) and [wiki](https://github.com/fehoz/lijef/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: heading anchors differ between renderers when titles contain punctuation or emoji, and HTML blocks inside Markdown switch the parser into a different mode.

## Usage

```sh
npx lijef input.md
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.md"]);
console.log(status);
```

Exit status is 0 when every file passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Setext headings (underlined with === or ---) are easy to miss with a regex.
- Fenced code blocks can use backticks or tildes, and the fence length matters.
- Trailing double spaces create hard line breaks that editors often strip.
- CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases.

## Install

```sh
npm install github:fehoz/lijef
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N files |
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Heading anchors differ between renderers when titles contain punctuation or emoji. HTML blocks inside Markdown switch the parser into a different mode. Setext headings (underlined with === or ---) are easy to miss with a regex. Fenced code blocks can use backticks or tildes, and the fence length matters. Trailing double spaces create hard line breaks that editors often strip. CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases.

## Example report

```
lijef: file 1: ok - heading anchors differ between renderers when titles contain
lijef: file 2: fix - HTML blocks inside Markdown switch the parser into a differe
lijef: file 3: warn - setext headings (underlined with === or ---) are easy to mis
lijef: file 4: fix - fenced code blocks can use backticks or tildes, and the fenc
lijef: file 5: ok - trailing double spaces create hard line breaks that editors 
lijef: file 6: fix - CommonMark and GitHub Flavored Markdown disagree on some lis
lijef: file 7: fix - heading anchors differ between renderers when titles contain
lijef: file 8: warn - HTML blocks inside Markdown switch the parser into a differe
lijef: file 9: warn - setext headings (underlined with === or ---) are easy to mis
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
