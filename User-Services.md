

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


