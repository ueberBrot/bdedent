# dedent

A Blood library that removes the indentation that all lines of a text share. It can also add indentation to each line.

In `"""` literals, Blood already removes the indentation of the closing `"""` at compile time, so use this library for text that your program builds or reads at run time.

## Install

```sh
blood pkg add github:ueberBrot/blood-dedent@v0.1.0 --name dedent
```

The library needs no capabilities and has no dependencies. It is tested with Blood 0.0.26 on macOS and Linux. Windows is untested.

## Example

This is [`examples/basic_tests.blood`](examples/basic_tests.blood). It moves a code block from eight spaces to one tab.

```blood
namespace examples.basic

test "move a code block to another indentation" {
    let found = "        if ready {\n            start()\n        }\n"
    let code = dedent.strip(found)
    assert code == "if ready {\n    start()\n}\n"
    assert dedent.indent(code, "\t") == "\tif ready {\n\t    start()\n\t}\n"
}
```

## Behavior

Indentation is the run of spaces and tabs at the start of a line. A line is blank if it contains only spaces and tabs, or nothing. All other characters are text, including a non-breaking space or a form feed.

A line ends with `\n` or `\r\n`. Both functions keep each line ending as it is, and they do not add or remove a final one. A `\r` without a `\n` after it is text.

```blood
pub fn strip(text: str) -> str
```

- The shared indentation is the longest run of spaces and tabs that every line starts with. Blank lines do not count.
- A tab and a space are different characters. If one line starts with a tab and another with a space, the lines share nothing and the text stays the same. If the lines start with the same mix, `strip` removes that mix.
- A blank line loses only the part of the shared indentation that it starts with. Whitespace after that part stays.
- If all lines are blank, the text stays the same.
- The first line gets no special treatment. If it has text and no indentation, nothing is removed.

```blood
pub fn indent(text: str, prefix: str) -> str
```

- Each line that is not empty gets `prefix` at its start. A blank line that contains spaces or tabs gets it too. An empty line does not.
- The prefix can be any text, such as four spaces, a tab or `> `.
- `strip` undoes `indent` if the prefix contains only spaces and tabs, and the text has no shared indentation. The text must also have at least one line that is not blank.

## License

[ISC](LICENSE)
