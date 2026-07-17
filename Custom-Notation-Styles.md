A new notation style derived from the currently selected style
can be created with the command
```lilypond
\ekmUserStyle USERSTYLE #'(
  (ALTERATION ELEMENT ...)
  ...
)
```

USERSTYLE is a freely chosen style name.
If it is an empty string `""`, the name of the currently selected style
extended with the suffix `"-user"` is taken.

ALTERATION is a rational number,
an [alteration name](Languages-and-Note-names#alteration-names),
or the name of a [special symbol](Special-Symbols).

For each specified alteration, a new accidental symbol is defined
which is the composition of the ELEMENTs.
For all other alterations where the previous accidental symbol
of ALTERATION appears likewise (usually combined with other symbols),
it is also replaced with the new one.
Therefore, the order of alterations in the definition list can be
significant, in particular, when a replaced accidental symbol
is again defined but for another alteration.
See the example [Diatonic](Examples#diatonic).

ELEMENT is one of the following:

- a code point (integer), e.g. `#xE47B` for Wilson plus
- a character literal, e.g. `#\b` for flat
- a string, e.g. `"bb"` for double-flat
- markup, e.g. `,(markup #:semisharp)`

Two or more elements are juxtaposed with a padding of 0.12 staff units,
but no extra space is inserted between the characters of a string.
Note that in a SMuFL compliant font,
accidental glyphs usually have a zero side-bearing.
This also applies to the Basic Latin (ASCII) characters in the
[Ekmelos](https://github.com/tr-igem/ekmelos) font, so that
`"bb"` is drawn without a padding, but `#\b #\b` with a padding.
See the example [HEWM](Examples#hewm).
