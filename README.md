# Arduino Cheat Sheet

Essential Arduino programming commands, functions, and hardware interfacing for embedded projects.

---

## Table of Contents
- [Basic Setup](#basic-setup)
- [Core Functions](#core-functions)
- [Digital I/O](#digital-io)
- [Analog I/O](#analog-io)
- [Serial Communication](#serial-communication)
- [Timing Functions](#timing-functions)
- [Libraries & Sensors](#libraries--sensors)
- [Hardware Interfacing](#hardware-interfacing)

---

## Basic Setup

### Arduino IDE Setup
```cpp
// Basic Arduino sketch structure
void setup() {
  // Initialization code - runs once
  Serial.begin(9600);           // Initialize serial communication
  pinMode(LED_BUILTIN, OUTPUT); // Set pin mode
}

void loop() {
  // Main code - runs repeatedly
  digitalWrite(LED_BUILTIN, HIGH);
  delay(1000);
  digitalWrite(LED_BUILTIN, LOW);
  delay(1000);
}
```

### Board Selection
| Board | Microcontroller | Digital Pins | Analog Pins | Flash Memory |
|-------|-----------------|--------------|-------------|--------------|
| Arduino Uno | ATmega328P | 14 | 6 | 32 KB |
| Arduino Mega | ATmega2560 | 54 | 16 | 256 KB |
| Arduino Nano | ATmega328P | 14 | 8 | 32 KB |
| ESP32 | ESP32 | 34 | 18 | 4 MB |
| ESP8266 | ESP8266 | 17 | 1 | 4 MB |

## Core Functions

### Setup and Loop
| Function | Description | Example |
|----------|-------------|---------|
| `setup()` | Initialization function | `void setup() { }` |
| `loop()` | Main execution loop | `void loop() { }` |

### Pin Configuration
| Function | Description | Example |
|----------|-------------|---------|
| `pinMode(pin, mode)` | Set pin mode | `pinMode(13, OUTPUT)` |
| `INPUT` | Input mode constant | `pinMode(2, INPUT)` |
| `OUTPUT` | Output mode constant | `pinMode(13, OUTPUT)` |
| `INPUT_PULLUP` | Input with pullup resistor | `pinMode(2, INPUT_PULLUP)` |

## Digital I/O

### Digital Operations
| Function | Description | Example |
|----------|-------------|---------|
| `digitalWrite(pin, value)` | Write digital value | `digitalWrite(13, HIGH)` |
| `digitalRead(pin)` | Read digital value | `int state = digitalRead(2)` |
| `HIGH` | Logic high (5V/3.3V) | `digitalWrite(13, HIGH)` |
| `LOW` | Logic low (0V) | `digitalWrite(13, LOW)` |

### Examples
```cpp
// LED Control
int ledPin = 13;
void setup() {
  pinMode(ledPin, OUTPUT);
}

void loop() {
  digitalWrite(ledPin, HIGH);  // Turn on LED
  delay(1000);                 // Wait 1 second
  digitalWrite(ledPin, LOW);   // Turn off LED
  delay(1000);                 // Wait 1 second
}

// Button Input
int buttonPin = 2;
int ledPin = 13;

void setup() {
  pinMode(buttonPin, INPUT_PULLUP);
  pinMode(ledPin, OUTPUT);
}

void loop() {
  if (digitalRead(buttonPin) == LOW) {
    digitalWrite(ledPin, HIGH);  // Button pressed, turn on LED
  } else {
    digitalWrite(ledPin, LOW);   // Button released, turn off LED
  }
}
```

## Analog I/O

### Analog Functions
| Function | Description | Example |
|----------|-------------|---------|
| `analogRead(pin)` | Read analog value (0-1023) | `int sensorValue = analogRead(A0)` |
| `analogWrite(pin, value)` | PWM output (0-255) | `analogWrite(9, 128)` |
| `map(value, fromLow, fromHigh, toLow, toHigh)` | Scale values | `map(analogRead(A0), 0, 1023, 0, 255)` |

### Examples
```cpp
// Potentiometer Reading
int potPin = A0;

void setup() {
  Serial.begin(9600);
}

void loop() {
  int sensorValue = analogRead(potPin);
  float voltage = sensorValue * (5.0 / 1023.0);
  Serial.print("Voltage: ");
  Serial.println(voltage);
  delay(500);
}

// PWM LED Brightness
int ledPin = 9;
int brightness = 0;
int fadeAmount = 5;

void loop() {
  analogWrite(ledPin, brightness);
  brightness += fadeAmount;
  
  if (brightness <= 0 || brightness >= 255) {
    fadeAmount = -fadeAmount;
  }
  delay(30);
}
```

## Serial Communication

### Serial Functions
| Function | Description | Example |
|----------|-------------|---------|
| `Serial.begin(baud)` | Initialize serial | `Serial.begin(9600)` |
| `Serial.print(data)` | Print data | `Serial.print("Hello")` |
| `Serial.println(data)` | Print with newline | `Serial.println("World")` |
| `Serial.available()` | Check for incoming data | `if (Serial.available())` |
| `Serial.read()` | Read one byte | `char c = Serial.read()` |
| `Serial.readString()` | Read string until timeout | `String data = Serial.readString()` |

### Examples
```cpp
// Serial Monitor Communication
void setup() {
  Serial.begin(9600);
  Serial.println("Arduino Ready!");
}

void loop() {
  if (Serial.available()) {
    String command = Serial.readString();
    command.trim();
    
    if (command == "LED_ON") {
      digitalWrite(13, HIGH);
      Serial.println("LED turned ON");
    } else if (command == "LED_OFF") {
      digitalWrite(13, LOW);
      Serial.println("LED turned OFF");
    }
  }
}

// Data Logging
void logSensorData() {
  float temperature = analogRead(A0) * (5.0 / 1023.0) * 100;
  
  Serial.print("Time: ");
  Serial.print(millis());
  Serial.print(", Temp: ");
  Serial.print(temperature);
  Serial.println("°C");
}
```

## Timing Functions

### Time-Related Functions
| Function | Description | Example |
|----------|-------------|---------|
| `delay(ms)` | Pause execution | `delay(1000)` |
| `delayMicroseconds(us)` | Microsecond delay | `delayMicroseconds(10)` |
| `millis()` | Milliseconds since start | `unsigned long time = millis()` |
| `micros()` | Microseconds since start | `unsigned long time = micros()` |

### Non-blocking Timing
```cpp
// Blink LED without delay
unsigned long previousMillis = 0;
const long interval = 1000;
int ledState = LOW;

void loop() {
  unsigned long currentMillis = millis();
  
  if (currentMillis - previousMillis >= interval) {
    previousMillis = currentMillis;
    
    if (ledState == LOW) {
      ledState = HIGH;
    } else {
      ledState = LOW;
    }
    
    digitalWrite(ledPin, ledState);
  }
}
```

## Libraries & Sensors

### Common Libraries
```cpp
#include <SoftwareSerial.h>  // Software serial
#include <Wire.h>            // I2C communication
#include <SPI.h>             // SPI communication
#include <EEPROM.h>          // EEPROM storage
#include <Servo.h>           // Servo control
#include <LiquidCrystal.h>   // LCD display
#include <DHT.h>             // Temperature/humidity sensor
```

### Sensor Examples
```cpp
// DHT22 Temperature/Humidity
#include <DHT.h>
#define DHTPIN 2
#define DHTTYPE DHT22
DHT dht(DHTPIN, DHTTYPE);

void setup() {
  Serial.begin(9600);
  dht.begin();
}

void loop() {
  float humidity = dht.readHumidity();
  float temperature = dht.readTemperature();
  
  if (!isnan(humidity) && !isnan(temperature)) {
    Serial.print("Humidity: ");
    Serial.print(humidity);
    Serial.print("% Temperature: ");
    Serial.print(temperature);
    Serial.println("°C");
  }
  delay(2000);
}

// Ultrasonic Sensor (HC-SR04)
int trigPin = 9;
int echoPin = 10;

long readDistance() {
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);
  
  long duration = pulseIn(echoPin, HIGH);
  long distance = duration * 0.034 / 2;
  
  return distance;
}
```

## Hardware Interfacing

### I2C Communication
```cpp
#include <Wire.h>

// I2C Master
void setup() {
  Wire.begin();        // Initialize as master
  Serial.begin(9600);
}

void loop() {
  Wire.beginTransmission(8); // Address 8
  Wire.write("Hello");       // Send data
  Wire.endTransmission();    // Stop transmitting
  delay(500);
}

// I2C Slave
void setup() {
  Wire.begin(8);                // Address 8
  Wire.onReceive(receiveEvent); // Register event
  Serial.begin(9600);
}

void receiveEvent(int bytes) {
  while (Wire.available()) {
    char c = Wire.read();
    Serial.print(c);
  }
  Serial.println();
}
```

### SPI Communication
```cpp
#include <SPI.h>

void setup() {
  SPI.begin();
  SPI.setDataMode(SPI_MODE0);
  SPI.setClockDivider(SPI_CLOCK_DIV16);
  Serial.begin(9600);
}

void loop() {
  byte response = SPI.transfer(0x41); // Send 'A'
  Serial.println(response, HEX);
  delay(1000);
}
```

### Interrupts
```cpp
// External interrupt
volatile boolean flag = false;

void setup() {
  pinMode(2, INPUT_PULLUP);
  attachInterrupt(digitalPinToInterrupt(2), buttonPressed, FALLING);
  Serial.begin(9600);
}

void loop() {
  if (flag) {
    Serial.println("Button was pressed!");
    flag = false;
  }
}

void buttonPressed() {
  flag = true; // Set flag in interrupt
}
```

## Advanced Examples

### WiFi Connection (ESP32/ESP8266)
```cpp
#include <WiFi.h>

const char* ssid = "your_wifi_name";
const char* password = "your_wifi_password";

void setup() {
  Serial.begin(115200);
  WiFi.begin(ssid, password);
  
  while (WiFi.status() != WL_CONNECTED) {
    delay(1000);
    Serial.println("Connecting to WiFi...");
  }
  
  Serial.println("WiFi connected!");
  Serial.print("IP address: ");
  Serial.println(WiFi.localIP());
}
```

### MQTT Client
```cpp
#include <WiFi.h>
#include <PubSubClient.h>

WiFiClient espClient;
PubSubClient client(espClient);

void callback(char* topic, byte* payload, unsigned int length) {
  String message = "";
  for (int i = 0; i < length; i++) {
    message += (char)payload[i];
  }
  Serial.println("Message: " + message);
}

void setup() {
  Serial.begin(115200);
  // WiFi setup...
  
  client.setServer("mqtt.broker.com", 1883);
  client.setCallback(callback);
}

void loop() {
  if (!client.connected()) {
    reconnect();
  }
  client.loop();
  
  // Publish sensor data
  float temp = 25.5;
  client.publish("sensors/temperature", String(temp).c_str());
  delay(5000);
}
```

---

## Resources
- [Arduino Reference](https://www.arduino.cc/reference/en/)
- [Arduino Libraries](https://www.arduino.cc/reference/en/libraries/)
- [ESP32 Documentation](https://docs.espressif.com/projects/esp-idf/en/latest/)
- [Arduino Forum](https://forum.arduino.cc/)

---
*Originally compiled from various sources. Contributions welcome!*