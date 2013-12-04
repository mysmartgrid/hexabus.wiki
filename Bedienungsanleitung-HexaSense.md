# Hinweise zur Dokumentation

Bitte beachten Sie die [Installationsanleitung HexaBus-Basisstation](Installationsanleitung-HexaBus-Basisstation) sowie die [Installationsanleitung HexaSense](Installationsanleitung-HexaSense)

# Sicherheit

Bitte beachten Sie die nachfolgenden Sicherheitshinweise.

Öffnen Sie nicht das Gehäuse des Gerätes.

Bitte beachten Sie, dass die Heizungsrohre für Vorlauf und Rücklauf heiß sein können!


# Hinweise zu Installation und Betrieb

Bitte beachten Sie die [Installationsanleitung HexaBus-Basisstation](Installationsanleitung-HexaBus-Basisstation) sowie die [Installationsanleitung HexaSense](Installationsanleitung-HexaSense)

# Bedienung

## Aufbau und Zubehör

Eine Skizze zum Aufbau des HexaSense inkl. Display gibt es hier:  
[HexaSense-Aufbau](https://github.com/wintermutepi/hexasense/blob/master/doc/Hexasense3.jpg)

![Aufbau HexaSense](https://raw.github.com/wintermutepi/hexasense/master/doc/Hexasense3.jpg)

Die Teile haben folgende Bezeichnungen und Funktionen:

1. Display  
zur Anzeige der aktuellen Temperatur, Luftfeuchte und Handlungsanweisungen sowie weiteren Meldungen.

2. HexaSense-Basisgerät  
zur Aufzeichnung der Messung der Rohranlegefühler sowie für Stromversorgung des Displays

3. Rohranlegefühler "PT100"  
zum Messen von Temperatur von Heizkörper-Vorlauf und -Rücklauf

4. Ethernet-Kabel, 3m lang  
zum Übertragen der Messwerte und für Stromversorgung des Displays

5. Netzteil  
zur Stromversorgung des HexaSense



## Übersicht über die Bedienelemente

Eine Skizze zum Display gibt es hier:  
[Display](https://github.com/wintermutepi/hexasense/blob/master/doc/Hexasense1.jpg)


![Display Bedienelemente](https://raw.github.com/wintermutepi/hexasense/master/doc/Hexasense1.jpg)

Die Bedienelemente haben folgende Funktionen:

1. E-Paper-Display  
zur Anzeige der aktuellen Temperatur, Luftfeuchte sowie Handlungsanweisung

2. Tasten "Lüften"  
zum Ein-/Ausschalten der Status-LED während des Lüftens

3. Taste "Pairing"  
zum Verknüpfen mit der Basisstation

4. Standfuß  
zum Aufstellen des Displays

5. Gehäuse

6. Belüftungsöffnungen

7. RJ45-Eingang zum Verbinden mit HexaSense-Basisgerät

## Maßnahmen vor Inbetriebnahme

1. Bitte richten Sie zuerst die HexaBus-Basisstation ein. Zur Installationsanleitung geht es hier:  
[Installationsanleitung HexaBus-Basisstation](Installationsanleitung-HexaBus-Basisstation)

2. Bitte installieren Sie anschließend HexaSense. Zur Installationsanleitung geht es hier:  
[Installationsanleitung HexaSense](Installationsanleitung-HexaSense)

## Statusanzeigen

| **Anzeige**   | **Beschreibung**          |  
| ------------- | ------------------------- |  
| ![Raumtemperatur 19 Grad, relative Luftfeuchte 40% - alles in Ordnung] (https://raw.github.com/mysmartgrid/hexasense/ms-dev/doc/19Grad40Prozent.jpg) | Raumtemperatur 19 Grad, relative Luftfeuchte 40% - alles in Ordnung |
| ![Raumtemperatur 17 Grad, Luftfeuchte 30 % - bitte die Heizung hochdrehen](https://raw.github.com/mysmartgrid/hexasense/ms-dev/doc/17Grad40Prozent.jpg) | Raumtemperatur 17 Grad, Luftfeuchte 30 % - bitte die Heizung hochdrehen |
| ![Raumtemperatur 16 Grad, Luftfeuchte 40 Prozent - bitte Hinweise auf der Website beachten](https://raw.github.com/mysmartgrid/hexasense/ms-dev/doc/16Grad40Prozent.jpg) | Raumtemperatur 16 Grad, Luftfeuchte 40 Prozent - bitte Hinweise auf der Website beachten |
| ![Raumtemperatur 22 Grad, Luftfeuchte 30 Prozent - bitte Raumluft befeuchten](https://raw.github.com/mysmartgrid/hexasense/ms-dev/doc/22Grad30Prozent.jpg) | Raumtemperatur 22 Grad, Luftfeuchte 30 Prozent - bitte Raumluft befeuchten |  

Weitere HexaSense Pictos hier einfügen.

## Störungsbehebung

### Störungen wegen fehlender Verbindung zur Basisstation
Wenn das Gerät keinen Kontakt zur HexaBus-Basisstation aufnehmen kann, zeigt es die Meldung "Fehler: Keine Verbindung zur Basisstation" an. 
Bitte prüfen Sie, ob die HexaBus-Basisstation eingeschaltet und eingerichtet ist. Anschließend prüfen Sie, ob die HexaBus-Basisstation mit dem HexaSense verknüpft ist. Im Auslieferungszustand ist das der Fall.

### Störungen wegen fehlender Internetverbindung
Wenn die HexaBus-Basisstation keine Verbindung zum Internet aufbauen kann, werden keine Temperatur- und Luftfeuchteverläufe auf der mySmartGrid-Website angezeigt. Bitte prüfen Sie, ob die HexaBus-Basisstation eingerichtet ist. Dabei wird die Verbindung zu mySmartGrid überprüft.

### Störungen wegen defekter Hardware
Wenn das Gerät keine Messung vom Rohranlegefühler erhält, zeigt es die Meldung "Fehler: Hardware defekt" an.
Prüfen Sie, ob wenigstens einer der PT100-Rohranlegefühler mit dem Eingang am HexaSense verbunden sind.