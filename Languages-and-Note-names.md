Each [tuning](Tunings) provides one or more languages for note names,
which can be selected with the command
```lilypond
\language "LANGUAGE"
```
If LANGUAGE is not supported by the respective tuning,
the default language is selected.

See [Lookup Tables](Usage#lookup-tables)
for all note names supported by Ekmelily.
The note names are based on the names for semi- and quarter-tones
given in LilyPond.


Alteration names
----------------

An alteration name is the accidental suffix of a note name
in the selected language.
It can be specified as a symbol in [custom notation styles](Custom-Notation-Styles)
and in commands like [\\ekmelic-char](Additional-Commands#ekmelic-char)
alternative to a rational number.
This is useful, in particular, to distinguish enharmonically
equivalent accidentals.

> All languages define note names with accidental suffixes,
> except for `ktm` in tuning 53.


Enharmonical equivalence
------------------------

Some notation styles support two distinct, enharmonically equivalent
accidentals, e.g. `arrow`, `rhm`, and `sims` for the one-quarter-tone
and the three-quarters-tone.
Therefore, Ekmelily defines two note names each,
like `cih` and `ciseh` in "nederlands", or `cqs` and `csaqf` in "english".
However, LilyPond does not support different accidentals
for the same alteration. As a workaround, the combined note names
like `ciseh` and `csaqf` have slightly differing alterations (+1/1024)
and therefore cause inaccurate MIDI output.


NoteNames context
-----------------

Ekmelily supports the `NoteNames` context and its properties.
Note names can be drawn in any supported language by setting the
`printNotesLanguage` property.
Else, the language selected for music entry is used.
Accidentals are drawn with [\\ekmelic-char-text](Additional-Commands#ekmelic-char-text).

The format can be specified with the `printAccidentalNames` property.
The first three values in the following table are equivalent to
LilyPond's normal behaviour.

| Value         | Draws |
|---------------|-------|
| `#t`          | Scale name and accidental (default)
| `#f`          | Scale name
| `'lily`       | Note name
| `'all`        | All alias note names stacked vertically
| `'alteration` | Alteration name
| `'fraction`   | Scale name and fraction of alteration
| `'accidental` | Accidental
