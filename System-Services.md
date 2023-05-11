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
