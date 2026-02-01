
Install from folder [ly](https://github.com/tr-igem/ekmelily/blob/main/ly)
the file for the desired [tuning](tunings)
as well as the main include file "ekmel-main.ily".

Add the following lines near the top of your LilyPond input file,
with `\include` for the desired [tuning](tunings).
Everything else is optional and the order of the commands after `\include` is not significant.
```
ekmFont = FONT
\include "ekmel..."
\ekmStyle STYLE
\ekmUserStyle USERSTYLE #'((ALTERATION ELEMENT ...) ...)
\language "LANGUAGE"
```


Ekmelily + Esmuflily
--------------------

See [Esmuflily](https://github.com/tr-igem/esmuflily)
for the support of other [SMuFL](http://www.smufl.org "Standard Music Font Layout")
music symbols (clefs, note heads, flags, etc.)
and how to combine both, Ekmelily + Esmuflily for a full SMuFL support.


Lookup Tables
-------------

- See the [lookup tables](http://www.ekmelic-music.org/en/extra/tables.html)
  with all accidentals and note names supported by Ekmelily,
- or create the desired lookup tables with LilyPond using
  [table.ly](https://github.com/tr-igem/ekmelily/blob/main/docs/table.ly).
