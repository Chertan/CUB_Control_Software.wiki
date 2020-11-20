Currently 3 modes are implemented:
	• Keyboard Input
	• Braille Keyboard Input
	• File Input

# Keyboard Input
 * Input is taken from the command line via stdin
*  tty and termios are used to set the terminal up such that no return character is needed for the typed characters to be read into the system
  
       ○ Note this does cause abnormal printing to the screen
 * Exit is via a keypress of ESC, CRTL-X or CRTL-C
*  Input is translated to braille via grade 1 Unified English Braille translation table
*  Allowing for different language keyboard requires the use of a different translation table in the function call to the liblouis library

# Braille Keyboard
* Input is taken from the Braille keyboard as individual characters input by the user
* This is converted via a look up table into the CUB Braille format
* Special characters and contractions still require to be set up such that they match between the two programs
* A special character will need to be implemented to signify the end of input

# File Input
* Input is taken from the file line by line
* Each line is translated as a whole to allow for grade 2 contractions and punctuation translation to be applied by liblouis
* Characters are then sent individually to the CUB
* Once the end of the file is reached, the end of input message is sent
