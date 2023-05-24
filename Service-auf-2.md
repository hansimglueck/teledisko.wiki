### Touscreen App  (app.py)

... als user-service konfigurieren:

```
nano ~/.config/systemd/user/teleflask-server.service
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


... als user-service konfigurieren:

```
nano ~/.config/systemd/user/kiosk.service
```

***

### Chroumium in kiosk mode starten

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


... als user-service konfigurieren:

```
nano ~/.config/systemd/user/kiosk.service
```




