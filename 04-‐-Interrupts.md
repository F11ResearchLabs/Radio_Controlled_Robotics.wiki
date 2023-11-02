**Overview**
Interrupt the current code immediately.
In our case we’ll have a program that blinks an LED and then when the switch is pressed it will immediately stop the loop and make the LED solid.




**Without Interrupt**

```C++
// Without Interrupt
int buttonPin = 7; // Define pin number for button
int ledPin = 4; // Define pin number for LED

void setup() {
  
  pinMode(ledPin, OUTPUT); // Set LED pin as output
  pinMode(buttonPin, INPUT_PULLUP); // Set button pin as input with pull-up resistor
 }

void loop() {

  while (digitalRead(buttonPin) == LOW) { // While button is not pressed
    digitalWrite(ledPin, HIGH); // Turn on LED
  }
    digitalWrite(ledPin, HIGH); // Turn on LED
    delay(1000); // Wait for 500ms
    digitalWrite(ledPin, LOW); // Turn off LED
    delay(1000); // Wait for 500ms
    digitalWrite(ledPin, HIGH); // Turn on LED
    delay(1000); // Wait for 500ms
    digitalWrite(ledPin, LOW); // Turn off LED
    delay(1000); // Wait for 500ms

}
```



**With Interrupt**

```C++
// With Interrupt
int buttonPin = 7; // Define pin number for button
int ledPin = 4; // Define pin number for LED

void setup() {
  
  pinMode(ledPin, OUTPUT); // Set LED pin as output
  pinMode(buttonPin, INPUT_PULLUP); // Set button pin as input with pull-up resistor
  attachInterrupt(digitalPinToInterrupt(buttonPin), pressedBlink, CHANGE);
}

void loop() {

    digitalWrite(ledPin, HIGH); // Turn on LED
    delay(1000); // Wait for 500ms
    digitalWrite(ledPin, LOW); // Turn off LED
    delay(1000); // Wait for 500ms
    digitalWrite(ledPin, HIGH); // Turn on LED
    delay(1000); // Wait for 500ms
    digitalWrite(ledPin, LOW); // Turn off LED
    delay(1000); // Wait for 500ms

}

void pressedBlink(){

  while (digitalRead(buttonPin) == LOW) { // While button is not pressed
    digitalWrite(ledPin, HIGH); // Turn on LED
  }

}
```


