# Mouse Cursor Verstecken

`sudo nano /etc/lightdm/lightdm.conf`


Look for the [Seat:*] section in the file, and under that section, add the following line:


`[Seat:*]`
`...`
`xserver-command=X -nocursor`
`...`





