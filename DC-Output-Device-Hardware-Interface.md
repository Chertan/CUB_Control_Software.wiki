Class which represents a output device with a DC output which can be activated in both directions
The Embosser coils and Paper Feed DC motors are both such devices

# Attributes
* Direction Pin - Used to set the direction of the DC voltage output
* Enable Pin - Activates the output
	
# Public Functions
* stop()
	* Stops current output of the DC device
	* No affect on following operations
* e_stop()
	* Flags a permanent stop to the DC output
	* Stops all DC Motor class device output
	* Used for fatal errors only (complete loss of operation/danger)
* pulse(<direction>, [<duration>]) 
	* Pulses the output in the given direction
* swap_pulse(<start_direction>, [<duration (sec) >], [<combine stop (True | False) >])
	* Pulses the output in the given start direction
	* Then pulses the output in the reverse direction
	* Can set duration of each pulse with the optional duration parameter in seconds
	* Can set the all stop flag to false to require separate calls to stop for each pulse
		* i.e. Default (True) will result in a single call to stop() stopping both forward and reverse pulses
		* False behaviour would mean a call to stop() stops the current operation but the reverse operation will still complete, requiring another call to stop() to stop it also
		* Useful for stopping pulses on separate conditions e.g. Pulse till sensor is false, reverse till true

# Private Functions
* __enable_output(<direction>)
	* Enables the DC output in the direction input
	* Sets the direction pin as per needed and pulls the enabled pin high
* __disable_output()
	* Deactivates the output and resets the direction to default
	* Pulls both enable and direction pins low
* __pulse_for(<time>, <direction>)
	* Used to output pulses of input time length
	* Performs a wait on the stop flag to ensure output stops when set without polling

# Initialisation
* Initialise stop_output Event flag (Default starts clear)
* Set enable pin as output set to low
* Set direction pin as output set low
