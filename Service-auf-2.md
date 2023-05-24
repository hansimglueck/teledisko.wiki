### Touscreen App  (app.py) 

... als user-service konfigurieren:

```
nano /home/alphi/.config/systemd/user/teleflask-server.service
```

... per Login starten (bzw. deaktivieren):

```
systemctl --user enable --now teleflask-server.service
systemctl --user disable --now teleflask-server.service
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


... als user-service konfigurieren:

```
nano ~/.config/systemd/user/teleflask-server.service               
```

***

### Chroumium in kiosk mode starten

... als user-service konfigurieren:

```
nano /home/alphi/.config/systemd/user/kiosk.service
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


... als user-service konfigurieren:

```
nano ~/.config/systemd/user/kiosk.service
```

***

### Sheduler um Video zu loeschen

... als user-service konfigurieren:

```
nano /home/alphi/.config/systemd/user/delete_videos.services
```

... per Login starten (bzw. deaktivieren):

```
systemctl --user enable --now delete_videos.services
systemctl --user disable --now delete_videos.services
```

... im Moment starten/stoppen:

```
systemctl --user start delete_videos.services
systemctl --user stop delete_videos.services
```

und seinen Status anzeigen:

```
systemctl --user status delete_videos.services
```


... als user-service konfigurieren:

```
nano ~/.config/systemd/user/delete_videos.services
```
teleflaskfiles.service

***

### Fon app mit Wartungs Mous fon_app.py

... als user-service konfigurieren:

```
nano /etc/systemd/system/teleflaskfiles.service
```

... per Login starten (bzw. deaktivieren):

```
systemctl --user enable --now teleflaskfiles.service
systemctl --user disable --now teleflaskfiles.service
```

... im Moment starten/stoppen:

```
systemctl --user start teleflaskfiles.service
systemctl --user stop teleflaskfiles.service
```

und seinen Status anzeigen:

```
systemctl --user status teleflaskfiles.service
```


... als user-service konfigurieren:

```
nano ~/.config/systemd/user/teleflaskfiles.service
```



