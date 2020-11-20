Class which represents a photo sensor (interrupter, reflector etc)

# Attributes
* Pin Number - GPIO pin of the sensors output line
* True Value - input value from GPIO that represent a "true" reading
	
# Functions
* read_sensor() 
	* Returns true or false dependant on if the input reading matches the true value attribute
* set_rising_callback(<callback>)  
	* Sets the callback function <callback> for the rising edge
* clear_rising_callback()
	* Clears the currently attached callback function for the rising edge
* set_falling_callback(<callback>)
	* Sets the callback function <callback> for the falling edge
* clear_falling_callback()
	* Clears the currently attached callback function for the falling edge
* set_either_callback(<callback>) 
	* Sets the callback function <callback> for either edge
* clear_either_callback() 
	* Clears the currently attached callback function for either edge
	
# Initialisation
* Set pin as input with pull up resistor
* Initialise callback variables as empty
