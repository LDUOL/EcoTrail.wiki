Für unser Projekt haben wir verschiedene Komponenten verwendet. 

* Als Kontrolleinheit, die alle Komponenten miteinander verbindet, haben wir den ESP8266 gewählt, da er über Anschlüsse für I2C und ein eigenes WLAN-Modul verfügt. Außerdem ist er im Vergleich zu einem Arduino deutlich platzsparender. 
* In dem EcoTrail ist ein 16*2 LCD-Display verbaut. Damit dieses auch serielle I2C-Daten anzeigen kann, ist es mit dem DEBO SPI LCD1602 Adapter verbunden.
* Für das Sammeln der Daten verwenden wir verschiedene Sensoren. Dazu gehören der GRV Sunlight (UV-Sensor), der DEBO MQ135 (Gassensor), der DEBO BMP280 (Temperatur- und Luftdrucksensor) und das ADXL 335 Accelerometer (Beschleunigungssensor).
* Dazu kommen die 3 LEDs in grün, gelb und rot, sowie der Knopf zum Steuern des Displays. Außerdem ist der Microcontroller mit einem Batteryshield verbunden. Somit kann das Gerät mit einer Batterie betrieben werden.

![einsetzenInsGehäuse](https://github.com/LDUOL/EcoTrail/assets/170420286/dabef58d-b2a3-4131-b5aa-c751d6091830)
