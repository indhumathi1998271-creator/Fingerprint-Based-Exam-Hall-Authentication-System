# Fingerprint-Based-Exam-Hall-Authentication-System
To design a system that verifies student identity using fingerprint authentication before allowing entry into the exam hall. This reduces proxy attendance, ensures exam integrity, and records attendance digitally.
#include <Adafruit_Fingerprint.h>
#include <SoftwareSerial.h>
#include <LiquidCrystal_I2C.h>

// LCD Setup
LiquidCrystal_I2C lcd(0x27, 16, 2);

// Fingerprint Sensor Setup
SoftwareSerial mySerial(2, 3); // RX, TX
Adafruit_Fingerprint finger = Adafruit_Fingerprint(&mySerial);

// Buzzer and LEDs
int ledGreen = 9;
int ledRed = 8;
int buzzer = 7;

void setup() {
  pinMode(ledGreen, OUTPUT);
  pinMode(ledRed, OUTPUT);
  pinMode(buzzer, OUTPUT);

  lcd.begin();
  lcd.backlight();
  lcd.setCursor(0,0);
  lcd.print("Exam Authentication");

  Serial.begin(9600);
  while (!Serial);

  finger.begin(57600);
  if (finger.verifyPassword()) {
    Serial.println("Fingerprint sensor found!");
  } else {
    Serial.println("Sensor not found :(");
    while (1) { delay(1); }
  }
}

void loop() {
  lcd.setCursor(0,1);
  lcd.print("Place Finger    ");

  getFingerprintID();
  delay(2000);
}

uint8_t getFingerprintID() {
  uint8_t p = finger.getImage();
  if (p != FINGERPRINT_OK) return p;

  p = finger.image2Tz();
  if (p != FINGERPRINT_OK) return p;

  p = finger.fingerFastSearch();
  if (p == FINGERPRINT_OK) {
    Serial.print("Access Granted! ID: "); Serial.println(finger.fingerID);
    lcd.setCursor(0,1); lcd.print("Access Granted ");
    digitalWrite(ledGreen, HIGH);
    digitalWrite(buzzer, HIGH);
    delay(2000);
    digitalWrite(ledGreen, LOW);
    digitalWrite(buzzer, LOW);
  } else {
    Serial.println("Access Denied");
    lcd.setCursor(0,1); lcd.print("Access Denied  ");
    digitalWrite(ledRed, HIGH);
    digitalWrite(buzzer, HIGH);
    delay(2000);
    digitalWrite(ledRed, LOW);
    digitalWrite(buzzer, LOW);
  }
  return finger.fingerID;
}

