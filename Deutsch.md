# OOTyW (OpenOffice Typographiewerkzeuge für yWriter-Benutzer)

## Allgemein

[yWriter](http://www.spacejock.com/yWriter5.html) ist ein kostenloses Schreibprogramm, dessen Stärken beim Strukturieren und Verfassen von Romanen sowie bei der Erfolgskontrolle während des Schreibprozesses liegen. Simon Haynes, der Programmierer von yWriter, legt Wert darauf, seine Software nicht mit Funktionen zu überfrachten, stattdessen bietet er die Möglichkeit, aus yWriter (Version 5) heraus beliebige andere Textverarbeitungsprogramme zu starten, um ausgewählte Szenen als RTF-Datei zu bearbeiten.

![Screenshot: Externen RTF-Editor für eine Szene aufrufen](https://raw.githubusercontent.com/peter88213/OOTyW/master/docs/Screenshots/yWeditExtRTF.png)

Ich benutze zu diesem Zweck [OpenOffice](https://www.openoffice.org/de) und habe es unter Windows 10 als _Standard-App_ für den Dateityp `RTF` eingestellt.

![Screenshot: Standard-RTF-Editor unter Windows 10 einstellen](https://raw.githubusercontent.com/peter88213/OOTyW/master/docs/Screenshots/win10StandardRTF.png)

Ich kann nun jede Szene wahlweise mit dem yWriter-Texteditor oder mit OpenOffice bearbeiten. OpenOffice lässt sich so einstellen, dass es bei der Eingabe korrekte Anführungszeichen verwendet. Damit es dabei nicht zu Verwechslungen mit Apostrophen kommt, tippe ich diese grundsätzlich als Rautenzeichen `#` ein. Da yWriter Gedankenstriche in einfache Trennstriche zurückverwandelt, gebe ich an ihrer Stelle immer zwei Trennstriche ein. 

Szenen, die mit dem yWriter-Texteditor verfasst wurden, zeigen wörtliche Rede in _Sekundenzeichen (Prime-Zeichen)_ an. 

![Screenshot: Text in yWriter](https://raw.githubusercontent.com/peter88213/OOTyW/master/docs/Screenshots/yWexample-de.png)

Bearbeitet man die Szene dann mit OpenOffice, kann man die Anführungszeichen, Apostrophe, Auslassungspunkte (Ellipsen) usw. durch die _Autokorrektur_-Funktion in die typographisch richtige Darstellung überführen lassen. Vorausgesetzt werden die entsprechenden Einstellungen. 

![Screenshot: Umwandlungsergebnis in OpenOffice Writer](https://raw.githubusercontent.com/peter88213/OOTyW/master/docs/Screenshots/QM-result-de.png)

Die Autokorrektur von OpenOffice ist etwas trickreich und kann unerwünschte Nebenwirkungen haben. Außerdem wirkt _AutoFormat während der Nachbearbeitung_ nicht auf Absätze, denen bereits eine Formatvorlage zugewiesen wurde (wie es z.B. bei Dokumenten, die von [yW2OO](https://github.com/peter88213/yW2OO/wiki/Deutsch) konvertiert wurden, der Fall ist). Vorhandene Gedankenstriche (Halbgeviertstriche) sollten vor der Weiterarbeit mit yWriter durch doppelte Trennstriche ersetzt werden. 

Das __OOTyW-Paket__ umfasst eine Sammlung von Makro-Befehlen, welche alle nötigen _Suchen und Ersetzen_-Vorgänge automatisieren.. 

![Screenshot: Benutzermenu in OpenOffice Writer](https://raw.githubusercontent.com/peter88213/OOTyW/master/docs/Screenshots/UserMenu-de.png)

Um ein umfangreiches Dokument nachträglich in Form zu bringen, muss man übrigens nicht jede Szene einzeln mit OpenOffice bearbeiten. Stattdessen bietet yWriter die Möglichkeit, das gesamte Dokument als `.rtf`-Datei zu exportieren (und nach der Bearbeitung wieder zu importieren). 

![Screenshot: Umwandlungsergebnis in OpenOffice Writer](https://raw.githubusercontent.com/peter88213/OOTyW/master/docs/Screenshots/yWexportProofing.png)

Um die korrekte Platzierung von Anführungszeichen zu prüfen, und um generell einen Überblick über die Dialoge im Text zu bekommen, kann man mit _OOTyW_ auch die wörtliche Rede hervorheben. 

![Screenshot: Wörtliche Rede in OpenOffice Writer](https://raw.githubusercontent.com/peter88213/OOTyW/master/docs/Screenshots/DirectSpeech-de.png)

Und um die Textdarstellung (Schriftart und -größe, Zeilenabstand) in OpenOffice und yWriter anzugleichen, installiert _OOTyW_ eine Dokumentenvorlage, die angepasst und auf Knopfdruck geladen werden kann. 



## Merkmale

* _Smart quote_-Makros konvertieren Prime (Minuten/Sekundenzeichen) der Schreibmaschinentastatur in deutsche oder amerikanische Anführungszeichen.
* _Suchen und ersetzen_-Makros für Ellipsen (Auslassungspunkte), Apostrophe und Gedankenstriche.
* Die Rückkehr zum Schreibmaschinenstil ist möglich.
* Wörtliche Rede zeigen, indem alles ausgegraut wird, was nicht in Anführungszeichen gesetzt ist. 
* Eine Dokumentenvorlage für die Benutzung als _yWriter external RTF editor_.

## Systemanforderungen

* __Windows__ (OOTyW ist unter Vista (32 Bit) und Win 10 (64 Bit) getestet).
* __OpenOffice.org 3.x oder Apache OpenOffice 4.x__
* __Java__ (OpenOffice benötigt es, um Makros auszuführen)


## Die neueste Version von OOTyW herunterladen

[Download-Seite](https://github.com/peter88213/OOTyW/releases)


## Freie Software

OOTyW ist [freie Software](https://www.gnu.org/philosophy/free-sw.html). 
Sie haben die Freiheit, sie zu verwenden, zu kopieren, zu verteilen, sie zu untersuchen und zu verbessern. 
OOTyW wird unter der [MIT License](http://www.opensource.org/licenses/mit-license.php) veröffentlicht.

