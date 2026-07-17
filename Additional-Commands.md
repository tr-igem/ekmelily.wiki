## \\ekmelicOutputSuffix

```lilypond
\ekmelicOutputSuffix
```
Set the name of the selected notation style as the output filename suffix
for the current `\book` section.


## \\ekmelic-style-name

```lilypond
\ekmelic-style-name
```
Draw the name of the selected notation style as markup.


## \\ekmelic-font-name

```lilypond
\ekmelic-font-name
```
Draw the name of the selected font as markup.


## \\ekmelic-char

```lilypond
\ekmelic-char ALTERATION
```
Draw the accidental of ALTERATION
(a rational number or an [alteration name](Languages-and-Note-names#alteration-names))
according to the selected notation style as markup.

Used property:
- `font-size` (1)


## \\ekmelic-char-text

```lilypond
\ekmelic-char-text ALTERATION
```
Draw the accidental of ALTERATION
(a rational number or an [alteration name](Languages-and-Note-names#alteration-names))
according to the selected notation style as markup,
vertically aligned for use outside of staves, like in
`NoteNames`, `ChordNames`, trill spanner, figured bass, or function theory text.

If property `style` is `'chord` or `'super` a standard accidental (U+E260 - U+E266)
is replaced with the corresponding chord symbol (U+ED60 - U+ED66)
and every accidental is bottom aligned.
If [Esmuflily](https://github.com/tr-igem/esmuflily) is present
an accidental is replaced with the font specific symbol provided there.
If `style` is `'super` the superscript (small) variant of the accidental
is selected if any.
These styles are used in `ChordNames`.

Used properties:
- `font-size` (0)
- `style` ('())


## \\ekmelic-elem

```lilypond
\ekmelic-elem ELEMENT
```
Draw ELEMENT with the selected [font](Fonts) as markup.
ELEMENT is a code point (integer), a character literal, a string, or markup.
This command is intended to combine glyphs from the selected font
with other markup in a [custom notation style](Custom-Notation-Styles).


## \\ekm-fraction

```lilypond
\ekm-fraction ARG1 ARG2
```
Draw a fraction of ARG1 and ARG2 as markup,
with a fraction bar according to property `style`:
- The default `'()` draws a horizontal bar.
  This is a variant of LilyPond's `\fraction` but with consistent vertical alignment.
- `'slash` draws a diagonal bar.
- `'line` draws a solidus (U+002F) with horizontally stacked numbers.

This command is used by the next two commands.

Used properties:
- `font-size` (0)
- `style` ('())


## \\ekmelic-fraction

```lilypond
\ekmelic-fraction ALTERATION
```
Draw ALTERATION
(a rational number or an [alteration name](Languages-and-Note-names#alteration-names))
as markup, ignoring [enharmonical equivalence](Languages-and-Note-names#enharmonical-equivalence).
If the denominator is 1, only the numerator is drawn,
else a fraction according to property `style`,
and with `fraction-size` relative to the font size unless `style` is `'line`.

Used properties:
- `fraction-size` (0)
- `style` ('())


## \\ekmelic-fraction-small

```lilypond
\ekmelic-fraction-small ALTERATION
```
Draw ALTERATION
(a rational number or an [alteration name](Languages-and-Note-names#alteration-names))
as markup like `\ekmelic-fraction` but with a 4 steps smaller fraction size.


## \\ekmelic-table

```lilypond
\ekmelic-table NATURAL COMPOSITE ORDER
```
Draw a table of all accidentals in the selected notation style as markup,
including the natural symbol if NATURAL is true,
and all composite accidentals if COMPOSITE is true.
[Enharmonically equivalent](Languages-and-Note-names#enharmonical-equivalence)
accidentals and [special symbols](Special-Symbols) are always ignored.
The accidentals are arranged in a row with the respective alteration
placed beneath, and sorted by ascending or descending alteration
if ORDER is 1 or -1, respectively, or by absolute alteration if ORDER is 2 or -2.

Used properties:
- `font-size` (0)
- `width` (4): Horizontal extent for each accidental.
- `baseline-skip`: Distance between accidental and alteration.
