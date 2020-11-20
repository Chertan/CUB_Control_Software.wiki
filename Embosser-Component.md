# Attributes
* embosser - DC Output Device interface object for the Embossing mechanism
* embosserHomeSensor -  PhotoSensor interface object for the embosser home sensor
* startTime - Time reference at the initialisation of the embosser, used to record timings
	
# Public Functions
* `startup()`
	* Runs startup routine for the embosser component
	* Runs test to ensure embosser is not jammed
* `activate([length=PULSE_LEN])`
	* Send the tool head to the home position
	* Returns number of steps taken
* `emergency_stop()`
	* Stops the stepper motor to a state that requires a hard restart of the program
	* For use with fatal errors to disable motor actions.

# Private Functions
* `__home_callback(<GPIO pin>, <input level>, <tick>)`
	* Function called when the home sensor is pulled high by the embosser returning home
	* Parameters are defined by the pigpio library, not used for this application
* `__leave_callback(<GPIO pin>, <input level>, <tick>)`
	* Function called when the home sensor is pulled low by the embossing leaving the home position
	* Parameters are defined by the pigpio library, not used for this application
		
# Initialisation
* Test the activation of embosser
* Checks to ensure the embossing plate leaves and returns to the home position
