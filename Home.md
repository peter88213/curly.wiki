# OOTyW (OpenOffice/LibreOffice typography tools for yWriter users)

## General

### What is missing from exported yWriter projects? 

[yWriter](http://www.spacejock.com/yWriter5.html) is a free word processor whose strengths are structuring novels and controlling the progress during the writing process. Simon Haynes, yWriter's programmer, insists on not overloading his software with functions, so some features such as "smart quotes" are missing.

In yWriter, you write the classic "typewriter" way like in other plain text editors.

![Screenshot: Text in yWriter](https://raw.githubusercontent.com/peter88213/OOTyW/master/docs/Screenshots/yWexample-en.png)

(Note: In order to avoid confusion of single quotation marks with apostrophes during the later revision, I always type them as a number sign "#". For dashes I enter two hyphens "--" in their place.)

After having converted an yWriter project into the OpenDocument format with the help of [yW2OO](https://github.com/peter88213/yW2OO/wiki/), you still have to do some reworking to get a typographically appealing layout, like this one:

![Screenshot: Conversion result in OpenOffice Writer](https://raw.githubusercontent.com/peter88213/OOTyW/master/docs/Screenshots/QM-result-en.png)

In the example shown above, you can see american style quotation marks and a correct apostrophe. All of these characters are not on the IBM computer keyboard, but may be desirable for a proper print layout.

### Why not auto correction?

In principle, OpenOffice or LibreOffice can convert the "false" quotes, apostrophes, ellipses, etc., into the typographically correct representation using the AutoCorrect function. However, the auto-correction of OpenOffice is a bit tricky and can have unwanted side effects. Further, AutoCorrect _while modifying existing text_ will not affect paragraphs that have already been assigned a style (as with documents converted by [yW2OO](https://github.com/peter88213/yW2OO/wiki/), for example).

More effective than the auto-correction function, therefore, is a sequence of appropriate search-and-replace operations which use regular expressions to insert typographically correct characters. The OOTyW package includes a collection of macro commands that automate these search-and-replace operations.

![Screenshot: OOTyW menu in OpenOffice Writer](https://raw.githubusercontent.com/peter88213/OOTyW/master/docs/Screenshots/UserMenu-en.png)

### What else does OOTyW offer?

In order to check the correct placement of quotes, and to get a general overview of the dialogues in the text, you can also emphasize verbatim speech with _OOTyW_.

![Screenshot: Show direct speech in OpenOffice Writer](https://raw.githubusercontent.com/peter88213/OOTyW/master/docs/Screenshots/DirectSpeech-en.png)

### And if I already use OpenOffice/LibreOffice as RTF editor in yWriter?

From yWriter (version 5), you can start any other word processing program to edit selected scenes as an RTF file.

![Screenshot: run external RTF scene editor](https://raw.githubusercontent.com/peter88213/OOTyW/master/docs/Screenshots/yWeditExtRTF.png)

I sometimes use [OpenOffice](https://www.openoffice.org) for this purpose, having set it as _default app_ for the file type `RTF`. Now I can edit each scene optionally with the yWriter text editor or OpenOffice. OpenOffice can be set to use correct quotes when typing. In order to avoid confusion with apostrophes, I always enter them as a number sign "#". Since yWriter converts dashes back into simple hyphens, I always enter two hyphens "--" in their place. If a text already contains dashes, OOTyW can convert them into two hyphens at the touch of a button.

To match the text representation (font face/size, line spacing) in OpenOffice and yWriter, _OOTyW_ installs a document template that can be customized and loaded at the touch of a button.

![Screenshot: yWriter.ott applied](https://raw.githubusercontent.com/peter88213/OOTyW/master/docs/Screenshots/RTFedit-en.png)

Incidentally, you do not have to edit each scene individually with OpenOffice to get an extensive document into shape later. Instead, yWriter provides the ability to export the entire document as a `.rtf` file and import it again after editing. The same rules apply here as for editing scenes with OpenOffice.

![Screenshot: yWriter "proofing" export](https://raw.githubusercontent.com/peter88213/OOTyW/master/docs/Screenshots/yWexportProofing.png)


## OOTyW Features

* _smart quotes_ macros converting primes into "german style", "AE style" or "BE style" quotation marks.
* _Search and replace_ macros for ellipses, apostrophes and En- or Em-dashes.
* Reverting to typewriter style keyboard characters is possible.
* Showing verbal speech by graying out everything that is not quoted. 
* A template for OpenOffice/Libreoffice as yWriter _external RTF editor_.

## System requirements

* __Windows__ (OOTyW is tested on Vista (32 bit) and Win 10 (64 bit))
* __OpenOffice.org 3.x or Apache OpenOffice 4.x or LibreOffice 6.x__
* __Java__ (OpenOffice needs it for macro execution)


## Get the newest version of OOTyW

[Download page](https://github.com/peter88213/OOTyW/releases)


## Free Software

OOTyW is [Free Software](https://www.gnu.org/philosophy/free-sw.html).  
You have the freedom to run, copy, distribute, study, change and improve the software.  
OOTyW is distributed under the [MIT License](http://www.opensource.org/licenses/mit-license.php).
