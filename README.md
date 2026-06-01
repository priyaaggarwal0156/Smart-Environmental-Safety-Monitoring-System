# Smart-Environmental-Safety-Monitoring-System
This repository consist of code for Smart Environmental Safety Monitoring System using ESP32 and IoT
#include <Keypad.h>
#include <Wire.h>
#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>

#define SCREEN_WIDTH 128
#define SCREEN_HEIGHT 64

Adafruit_SSD1306 display(SCREEN_WIDTH, SCREEN_HEIGHT, &Wire, -1);

// ----------- PINS -----------
#define IR_PIN 2
#define PIR_PIN 3
#define HALL_PIN 4
#define TOUCH_PIN 5
#define PIEZO_PIN A0
#define BUZZER_PIN A2

// ----------- KEYPAD -----------
const byte ROWS = 4;
const byte COLS = 4;

char keys[ROWS][COLS] = {
  {'1','2','3','A'},
  {'4','5','6','B'},
  {'7','8','9','C'},
  {'*','0','#','D'}
};

byte rowPins[ROWS] = {7,8,9,10};
byte colPins[COLS] = {11,12,13,A1};

Keypad keypad = Keypad(makeKeymap(keys), rowPins, colPins, ROWS, COLS);

// ----------- VARIABLES -----------
String correctRoll = "101";
String enteredRoll = "";
int piezoThreshold = 50;

void setup() {

  pinMode(IR_PIN, INPUT);
  pinMode(PIR_PIN, INPUT);
  pinMode(HALL_PIN, INPUT);
  pinMode(TOUCH_PIN, INPUT);
  pinMode(BUZZER_PIN, OUTPUT);

  Wire.begin();

  if (!display.begin(SSD1306_SWITCHCAPVCC, 0x3C)) {
    while (true);   // stop if OLED not found
  }

  display.clearDisplay();
  display.setTextSize(1);
  display.setTextColor(WHITE);
  display.display();
}

void loop() {

  char key = keypad.getKey();

  if (key) {

    if (key >= '0' && key <= '9') {
      enteredRoll += key;
    }

    else if (key == '*') {
      enteredRoll = "";
    }

    else if (key == '#') {
      checkAttendance();
      enteredRoll = "";
      delay(2000);
    }
  }

  showStatus();
}

// ----------- DISPLAY STATUS -----------
void showStatus() {

  display.clearDisplay();
  display.setCursor(0,0);

  display.print("IR: ");
  display.println(digitalRead(IR_PIN));

  display.print("PIR: ");
  display.println(digitalRead(PIR_PIN));

  display.print("HALL: ");
  display.println(!digitalRead(HALL_PIN));

  display.print("TOUCH: ");
  display.println(digitalRead(TOUCH_PIN));

  display.print("PIEZO: ");
  display.println(analogRead(PIEZO_PIN));

  display.print("ROLL: ");
  display.println(enteredRoll);

  display.display();
}

// ----------- VERIFY -----------
void checkAttendance() {

  bool ir = digitalRead(IR_PIN);
  bool pir = digitalRead(PIR_PIN);
  bool hall = !digitalRead(HALL_PIN);
  bool touch = digitalRead(TOUCH_PIN);
  int piezo = analogRead(PIEZO_PIN);

  display.clearDisplay();
  display.setCursor(0,20);

  if (ir && pir && hall && touch && piezo > piezoThreshold
      && enteredRoll == correctRoll) {

    display.println("ATTENDANCE OK");
    digitalWrite(BUZZER_PIN, HIGH);
    delay(300);
    digitalWrite(BUZZER_PIN, LOW);

  } else {

    display.println("PROXY ATTEMPT");
    digitalWrite(BUZZER_PIN, HIGH);
    delay(1000);
    digitalWrite(BUZZER_PIN, LOW);
  }

  display.display();
}
