Do conversions according to Germany's conventions.

Konvertierungen nach den in Deutschland üblichen Regeln.

Beispiel:

![Screenshot: Umwandlungsergebnis in OpenOffice Writer](https://raw.githubusercontent.com/peter88213/OOTyW/master/docs/Screenshots/QM-result-de.png)

## Subroutinen

#### Main
Tastaturglyphen durch  typographisch korrekte Glyphen ersetzen.

Aufrufe: `Common.Main`,`Common.En_dash`,`SmartQuotes`,`ProtectQM`.

#### SmartQuotes
Prime durch Chevrons ersetzen.

Aufruf: `Common.SmartQuotes("›","‹","»","«")`.

####  TypewriterView
Zurück zum "Schreibmaschinenstil".

Aufrufe: `Revert.Apostrophe`,`Revert.Ellipsis`,`Revert.En_dash`,`Revert.Prime`,`Revert.UnprotectQM`.

#### ShowDirectSpeech
Alles außer wörtlicher Rede (gekennzeichnet durch Chevrons) ausgrauen.

Aufruf: `Common.ShowDirectSpeech("»[^»]+«")`.

#### StandardView
Den gesamten Text auf die Standardfarbe zurücksetzen.

Aufruf: `Common.StandardView`.

#### ProtectQM
Silbentrennung vor und nach Anführungszeichen verhindern.

Aufrufe: `Common.ProtectQM("»","«")`,`Common.ProtectQM("„","“")`.

#### UnprotectQM
Nichttrennbare Leerzeichen um Ellipsen und Gedankenstriche entfernen.

Aufrufe: `Common.UnprotectQM("»","«")`,`Common.UnprotectQM("„","“")`.

#### Chevrons
Gänsefüßchen in Chevrons umwandeln.

#### Anfuehrungszeichen
Chevrons in Gänsefüßchen umwandeln.


