Language independent part of the OOTyW macro library.

## Subroutines

#### Main
Smart apostrophes and ellipses (calling `Apostrophe` and `Ellipsis`).

#### Apostrophe
Smart apostrophes (replace number signs and non-spaced single primes by apostrophes).

#### Ellipsis
Smart ellipses (replace triple periods by ellipses).

#### En_dash
Smart en-dashes (replace double hyphens by en-dashes).

#### Em_dash
Smart em-dashes (replace double hyphens by em-dashes).

#### ProtectQM(ChOpen,ChClose)
Put non-breakable spaces at en-dashes and ellipses leading or terminating direct speech.

#### UnprotectQM(ChOpen,ChClose)
Replace non-breakable spaces by simple spaces at en-dashes and ellipses leading or terminating direct speech.

#### SmartQuotes(ChOpen1,ChClose1,ChOpen2,ChClose2)
Replace single and double primes by smart quotes according to parameters.

#### ShowDirectSpeech(QuotedTextPattern)
Colorize non-direct speech (as defined by regular expression) light gray.

#### StandardView
Set all text to default color.

#### sar(AOldStr,ANewStr,regex)
Search and replace an array of strings. Regular expressions optional.
