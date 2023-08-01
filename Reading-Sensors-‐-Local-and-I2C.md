


In this lab we look at reading a basic IR Proximity Sensor.

Here's a link to the type of sensor on Amazon:

[https://www.amazon.com/s?k=ir+proximity+sensor](https://www.amazon.com/s?k=ir+proximity+sensor)


Other topics we'll be introducing is the use of a _"struct"_ to help organize our variables. This will seem more effort than it's worth in this small application but it will be very helpful as we add more sensors.


[ Arduino Reference](https://www.arduino.cc/reference/en/)


**Important Concepts**


**Comparison Operators**

`!= (not equal to)`

`< (less than)`

`<= (less than or equal to)`

`== (equal to)`

`> (greater than)`

`>= (greater than or equal to)`


NOTE:
= (assignment operator) This is not an equality statement but rather "this thing" is "this thing".

Example:

mySensor = analogRead(4);


## **Local Read**

In the first section we'll read the sensor locally. Meaning, we'll have the sensor on the slave device and read it on the slave, and light an LED that is also on the slave. No I2C yet.
We'll print the data in the Serial Monitor and have it light and LED when triggered.



## **I2C Read**

In this section we'll read the sensor data from the slave, on the master .
After reading the sensor data, we'll light an LED on the master when the sensor is triggered.
We'll also have the LED still lighting on the slave. This will show us if there is any noticeable latency.


Here is the code for each Arduino and you can find the .ino files in the repo.


### **LOCAL SENSOR READ - On Slave Arduino**

```cpp


void setup() {
  // put your setup code here, to run once:
Serial.begin(9600);
pinMode(14, INPUT);
pinMode(6, OUTPUT);

}

void loop() {
  // put your main code here, to run repeatedly:

int sensor01 = digitalRead(14);
Serial.println(sensor01);

if (sensor01 == 0)
{
analogWrite(6, 120);
}
else{
analogWrite(6, 0);

}



}



```



### **I2C SENSOR READ**
### **MASTER**

```cpp


#include <Wire.h>
#define SLAVE_ADDRESS 0x04



struct SensorData {
  int sensor01;
  int sensor02;
};

SensorData sdata; // Declare sensor data variable at global scope


void setup() {
  // put your setup code here, to run once:

Serial.begin(9600);
Wire.begin(); // join i2c bus as master

}

void loop() {
  // put your main code here, to run repeatedly:

  // Request sensor data from slave
  Wire.requestFrom(SLAVE_ADDRESS, sizeof(sdata));

Wire.readBytes((byte*)&sdata, sizeof(sdata));
  Serial.print("Sensor 1: ");
  Serial.println(sdata.sensor01);
//delay (100); //this is for latency testing - enable this and watch what happens

if (sdata.sensor01 == 0){
  analogWrite(9,150);
}
else{
  analogWrite(9,0);
}


}


void talk(){
\\ This will eventually be to hold the I2C reading process so it can be called with a simple format in the loop 
}



```

### **SLAVE**



```cpp


#include <Wire.h>

#define SLAVE_ADDRESS 0x04

struct SensorData {
  int sensor01;
  //int sensor02; // This line is commented out until we add more sensors
};

SensorData sdata; // Declaring sensor data variable at global scope

void setup() {
  Serial.begin(9600);
  pinMode(14, INPUT);
  //pinMode(18, INPUT); // This line can be commented out if you're not using sensor02 
  pinMode(6, OUTPUT);
  Wire.begin(SLAVE_ADDRESS); // join i2c bus as slave with address 0x04
  Wire.onRequest(requestEvent); // Register the requestEvent function
}

void loop() {
  if (sdata.sensor01 == 0){
    analogWrite(6, 140);
  } else {
    analogWrite(6, 0);
  }
}

void requestEvent() {
  sdata.sensor01 = digitalRead(14);
  //sdata.sensor02 = digitalRead(18); // This line can be commented out if you're not using sensor02
  Serial.println(sdata.sensor01);
  Wire.write((byte*)&sdata, sizeof(sdata));
}



```





