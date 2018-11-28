# Iteration 1: Working tutorial system (breadboarded, unmodified tutorial)  
## Component-level tests:
### Transceivers:
* Capable of transmitting and receiving accurate data over very short unobstructed range (~20 feet)
* Capable of transmitting and receiving accurate data over very short obstructed range (~20 feet, through        
  reasonable obstructions that might be present during launch)
* Capable of transmitting and receiving accurate data over short unobstructed range (~800 feet)
* Capable of transmitting and receiving accurate data over short obstructed range (~800 feet, through reasonable 
  obstructions that might be present during launch)
* Capable of transmitting and receiving accurate data over medium unobstructed range (~1600 feet)
* Capable of transmitting and receiving accurate data over medium obstructed range (~1600 feet, through reasonable 
  obstructions that might be present during launch)
* Capable of transmitting and receiving accurate data over max unobstructed range of FU3 mode (~3200 feet)
* Capable of transmitting and receiving accurate data over max obstructed range of FU3 mode (~3200 feet, through 
  reasonable obstructions that might be present during launch)
* Test transceiver reconnect after max range is exceeded
### GPS breakout:
* GPS breakout provides reasonable coordinates (within 5 meters of actual coordinates)
* GPS breakout provides coordinates at sufficient frequency of 1-10 Hz
* GPS breakout gets a fix in a reasonable amount of time
* GPS breakout gets a fix with non-ideal orientation (facing down)
* Determine whether external antenna is necessary 
## System-level tests:
* Capable of handshaking to initiate communication
* Baud rate is reasonable for receiving GPS coordinates within reasonable amount of time 
* Transmits valid GPS data over very short unobstructed range (~20 feet)
* Transmits valid GPS data over short unobstructed range (~800 feet)
* Transmits valid GPS data over medium unobstructed range (~1600 feet)
* Transmits valid GPS data over max unobstructed range in FU3 mode (~3200 feet)

***

# Iteration 2: Extended range system (breadboarded, changed to FU4 mode, change to desired antennae) 
## System-level tests:
* Capable of handshaking to initiate communication
* Baud rate is reasonable for receiving GPS coordinates within reasonable amount of time 
* Transmits valid GPS data over very short unobstructed range (~20 feet)
* Transmits valid GPS data over short unobstructed range (~800 feet)
* Transmits valid GPS data over medium unobstructed range (~1600 feet)
* Transmits valid GPS data over long unobstructed range in mode (~3200 feet)
* Transmits valid GPS data over very long unobstructed range (~4500 feet)
* Transmits valid GPS data over max unobstructed range in FU4 mode (~5900 feet)

***

# Iteration 3: Flight-ready (off breadboard)
## Component-level tests:
### Integrated PCB Route
* Successfully transplanted SMD parts from component boards to main PCB board
    *  Each component section tested individually for functionality based on previous iterations’ tests
    *  No obvious physical damage from heat
### Isolated Assembly Route
*  Each component screwed into respective locations
*  No mismatch between holes that could lead to PCB stress
*  Individual components reiterated with previous extended range system tests
## System-level tests:
### Components’ physical security
* System can withstand sudden physical movements (repeated shaking and sudden linear and angular 
  acceleration/deceleration)
### System functionality
* Reiterate previous extended range tests with new system




