1. Raspbian Stretch light image runterladen von https://www.raspberrypi.org/downloads/raspbian/
2. Etcher runterladen von https://etcher.io/
3. Etcher starten, flashen
4. auf der SD Karte config.txt öffnen:
 * dtoverlay=hifiberry-amp hinzufügen 
 * dtparam=audio=on auskommentieren
 * dtparam=spi=on
 * dtoverlay=spi-bcm2708
6. im root verzeichnis der boot partition eine datei 'ssh.txt' erstellen
5. SD Karte in den Raspberry stecken
6. Raspberry mit LAN Verbinden und IP Adresse ermitteln (fritz.box, speedport.ip etc)
7. putty runterladen und verbinden (BN: pi, pw: raspberry)
8. WLAN konfigurieren:
sudo nano /etc/wpa_supplicant/wpa_supplicant.conf ergänzen um
```bash
network={
        ssid="MySSID"
        psk="MyPassword"
}
```
7. sudo apt-get update
8. sudo apt-get upgrade 
9. sudo apt-get install:
 * git
 * python-dev


9.Mopidy installieren wie (https://docs.mopidy.com/en/latest/installation/debian/#debian-install) jessy durch stretch ersetzen
10. sudo apt-get install mopidy mopidy-spotify (https://github.com/mopidy/mopidy-spotify)


Testen des HiFi Berry: speaker-test -D hifiberry -c 2

## Display in Betrieb nehmen
### Anschluss
In diesem Projekt wird das Display mittels I2C Bus angeschlossen. Dazu kann das Display wie folgt an den Raspberry angeschlossen werden:
GND -> Port 6, 9, 14, 20, 25, 30, 34, 39
VCC -> Port 1 oder 17 (3,3V)
SCL -> Port 5
SDA -> Port 3

### Installation
1. Execute: sudo apt-get install i2c-tools i2c-dev python-imaging
2. Add following to /etc/modules 
```bash
i2c-bcm2708
i2c-dev
```
3. Add following to /boot/config.txt 
```bash
dtparam=i2c_arm=on
dtparam=i2c1=on
```
4. Reboot

### Links:
* https://github.com/adafruit/Adafruit_Python_SSD1306.git
* https://webnist.de/i2c-oled-display-mit-python-am-raspberrypi/



