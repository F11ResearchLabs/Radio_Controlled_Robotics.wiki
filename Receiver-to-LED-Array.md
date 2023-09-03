To accommodate for the variation in the switch signal, we can modify the if statements to check for a range of pulse durations rather than a specific value.

Here's the code with a +-100ms tolerance:


CODE

```C++
int receiverPin = 2; // the pin the receiver signal is connected to
int pulseDuration; // variable to hold the pulse duration
int ledPin = 13; // the pin the LED is connected to
int ledState = LOW; // variable to hold the LED state

void setup() {
  pinMode(receiverPin, INPUT);
  pinMode(ledPin, OUTPUT);
  Serial.begin(9600);
}

void loop() {
  // read the pulse duration from the receiver channel
  pulseDuration = pulseIn(receiverPin, HIGH);

  // print the pulse duration to the serial monitor
  Serial.print("Pulse duration: ");
  Serial.println(pulseDuration);

  // control the LED based on the pulse duration
  if (pulseDuration >= 900 && pulseDuration <= 1100) {
    digitalWrite(ledPin, LOW); // turn off the LED
    delay(1000); // wait for 1 second
  } else if (pulseDuration >= 1400 && pulseDuration <= 1600) {
    digitalWrite(ledPin, ledState); // toggle the LED state
    ledState = !ledState;
    delay(1000); // wait for 1 second
  } else if (pulseDuration >= 1900 && pulseDuration <= 2100) {
    digitalWrite(ledPin, ledState); // toggle the LED state
    ledState = !ledState;
    delay(100); // wait for 0.1 seconds
  }
}
```