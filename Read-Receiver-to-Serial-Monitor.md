This is a preliminary test to simply read the pulse duration from the receiver channel and print it to the serial monitor.

The receiver needs to be on an ANALOG pin.


CODE

```C++
int receiverPin = 21; // the pin the receiver signal is connected to
int pulseDuration; // variable to hold the pulse duration

void setup() {
  pinMode(receiverPin, INPUT);
  Serial.begin(9600);
}

void loop() {
  // read the pulse duration from the receiver channel
  pulseDuration = pulseIn(receiverPin, HIGH);

  // print the pulse duration to the serial monitor
  Serial.print("Pulse duration: ");
  Serial.println(pulseDuration);
}

```