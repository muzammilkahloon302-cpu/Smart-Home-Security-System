# Smart-Home-Security-System
An Arduino-based Smart Home Security System that detects unauthorized movement using a PIR motion sensor, activates an alarm, controls a servo door lock, and displays system status on a 16x2 LCD. The system is designed to improve home security through real-time monitoring and automated responses.

# Smart Home Security System

## Overview

The Smart Home Security System is an Arduino-based project designed to improve home safety through automatic intrusion detection. The system continuously monitors the surrounding area using a PIR motion sensor. When motion is detected, the Arduino activates a buzzer alarm, illuminates a warning LED, locks the door using a servo motor, and displays the system status on a 16x2 LCD.

The project demonstrates the integration of multiple sensors and actuators to create a reliable and cost-effective home security solution.

---

<img width="512" height="279" alt="image" src="https://github.com/user-attachments/assets/6ae292c6-a843-4e95-a42b-817aabda1920" />


## Features

- Motion detection using PIR Sensor
- Automatic alarm activation
- Servo-controlled door lock
- LCD status display
- Visual warning using LEDs
- Low-cost embedded security solution
- Expandable with IoT and GSM notifications

---

## Components Used

- Arduino Uno
- PIR Motion Sensor (HC-SR501)
- SG90 Servo Motor
- Active Buzzer
- 16x2 LCD Display
- 10K Potentiometer
- Red LED
- Green LED
- 220Ω Resistors
- Breadboard
- Jumper Wires
- USB Cable

---

## Software Used

- Arduino IDE

---

## Working Principle

The PIR motion sensor continuously monitors the environment for movement.

When motion is detected:

- Arduino activates the buzzer.
- Red LED turns ON.
- Servo motor locks the door.
- LCD displays "Intruder Detected!"

When no motion is detected:

- Alarm is OFF.
- Green LED remains ON.
- LCD displays "System Secure".
- Servo returns to unlocked position.

---

## Applications

- Home Security
- Office Security
- Warehouse Monitoring
- Laboratory Protection
- Smart Buildings
- Intruder Detection Systems

---

## Future Improvements

- GSM SMS Alerts
- Wi-Fi Notifications
- ESP32 IoT Dashboard
- Face Recognition
- RFID Access Control
- Fingerprint Authentication
- Mobile Application
- CCTV Camera Integration

---

*** Code ***
/*
  Smart Home Security System
  Author: Muhammad Muzammal Ali

  Components:
  - Arduino Uno
  - PIR Motion Sensor
  - Servo Motor
  - 16x2 LCD
  - Active Buzzer
  - Red LED
  - Green LED
*/

#include <Servo.h>
#include <LiquidCrystal.h>

// LCD Pins
LiquidCrystal lcd(12, 11, 5, 4, 3, 10);

// Servo
Servo doorLock;

// Pin Definitions
const int pirPin = 2;
const int buzzer = 8;
const int redLED = 6;
const int greenLED = 7;
const int servoPin = 9;

int motion = 0;

void setup() {

  pinMode(pirPin, INPUT);
  pinMode(buzzer, OUTPUT);
  pinMode(redLED, OUTPUT);
  pinMode(greenLED, OUTPUT);

  doorLock.attach(servoPin);

  Serial.begin(9600);

  lcd.begin(16, 2);

  lcd.clear();
  lcd.setCursor(0, 0);
  lcd.print("HOME SECURITY");

  lcd.setCursor(0, 1);
  lcd.print("Initializing");

  delay(3000);

  doorLock.write(0);

  digitalWrite(greenLED, HIGH);
  digitalWrite(redLED, LOW);

  lcd.clear();
  lcd.print("System Ready");
}

void loop() {

  motion = digitalRead(pirPin);

  if (motion == HIGH) {

    Serial.println("Motion Detected");

    lcd.clear();
    lcd.setCursor(0,0);
    lcd.print("INTRUDER");

    lcd.setCursor(0,1);
    lcd.print("DETECTED!");

    digitalWrite(redLED, HIGH);
    digitalWrite(greenLED, LOW);

    tone(buzzer,1000);

    doorLock.write(90);

    delay(3000);

  }

  else {

    Serial.println("Area Secure");

    lcd.clear();
    lcd.setCursor(0,0);
    lcd.print("SYSTEM SECURE");

    lcd.setCursor(0,1);
    lcd.print("Monitoring...");

    digitalWrite(redLED, LOW);
    digitalWrite(greenLED, HIGH);

    noTone(buzzer);

    doorLock.write(0);

    delay(500);

  }

}

---

## Author

Muhammad Muzammal Ali
