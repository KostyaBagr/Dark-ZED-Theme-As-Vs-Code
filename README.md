# Dark ZED theme, closer to VS Code

Ayu Mirage, darker and a bit colder, with the file tree and the terminal laid out the way they sit in VS Code. Vim stays on. The usual VS Code keymap stays on too.

## File tree

On stock Ayu Mirage the filenames are a washed-out gray, and the project root turns bright green as soon as git sees an untracked file. The override raises the text so names are readable, and paints that green in the same blue-gray as the rest of the tree.

![Editor, file tree and terminal](imgs/editor.png)

The terminal stops at the file tree instead of sliding underneath it. The tree keeps the full height of the window.

## File search and terminal tabs

`Ctrl+;` opens search by filename. `Ctrl+Shift+;` opens another terminal tab. Zed records the second chord as `ctrl-:` , because Shift and `;` produce a colon. Binding `ctrl-shift-;` does nothing.

![File search over two terminal tabs](imgs/file-search.png)

## Shortcuts

| Keys | What it does |
| --- | --- |
| `Ctrl+;` | Search files by name |
| `Ctrl+Shift+;` | New terminal tab |
| `Ctrl+\`` | Show or hide the terminal panel |
| `Space Space w` | Put jump labels on words |
| `Space Space s` | Jump forward to the next two characters |
| `Space Space S` | Same jump, backwards |

`Ctrl+P`, `Ctrl+Shift+P`, `Ctrl+B` and the other VS Code keys still work. The base keymap was not replaced.

`Space Space` is the old vim leader, which was Space. Zed has no EasyMotion plugin. `w` is the built-in labeled jump. `s` and `S` are sneak, a two-character search. A plain `s` in normal mode still substitutes one character.

## Python

Saving a Python file runs Ruff: format, sort imports, and apply the fixes Ruff can do by itself. Line length is whatever the project sets in `pyproject.toml`. Autosave is on, after one second, so Ruff runs on that save too.

## Editor bits carried over from VS Code

- No minimap.
- Tabs stay pinned. Opening a file does not replace the current tab.
- No icons on editor tabs.
- Cursor is a bar. The terminal cursor blinks.
- Rulers at columns 99 and 120.
- `*.tmpl` is treated as HTML.
- Autosave after one second.
- UI font 16, editor font 13.

## Install

`settings.json` and `keymap.json` in this repo are the pieces that matter. Merge them into `~/.config/zed/`, do not drop them on top of a settings file you already use.

The theme override is keyed to `Ayu Mirage`. If the dark theme name in your settings is different, the colors will not apply.
