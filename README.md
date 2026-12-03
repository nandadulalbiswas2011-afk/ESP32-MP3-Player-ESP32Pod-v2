# ESP32-MP3-Player-ESP32Pod
# ESP32Pod v2

A DIY audio player built with an original ESP32, a PCM5102A DAC over I2S, a microSD card module and microSD card, a 0.96-inch SSD1306 OLED display, and 5 push buttons.


## Components

* Original ESP32
* PCM5102A DAC module
* MicroSD card module
* MicroSD card
* 0.96-inch SSD1306 I2C OLED display (128x64)
* 5 push button


## Pin Mapping

* **PCM5102A DAC Board:**
  * `VCC` -> ESP32 `3V3` (or `5V` per module silkscreen)
  * `GND` -> ESP32 `GND`
  * `BCK` -> GPIO 26
  * `LRC` -> GPIO 25
  * `DIN` -> GPIO 22
  * `SCK` -> `GND`
  * `FLT` -> `GND`
  * `DMP` -> `GND`
  * `FMT` -> `GND`
* **0.96-inch SSD1306 OLED (I2C, `0x3C`):**
  * `VCC` -> ESP32 `3V3` (or `5V` per module silkscreen)
  * `GND` -> ESP32 `GND`
  * `SDA` -> GPIO 21
  * `SCL` -> GPIO 19
* **MicroSD Card Module (SPI):**
  * `VCC` -> ESP32 `3V3` or `5V` (match your module's regulator rating)
  * `GND` -> ESP32 `GND`
  * `CS` -> GPIO 5
  * `SCK` -> GPIO 18
  * `MOSI` -> GPIO 23
  * `MISO` -> GPIO 35 (or GPIO 19 when not sharing SCL)
* **5 Push Buttons (one side to `GND` using `INPUT_PULLUP`, other side to GPIO):**
  * Common Pin (all 5 buttons) -> ESP32 `GND`
  * Previous Track -> GPIO 12
  * Play / Pause -> GPIO 13
  * Next Track -> GPIO 14
  * Volume Down -> GPIO 27
  * Volume Up -> GPIO 33


## Libraries

* `ESP32-audioI2S`
* `Adafruit GFX Library`
* `Adafruit SSD1306`


## Source Code

```cpp
#include <Arduino.h>
#include <WiFi.h>
#include <Wire.h>
#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>
#include "Audio.h"

// Wi-Fi credentials (optional if streaming or using local files)
const char* WIFI_SSID = "YOUR_WIFI_SSID";
const char* WIFI_PASS = "YOUR_WIFI_PASSWORD";

// 0.96-inch SSD1306 OLED (128x64, I2C)
#define SCREEN_WIDTH 128
#define SCREEN_HEIGHT 64
#define OLED_RESET -1
#define OLED_ADDR 0x3C
Adafruit_SSD1306 display(SCREEN_WIDTH, SCREEN_HEIGHT, &Wire, OLED_RESET);

// PCM5102A I2S pins on ESP32
#define I2S_BCLK 26
#define I2S_LRC  25
#define I2S_DOUT 22

// 5 Push button pins (wired to GND using INPUT_PULLUP)
#define BTN_PREV     12
#define BTN_PLAY     13
#define BTN_NEXT     14
#define BTN_VOL_DOWN 27
#define BTN_VOL_UP   33

Audio audio;

// Sample playlist (replace with your own file paths or stream URLs)
const char* tracks[] = {
  "/track1.mp3",
  "/track2.flac",
  "/track3.wav"
};
const int TRACK_COUNT = sizeof(tracks) / sizeof(tracks[0]);

int currentTrack = 0;
int volumeLevel = 12; // 0 to 21
bool isPlaying = false;

unsigned long lastDebounceTime = 0;
const unsigned long debounceDelay = 180;

void updateDisplay() {
  display.clearDisplay();
  display.setTextSize(1);
  display.setTextColor(SSD1306_WHITE);

  display.setCursor(0, 0);
  display.println("ESP32Pod v2");
  display.drawLine(0, 10, SCREEN_WIDTH - 1, 10, SSD1306_WHITE);

  display.setCursor(0, 16);
  display.print("State: ");
  display.println(isPlaying ? "Playing" : "Paused");

  display.setCursor(0, 28);
  display.print("Track ");
  display.print(currentTrack + 1);
  display.print("/");
  display.println(TRACK_COUNT);

  display.setCursor(0, 38);
  display.println(tracks[currentTrack]);

  display.setCursor(0, 52);
  display.print("Vol: ");
  display.print(volumeLevel);
  display.println("/21");

  display.display();
}

void playTrack(int index) {
  if (index < 0) {
    index = TRACK_COUNT - 1;
  } else if (index >= TRACK_COUNT) {
    index = 0;
  }
  currentTrack = index;
  audio.stopSong();
  isPlaying = audio.connecttoFS(SD, tracks[currentTrack]);
  updateDisplay();
}

void handleButtons() {
  if ((millis() - lastDebounceTime) < debounceDelay) {
    return;
  }

  if (digitalRead(BTN_PREV) == LOW) {
    lastDebounceTime = millis();
    playTrack(currentTrack - 1);
  } else if (digitalRead(BTN_PLAY) == LOW) {
    lastDebounceTime = millis();
    audio.pauseResume();
    isPlaying = !isPlaying;
    updateDisplay();
  } else if (digitalRead(BTN_NEXT) == LOW) {
    lastDebounceTime = millis();
    playTrack(currentTrack + 1);
  } else if (digitalRead(BTN_VOL_DOWN) == LOW) {
    lastDebounceTime = millis();
    if (volumeLevel > 0) {
      volumeLevel--;
      audio.setVolume(volumeLevel);
      updateDisplay();
    }
  } else if (digitalRead(BTN_VOL_UP) == LOW) {
    lastDebounceTime = millis();
    if (volumeLevel < 21) {
      volumeLevel++;
      audio.setVolume(volumeLevel);
      updateDisplay();
    }
  }
}

void setup() {
  Serial.begin(115200);

  pinMode(BTN_PREV, INPUT_PULLUP);
  pinMode(BTN_PLAY, INPUT_PULLUP);
  pinMode(BTN_NEXT, INPUT_PULLUP);
  pinMode(BTN_VOL_DOWN, INPUT_PULLUP);
  pinMode(BTN_VOL_UP, INPUT_PULLUP);

  Wire.begin(21, 19); // SDA = 21, SCL = 19 (adjust if needed)
  if (!display.begin(SSD1306_SWITCHCAPVCC, OLED_ADDR)) {
    Serial.println("OLED init failed");
    while (true);
  }

  audio.setPinout(I2S_BCLK, I2S_LRC, I2S_DOUT);
  audio.setVolume(volumeLevel);

  playTrack(currentTrack);
}

void loop() {
  audio.loop();
  handleButtons();
}