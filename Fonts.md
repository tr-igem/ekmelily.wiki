Ekmelily requires a font for accidentals defined by code point,
character literal, or string.
This applies to all accidentals in the
[predefined notation styles](Predefined-Notation-Styles).
Each of them is a [SMuFL](http://www.smufl.org "Standard Music Font Layout") recommended character
or [Ekmelos](https://github.com/tr-igem/ekmelos) specific optional glyph
(starting at code point U+F600).

Ekmelily uses Ekmelos by default.
Another font can be selected, either with the variable preceding the include file
```
ekmFont = "FONT"
```
or with the command line option
(produces a warning "no such internal option" which can be ignored)
```
-dekmfont=FONT
```

Note that both, Ekmelily and [Esmuflily](https://github.com/tr-igem/esmuflily)
select a font that way.
A separate font for accidentals only can be specified
with the `font-name` property.
```
\override Accidental.font-name = #"FONT"
```

The glyphs from LilyPond's Emmentaler font can be used with markup in a
[custom notation style](Custom-Notation-Styles).
See the example [lilysingle](Examples#lilysingle).


Drawing paths
-------------

Ekmelily supports drawing paths instead of font glyphs,
which allows to produce stand-alone SVG output.

A trailing `#` in FONT switches to drawing paths
which effects all accidentals defined by code point or character literal,
in particular, all accidentals in the [predefined notation styles](Predefined-Notation-Styles).
It includes the file "FNAME-paths.ily" if available,
where FNAME is the font name in all lowercase.
This file must provide the Scheme procedure `ekm-path-stencil`.

Such a file can be generated with
[pathtable.py](https://github.com/tr-igem/ekmelos/blob/main/scripts/pathtable.py).
See [ekmelos-paths.ily](https://github.com/tr-igem/ekmelos/blob/main/ly/ekmelos-paths.ily).
for the Ekmelos font.

Note that paths do not support:

- Spaces and other glyphs without a contour.
- Font features like stylistic alternates and ligatures.
- Side-bearing.
