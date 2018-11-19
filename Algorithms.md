## "Smart quotes" feature

### First attempt: regex using backreference

Searching for text correctly embraced by primes and replacing it by the "same" text embraced by quotation marks.

_Search_ `(\"\<)([^\"]*[\.\?!,]?)(\")`
_Replace_ `“$2”`

_Search_ `(\'\<)([^\']*[\.\?!,]?)(\')`
_Replace_ `‘$2’`

__Drawback__

Quoting works well, but `$2` backreference omits formatting tags (such as bold, italics or character styles) within quotes (see issue #3).

### Second attempt: regex loop without backreference (the order does matter)

First replacing primes clearly set at a word's beginning by opening quotation marks. Afterwards replacing all other primes by closing quotation marks.

_Search_ `^\"`
_Replace_ `“`

_Search_ `\<space\>\"`
_Replace_ `\<space\>“`

_Search_ `\"`
_Replace_ `”`

_Search_ `^\'`
_Replace_ `‘`

_Search_ `\<space\>\'`
_Replace_ `\<space\>‘`

_Search_ `“\'`
_Replace_ `“‘`

_Search_ `\'`
_Replace_ `’`

__Drawback__

Single quotation marks may be confused with apostrophes, e.g. "living in the '90s" will cause a false result.


## Apostrophes

### First run: Replacing single primes embraced by _non space_ characters

_Search_ `([a-zäöüß])\'([a-zäöüß])`
_Replace_ `$1’$2`

_Note: The set of special characters is restricted to common german text. Another regular expression for \<not a space character\> might do better_  

### Second run: Replacing number sign as apostrophe substitute

On the german IBM keyboard, the number sign and the single prime are assigned the same key. So it's obvious to substitute the ambiguous prime by a number sign, meaning an apostrophe. Conversion afterwards is quite easy.

_Search_ `#`
_Replace_ `’`

_Note: this may be replaced by another substitute, if number signs are part of the text._


