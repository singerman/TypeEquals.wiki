# Arduino Code Blocks 12/17/16

>// Wes O TypeEquals Arduino code-plan 11/28/16 

*long UVsensor = analogRead(0); //read first analog (UV sensor)

*long Photocell = analogRead(1); //read second analog (Photocell)

*long Airtemp = analogRead(2); //read third analog (Air Temperature)

     void setup() { 
     Serial.begin(9600); // initialize the serial communication:
     }

     void loop() {
     UVsensor = analogRead(0); //read first analog (UV sensor)
     Photocell = analogRead(1); //read second analog (Photocell)
     Airtemp = analogRead(2); //read third analog (Air Temperature)

     Serial.print(analogRead(UVsensor), DEC); //first analog (UV sensor)
     Serial.print(",");
     Serial.print(analogRead(Photocell), DEC); //second analog (Photocell)
     Serial.print(",");
     Serial.print(analogRead(Airtemp), DEC); //third analog (Air Temperature)
     Serial.println();
     delay(1000);
     }

// https://www.processing.org/tutorials/data/ //

// http://meettechniek.info/embedded/arduino-analog.html //

// http://wiring.org.co/learning/basics/sendingmultipledata.html //

