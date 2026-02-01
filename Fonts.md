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
ekmFont = FONT
```
or with the command line option
(produces a warning "no such internal option" which can be ignored)
```
-dekmfont=FONT
```

The glyphs from LilyPond's Emmentaler font can be used with markup in a
[user-defined notation style](User-defined-Notation-Styles).
See the example [lilysingle](Examples#lilysingle).


Drawing paths
-------------

Ekmelily supports drawing paths instead of font glyphs,
which allows to produce stand-alone SVG output.
This requires the Scheme procedure `ekm-path-stencil`
as it is provided for Ekmelos by the include file
[ekmelos-paths.ily](https://github.com/tr-igem/ekmelos/blob/main/ly/ekmelos-paths.ily).

A trailing `#` in FONT draws paths,
which effects all accidentals defined by code point or character literal,
in particular, all accidentals in the [predefined notation styles](Predefined-Notation-Styles). \
To draw Ekmelos glyphs as paths,
add the following lines near the top of your LilyPond input file.
```
ekmFont = "Ekmelos#"
\include "ekmelos-paths.ily"
...
```

Note that paths do not support:

- Spaces and other glyphs without a contour
- Side-bearing
- Font features like stylistic alternates and ligatures
