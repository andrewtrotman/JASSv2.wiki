# About
As part of the build process, unicode_database_to_c is build and run to generate the tables necessary for the JASS implementations of the Unicode ctype-like methods (the is, its output is unicode.cpp).  JASS has a seperate type for plain 7-bit ASCII characters, see ascii.h for details.  At time of writing, the Unicode standard was at version 9.0.
Documentation on how to read the files that are used is given in [Unicode Standard Annex #44](http://www.unicode.org/reports/tr44/).


# Usage
`unicode_database_to_c UnicodeData.txt PropList.txt CaseFolding.txt`

Where [UnicodeData.txt](http://www.unicode.org/Public/UCD/latest/ucd/UnicodeData.txt), [PropList.txt](http://www.unicode.org/Public/UCD/latest/ucd/PropList.txt) and [CaseFolding.txt](http://www.unicode.org/Public/UCD/latest/ucd/CaseFolding.txt) are the said files from the Unicode Database.
