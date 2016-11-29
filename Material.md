### Arduino Material

* Arduino Nano

* 3 Pressure detector

* 3 RGB leds

* Bluetooth

* Cables

* Battery

### Model Materials

* Plastic bracelet

* Ice skate

* Shoe insole





#### Arduino Nano

We have bought two Arduinos Nano to elaborate our project and we have checked it's correct use using the following simple code onn a blinking led. The result was positive, and the Arduino worked well.

```C

int led=12;

void setup() {
  pinMode(led, OUTPUT);

  Serial.begin(9600);
}

void loop() {
digitalWrite(led, HIGH);
delay(500);
digitalWrite(led,LOW);
delay(500);

}

```

* 3 RGB leds

In order to know how the RGB LEDs work, we create simple code to learn how to use them. The following codes are, firstly a simple blinking led in three colors, and secondly the same blinking but activated with a button. 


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
```C

int led1R = 13;
int led1G = 11;
int led1B = 12;
int but = 8;

///****************************************************
/// FUNCTIONS

void red() {
  digitalWrite(led1R, LOW);
  digitalWrite(led1G, HIGH);
  digitalWrite(led1B, HIGH);

}
void green() {
  digitalWrite(led1R, HIGH);
  digitalWrite(led1G, LOW);
  digitalWrite(led1B, HIGH);

}
void blue() {
  digitalWrite(led1R, HIGH);
  digitalWrite(led1G, HIGH);
  digitalWrite(led1B, LOW);

}
void off() {
  digitalWrite(led1R, HIGH);
  digitalWrite(led1G, HIGH);
  digitalWrite(led1B, HIGH);

}

///****************************************************
///SETUP

void setup() {
  pinMode(led1R, OUTPUT);
  pinMode(led1G, OUTPUT);
  pinMode(led1B, OUTPUT);
  pinMode(but, INPUT);
  Serial.begin(9600);


}

///****************************************************
///LOOP

void loop() {

  int button = digitalRead(but);

  if (button == 1) {
    red();
    delay(1000);
    green();
    delay(1000);
    blue();
    delay(1000);

  } else {
    off();

    Serial.println(but);

  }

}


```





