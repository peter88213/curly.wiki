# OOTyW (OpenOffice typography tools for yWriter users)

## General

[yWriter](http://www.spacejock.com/yWriter5.html) is a free word processor whose strengths are structuring novels and controlling the progress during the writing process. Simon Haynes, yWriter's programmer is keen not to overburden his software with features, but instead offers the ability to start any other word processor from yWriter (version 5) to edit selected scenes as RTF files.

![Screenshot: run external RTF scene editor](https://raw.githubusercontent.com/peter88213/OOTyW/master/docs/Screenshots/yWeditExtRTF.png)

I use [OpenOffice](https://www.openoffice.org/de) for this purpose, having set it as _default app_ for the file type `RTF`.

![Screenshot: Standard-RTF-Editor unter Windows 10 einstellen](https://raw.githubusercontent.com/peter88213/OOTyW/master/docs/Screenshots/win10StandardRTF.png)

Now I can edit each scene optionally with the yWriter text editor or OpenOffice. OpenOffice can be set to use correct quotes when typing. In order to avoid confusion with apostrophes, I always enter them as a number sign `#`. Since yWriter converts dashes back into simple hyphens, I always enter two hyphens in their place. 

Scenes written using the yWriter text editor display direct speech embraced by prime characters.

![Screenshot: Text in yWriter](https://raw.githubusercontent.com/peter88213/OOTyW/master/docs/Screenshots/yWexample-en.png)

If you then edit the scene with OpenOffice, you can use the auto- correction function to convert the "false" quotation marks, apostrophes, ellipses, etc. into their typographically correct representation.

![Screenshot: Conversion result in OpenOffice Writer](https://raw.githubusercontent.com/peter88213/OOTyW/master/docs/Screenshots/QM-result-en.png)

The auto-correction of OpenOffice is a bit tricky and can have unwanted side effects. Further, AutoCorrect _while modifying existing text_ will not affect paragraphs that have already been assigned a style (as with documents converted by [yW2OO](https://github.com/peter88213/yW2OO/wiki/), for example). Existing dashes should be replaced by double hyphens before continuing with yWriter.


The __OOTyW package__ includes a collection of macro commands that automate all the necessary _find and replace_ operations. 

![Screenshot: OOTyW menu in OpenOffice Writer](https://raw.githubusercontent.com/peter88213/OOTyW/master/docs/Screenshots/UserMenu-en.png)

Incidentally, you do not have to edit each scene individually with OpenOffice to get an extensive document into shape later. Instead, yWriter provides the ability to export the entire document as a `.rtf` file and reimport it after editing.

![Screenshot: yWriter "proofing" export](https://raw.githubusercontent.com/peter88213/OOTyW/master/docs/Screenshots/yWexportProofing.png)

In order to check the correct placement of quotes, and to get a general overview of the dialogues in the text, you can also highlight the verbal speech with _OOTyW_.

![Screenshot: Show direct speech in OpenOffice Writer](https://raw.githubusercontent.com/peter88213/OOTyW/master/docs/Screenshots/DirectSpeech-en.png)

And to match the text representation (font face/size, line spacing) in OpenOffice and yWriter, _OOTyW_ installs a document template that can be customized and loaded at the touch of a button.


## Features

* _Smart quote_ macros converting primes into "german style" or "US style" quotation marks.
* _Search and replace_ macros for ellipses, apostrophes and En-Dashes.
* Reverting to typewriter style keyboard characters is possible.
* Show direct speech by de-emphasizing text not embraced in quotation marks. 
* Template for OpenOffice as yWriter _external RTF editor_.

## System requirements

* __Windows__ (OOTyW is tested on Vista (32 bit) and Win 10 (64 bit))
* __OpenOffice.org 3.x or Apache OpenOffice 4.x__
* __Java__ (OpenOffice needs it for macro execution)


## Get the newest version of OOTyW

[Download page](https://github.com/peter88213/OOTyW/releases)


## Free Software

OOTyW is [Free Software](https://www.gnu.org/philosophy/free-sw.html).  
You have the freedom to run, copy, distribute, study, change and improve the software.  
OOTyW is distributed under the [MIT License](http://www.opensource.org/licenses/mit-license.php).
