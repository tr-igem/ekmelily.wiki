Each [tuning](Tunings) provides one or more predefined notation styles,
which can be selected either with the command
```
\ekmStyle STYLE
```
or with the command line option
(produces a warning "no such internal option" which can be ignored)
```
-dekmstyle=STYLE
```
If STYLE is not supported by the respective tuning,
the default notation style is selected.

All these styles require a SMuFL compliant [font](Fonts).
All optional glyphs (starting at code point U+F600)
are private supplements of [Ekmelos](https://github.com/tr-igem/ekmelos). \
Tuning <u>N</u> denotes the default style in this tuning.

| Style | Name | Tunings |
|-------|------|---------|
| `std` | Standard | 12 <u>19</u> |
| `std` | Standard | <u>31</u> |
| `stc` | Stein / Couper | <u>24</u> |
| `stz` | Stein / Zimmermann | 24 31 |
| `stvt` | Stein / Van Blankenburg / Tartini | 24 |
| `sth` <sup><a name="b1">[1](#f1)</a></sup> | Stein / Half flat | 31 |
| `bl` <sup><a name="b2">[2](#f2)</a></sup> | Blackwood | 24 |
| `four` | Digit 4 | 24 |
| `go` | Gould | 24 <u>36</u> |
| `arabic` <sup><a name="b3">[3](#f3)</a></sup> | Arabic | 24 <u>arabic</u> |
| `helmakam` <sup><a name="b4">[4](#f4)</a></sup> | Hel Makam | arabic |
| `persian` | Persian | 24 |
| `persian` <sup><a name="b5">[5](#f5)</a></sup> | Persian | 96 |
| `aeu` <sup><a name="b6">[6](#f6)</a></sup> | Arel-Ezgi-Uzdilek | <u>53</u> |
| `aeuek` <sup><a name="b7">[7](#f7)</a></sup> | Arel-Ezgi-Uzdilek | 53 |
| `dia` <sup><a name="b8">[8](#f8)</a></sup> | Diatonic | 53 |
| `thm` | Turkish folk music | 53 |
| `arrow` | Arrow | 24 36 <u>72</u> |
| `bos` | Bosanquet commatic | 36 72 |
| `haba` | Hába | 24 |
| `haba` <sup><a name="b9">[9](#f9)</a></sup> | Hába | 36 72 |
| `wys` | Wyschnegradsky | 36 72 |
| `fern` | Ferneyhough | 72 |
| `gostc` | Gould / Stein / Couper | 72 |
| `gostz` | Gould / Stein / Zimmermann | 48 72 |
| `hesse` <sup><a name="b10">[10](#f10)</a></sup> | Hesse | 72 |
| `rhm` <sup><a name="b11">[11](#f11)</a></sup> | Richter Herf / Maedel | 72 |
| `rhmk` <sup><a name="b12">[12](#f12)</a></sup> | Richter Herf / Maedel | 72 |
| `sims` | Sims | 72 |
| `om` <sup><a name="b13">[13](#f13)</a></sup> | OpenMusic | 96 |
| `he` | Extended Helmholtz-Ellis | 5JI |
| `sag` | Sagittal | 12 19 24 31 36<br><u>48</u> 53 72 <u>96</u> <u>5JI</u> |
| `msag` <sup><a name="b14">[14](#f14)</a></sup> | Mixed Sagittal | 12 19 24 31 36<br>48 72 96 5JI |

See [Lookup Tables](Usage#lookup-tables)
for all accidentals in the predefined notation styles.

----

1.  <a name="f1">`sth`</a>:
    Uses the optional glyphs U+F612 - U+F613 for the semi-flats.
    [↑](#b1)
2.  <a name="f2">`bl`</a>:
    Uses the optional glyphs U+F610 - U+F611.
    [↑](#b2)
3.  <a name="f3">`arabic`</a>:
    See "ekmel-arabic.ily" for Arabic maqamat.
    [↑](#b3)
4.  <a name="f4">`helmakam`</a>:
    Uses the optional glyph U+F61B for the slashed double-flat.
    [↑](#b4)
5.  <a name="f5">`persian`</a>:
    Uses the optional glyphs U+F676 - U+F677 and U+F76C - U+F783.
    [↑](#b5)
6.  <a name="f6">`aeu`</a>:
    Uses the optional glyph U+F619 for the reversed slashed flat.
    See LilyPond's "turkish-makam.ly" for keys.
    [↑](#b6)
7.  <a name="f7">`aeuek`</a>:
    Equals `aeu` but does not use the reversed slashed flat,
    that is, eksik-bakiye = koma.
    [↑](#b7)
8.  <a name="f8">`dia`</a>:
    Uses the optional glyphs U+F61C - U+F61D for the quadruple sharp and flat.
    [↑](#b8)
9.  <a name="f9">`haba`</a>:
    Uses the optional glyphs U+F660 - U+F670.
    [↑](#b9)
10. <a name="f10">`hesse`</a>:
    Uses the optional glyphs U+F606 - U+F60B for the degrees within the semitone.
    [↑](#b10)
11. <a name="f11">`rhm`</a>:
    Uses the optional glyphs U+F600 - U+F605 for the degrees within the semitone.
    [↑](#b11)
12. <a name="f12">`rhmk`</a>:
    Equals `rhm` but with kink arrows.
    Uses the optional glyphs U+F784 - U+F789 for the degrees within the semitone.
    [↑](#b12)
13. <a name="f13">`om`</a>:
    Uses the optional glyphs U+F758 - U+F75F.
    [↑](#b13)
14. <a name="f14">`msag`</a>:
    Uses the large double sharp U+E47D.
    Hence it is different from `std` even for 12-EDO.
    [↑](#b14)
