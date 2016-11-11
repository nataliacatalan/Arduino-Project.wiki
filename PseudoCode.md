codig per penjar a la wiki el pseudocode

Here we have written the tomabrush pseudocode:
```

int led1R
int led1G
int led1B
int led2R
int led2G
int led2B
int led3R
int led3G
int led3B
int sensor1
int sensor2
int sensor3
int startangel


void setup() {
  // put your setup code here, to run once:

}

void loop() {
  // put your main code here, to run repeatedly:

  if (swichmode == 1) {

    if (startangel == 0) {
      digitalWrite(led1R, LOW)
      digitalWrite(led1G, LOW)
      digitalWrite(led1B, LOW)
      digitalWrite(led2R, LOW)
      digitalWrite(led2G, LOW)
      digitalWrite(led2B, LOW)
      digitalWrite(led3R, LOW)
      digitalWrite(led3G, LOW)
      digitalWrite(led3B, LOW)
    }


    if (sensor2 < XXX millis(3000)) {

      startangel = 1
      analogRead(sensor1);
      analogRead(sensor2);
      analogRead(sensor3);

      if (sensor2 > sensor1 && sensor 2 > sensor3) {
        digitalWrite(led2G, HIGH)
      }

      else if (sensor2 < sensor1 $$ sensor 1 > sensor3) {
        digitalWrite (led2B, HIGH)
        digitalWrite (led1R, HIGH)
      }

      else if (sensor2 < sensor3 $$ sensor 3 > sensor1) {
        digitalWrite (led2B, HIGH)
        digitalWrite (led1R, HIGH)
      }

    }

    if (sensor3 > sensor2 && sensor3 > sensor 1 millis(3000))

      startangel = 0



    }



}

```