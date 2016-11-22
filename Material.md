### Arduino Material

* Arduino

* 3 Pressure detector

* 3 RGB leds 
..* In order to know how the RGB LEDs work, we create simple code to learn how to use them. The following codes are, firstly the simple blinking led in three colors, and secondly the sambe blinking but activated with a button.
```C

int led1R = 13;
int led1G = 11;
int led1B = 12;


void setup() {
  pinMode(led1R, OUTPUT);
  pinMode(led1G, OUTPUT);
  pinMode(led1B, OUTPUT);


}

void loop() {

  digitalWrite(led1R, LOW);
  digitalWrite(led1G, HIGH);
  digitalWrite(led1B, HIGH);
  delay(1000);
  digitalWrite(led1R, HIGH);
  digitalWrite(led1G, LOW);
  digitalWrite(led1B, HIGH);
  delay(1000);
  digitalWrite(led1R, HIGH);
  digitalWrite(led1G, HIGH);
  digitalWrite(led1B, LOW);
  delay(1000);
}
```

* Bluetooth

* Cables

* Battery

### Model Materials

* Plastic bracelet

* Ice skate

* Shoe insole



