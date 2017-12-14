## Betriebssystem
1. Raspbian Stretch light Image Herunterladen (https://www.raspberrypi.org/downloads/raspbian/)
2. Etcher runterladen von https://etcher.io/
3. Etcher starten, flashen
4. auf der SD Karte config.txt editieren und folgendes hinzufügen
```bash
dtoverlay=hifiberry-amp
dtparam=spi=on
dtoverlay=spi-bcm2708
```
Sowie folgendes **auskommentieren**
```bash
#dtparam=audio=on
```
6. Für das Aktivieren von SSH im Root-Verzeichnis der Boot-Partition eine Datei 'ssh.txt' erstellen
5. SD Karte in den Raspberry stecken
6. Raspberry mit LAN Verbinden und IP Adresse ermitteln (fritz.box, speedport.ip etc)
7. putty runterladen und verbinden (BN: pi, pw: raspberry)
8. sudo apt-get update
9. sudo apt-get upgrade 


## Basiseinrichtung
### WLAN
WLAN konfigurieren durch hinzufügen in der Datei /etc/wpa_supplicant/wpa_supplicant.conf
```bash
network={
        ssid="MySSID"
        psk="MyPassword"
}
```
### Basis Pakete installieren
```bash
sudo apt-get install git \
  python-dev \
  python-pip
```
### Audio einrichten
1. Editor /etc/asound.conf
```bash
pcm.!default{
# type hw card 0
  type plug
  slave.pcm "hifiberry"
}
ctl.!default{
 type hw card 0
}
pcm.hifiberry{
 type softvol
 slave.pcm "plughw:0"
 control.name "Master"
 control.card 0
}
```
2. Testen des HiFi Berry: 
```
bash speaker-test -D hifiberry -c 2
```
Links:
 - https://support.hifiberry.com/hc/en-us/articles/205377202-Adding-software-volume-control
## Mopidy einrichten
### Installation
 Mopidy installieren wie (https://docs.mopidy.com/en/latest/installation/debian/#debian-install) jessy durch stretch ersetzen
 ```bash
sudo apt-get install mopidy \
               mopidy-spotify
```
Links:
 - https://docs.mopidy.com/en/latest/installation/debian/#debian-install
 - https://github.com/mopidy/mopidy-spotify

### ALSAMixer für Mopidy installieren
```bash
pip install Mopidy-ALSAMixer
```
Konfiguration `/etc/mopidy/mopidy.conf` um folgendes erweitern:
```bash
[audio]
mixer = alsamixer

[alsamixer]
card = 0
control = Master
min_volume = 0
max_volume = 100
volume_scale = cubic
```
Mopidy neustarten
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



