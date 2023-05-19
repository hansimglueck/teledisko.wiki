```
sudo apt-get install autossh
sudo nano /etc/systemd/system/ssh-tunnel.service
```

```
[Unit]
Description=SSH Tunnel
After=network.target

[Service]
ExecStart=/usr/bin/autossh -fN -o "ServerAliveInterval=30" -o "ServerAliveCountMax=99999" -R 12333:localhost:22 user@server

[Install]
WantedBy=multi-user.target
```

```
sudo systemctl enable --now ssh-tunnel.service
```

vorher mit `ssh-keygen` einen schlüssel erzeugen und auf dem server hinterlegen
und sichergehen, dass eine normale ssh-Verbindung läuft (.known-hosts)
