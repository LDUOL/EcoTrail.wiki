Den gesamten Programmcode für den EcoTrail haben wir in der Arduino IDE geschrieben. Im Folgenden werde ich auf diesen Code genauer eingehen und ihn Abschnitt für Abschnitt erklären.

### 1. Abschnitt

```C++
#include <Wire.h>
#include <Adafruit_Sensor.h>
#include <Adafruit_BMP280.h>
#include <Adafruit_MPU6050.h>
#include <LiquidCrystal_I2C.h>
#include <ESP8266WiFi.h>
#include <ESP8266WebServer.h>

// WLAN-Konfigurationsdaten
const char* ssid = "-"; // Ersetze dies durch deinen WLAN-SSID
const char* password = "-"; // Ersetze dies durch dein WLAN-Passwort

// Webserver initialisieren
ESP8266WebServer server(80);

// Pins für MP135 Sensor
#define MP135_PIN A0

// BMP280 I2C Adresse
#define BMP280_I2C_ADDRESS 0x76

// LED Pins
#define GREEN_LED_PIN D5
#define YELLOW_LED_PIN D6
#define RED_LED_PIN D7

// Button Pin
#define BUTTON_PIN D8

// Initialisiere die LiquidCrystal_I2C Bibliothek mit der I2C Adresse deines LCDs (meist 0x27 oder 0x3F)
LiquidCrystal_I2C lcd(0x27, 16, 2);

// BMP280 Sensorobjekt
Adafruit_BMP280 bmp;

// MPU6050 Sensorobjekt
Adafruit_MPU6050 mpu;

// Variablen für Schrittzählung
int stepCounter = 0;

// Bildschirmstatus Variable
int screenState = 0;

// Debounce Variablen
unsigned long lastDebounceTime = 0;
unsigned long debounceDelay = 50;
int lastButtonState = LOW;
int buttonState = LOW;
```
In dem 1. Abschnitt des Codes werden zunächst sämtliche Bibliotheken für die Komponenten importiert. Daraufhin werden die WLAN-Zugangsdaten für die Internetverbindung definiert. Es folgt die Initialisierung des Webservers, der PINs und der Sensorobjekte. Zudem werden verschiedene Variablen für den Schrittzähler und die spätere Display-Ausgabe per Knopfsteuerung festgelegt.

### 2. Abschnitt

```C++
void setup() {
  Serial.begin(115200);

  // Mit WLAN verbinden
  WiFi.begin(ssid, password);
  Serial.print("Connecting to ");
  Serial.print(ssid);
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }
  Serial.println("");
  Serial.println("WiFi connected.");
  Serial.println("IP address: ");
  Serial.println(WiFi.localIP());

  // Webserver-Routen definieren
  server.on("/", handleRoot);
  server.onNotFound(handleNotFound);
  server.begin();
  Serial.println("HTTP server started");

  // Initialisiere den BMP280 Sensor
  if (!bmp.begin(BMP280_I2C_ADDRESS)) {
    Serial.println("Could not find a valid BMP280 sensor, check wiring!");
    while (1);
  }

  // Initialisiere den MPU6050 Sensor
  Wire.begin();
  if (!mpu.begin()) {
    Serial.println("Failed to find MPU6050 chip");
    while (1) {
      delay(10);
    }
  }
  Serial.println("MPU6050 Found!");

  // Setup Bewegungserkennung
  mpu.setHighPassFilter(MPU6050_HIGHPASS_0_63_HZ);
  mpu.setMotionDetectionThreshold(1);
  mpu.setMotionDetectionDuration(20);
  mpu.setInterruptPinLatch(true);	// Keep it latched.  Will turn off when reinitialized.
  mpu.setInterruptPinPolarity(true);
  mpu.setMotionInterrupt(true);

  delay(100);

  // Initialisiere das LCD
  lcd.init();
  lcd.backlight();

  // Initialisiere die LED Pins
  pinMode(GREEN_LED_PIN, OUTPUT);
  pinMode(YELLOW_LED_PIN, OUTPUT);
  pinMode(RED_LED_PIN, OUTPUT);

  // Initialisiere den Button Pin
  pinMode(BUTTON_PIN, INPUT_PULLUP);

  delay(100);
}
```
In diesem Abschnitt werden die LEDs, das LCD-Display und der Button initialisiert. Zusätzlich werden alle Sensoren angesteuert. Sollten bestimmte Komponenten nicht korrekt angeschlossen sein, dann würde das Programm an dieser Stelle pausieren und auf die Verbindung zum Sensor warten.
Um das Debugging einfacher zu gestalten, werden sämtliche Informationen auf dem Serial Monitor ausgegeben.
Des Weiteren wird das Accelerometer durch verschiedene Methoden darauf programmiert, Bewegungen bzw. Schritte festzustellen. Unter anderem werden hier Schwellenwert (" mpu.setMotionDetectionThreshold") und Pufferzeit (" mpu.setMotionDetectionDuration") festgelegt.

### 3. Abschnitt
