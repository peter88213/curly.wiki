# Program structure ot the OOtyW extension

## Library: OOTyW

### Module Common
Language independent part of the library.

#### Subroutine Main
Smart apostrophes and ellipses (call `Apostrophe` and `Ellipsis`).

#### Subroutine Apostrophe
Smart apostrophes.

#### Subroutine Ellipsis
Smart ellipses (replace triple periods by ellipses).

#### Subroutine En_dash
Smart en-dashes (replace double hyphens by en-dashes).

#### Subroutine Em_dash
Smart em-dashes (replace double hyphens by em-dashes).

#### Subroutine ProtectQM(ChOpen,ChClose)
Put non-breakable spaces at en-dashes and ellipses leading or terminating direct speech.

#### Subroutine UnprotectQM(ChOpen,ChClose)
Replace non-breakable spaces by simple spaces at en-dashes and ellipses leading or terminating direct speech.

#### Subroutine SmartQuotes(ChOpen1,ChClose1,ChOpen2,ChClose2)
Replace single and double primes by smart quotes according to parameters.

#### Subroutine ShowDirectSpeech(QuotedTextPattern)
Colorize non-direct speech (as defined by regular expression) light gray.

#### Subroutine StandardView
Set all text to default color.

#### Subroutine sar(AOldStr,ANewStr,regex)
Search and replace an array of strings. Regular expressions optional.

### Module QM_de_DE

### Module QM_en_GB

### Module QM_en_US

### Module Revert

### Module RTFedit