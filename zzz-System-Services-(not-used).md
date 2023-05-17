### Kiosk-Modus
... als service konfigurieren:

```
sudo nano /etc/systemd/system/kiosk.service
```

... per Systemstart starten (bzw. deaktivieren):

```
sudo systemctl enable kiosk.service
sudo systemctl disable kiosk.service
```

... im Moment starten/stoppen:

```
sudo systemctl start kiosk.service
sudo systemctl stop kiosk.service
```

und seinen Status anzeigen:

```
sudo systemctl status kiosk.service
```


### Flask-Server
... als service konfigurieren:

```
sudo nano /etc/systemd/system/teleflask.service
```

... per Systemstart starten (bzw. deaktivieren):

```
sudo systemctl enable teleflask.service
sudo systemctl disable teleflask.service
```

... im Moment starten/stoppen:

```
sudo systemctl start teleflask.service
sudo systemctl stop teleflask.service
```

und seinen Status anzeigen:

```
sudo systemctl status teleflask.service
```

oder die Log-Nachrichten in Echtzeit sehen:

```
sudo tail /var/log/syslog | grep teleflask
```


#### Workaround to make the picamera-recording working, when running as a system service

[https://github.com/raspberrypi/picamera2/issues/467#issuecomment-1368976884](https://github.com/raspberrypi/picamera2/issues/467#issuecomment-1368976884)
(using alsa didnt work out, running as user service seemed to tedious...)

Managed to get this working. The issue is that for some reason, pulseaudio is not reachable/working/whatever while being accessed from systemd-ran processes. You can check this easily by creating a dead-simple systemd service which starts ffmpeg -sources pulse - the output of this will not have any audio devices, while running the very same command by hand, you can see the devices. The other giveaway to investigate pulseaudio was that if you disable the audio, the service works as it should.

The solution (or rather workaround..) is to run pulseaudio as a system-wide daemon instead of a per-user one. I've done the following steps:

    sudo systemctl --global disable pulseaudio.service pulseaudio.socket - first we disable pulseaudio services
    sudo usermod -a -G pulse-access root - we prepare for pulseaudio to be run as a system-wide "daemon" by the root user. For that to work, all users need to be added to the pulse-access group.
    sudo usermod -a -G pulse-access <your_username> - replace your user here which you want to run your service under systemd which needs to access pulseaudio.
    Edit (as root) /etc/pulse/client.conf and set autospawn = no
    Create a systemd service to run pulseaudio:
    4.1. Create a file named pulseaudio-system.service and copy the content below.
    4.2. Copy this to systemd: sudo cp pulseaudio-system.service /lib/systemd/system/
    sudo systemctl daemon-reload
    sudo systemctl enable pulseaudio-system.service - enable the service
    sudo reboot - reboot the PI
    (optional) ffmpeg -sources pulse - After reboot, test if ffmpeg detects audio devices. You should see some detected devices at the end of the output.

Here's the content for the pulseaudio-system.service file:

```
[Unit]
Description=PulseAudio workaround
After=network.target
StartLimitIntervalSec=0

[Service]
Type=simple
Restart=always
RestartSec=1
User=root
ExecStart=/usr/bin/pulseaudio --system --disallow-exit --disallow-module-loading --daemonize=no
WorkingDirectory=/root/
StandardOutput=append:/root/pulseaudio.log
StandardError=append:/root/pulseaudio.err

[Install]
WantedBy=multi-user.target
```
Also worth noting, that using pulseaudio this way is not recommended even by pulseaudio itself; security reasons and whatnot. So keep that in mind too if you want to use this workaround.

