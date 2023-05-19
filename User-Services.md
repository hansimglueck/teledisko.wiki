

### Kiosk-Modus
... als service konfigurieren:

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
... als service konfigurieren:

```
nano ~/.config/systemd/user/teleflask-server.service
```

... per Systemstart starten (bzw. deaktivieren):

```
systemctl --user enable --now teleflask.service
systemctl --user disable --now  teleflask.service
```

... im Moment starten/stoppen:

```
systemctl --user start teleflask.service
systemctl --user stop teleflask.service
```

und seinen Status anzeigen:

```
systemctl --user status teleflask.service
```

oder die Log-Nachrichten in Echtzeit sehen:

```
sudo tail /var/log/syslog
```
Die app.py war aufport **5051** 

Kiosk-Service auf port 5000

Description=Chromium Kiosk
Wants=graphical.target
After=graphical.target
#teleflask-server.service

[Service]
Environment=DISPLAY=:0
Environment=XAUTHORITY=/home/alphi/.Xauthority
#Type=simple
ExecStart=/usr/bin/chromium-browser --hide-cursor --kiosk http://localhost:**5000**
#ExecStart=/bin/bash /home/alphi/kiosk.sh 

Habe die app.py auf port 5000 eingesellt

if (__name__ == '__main__'):
    # Uncomment once to reflect changes to the model (and delete the database-file)
    # with app.app_context():
    #     print('Creating database tables...')
    #     db.create_all()
    #     print('Done.')
    app.run(debug=True, port= 5000, host='0.0.0.0')

