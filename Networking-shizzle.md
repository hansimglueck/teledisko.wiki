


## Unifi installieren

` sudo apt install haveged -y`

 Dann Version 6.5.55 ohne weitere Parameter installiert aus https://community.ui.com/questions/UniFi-Installation-Scripts-or-UniFi-Easy-Update-Script-or-UniFi-Lets-Encrypt-or-UniFi-Easy-Encrypt-/ccbc7530-dd61-40a7-82ec-22b17f027776



## Raspi network config

`sudo nano /etc/sysctl.conf`

```
    net.ipv6.conf.all.disable_ipv6 = 1
    net.ipv6.conf.default.disable_ipv6 = 1
    net.ipv6.conf.lo.disable_ipv6 = 1
```


`sudo sysctl -p`



## IP-Adressen setzen


### set adress for Unifi controller on uiraspi2

`sudo vi /etc/dhcpcd.conf`

```
    interface eth0  
    static ip_address=192.168.1.1/24
    interface wlan0
```

#### set address on telepi2

`sudo vi /etc/dhcpcd.conf`

```
    interface eth0
    static ip_address=192.168.1.2/24
    static routers=192.168.1.1
    static domain_name_servers=192.168.1.1
```


#### set address on telepi42

`sudo vi /etc/dhcpcd.conf`

```
    interface eth0
    static ip_address=192.168.1.3/24
    static routers=192.168.1.1
    static domain_name_servers=192.168.1.1
```


### Permananent wifi aus

on telepi2 and telepi42 in /boot/config.txt add:

```
     // Additional overlays and parameters are documented /boot/overlays/README
    dtoverlay=disable-wifi
```


### Network management


#### dnsmasq setup on uiraspi2


`sudo mv /etc/dnsmasq.conf /etc/dnsmasq.conf.orig`

`sudo nano /etc/dnsmasq.conf`

```
    interface=eth0
    no-dhcp-interface=wlan0
    dhcp-range=192.168.1.50,192.168.1.254,30m
    dhcp-option=option:dns-server,192.168.1.1,9.9.9.9
```

`sudo systemctl enable dnsmasq`

`sudo service dnsmasq start`


#### local DNS in hosts files


On uiraspi2 in /etc/hosts

```
127.0.1.1       uiraspi2 uiraspi2.local
192.168.1.2     elixyr.energy www.elixyr.energy elixyr.disco
192.168.1.2     telepi2 telepi2.local
192.168.1.3     telepi42 telepi42.local
```

On telepi2 in /etc/hosts

```
127.0.0.1       telepi2 telepi2.local
192.168.1.1     uiraspi2 uiraspi2.local
192.168.1.2     elixyr.disco    
192.168.1.2     elixyr.energy www.elixyr.energy
192.168.1.3     telepi42 telepi42.local
```

On telepi42 in /etc/hosts

```
127.0.1.1       telepi42 telepi42.local
```



### Routing and NAT


On uiraspi2 add the following lines at bottom of /etc/sysctl.conf

`net.ipv4.ip_forward=1`

`sudo sh -c "echo 1 > /proc/sys/net/ipv4/ip_forward"`

`sudo iptables -t nat -A POSTROUTING -o wlan0 -j MASQUERADE`

`sudo sh -c "iptables-save > /etc/iptables.ipv4.nat"`

`sudo nano /etc/rc.local`


Add above “exit 0”:

`iptables-restore < /etc/iptables.ipv4.nat`




### nginx auf telepi2


`sudo apt install curl gnupg2 ca-certificates lsb-release ubuntu-keyring`

```
sudo curl https://nginx.org/keys/nginx_signing.key | gpg --dearmor \
    | sudo tee /usr/share/keyrings/nginx-archive-keyring.gpg >/dev/null
sudo echo "deb [signed-by=/usr/share/keyrings/nginx-archive-keyring.gpg] \
http://nginx.org/packages/debian `lsb_release -cs` nginx" \
    | sudo tee /etc/apt/sources.list.d/nginx.list
```

`sudo apt update`

`sudo apt install nginx`

`sudo nano /etc/nginx/sites-available/elixyr.conf`

```
server {
    listen 80 default_server;
    return 403;
}
```

```
server {
    listen 80;
    server_name elixyr.energy www.elixyr.energy;
    location / {
        proxy_pass http://localhost:8081;
    }
}
```


`sudo ln -s /etc/nginx/sites-available/elixyr.conf sites-enabled/elixyr.conf`
`sudo rm /etc/nginx/sites-enabled/default`



### Access Point für Tunnel


`sudo nano /etc/wpa_supplicant/wpa_supplicant.conf`

```
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1
country=DE

network={
       ssid="elixyrtunnel"
       psk="XXXXXXXXXXX"
       key_mgmt=WPA-PSK
}
```


`sudo wpa_passphrase "elixyrtunnel" "XXXXXXXXXXX" | sudo tee -a /etc/wpa_supplicant/wpa_supplicant.conf`


### Firewall

`sudo apt install ufw`


#### uiraspi2

```
sudo ufw allow OpenSSH
sudo ufw allow SSH
sudo ufw allow DNS
sudo ufw allow bootps
sudo ufw allow 53/udp
sudo ufw allow 53/tcp
sudo ufw allow 67/udp 
sudo ufw route allow in on eth0 out on wlan0
sudo ufw allow proto tcp from any to any port 8080
ufw allow proto tcp from any to any port 8443
```

#### telepi2

```
sudo ufw allow OpenSSH
sudo ufw allow SSH
sudo ufw allow VNC
sudo ufw allow "Nginx HTTP"
sudo ufw allow from 192.168.1.3 proto tcp to any port 5000
```

#### telepi42

```
sudo ufw allow OpenSSH
sudo ufw allow SSH
sudo ufw allow from 192.168.1.2 proto tcp to any port 5001
```

`sudo ufw enable`
`sudo ufw status`


#### Enable and check on each machine

`sudo ufw enable`
`sudo ufw status`


### SSH connection

`sudo nano /etc/sudoers.d/010_pi-nopasswd`

```
    pi ALL=(ALL) NOPASSWD: ALL
```

#### on all machines set in /etc/ssh/sshd_config

```
PubkeyAuthentication yes
PasswordAuthentication no 
ChallengeResponseAuthentication no
```

`sudo systemctl reload sshd`



### Remote access

Setup another network/hotspot for remote Access, replace the two parameters <your_SSID> and <your_psk>

`sudo sh -c 'wpa_passphrase <your_SSID> <your_psk> >> /etc/wpa_supplicant/wpa_supplicant.conf'`




### Unifi Access Point settings

`set-inform http://10.10.10.100:8080/inform`

`ifconfig eth0 192.168.x.x netmask 255.255.x.x`

`vi /etc/udhcpc/udhcpc`
-> Fallback IP ins 10er Netz
