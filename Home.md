Welcome to the newpi wiki!

# Stappen gedaan
1. installatie bookworm 64bit
2. sudo apt update
3. sudo apt install minicom
4. sudo apt install git
5. git clone https://github.com/RaspberryPiFoundation/weather-station
6. sudo apt install python3-pip -y
7. sudo python3 -m pip install --break-system-packages RPi.bme280; geen gebruik makend van virtuele omgeving omdat de hele omgeving voor weerstation wordt gebruikt.
8. via sudo raspi-config > interfaces > geactiveerd I2C interface

i2cdetect niet actief


