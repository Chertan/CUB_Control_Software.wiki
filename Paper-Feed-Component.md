Note this class is to be completed with the implementation of the Paper feed system
The current class is a template for simulation and future implementation

# Attributes
* lineStepper - Tool stepper motor used to complete line feeding operations
* paperFeed - Paper feed Dc motor used to load paper from the tray into the embosser
* lineINputSensor - Sensor on the paper input side of the embosser to sense incoming paper
* lineOutputSensor - Sensor on the paper output side of the embosser to sense outgoing paper
* A4PaperSensor - Sensor located at the width of an A4 paper in the feeder tray
* BraillePaperSensor - Sensor located at the width of an Braille paper in the feeder tray
* exit - Boolean flag to denote when the component has been notified to close
* cub_pipe - Communication pipe used by external threads to communicate with the Head Traverser
* tool_pipe - Communication pipe used by the Head Traverser thread to communicate with external threads

# Public Functions
* thread_in()
	* Entry function for the component thread
	* Runs start-up routine then begins main operation loop
	* Handles possible exceptions by outputting error to main thread
* get_paper_size()
	* Returns the number of characters per line on the current type of paper loaded into the tray
	* Current used to determine length on each movement
	* Update could store this value in the main thread until moved to a new page, rather than re-sensing
* get_paper_length()
	* Returns the number of lines on the current type of paper loaded into the tray
	* Current used to determine length on each movement
	* Update could store this value in the main thread until moved to a new page, rather than re-sensing
* send(<msg>)
	* Places the input message into the pipe to be received by the Feeder Thread
	* Used to send messages to the Feeder Thread during operation
* recv()
	* Returns the message in the front of the message queue from the Feeder thread
	* Used to retrieve messages from the Feeder thread
* close()
	* Sets the exit flag to true to notify component that the system is closing
	* Called by the main thread during system shutdown
* emergency_stop()
	* Shuts down the tool stepper motor to prevent future operation requiring a hard reset to restore
	* For use with fatal errors to disable motor actions.
		
# Private Functions
* __startup()
	* Runs the start-up routine for the Feeder component
	* Returns the tool to the blank position 
	* Then completed a rotation test
	* Raises an exception if any of the movements fail
	* Otherwise sends acknowledgement message to the main thread
* __run()
	* Contains the main operational loop for the Feeder component
	* The loop waits on a message from the main thread
	* Then performs actions based on the messages contents
	* If the action is successful, an acknowledgement message is returned to the main thread
	* The function exits when an error occurs or the thread is told to close:
		* Through a message
		* Or call to close()
* __feed_line([reverse=False])
	* Feeds to the next line of the page
	* Optional argument allows for reverse feeding
* __feed_lines(<count>, [reverse=False])
	* Feeds multiple lines of the page
	* Calls the feed_line function for the count value input
	* Optional argument allows for reverse feeding
* __feed_paper()
	* Feeds a page from the tray into the embosser until it is sensed by the output side sensor
* __eject()
	* Ejects the currently loaded paper until it is no longer sensed by the output side sensor
* __output(<msg>)
	* Places the input message into communication pipe to be sent an external thread
	* Used by the Selector to send acknowledgement messages and error reports to the main thread
* __input()
	* Returns the first message in queue which has been sent to the Selector via send()
	* This function is blocking if no message currently exists in the queue
* __eject_callback(<GPIO pin>, <input level>, <tick>)
	* Callback function called when the Output side sensor no longer detects paper
	* Stops the line feed stepper motor
	* Parameters are defined by the pigpio library, not used for this application
* __load_callback(<GPIO pin>, <input level>, <tick>)
	* Callback function called when input Side Sensor detects paper
	* Stops the paper feed dc motor
	* Parameters are defined by the pigpio library, not used for this application
	
# Initialisation
* To be developed to suite physical implementation
