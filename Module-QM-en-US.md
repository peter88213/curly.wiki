Do conversions according to AE conventions.

Example:

![Screenshot: Conversion result in OpenOffice Writer](https://raw.githubusercontent.com/peter88213/OOTyW/master/docs/Screenshots/QM-result-en.png)

## Subroutines

#### Main
Replace keyboard glyphs by typographical correct glyphs. 

Calling `Common.Main`, `Common.Em_dash`, `SmartQuotes`, `ProtectQM`.

#### SmartQuotes
Replace primes by AE style quotation marks.

Calling `Common.SmartQuotes("‘","’","“","”")`.

#### TypewriterView
Go back to "typewriter" style.

Calling `Revert.Prime`, `Revert.Ellipsis`, `Revert.Em_dash`, `Revert.UnprotectQM`.

#### ProtectQM
Prevent hyphenation around quotation marks.

Calling `Common.ProtectQM("“","”")`.

#### UnprotectQM
Allow hyphenation around quotation marks.

Calling `Common.UnprotectQM("“","”")`.

#### ShowDirectSpeech
De-emphasize all but direct speech.

Calling `Common.ShowDirectSpeech("“[^“]+”")`.

#### StandardView
Set all text to default color.

Calling `Common.StandardView`.