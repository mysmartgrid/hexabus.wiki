# Bootloader Dokumentation

___
***Wichtig:*** Damit der Bootloader funktioniert, muss das BOOTRST Fuse-Bit gesetzt sein.
___
###Starten des Bootloaders:

* Im laufenden Contiki durch Drücken des Tasters für 5 Sekunden
* Durch gedrückt halten des Tasters beim Einstecken.

In beiden Fällen wird ein EPROM-Flag gesetzt, welches erst nach erfolgreichem Flashen wieder zurückgesetzt wird.

###Prüfen auf Integrität des Flash-Speichers:

Beim Start wird ein CRC-Wert über den kompletten Speicher (mit Ausnahme des Bootsektors) berechnet, welcher mit einem im EPROM abgelegten CRC-Wert verglichen wird.
Der CRC im EPROM wird nach erfolgreichem Flashen ausgerechnet und geschrieben.
Sollten die beiden CRC-Werte nicht übereinstimmen bleibt das Programm im Bootloader.

###Anzeige des Bootloader-Modus:

Durch eine blinkende rote LED wird angezeigt, dass der Bootloader läuft.


###Verlassen des Bootloaders:

Nach 30 Sekunden ohne Anweisung zum Flashen wird der Bootloader verlassen. Dabei wird die Stelle 0x0000 des Flash-Speichers angesprungen.


##Flashen:

Das Flashen kann durch die Linux-Konsolenapplikation „BootloaderFlasher“ erledigt werden. Mit dem Parameter „-h“ wird eine Beschreibung der verschiedenen Parameter angezeigt.


###Flashen des USB-Sticks:

Der zu flashende USB-Stick muss sich im Bootloader-Modus befinden. An dem Gerät, an welchem der USB-Stick angeschlossen ist, muss die Applikation „BootloaderFlasher“ mit dem zu flashenden Hex-File als Parameter gestartet werden. Das Flashen sollte nun automatisch ablaufen.


###Flashen der Steckdose:

Die zu flashende Steckdose muss in den Bootloader-Modus versetzt werden.
Auf dem Gerät, an welchem der mit der Steckdose verbundene USB-Stick angeschlossen ist, muss die Applikation „BootloaderFlasher“ mit dem Parameter „-f“ und dem zu flashenden Hex-File gestartet werden. Das Flashen sollte nun automatisch ablaufen.

##Einspielen der Bootloader Firmware:

Sollte der Bootloader nicht mehr funktionieren, so muss dieser via JTAG neu geschrieben werden. Dies geht bei Verwendung eines AVR JTAGMKII durch das aufrufen von:

`make` 

`make program`

in den entsprechenden Verzeichnis `firmware/bootloader/Socket/` für die Steckdose und `firmware/bootloader/USB/` für den USB-Stick.

Wurde beim schreiben des Bootloaders das EEPROM ausversehen gelöscht so kann es mit dem Kommando:

`avrdude -p atmega1284p -P usb -c jtagmkII -U eeprom:w:Bootloader.eep`

bzw. für den USB-Stick mit:

`avrdude -p at90usb1287 -P usb -c jtagmkII -U eeprom:w:Bootloader.eep`

neu gebrannt werden. Wichtig hierbei ist es, die ursprüngliche MAC-Adresse des Geräts im EEPROM-Bereich der Bootloader.c eizutragen.

Falls avrdude einen device signature error meldet, gibt es folgenden Workaround: avrdude mit dem zusätzlichen Parameter `-F` aufrufen. Dadurch wird die device signature ignoriert und das Flashen funktioniert.
## Weitere Infos


###Kommunikationsprotokoll USB-Bootloader:

Mit dem USB-Bootloader wird eine serielle Kommunikation über einen virtuellen seriellen Port aufgebaut.
Nach dem Starten wartet der Bootloader am seriellen Port auf einen Befehl:
Es werden die Befehle e (Bootlader beenden) und p (Bootloader programmieren) angenommen.

Wird der Bootloader mit dem Befehl e beendet, quittiert er das mit dem Hex-Wert 0x06. Danach wird der Bootloader verlassen.

Wird mit dem Befehl p der Programmiermodus gestartet, bestätigt der Bootloader dies mit dem Hexwert 0x01.

Jetzt erwartet der Bootloader Zeile für Zeile die Daten eines Intel Hexfiles. Jede Zeile muss mit dem Wert ‘:‘ beginnen. Beginnt die Zeile nicht mit diesem Wert wird der Programmiermodus verlassen und der Hexwert 0x00 wird zurückgegeben.

Am Ende jeder Zeile steht eine Prüfsumme, die vom Bootloader geprüft wird.

Stimmt diese, werden die Daten der Zeile auf den Flashspeicher geschrieben und es wird der Hexwert 0x05 zurückgegeben. Dann kann die nächste Zeile übertragen werden.

Stimmt die Prüfsumme nicht, wird der Hexwert 0x06 zurückgegeben. Dann muss die Zeile erneut übertragen werden.

Die letzte Zeile jedes Intel Hexfiles enthält den „End Of File Record“. Sobald diese Zeile übertragen wird, wird der Programmiermodus verlassen und davon ausgegangen, dass ein gültiges Image geschrieben wurde.

###Kommunikationsprotokoll Steckdosen-Bootloader:

Soll eine Steckdose geflasht werden läuft die Kommunikation über die serielle Verbindung mit dem USB-Stick auf die selbe Weise ab, wie wenn sich der USB-Stick im Bootloader-Modus befindet. Allerdings wird das Flashen nicht mit dem Befehl -p eingeleitet, sondern der USB-Stick wird im laufenden Contiki mit dem Befehl -f in den Flash-Modus versetzt. Der USB-Stick befindet sich weiterhin in Contiki, jedoch ignoriert er für die Dauer des Flashens Pakete vom Transceiver, welche nicht von der zu flashenden Steckdose kommen. Außerdem werden keine Statusmeldungen von Contiki über die serielle Verbindung ausgegeben.

Die einzelnen Zeilen des Hex-Files sendet der USB-Stick über den Transceiver an die Steckdose. Diese sendet jeweils ein Paket zurück um die Zeile zu bestätigen oder erneut anzufordern. Das Paket beinhaltet den Hexwert 0x06 wenn er die Zeile erneut gesendet haben möchte oder 0x05 wenn die nächste Zeile gesendet werden soll.

Die Steckdose generiert beim Start im Bootloader einen 2-Byte großen zufälligen Wert, welcher beim Flashen in jedem Paket an den USB-Stick mitgesendet wird. Nachdem der USB-Stick den Wert das erste Mal bekommen hat, sendet auch er den Wert in jedem Paket mit. So wird sichergestellt, dass nicht ein zufällig gleichzeitig ablaufender Flashvorgang diesen Flashvorgang stört.



