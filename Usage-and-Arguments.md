Note that before running, the PiGPIO daemon process must be started with:
`:> sudo pigpiod`

# Usage
`:> python3 CUBrailler.py [-h] [-nowrap] [-inputfile [<Filename>]]`
		                `[-file_language [<File Language>]]`
		                `[-log [<Logging Level>]] [-logfile [<Filename>]]`
		                `<Input Mode>`
# Example
	• Running in File input mode, taking input from the file 'testinput.txt'
	• With a log level of info, outputting to the file test.log
	
	python3 CUBrailler.py -log info -logfile test.log -inputfile testinput.txt File

# Help Output
	positional arguments:
	  <Input Mode>          Mode selection for Input to the Brailler
	
	optional arguments:
	  -h, --help            show this help message and exit
	  -nowrap               Disables partial word wrapping on new lines
	  -inputfile [<Filename>]
	                        File name for file input
	  -file_language [<File Language>]
	                        Language of file text for file input
	  -log [<Logging Level>]
	                        Level of Logging output
	  -logfile [<Filename>]
	                        File name for logging output

# Required
	• mode 
		○ Required Argument
		○ Sets the input mode of the Input operation
		○ Must be a member of the INPUT_MODES dictionary defined in the Input class
		○ String value is converted to uppercase to remove case sensitivity
	• -inputfile
		○ Required only if the mode is set to file
		○ Sets the file to read input from for file input

# Optional
	• -file_language
		○ Allows for files not in English text to be translated and used as input
		○ Current not used but allows simple implementation of reading braille or other language files
		○ Defaults to "ENG" for English text file
	• -log
		○ Sets the logging level for the program operation
		○ Changes the detail shown in the logs
		○ String value converted to uppercase to remove sensitivity
		○ Defaults to warning for regular operation
		○ Must be one of [Debug, Info, Warning, Error, Critical]
	• -logfile
		○ Sets the output file for the system logging
		○ If not set, the log output is printed to the terminal
		
# Flag Arguments
	• -nowrap
		○ Sets the value of word_wrap to ensure words are not split across lines
		○ If flag is present, words are buffered and printed at once, moving to the next line if not fitting on the current line
