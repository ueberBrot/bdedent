# bdedent

[![BloodPkg](https://bloodpkg.org/badge/ueberbrot/bdedent.svg)](https://bloodpkg.org/pkg/ueberbrot/bdedent/)

A Blood library that removes the indentation that all lines of a text share, or adds indentation to each line.

> [!WARNING]
> **Do not use `bdedent` in production.**
>
> It is written in [Blood](https://github.com/anomalyco/blood), a new language that is not stable yet. The API can change without notice. Nobody has reviewed the security of Blood or `bdedent`.

## Install

```sh
blood pkg add github:ueberBrot/bdedent@v0.0.2
```

You need Blood 0.0.28. The library has no dependencies and needs no capabilities. It is tested on macOS and Linux, but not on Windows.

For a `"""` literal in your code, you often do not need it: Blood removes the indentation of the closing `"""` from each line at compile time.

## Example

```blood
namespace examples.basic

test "move a code block to another indentation" {
    let found = "        if ready {\n            start()\n        }\n"
    let code = bdedent.strip(found)
    assert code == "if ready {\n    start()\n}\n"
    assert bdedent.indent(code, "\t") == "\tif ready {\n\t    start()\n\t}\n"
}
```

## Remove indentation

```blood
pub fn strip(text: str) -> str
```

- `strip` removes the longest run of spaces and tabs that every line starts with. Blank lines do not count.
- A tab and a space are different characters. If one line with text starts with a tab and another line with text starts with a space, the text stays the same.
- A blank line loses only the part of the shared indentation that it has.
- If the first line has text and no indentation, the text stays the same.

## Add indentation

```blood
pub fn indent(text: str, prefix: str) -> str
```

- `indent` adds `prefix` to each line, except to empty lines. A line of only spaces or tabs gets it too.
- The prefix can be any text, such as four spaces, a tab or `> `.

Both functions keep each line ending, `\n` or `\r\n`, as it is and add none of their own. A `\r` alone does not end a line.

## License

[ISC](LICENSE)
