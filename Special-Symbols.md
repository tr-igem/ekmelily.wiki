Every notation style includes the following special symbols
which are assigned to names instead of alterations.

| Symbol | Predefined | Description |
|--------|------------|-------------|
| `default`    | Nothing | Default accidental for alterations without a defined accidental. This applies to the [universal notation styles](Universal-Notation-Styles) and to some styles for 53 and 96-EDO, or it can occur with `\transpose`.
| `leftparen`  | #xE26A  | Left parenthesis for cautionary accidentals.
| `rightparen` | #xE26B  | Right parenthesis for cautionary accidentals.

The special symbols of all [predefined styles](Predefined-Notation-Styles)
are equal to the [universal style](Universal-Notation-Styles) `void`. \
They can be [customized](Custom-Notation-Styles) like accidentals:
```lilypond
\ekmUserStyle USERSTYLE #'(
  (default ELEMENT ...)
  (leftparen ELEMENT ...)
  (rightparen ELEMENT ...)
  ...
)
```

If both, the accidental and the parentheses are defined by a single
code point, character literal, or string, the entire cautionary
accidental is drawn as a single string.
This enables the use of a ligature if one is provided by the
selected [font](Fonts).
