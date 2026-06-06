# Task 1 – Temperature Monitoring & LCD Display

## Objective

To read temperature data from a temperature sensor and display the current temperature on a 16x2 LCD display in real time using Arduino. The project demonstrates sensor interfacing, LCD communication, and real-time monitoring.

## Components Used

- Arduino UNO / ESP32
- Temperature Sensor (DHT22 / TMP36)
- 16x2 LCD Display
- Breadboard
- Jumper Wires

## Software Used

- Arduino IDE
- Tinkercad / Wokwi Simulator
- LiquidCrystal_I2C Library
- DHT Sensor Library

## Circuit Connections

### Temperature Sensor

| Sensor Pin | Arduino |
|------------|----------|
| VCC | 5V |
| DATA | D15 |
| GND | GND |

### LCD 16x2 (I2C)

| LCD Pin | ESP32 |
|----------|--------|
| VCC | 5V |
| GND | GND |
| SDA | GPIO21 |
| SCL | GPIO22 |

## Working Principle

The temperature sensor continuously measures the surrounding temperature and sends the readings to the microcontroller. The microcontroller processes the data and displays the current temperature on the 16x2 LCD display. The temperature values are updated periodically and can also be monitored through the serial monitor.

## Arduino Code

#include <Wire.h>
#include <LiquidCrystal_I2C.h>
#include <DHTesp.h>

LiquidCrystal_I2C lcd(0x27, 16, 2);

const int DHT_PIN = 15;
DHTesp dhtSensor;

void setup() {
  lcd.init();
  lcd.backlight();

  dhtSensor.setup(DHT_PIN, DHTesp::DHT22);
}

void loop() {

  TempAndHumidity data =
      dhtSensor.getTempAndHumidity();

  lcd.clear();

  lcd.setCursor(0,0);
  lcd.print("Temp:");

  lcd.setCursor(0,1);
  lcd.print(data.temperature);
  lcd.print(" C");

  delay(2000);
}

## Output

The LCD successfully displays the real-time temperature measured by the sensor.

Example Output:

Temp:
24.00 C


## Results

- Temperature sensor interfacing completed successfully.
- Real-time temperature values displayed on LCD.
- LCD communication tested and verified.
- Continuous monitoring achieved.


## Conclusion

This project successfully implemented a temperature monitoring system using a temperature sensor and a 16x2 LCD display. The system accurately reads temperature values and displays them in real time, demonstrating the fundamentals of embedded systems, sensor interfacing, and display integration.



Pradhap R

Embedded Systems Internship – Task 1
