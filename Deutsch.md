# OOTyW (OpenOffice/LibreOffice Typographiewerkzeuge für yWriter-Benutzer)

## Allgemein

### Was fehlt bei exportierten yWriter-Projekten?

[yWriter](http://www.spacejock.com/yWriter5.html) ist ein kostenloses Schreibprogramm, dessen Stärken beim Strukturieren und Verfassen von Romanen sowie bei der Erfolgskontrolle während des Schreibprozesses liegen. Simon Haynes, der Programmierer von yWriter, legt Wert darauf, seine Software nicht mit Funktionen zu überfrachten, deshalb fehlen einige Merkmale wie z.B. die automatische Umwandlung von Anführungszeichen, Apostrophen und Gedankenstrichen. 

In yWriter schreibt man im klassischen "Schreibmaschinen"-Stil wie auch in anderen einfachen Texteditoren:

![Screenshot: Text in yWriter](https://raw.githubusercontent.com/peter88213/OOTyW/master/docs/Screenshots/yWexample-de.png)

(Anmerkung: Damit es bei der späteren Überarbeitung nicht zu Verwechslungen einfacher Anführungszeichen mit Apostrophen kommt, tippe ich diese grundsätzlich als Rautenzeichen "#" ein. Für Gedankenstriche gebe ich zwei Trennstriche "--" ein.)

Wandelt man das yWriter-Projekt mit Hilfe von [yW2OO](https://github.com/peter88213/yW2OO/wiki/Deutsch) ins OpenDocument-Format um, ist noch einige Nacharbeit zu leisten, um ein typographisch ansprechendes Layout zu erhalten, wie z.B. dieses:

![Screenshot: Korrekte Anführungszeichen und Apostroph in OpenOffice Writer](https://raw.githubusercontent.com/peter88213/OOTyW/master/docs/Screenshots/QM-result-de.png)

Im obigen Beispiel sieht man Chevrons als Anführungszeichen und einen korrekten Apostroph. All diese Zeichen liegen nicht auf der IBM-Computertastatur, können aber für eine einwandfreie Druckvorlage erwünscht sein.  

### Warum nicht Autokorrektur?

Im Prinzip kann OpenOffice oder LibreOffice die Anführungszeichen, Apostrophe, Auslassungspunkte (Ellipsen) usw. mit Hilfe der _Autokorrektur_-Funktion in die typographisch richtige Darstellung überführen. Vorausgesetzt werden die entsprechenden Einstellungen. Die Autokorrektur von OpenOffice ist jedoch etwas trickreich und kann unerwünschte Nebenwirkungen haben. Außerdem wirkt _AutoFormat während der Nachbearbeitung_ nicht auf Absätze, denen bereits eine Formatvorlage zugewiesen wurde (wie es z.B. bei Dokumenten, die von [yW2OO](https://github.com/peter88213/yW2OO/wiki/Deutsch) konvertiert wurden, der Fall ist).

Wirksamer als die Autokorrektur-Funktion ist deshalb eine Folge von geeigneten *Suchen-und-Srsetzen*-Vorgängen, welche mit Hilfe von regulären Ausdrücken die typographisch richtigen Zeichen einsetzen. Das __OOTyW-Paket__ umfasst eine Sammlung von Makro-Befehlen, welche diese _Suchen und Ersetzen_-Vorgänge automatisieren.  

![Screenshot: Benutzermenu in OpenOffice Writer](https://raw.githubusercontent.com/peter88213/OOTyW/master/docs/Screenshots/UserMenu-de.png)

### Was hat OOTyW noch zu bieten?

Um die korrekte Platzierung von Anführungszeichen zu prüfen, und um generell einen Überblick über die Dialoge im Text zu bekommen, kann man mit _OOTyW_ auch die wörtliche Rede hervorheben. 

![Screenshot: Wörtliche Rede in OpenOffice Writer](https://raw.githubusercontent.com/peter88213/OOTyW/master/docs/Screenshots/DirectSpeech-de.png)

### Und wenn ich OpenOffice bereits als RTF-Editor in yWriter benutze?

Aus yWriter (Version 5) heraus kann man beliebige andere Textverarbeitungsprogramme starten, um ausgewählte Szenen als RTF-Datei zu bearbeiten.

![Screenshot: Externen RTF-Editor für eine Szene aufrufen](https://raw.githubusercontent.com/peter88213/OOTyW/master/docs/Screenshots/yWeditExtRTF.png)

Ich benutze manchmal zu diesem Zweck [OpenOffice](https://www.openoffice.org/de) und habe es unter Windows 10 als _Standard-App_ für den Dateityp `RTF` eingestellt. Ich kann nun jede Szene wahlweise mit dem yWriter-Texteditor oder mit OpenOffice bearbeiten. OpenOffice lässt sich so einstellen, dass es bei der Eingabe korrekte Anführungszeichen verwendet. Damit es dabei nicht zu Verwechslungen mit Apostrophen kommt, tippe ich diese auch mit Openoffice grundsätzlich als Rautenzeichen "#" ein. Da yWriter Gedankenstriche in einfache Trennstriche zurückverwandelt, gebe ich an ihrer Stelle immer zwei Trennstriche "--" ein. Falls ein Textteil bereits Gedankenstriche enthält, kann OOTyW diese auf Knopfdruck in zwei Trennstriche umwandeln.

Um die Textdarstellung (Schriftart und -größe, Zeilenabstand) in OpenOffice und yWriter anzugleichen, installiert _OOTyW_ eine Dokumentenvorlage, die angepasst und auf Knopfdruck geladen werden kann. 

Um ein umfangreiches Dokument nachträglich in Form zu bringen, muss man übrigens nicht jede Szene einzeln mit OpenOffice bearbeiten. Stattdessen bietet yWriter die Möglichkeit, das gesamte Dokument als `.rtf`-Datei zu exportieren und nach der Bearbeitung wieder zu importieren. Hier gelten die gleichen Regeln wie für das Editieren von Szenen mit OpenOffice.

![Screenshot: yWriter "proofing" Export](https://raw.githubusercontent.com/peter88213/OOTyW/master/docs/Screenshots/yWexportProofing.png)

## Merkmale von OOTyW

* _Smart quotes_-Makros konvertieren Prime (Minuten/Sekundenzeichen) der Schreibmaschinentastatur in deutsche, englische oder amerikanische Anführungszeichen.
* _Suchen und ersetzen_-Makros für Ellipsen (Auslassungspunkte), Apostrophe und Gedankenstriche.
* Die Rückkehr zum Schreibmaschinenstil ist möglich.
* Wörtliche Rede zeigen, indem alles ausgegraut wird, was nicht in Anführungszeichen gesetzt ist. 
* Eine Dokumentenvorlage für die Benutzung von OpenOffice/Libreoffice als _yWriter external RTF editor_.

## Systemanforderungen

* __Windows__ (OOTyW ist unter Vista (32 Bit) und Win 10 (64 Bit) getestet).
* __OpenOffice.org 3.x oder Apache OpenOffice 4.x oder LibreOffice 6.x__
* __Java__ (OpenOffice benötigt es, um Makros auszuführen)


## Die neueste Version von OOTyW herunterladen

[Download-Seite](https://github.com/peter88213/OOTyW/releases)


## Freie Software

OOTyW ist [freie Software](https://www.gnu.org/philosophy/free-sw.html). 
Sie haben die Freiheit, sie zu verwenden, zu kopieren, zu verteilen, sie zu untersuchen und zu verbessern. 
OOTyW wird unter der [MIT License](http://www.opensource.org/licenses/mit-license.php) veröffentlicht.

