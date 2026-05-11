Welcome to the newpi wiki!

# Stappen gedaan
1. installatie bookworm 64bit
2. sudo apt update
3. sudo apt install minicom
4. sudo apt install git
5. git clone https://github.com/RaspberryPiFoundation/weather-station
6. sudo apt install python3-pip -y
7. sudo python3 -m pip install --break-system-packages RPi.bme280; geen gebruik makend van virtuele omgeving omdat de hele omgeving voor weerstation wordt gebruikt.
8. sudo apt install i2c-tools -y

resultaat:

wgwolters@NewPi:~ $ i2cdetect -y 1
     
0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f

00:                         -- -- -- -- -- -- -- -- 

10: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 

20: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 

30: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
 
40: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 

50: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 

60: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 

70: -- -- -- -- -- -- -- --   


De weather-hat is nog niet verbonden dus geen resultaat.



9. toegevoegd aan map /home/wgwolters/weather-station: de bestanden weather_station_byo.py en bme280_sensor.py.  voorzover ik weet de enige bestanden die voor de gemaakte hat nodig zijn.

10. toegevoegd aan /boot/firmware/config.txt:
[all]

**dtoverlay=disable-bt**

enable_uart=1

"/boot/firmware/config.txt" 53 lines, 1281 bytes written
Om bluetooth uit te zetten zodat die niet conflicteert met uart.




