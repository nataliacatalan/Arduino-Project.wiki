#### 3 RGB leds

Our product should bring three RGB LEDs to indicate various things in one object. So we have to see how it worked an RGB LED to incorporate it into the product and the Arduino.

At first, we thought it Led RGB worked like a normal LED, except that had several inputs for different colours. But when we did the first tests, we realized that RGB LED's operate in a different way. First, the output of the LED must go to the 5V instead of Ground, which is what a normal LED works. Then, we observed that in such as Digital as Analog, the activation of Led’s was reversing than normal. That is, for lighting the LED (Digital) has scheduled LOW instead of HIGH, and turn it off, you should also program in reverse; and lighting the LED (Analog) program has 0 instead of 255, and turn it off, you should also program in reverse. Finally, we note that entries for different LED colours are different between RGB LED's. Therefore, we had to discover what order colours have our input Led's.

We create simple code to learn how to use them. The following codes are, firstly a simple blinking led in three colors, and secondly the same blinking but activated with a button. 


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





