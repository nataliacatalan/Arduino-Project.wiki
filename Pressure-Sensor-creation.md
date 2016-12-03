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