* Module to perform the translation of a character or string into CUB Braille Format

# Languages
* The language/format of the input string can be one of the following
	* "ENG" - English
	* "UEB" - Unified English Braille 
	* "BKB" - Braille Keyboard
* Additional languages can be added by:
	* Add abbreviation to FILE_LANGUAGES list in the Input file
	* Add handler in translate function to use required translation table

# Liblouis
* Open source library Liblouis used to translate English text into UEB format
* Uses premade translation tables which are available for most braille languages
* List can be found Here

# Conversion to CUB Braille Format
* Once in a braille format, the characters are converted into CUB Braille format via a look up table
* Look up tables are defined for each Braille format to be converted
* Tables return the CUB Braille format of the character used as the dictionary key
* Currently:
	* ueb_to_br - Unified English braille characters to Cub Braille format
	* b_keyboard_to_br - Braille Keyboard characters to Cub Braille format
* To add a braille format to convert:
	* Add language as per above
	* Create lookup table following same template as existing
	* Add statement to use new lookup table to append to output list
