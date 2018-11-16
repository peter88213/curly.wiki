# "smart quotes" feature

## Regular expressions for quotation mark conversion in OpenOffice


### Quotation marks (english style)
_Search_ `(\"\<)([^\"]*[\.\?!,]?)(\")`

_Replace_ `“$2”`

[X] Regular expression

_Search_ `(\'\<)([^\']*[\.\?!,]?)(\')`

_Replace_ `‘$2’`

### Apostrophe ()
_Search_ `'`

_Replace_ `’`

### Chevrons (german style 'inverted' guillemets)
_Suchen_ `(\"\<)([^\"]*[\.\?!,]?)(\")`

_Ersetzen_ `»$2«`

[X] Regulärer Ausdruck

_Suchen_ `(\'\<)([^\']*[\.\?!,]?)(\')`

_Ersetzen_ `›$2‹`



