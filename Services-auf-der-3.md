* turn up the volume:
```
sudo nano /etc/systemd/system/audio-startup.service
```
```
[Unit]
Description=Set Speaker Playback Volume at Startup

[Service]
ExecStart=/usr/bin/amixer sset Speaker Playback Volume 100%

[Install]
WantedBy=multi-user.target
```
```
sudo systemctl enable audio-startup.service
```

* media-player:
```
sudo nano /etc/systemd/system/media-socket-server.service
```
```
[Unit]
Description=Media Socker Server
After=network.target

[Service]
User=pi
ExecStart=/home/pi/teledisko/media-player/venv/bin/python3 /home/pi/teledisko/media-player/media_player_socket_server.py
WorkingDirectory=/home/pi/teledisko/media-player/
Restart=always
RestartSec=5s

[Install]
WantedBy=multi-user.target
```
