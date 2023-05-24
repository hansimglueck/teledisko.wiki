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
nano ~/.config/systemd/user/delete_videos.service
```

... per Login starten (bzw. deaktivieren):

```
systemctl --user enable --now teleflask-server.service
systemctl --user disable --now teleflask-server.service

... im Moment starten/stoppen:

```
systemctl --user start teleflask-server.service
systemctl --user stop teleflask-server.service
```

und seinen Status anzeigen:

```
systemctl --user status teleflask-server.service`
```




