# **Sensor Input && Output**

1. ## Input << <em>Light Energy
### Output >> *Solar Irradiance data flow* 

1. ## Input << <em>Air Humidity and Temperature 
### Output >> *Environmental data flow* 

1. ## Input << <em>Ultraviolet Energy 
### Output >> *Environmental data flow* 

![Schematic 1](https://github.com/singerman/TypeEquals/blob/master/Three%2520Pictures/Schematic1.png)

![Schematic 2](https://github.com/singerman/TypeEquals/blob/master/Three%2520Pictures/Schematic2.png)

##  /* Code Plan Set-Up for TypeEquals 
## *  Wes Oler
## */
Library Header Files:
--processing.serial.*

void setup() {

Input:
// read UV sensor
// read Photocell sensor
// read Air Humidity and Temperature sensor
}

void loop() {
  
Processing:
//flash L.E.D. indication light (Red OR Green)
//read Potentiometer
//switch state (On OR Off)

Output:
//Serial.communication out to Visual display (TBD)
//Abstract User interface
}