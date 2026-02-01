Ekmelily supports different tunings available as separate include files.
Each provides its own set of [languages](Languages-and-Note-names)
and [predefined notation styles](Predefined-Notation-Styles).
The first language and notation style specified in the following table
is the default in the respective tuning.
Some languages have alias names (in parentheses).

| Tuning  | Include file | Languages | Notation styles |
|---------|--------------|-----------|-----------------|
| 12 | ekmel-12.ily | `nederlands english deutsch català (catalan) español (espanol) italiano français português (portugues) norsk suomi svenska svenska_ny vlaams` | `std sag msag`
| 19 | ekmel-19.ily | `nederlands english deutsch català (catalan) español (espanol) italiano français português (portugues) norsk suomi svenska svenska_ny vlaams` | `std sag msag`
| 24 | ekmel-24.ily | `nederlands english deutsch català (catalan) español (espanol) italiano français português (portugues) norsk suomi svenska svenska_ny vlaams` | `stc stz go stvt arrow sag msag arabic persian four haba bl`
| arabic | ekmel-arabic.ily <sup><a name="b1">[1](#f1)</a></sup> | `italiano arabic` | `arabic helmakam`
| 31 | ekmel-31.ily | `nederlands deutsch español (espanol) français italiano português (portugues)` | `std sag msag stz sth`
| 36 | ekmel-36.ily | `nederlands english deutsch norsk suomi svenska` | `go arrow sag msag wys bos haba`
| 48 | ekmel-48.ily | `nederlands english deutsch` | `sag msag gostz`
| 53 | ekmel-53.ily | `makam thm ktm english number` | `aeu aeuek thm sag dia`
| 72 | ekmel.ily | `nederlands english deutsch norsk suomi svenska` | `arrow rhm rhmk sims hesse sag msag wys gostz gostc bos fern haba`
| 96 | ekmel-96.ily | `nederlands english deutsch` | `sag msag persian om`
| 5ji | ekmel-5ji.ily | `nederlands` | `sag msag he`

----

1.  <a name="f1"></a>
    "ekmel-arabic.ily" is a variant of "ekmel-24.ily" for Arabic scores,
    like LilyPond's "arabic.ly" and "hel-arabic.ly" but with the correct
    accidentals U+ED30 - U+ED38. It also supports Arabic maqamat (keys).
    [↑](#b1)
