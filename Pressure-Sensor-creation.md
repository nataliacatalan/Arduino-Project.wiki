To elaborate our project, we needed three pressure sensors. We decided to create our own senors using a conductive bag. The elaboration consists in cutting some layers of materia (as we want a sensor that works with hight weights, we put 5 layers of material) and on the top and bottom we placed the two wires making a curl. To maintain everything together, we put some Scotch tape on the surfaces.

Here you can see a picture of our pressure sensors.



The connection with the Arduino board is the following:

![](https://github.com/nataliacatalan/Arduino-Project/blob/master/Fitxer_005(1).jpeg)
![](https://github.com/nataliacatalan/Arduino-Project/blob/master/pressure.jpg)

To calculate the type of resistance we have to put, we calculated the intensity between the different parts of the sensor using a voltmeter and the result was taht the most appropiate is the 50 Ω one.

When we started testing the values with the sensors in the foot, the results were, when the foot wasn't touching the floor, between 200-300 and, when it was touching the floor, from 300 to 450 approx. 

```C
int sensor = A2;
int value;

void setup() {
  pinMode(sensor, INPUT);
  Serial.begin(9600);
}

void loop() {
  value = analogRead(sensor);
  delay(500);
  Serial.println(value);
}
```