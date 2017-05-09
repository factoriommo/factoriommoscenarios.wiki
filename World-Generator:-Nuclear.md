# World generator: Nuclear
[nuclear.lua](../blob/master/nuclear.lua)
## Function
This world starts with a fully functional Nuclear reactor capable of producing 2.4GW of power.  The reactor has been pre-supplied with `HOURS_OF_FUEL` hours of fuel.  Regular boilers and solar technologies have been disabled.  Goal is to launch a rocket or refuel the reactor before the reactor runs out of fuel.
## Configuration
Update `HOURS_OF_FUEL` with the number of hours before reactor shuts down.
## TODO: 
* Allow solar tech research, but disallow placing solar or accumulator entities.
