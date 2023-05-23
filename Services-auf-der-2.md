### Sheduler for Delete Videos every hour from Usb-Stick 
... als user-service konfigurieren:

```
nano ~/.config/systemd/user/delete_videos.service
```

... per Login starten (bzw. deaktivieren):

```
systemctl --user enable --now delete_videos.service
systemctl --user disable --now delete_videos.service
```

... im Moment starten/stoppen:

```
systemctl --user start delete_videos.service
systemctl --user stop delete_videos.service
```

und seinen Status anzeigen:

```
systemctl --user status delete_videos.service

### Kiosk-Modus
... als user-service konfigurieren:

```
nano ~/.config/systemd/user/kiosk.service
```

... per Login starten (bzw. deaktivieren):

```
systemctl --user enable --now kiosk.service
systemctl --user disable --now kiosk.service
```

... im Moment starten/stoppen:

```
systemctl --user start kiosk.service
systemctl --user stop kiosk.service
```

und seinen Status anzeigen:

```
systemctl --user status kiosk.service
```


### Flask-Server
... als user-service konfigurieren:

```
nano ~/.config/systemd/user/teleflask-server.service
```

... per Systemstart starten (bzw. deaktivieren):

```
systemctl --user enable --now teleflask-server.service
systemctl --user disable --now  teleflask-server.service
```

... im Moment starten/stoppen:

```
systemctl --user start teleflask-server.service
systemctl --user stop teleflask-server.service
```

und seinen Status anzeigen:

```
systemctl --user status teleflask-server.service
```

oder die Log-Nachrichten in Echtzeit sehen:

```
sudo tail /var/log/syslog
```

### fileserver
als system-service konfigurieren:

```
sudo nano /etc/systemd/system/teleflask-server.service
```

```
[Unit]
Description=TelediscoFlaskFileServer
After=network.target

[Service]
User=alphi
WorkingDirectory=/home/alphi/Desktop/teledisko/flask-server/
#ExecStart=/home/pi/teledisko/flask-server/venv/bin/python3 /home/pi/teledisko/flask-server/audio_video_capture.py
ExecStart=/home/alphi/Desktop/teledisko/flask-server/myvenv/bin/python3 /home/alphi/Desktop/teledisko/flask-server/fon_app.py
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

