# Attributes
* mode           - Mode of input selected for operation. See Input Modes
* runFlag        - Flag to pause and start input operation
* exit           - Flag to signal the input thread to finish input
## Pipes
* cub_pipe       - Pipe used by the CUB thread to communicate to the Input thread
* input_cub_pipe - Pipe used by the Input thread to communicate to the CUB thread
* BKeyboard_pipe - Pipe used by the Braille Keyboard process to communicate to the Input thread
* input_pipe_BKB - Pipe used by the Input thread to communicate to the Braille Keyboard process
## Braille Keyboard Input
* p_BKeyboard    - Running process of the Braille keyboard input program
## Keyboard Input
* f_stdin        - File of the systems standard input
* terminal_old   - Settings of the terminal before input mode was entered
## File Input
* inFilename     - File name of the input file for FILE input mode
* inFileLang     - Language/Format of the input file (Allows for pre-translated Braille text files)
* inFile         - File opened for file input
## Input Logging
* inputlogFilename        - File name of the logging file for the input characters
* inputlogFile            - File opened for logging input characters
* translation_logFilename - File name of the logging file for the translated input characters
* translationlogFile      - File opened for logging translated input characters

# Public Functions
* `thread_in()`
	* Entry function for the component thread
	* Runs start-up routine then begins main operation loop
	* Handles possible exceptions by outputting error to main thread
* `start_input()`
	* Sets the input into operational mode
	* Wakes thread if it is waiting on the flag to begin
* `pause_input()`
	* Pauses the input temporarily
	* Puts the thread to sleep until start_input() or close is called
* `send(<msg>)`
	* Places the input message into the pipe to be received by the Tool Selector Thread
	* Used to send messages to the Tool Selector Thread during operation
* `recv()`
	* Returns the message in the front of the message queue from the Tool Selector thread
	* Used to retrieve messages from the Tool Selector thread
* `close()`
	* Sets the exit flag to true to notify component that the system is closing
	* Called by the main thread during system shutdown

# Private Functions
* `__startup()`
	* Runs the start-up routine for the Input component
	* Sets up the input mode ready for input
* `__run()`
	* Contains the main operational loop for the Input component
	* The loop takes a block (character or line) of input from the input method
	* Then performs translation into Cub Braille Format is needed
	* Each character is then sent to the main thread
	* The function exits when an error occurs, thread is told to close or the end of input is reached:
* `__take_input()`
	* Takes the next set of characters from current input method
	* Depending on the mode, receives the next character or line from the input
	* Processes the one or more characters by translating into CUB Braille format 
	* Returns the list of one or more characters
	* If there is no more input to be processes or the input has signalled the end of  the file, returns the end of input character instead
* `__log_input(<chars>)`
	* Logs the received and translated input into the input log file
* `__output_cub(<msg>)`
	* Places the input message into communication pipe to be sent to the main thread
	* Used by the Input thread to send input characters to the main thread
* `__input_cub()`
	* Returns the first message in queue which has been sent to the Input from the main thread
	* This function is blocking if no message currently exists in the queue
* `__output_b_keyboard(<msg>)`
	* Places the input message into communication pipe to be sent to the braille keyboard process
	* Used by the Input thread to send input characters to the main thread
* `__input_b_keyboard()`
	* Returns the first message in queue which has been sent to the Input from the braille keyboard process
	* This function is blocking if no message currently exists in the queue
