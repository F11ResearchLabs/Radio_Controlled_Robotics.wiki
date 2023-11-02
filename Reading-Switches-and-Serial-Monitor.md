**Overview**


In this exercise we’ll be looking at how to blink an LED with a switch.
You will need to solder a momentary switch to 

As a small variance, we’ll be using the “const int” operator rather than the “#define”.




**Concepts**

Reading the state of an input into a variable

Using ! to flip a value
	X = true 
	!X = false

Pullup and pulldown





**Example 1**

This code uses a switch connected to a digital input pin to turn an LED on and off, and it also prints the state of the switch to the serial monitor.

```C++
// Example 1
const int buttonPin = 6; // Define pin number for button
const int ledPin = 4; // Define pin number for LED

void setup() {
pinMode(buttonPin, INPUT_PULLUP); // Set button pin as input with pull-up resistor
pinMode(ledPin, OUTPUT); // Set LED pin as output
Serial.begin(9600); // Initialize serial communication
}

void loop() {
int buttonState = digitalRead(buttonPin); // Read state of button
digitalWrite(ledPin, buttonState); // Set LED state to button state
Serial.println(buttonState); // Print button state to serial monitor
delay(10); // Wait for 10ms
}
```


Note that in this example, we are using the internal pull-up resistor of the Arduino's digital input pin to avoid the need for an external resistor. 

Without a pull-up resistor, the input pin would be floating, and it could pick up interference from the environment, causing false readings. By enabling the internal pull-up resistor with the `INPUT_PULLUP` parameter in `pinMode()`, we ensure that the input pin is pulled HIGH when the button is not pressed. When the button is pressed, it grounds the input pin, pulling it LOW, and we can detect this with `digitalRead()`.


**Example 2**


You can easily change the code so that the LED is turned on when the button is pressed instead of when the button is released. To do this, you can invert the logic of the `digitalRead()` function.

```C++
// Example 2
const int buttonPin = 6; // Define pin number for button
const int ledPin = 4; // Define pin number for LED

void setup() {
pinMode(buttonPin, INPUT_PULLUP); // Set button pin as input with pull-up resistor
pinMode(ledPin, OUTPUT); // Set LED pin as output
Serial.begin(9600); // Initialize serial communication
}

void loop() {
int buttonState = digitalRead(buttonPin); // Read state of button
int ledState = !buttonState; // Invert button state to turn on LED when button is pressed
digitalWrite(ledPin, ledState); // Set LED state to inverted button state
Serial.println(buttonState); // Print button state to serial monitor
delay(10); // Wait for 10ms
}
```

In this code, we use the `!` (NOT) operator to invert the value of `buttonState`, which is HIGH when the button is not pressed and LOW when the button is pressed. By inverting this value, `ledState` will be HIGH when the button is pressed and LOW when the button is not pressed. We then use `digitalWrite()` to set the state of the LED to `ledState`, which will turn the LED on when the button is pressed.

Note that we also need to invert the state we print to the serial monitor to match the new logic.


**Example 3**

Alternatively, if you want to keep the logical state names as `HIGH` and `LOW`, you can use an `if` statement to set a variable to 1 when the button is pressed and 0 when the button is not pressed.

```C++
//Example 3
const int buttonPin = 6; // Define pin number for button
const int ledPin = 4; // Define pin number for LED

void setup() {
  pinMode(buttonPin, INPUT_PULLUP); // Set button pin as input with pull-up resistor
  pinMode(ledPin, OUTPUT); // Set LED pin as output
  Serial.begin(9600); // Initialize serial communication
}

void loop() {
  int buttonState = digitalRead(buttonPin); // Read state of button
  int buttonPressed = 0; // Initialize variable to 0
  if (buttonState == LOW) { // If the button is pressed
    buttonPressed = 1; // Set variable to 1
  }
  digitalWrite(ledPin, buttonPressed); // Set LED state to buttonPressed variable
  Serial.println(buttonState); // Print button state to serial monitor
  delay(10); // Wait for 10ms
}
```


In this code, we use an `if` statement to check if the button is pressed by testing if the `buttonState` variable is equal to `LOW`. If the button is pressed, we set the `buttonPressed` variable to 1, otherwise, we leave it at 0. We then set the state of the LED to the value of the `buttonPressed` variable, and we print the state of the button to the serial monitor as `buttonState`.