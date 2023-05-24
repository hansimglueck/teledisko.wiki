```
sudo nano /etc/systemd/system/ssh-tunnel.service
```

```
[Unit]
Description=SSH Tunnel
After=network.target

[Service]
User=pi
ExecStart=/usr/bin/ssh -o "ServerAliveInterval=30" -o "ServerAliveCountMax=99999" -N -R 12333:localhost:22 user@host
RestartSec=5
Restart=always

[Install]
WantedBy=multi-user.target
```

```
sudo systemctl enable --now ssh-tunnel.service
```

vorher mit `ssh-keygen` einen schlüssel erzeugen und auf dem server hinterlegen
und sichergehen, dass eine normale ssh-Verbindung läuft (.known-hosts)

dann verbinden mit:
```
ssh -p12333 raspberry-user@host
```

(korrekte sensitive daten in der cloud)