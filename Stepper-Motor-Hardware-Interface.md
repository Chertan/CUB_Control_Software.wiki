Class which represents a Stepper motor which is connected by a stepper motor driver
with three input pins; enable, direction and step.

# Attributes
* Direction Pin - Used to set direction of motor rotation
* Enable Pin - Used to switch power to the motor
* Step Pin - Used to signal a single step of the motor
* Start Speed - Initial speed of the motor from a stationary position
* Max Speed - Maximum speed of the motor
* Ramp Rate - Rate of speed increase from start to max speeds
	
# Public Functions
* stop()
	* Stops the current operation of the motor
	* Following operations still complete
* e_stop()
	* Flags a permanent stop to the stepper motors
	* Stops all stepper motor classes
	* Used for fatal errors only (complete loss of operation/danger)
* move_steps(<count>, <direction>)
	* Move steps equal to the input count in the input direction
	* Stops (or does not start) if the emergency stop flag is set
	* Stops if the stop flag is set

# Private Functions
* __startup_motor(<direction>)
	* Sets up the output pins for motor operation
	* Does not start up the motor if the emergency stop flag is true
	* Will reset the soft stop flag
* __disable_motor()
	* Used to set all output pins to low once operation is complete
	* Also called by the stop and e_stop functions
* __step_motor(speed)
	* Pulses the motor then sleeps for some period
	* Sleep duration is related to the input speed
	* Higher the speed, the shorter the sleep duration

# Initialisation
* Initialise stop_motor Event flag (Default starts clear)
* Set step pin to output set low
* Set Enable pin to output set low
* Set direction pin to output set low
