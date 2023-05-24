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
```
