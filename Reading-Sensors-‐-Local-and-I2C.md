
# **Reading Sensors - Local and I2C**  


In this lab we look at reading a basic sensor.
Other topics we'll be introducing is the use of a _"struct"_ to help organize our variables. This will seem more effort than it's worth in this small application but it will be very helpful as we add more sensors.

## **Local Read**

In the first section we'll read the sensor locally. Meaning, we'll have the sensor on the slave device and read it on the slave, and light an LED that is also on the slave. No I2C yet.
We'll print the data in the Serial Monitor and have it light and LED when triggered.



## **I2C Read**

In this section on the master we'll read the sensor data from the slave.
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
//delay (100);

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
  //int sensor02;
};

SensorData sdata; // Declare sensor data variable at global scope

void setup() {
  // put your setup code here, to run once:
Serial.begin(9600);
pinMode(14, INPUT);
pinMode(18, INPUT);
pinMode(6, OUTPUT);
Wire.begin(SLAVE_ADDRESS); // join i2c bus as slave with address 0x04
Wire.onReceive(receiveEvent); // When data is received, call function receiveEvent
Wire.onRequest(requestEvent); // Register the requestEvent function
}

void loop() {
  // put your main code here, to run repeatedly:

// this section is to vaidate the sensor struct read function
if (sdata.sensor01 == 0){
  analogWrite (6, 140);
}
  else{
  analogWrite (6, 0);
  }


}





void receiveEvent(int bytesReceived)
{
  while (Wire.available()) // While there is data available
  {
    int command = Wire.read(); // Read the command sent by master
    

  }
}


void requestEvent() {
  // Send the variable value to the master
  // This may be better thought of as ""REQUESTED event" - it isn't requesting anything on the slave

sdata.sensor01 = digitalRead(14);
sdata.sensor02 = digitalRead(2);
Serial.println(sdata.sensor01); // this prints the value of the specified sensor in the serial monitor
  Wire.write((byte*)&sdata, sizeof(sdata));
}





```





