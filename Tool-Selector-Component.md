# Attributes
* toolStepper - Stepper motor class to represent the Tool selection stepper motor
* toolHomeSensor - PhotoSensor class for the Photosensor used to detect the home tool position
* currentTool - Tracks the current tool which is in the selected (Embossing) position
* exit - Boolean flag to denote when the component has been notified to close
* cub_pipe - Communication pipe used by external threads to communicate with the Head Traverser
* tool_pipe - Communication pipe used by the Head Traverser thread to communicate with external threads

# Functions
* thread_in()
	* Entry function for the component thread
	* Runs start-up routine then begins main operation loop
	 Handles possible exceptions by outputting error to main thread
* send(<msg>)
	* Places the input message into the pipe to be received by the Tool Selector Thread
	* Used to send messages to the Tool Selector Thread during operation
* recv()
	* Returns the message in the front of the message queue from the Tool Selector thread
	* Used to retrieve messages from the Tool Selector thread
* close()
	* Sets the exit flag to true to notify component that the system is closing
	* Called by the main thread during system shutdown
* emergency_stop()
	* Shuts down the tool stepper motor to prevent future operation requiring a hard reset to restore
	* For use with fatal errors to disable motor actions.

# Private Functions
* __startup()
	* Runs the start-up routine for the Tool Selector component
	* Returns the tool to the blank position 
	* Then completed a rotation test
	* Raises an exception if any of the movements fail
* __rotation_test()
	* Completes a rotation test of the traversal head
	* Rotates from the home position by a full rotation
	* Counts the number of steps taken
	* Measures the expected vs observed steps taken to identify missed steps
	* Returns the number of steps taken to complete the test
* __run()
	* Contains the main operational loop for the Selector component
	* The loop waits on a message from the main thread
	* Then performs actions based on the messages contents
	* If the action is successful, an acknowledgement message is returned to the main thread
	* The function exits when an error occurs or the thread is told to close:
		* Through a message
		* Or call to close()
* __output(<msg>)
	* Places the input message into communication pipe to be sent an external thread
	* Used by the Selector to send acknowledgement messages and error reports to the main thread
* __input()
	* Returns the first message in queue which has been sent to the Selector via send()
	* This function is blocking if no message currently exists in the queue
* __tool_home() 
	* Rotates the tool head to select the blank face
* __tool_select(<tool>) 
	* Rotates the tool head to select the input tool (described in hardware notes Tool Description)
* __home_callback(<GPIO pin>, <input level>, <tick>)
	* Function called when the home sensor is pulled low
	* Parameters are defined by the pigpio library, not used for this application

# Initialisation
* Initialise Stepper motor
* Rotate to blank face
* Test movement, one full rotation in expected steps

# Tool Select
* Want to minimise rotation distance
* Dependant on the current tool (green) and desired tool (blue)
```
0         1        2(blue)      3        4      5(green)     6	     7
```
* Maximum distance is 4 - direction doesn’t matter
* Movement possibilities of: (where -ve is reverse movement)
```
-3(blue)  -2	     -2	     0(green)	  1	   2	     3	      4
```	
* Need to translate the current tool to zero i.e subtract the current tool from the desired tool
				T_adj=T_desired−T_curr
				i.e〖 T〗_adj=2 −5=−3
				
* But need a way to easily circulate from -3 back to 4 if there is an overflow
	* i.e For current of 6 and desired of 0
				T_adj=T_desired−T_curr
T_adj=0−6=−6
	* This should be a T_adj=2
	* Thus if the found T_adj  is less than -3, simply add 8 to get the real adjusted number
* With this number between -3 and 4, we can move the tool
* -ve numbers are rotations backwards
* +ve numbers are rotations forwards

# Known Issues
* Home Spin:
	* Occasionally when rotating to the home position the tool is perform a full rotation, passing the home position once before only stopping on the second pass
	* Cause is unknown, seems as if the first callback never occurs
	* As the second rotation is caught it doesn't seem like an issue with the sensor
	* An issue/delay in linking the callback perhaps, however it is not always an issue