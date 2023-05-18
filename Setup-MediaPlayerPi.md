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

sudo nano /etc/modprobe.d/alsa-blacklist.conf
  blacklist snd_bcm2835

sudo reboot

cd rpi-rgb-led-matrix
make -C examples-api-use

sudo examples-api-use/demo -D 0 --led-slowdown-gpio=2 --led-rows=32 --led-cols=64  --led-chain=5 --led-parallel=3 --led-pixel-mapper=V-mapper

cd utils/
sudo apt-get install pkg-config libavcodec-dev libavformat-dev libswscale-dev
make video-viewer
```

* python-service setup:
```
sudo apt install python3-pip python3-venv
git clone https://github.com/hansimglueck/teledisko.git

sudo nano 