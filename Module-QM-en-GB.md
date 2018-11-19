Do conversions according to BE conventions.

Example:

![Screenshot: Conversion result in OpenOffice Writer](https://raw.githubusercontent.com/peter88213/OOTyW/master/docs/Screenshots/QM-result-en-GB.png)

## Subroutines

#### Main
Replace keyboard glyphs by typographical correct glyphs. 

Calling `Common.Em_dash`, `Common.Main`, `SmartQuotes`, `ProtectQM`.

#### SmartQuotes
Replace primes by BE style quotation marks.

Calling `Common.SmartQuotes("“","”","‘","’")`.

#### TypewriterView
Go back to "typewriter" style. 

_Note: Because this subroutine changes single quotes into double primes and double quotes into single primes, the `Revert.Prime` subroutine is not applicable._

Calling `Revert.Ellipsis`, `Revert.Em_dash`, `Revert.UnprotectQM`.

#### ProtectQM
Prevent hyphenation around quotation marks.

Calling `Common.ProtectQM("‘","’")`.

#### UnprotectQM
Allow hyphenation around quotation marks.

Calling `Common.UnprotectQM("‘","’")`.

#### ShowDirectSpeech
De-emphasize all but direct speech.

Calling `Common.ShowDirectSpeech("‘[^‘]+’")`.

#### StandardView
Set all text to default color.

Calling `Common.StandardView`.