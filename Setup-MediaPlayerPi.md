SD42:

* Raspi OS Lite Bullseye neuste Version (2023-05-03)
* upgrade:
```
sudo apt-get update
sudo apt-get upgrade
````
* install rpi-rgb-led-matrix: (https://www.reichelt.de/magazin/projekte/mit-dem-raspberry-pi-individuel-auf-led-matrizen-anzeigen/)
```
sudo apt-get install git
git clone https://github.com/hzeller/rpi-rgb-led-matrix

sudo nano /boot/config.txt
  # Enable audio (loads snd_bcm2835)
  dtparam=audio=off

sudo reboot

cd rpi-rgb-led-matrix
make -C examples-api-use

sudo examples-api-use/demo -D 0 --led-rows=64 --led-cols64 --led-slowdown-gpio=2
```
