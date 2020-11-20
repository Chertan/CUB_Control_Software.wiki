# Attributes
* traverseStepper - Stepper motor interface object for the traversal stepper motor
* traverseHomeSensor - PhotoSensor interface object for the traverse home sensor
* currentStep - Tracks current position of head in number of step away from home
* exit - Boolean flag to denote when the component has been notified to close
* Cub_pipe - Communication pipe used by external thread to communicate with the Head Traverser
* Head_pipe - Communication pipe used by the Head Traverser thread to communicate with external threads

# Public Functions
* thread_in()
	* Entry function for the component thread
	* Runs start-up routine then begins main operation loop
	* Handles possible exceptions by outputting error to main thread
* send(<msg>)
	* Places the input message into the pipe to be received by the Traverser Thread
	* Used to send messages to the Traverser Thread during operation
* recv()
	* Returns the message in the front of the message queue from the Traverser thread
	* Used to retrieve messages from the Traverser thread
* close()
	* Sets the exit flag to true to notify component that the system is closing
	* Called by the main thread during system shutdown
* emergency_stop()
	* Stops the stepper motor to a state that requires a hard restart of the program
	* For use with fatal errors to disable motor actions.
		
# Private Functions
* __startup()
	* Runs the start-up routine for the Traverser component
	* Returns the head to the home position 
	* Then completed a movement test
	* Raises an exception if any of the movements fail
* __movement_test()
	* Completes a movement test of the traversal head
	* Moves half the maximum steps in the positive direction
	* Then equal steps in the reverse direction
	* Measures the expected vs observed steps taken to identify missed steps
* __run()
	* Contains the main operational loop for the Traverser component
	* The loop waits on a message from the main thread
	* Then performs actions based on the messages contents
	* If the action is successful, an acknowledgement message is returned to the main thread
	* The function exits when an error occurs or the thread is told to close:
		* Through a message
		* Or call to close()
* __output(<msg>)
	* Places the input message into communication pipe to be sent an external thread
	* Used by the Translator to send acknowledgement messages and error reports to the main thread
* __input()
	* Returns the first message in queue which has been sent to the Traverser via send()
	* This function is blocking if no message currently exists in the queue
* __traverse_home()
	* Send the tool head to the home position
	* Returns number of steps taken
* __traverse_column([reverse=False])
	* Traverses the distance between two columns of a single braille cell
	* Setting the optional reverse argument to True will move backwards by the same distance
* __traverse_character([reverse=False])
	* Traverses the distance between two braille cells
	* Setting the optional reverse argument to True will move backwards by the same distance
* __home_callback(<GPIO pin>, <input level>, <tick>)
	* Function called when the home sensor is pulled high
	* Parameters are defined by the pigpio library, not used for this application
		
# Initialisation
* Return to home
* Test movement by moving to centre of page then returning home
* If not able to reach home, and error is reported and output disabled
