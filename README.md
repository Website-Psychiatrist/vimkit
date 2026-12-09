# vimkit

The shared half of vimkit: a language-neutral keymap schema and conformance vectors. No code lives here.

vimkit gives an app modal, vim-style keys: modes, counts, sequences, a confirm step, a which-key panel and a help list. Each language has its own implementation. They agree because they run the same vectors.

| Repo | For |
|---|---|
| [vimkit-react](https://github.com/Website-Psychiatrist/vimkit-react) | React apps, on TanStack Hotkeys |
| [vimkit-bubbletea](https://github.com/Website-Psychiatrist/vimkit-bubbletea) | Go terminal apps, on Bubble Tea |

## What is here

- `schema/keymap.schema.json`: the data half of a keymap (modes, bindings, keys, counts, confirm). Handlers are never in the file; the app attaches them by `command` id.
- `vectors/vectors.json`: scripted runs. Each case gives a keymap, a list of key presses and the expected mode, count, pending confirm and fired commands after every press. An implementation passes when every case matches.
- `docs/notation.md`: how keys are written.

## Rules for a new implementation

1. Load the schema, reject a keymap that does not validate.
2. Run every vector. A failing vector is a bug in the implementation or an amendment to the vectors, never a skipped test.
3. Keep key matching in a library of your language; implement modes, counts, confirm and the checker on top.

## Licence

MIT.
