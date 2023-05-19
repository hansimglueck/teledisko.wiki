

`sudo nano /etc/lightdm/lightdm.conf`


Look for the [Seat:*] section in the file, and under that section, add the following line:


`[Seat:*]`
`...`
`xserver-command=X -nocursor`
`...`


Save the file and exit (Ctrl+X, then Y to confirm, and Enter to save).

Reboot your Raspberry Pi:


`sudo reboot`



eventuell muss elo driver- service nochmal  enabled werden , damit er die calibrierung angepasst wird:

` systemctl enable elo.service`
 `systemctl status elo.service`


