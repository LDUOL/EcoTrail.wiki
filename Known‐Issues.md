Während der Entwicklung und dem Testen des EcoTrails sind uns einige Probleme aufgefallen, die wir hier noch einmal festhalten wollen.

* Wir haben die Größe des Gehäuses deutlich unterschätzt. Unser Prototyp ist durch seine Größe relativ unhandlich und sperrig, weshalb es herausfordernd sein könnte, das Gerät mit auf Wanderungen zu nehmen.
* Wir haben vermehrt festgestellt, dass der ESP keine Verbindung zu öffentlichen WLAN-Netzwerken herstellen konnte. Zum jetzigen Zeitpunkt wissen wir nicht, ob dies ein subjektives oder allgemeines Problem ist. 
* Der von uns benutzte UV-Sensor wurde trotz Testen mit verschiedenen Bibliotheken nicht von unserem ESP erkannt. Wir empfehlen daher, einen anderen Sensor statt dem GRV Sunlight zu benutzen. 
* Manchmal bricht die Verbindung vom BMP280-Sensor zum Microcontroller ab. Dies kann durch das Drücken des Reset-Knopfs am Microcontroller behoben werden. 