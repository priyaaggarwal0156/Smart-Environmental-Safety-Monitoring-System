# Smart-Environmental-Safety-Monitoring-System
This repository consist of code for Smart Environmental Safety Monitoring System using ESP32 and IoT
Code:-
/********************************************************
      FINAL ENVIRONMENT MONITORING SYSTEM
      ESP32 + OLED + BLYNK + ALL SENSORS
********************************************************/

/**************** BLYNK CONFIG ****************/
#define BLYNK_TEMPLATE_ID "TMPL3Bd8CwLTA"
#define BLYNK_TEMPLATE_NAME "Environmental Safety System"
#define BLYNK_AUTH_TOKEN "T5GXzuE1OyGRsNQXJJ2jX_jNWN6hRXrN"


#define BLYNK_PRINT Serial

#include <WiFi.h>
#include <BlynkSimpleEsp32.h>
#include <Wire.h>
#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>

/**************** WIFI ****************/
char ssid[] = "samsung";
char pass[] = "12345678";

/**************** PIN DEFINITIONS ****************/
#define MQ2_DO       14
#define MQ135_AO     35
#define WATER_PIN    32
#define RAIN_PIN     34
#define PIR_PIN      27
#define BUZZER_PIN   26

/**************** OLED ****************/
Adafruit_SSD1306 display(128, 64, &Wire, -1);

/**************** TIMER ****************/
BlynkTimer timer;

/**************** NOTIFICATION CONTROL ****************/
bool notificationSent = false;

/********************************************************
                    SENSOR FUNCTION
********************************************************/
void sendSensorData()
{
  /******** SENSOR READINGS ********/

  int mq2 = digitalRead(MQ2_DO);

  int mq135 = analogRead(MQ135_AO);

  int water = analogRead(WATER_PIN);

  int rain = analogRead(RAIN_PIN);

  int motion = digitalRead(PIR_PIN);

  /******** PERCENTAGE CONVERSION ********/

  float airPercent =
      (mq135 / 4095.0) * 100.0;

  float waterPercent =
      (water / 4095.0) * 100.0;

  // Rain sensor gives LOW value when wet
  float rainPercent =
      100.0 - ((rain / 4095.0) * 100.0);

  /********************************************************
                    SENSOR CONDITIONS
  ********************************************************/

  bool gasDetected = false;

  // MQ2 + MQ135 combined logic
  if(mq2 == 0 && airPercent > 35)
  {
    gasDetected = true;
  }

  bool waterDetected = false;

  if(waterPercent > 60)
  {
    waterDetected = true;
  }

  bool rainDetected = false;

  if(rainPercent > 40)
  {
    rainDetected = true;
  }

  bool motionDetected = false;

  if(motion == 1)
  {
    motionDetected = true;
  }

  /********************************************************
                      SYSTEM STATUS
  ********************************************************/

  String status = "SAFE";

  if(
      gasDetected ||
      waterDetected ||
      rainDetected ||
      motionDetected
    )
  {
    status = "DANGER";

    digitalWrite(BUZZER_PIN, HIGH);

    /******** SEND NOTIFICATION ********/

    if(!notificationSent)
    {
      String message = "Alert: ";

      if(gasDetected)
        message += "Gas Detected ";

      if(waterDetected)
        message += "Water Level High ";

      if(rainDetected)
        message += "Rain Detected ";

      if(motionDetected)
        message += "Motion Detected ";

      Blynk.logEvent(
        "danger_alert",
        message
      );

      notificationSent = true;
    }
  }

  else
  {
    status = "SAFE";

    digitalWrite(BUZZER_PIN, LOW);

    notificationSent = false;
  }

  /********************************************************
                    OLED DISPLAY
  ********************************************************/

  display.clearDisplay();

  display.setTextSize(1);

  display.setTextColor(WHITE);

  display.setCursor(0,0);
  display.println("ENV MONITOR");

  display.print("Gas: ");
  if(gasDetected)
    display.println("YES");
  else
    display.println("NO");

  display.print("Air: ");
  display.println((int)airPercent);

  display.print("Water: ");
  display.println((int)waterPercent);

  display.print("Rain: ");
  display.println((int)rainPercent);

  display.print("Motion: ");
  display.println(motion);

  display.print("Status: ");
  display.println(status);

  display.display();

  /********************************************************
                        BLYNK
  ********************************************************/

  Blynk.virtualWrite(V0, gasDetected);

  Blynk.virtualWrite(V1, airPercent);

  Blynk.virtualWrite(V2, waterPercent);

  Blynk.virtualWrite(V3, rainPercent);

  Blynk.virtualWrite(V4, motion);

  Blynk.virtualWrite(V5, status);

  /********************************************************
                    SERIAL MONITOR
  ********************************************************/

  Serial.print("Gas: ");
  Serial.print(gasDetected);

  Serial.print(" | Air: ");
  Serial.print(airPercent);

  Serial.print(" | Water: ");
  Serial.print(waterPercent);

  Serial.print(" | Rain: ");
  Serial.print(rainPercent);

  Serial.print(" | Motion: ");
  Serial.print(motion);

  Serial.print(" | Status: ");
  Serial.println(status);
}

/********************************************************
                        SETUP
********************************************************/
void setup()
{
  Serial.begin(115200);

  /******** PIN MODES ********/

  pinMode(MQ2_DO, INPUT);

  pinMode(PIR_PIN, INPUT);

  pinMode(BUZZER_PIN, OUTPUT);

  /******** I2C FOR OLED ********/

  Wire.begin(21, 22);

  /******** OLED INIT ********/

  if(!display.begin(SSD1306_SWITCHCAPVCC, 0x3C))
  {
    Serial.println("Trying OLED 0x3D");

    if(!display.begin(SSD1306_SWITCHCAPVCC, 0x3D))
    {
      Serial.println("OLED FAILED");

      while(true);
    }
  }

  display.clearDisplay();
  display.display();

  /******** BLYNK CONNECT ********/

  Blynk.begin(
      BLYNK_AUTH_TOKEN,
      ssid,
      pass
  );

  /******** TIMER ********/

  timer.setInterval(
      2000L,
      sendSensorData
  );
}

/********************************************************
                          LOOP
********************************************************/
void loop()
{
  Blynk.run();

  timer.run();
}

