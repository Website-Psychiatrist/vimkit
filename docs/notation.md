# Key notation

Keys are lowercase, space separated chords. A sequence is several chords: `g g`.

| Written | Means |
|---|---|
| `j` | the key j |
| `shift+g` | Shift and g (a capital G) |
| `ctrl+d` | Control and d |
| `enter`, `escape`, `space`, `tab` | named keys |
| `arrowleft` | the left arrow |
| `?`, `/`, `[`, `3` | the character |

Letter case is not significant in the schema (`J` equals `j`); use `shift+` for shifted letters. Each implementation translates this notation to its own library's names.

Terminals cannot report every chord: `ctrl+i` arrives as tab, `ctrl+m` as enter. A terminal implementation should warn about such keys.
