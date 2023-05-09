From [https://pimylifeup.com/raspberry-pi-captive-portal/](https://pimylifeup.com/raspberry-pi-captive-portal/):

## AP-Mode

1. First run an update on the Raspberry Pi by running the following two commands. (_For now I skipped the upgrade_)

```
sudo apt update
# sudo apt upgrade 
```

2. Command to install hostapd, dnsmasq and iptables.

```
sudo apt install hostapd dnsmasq iptables
```

3. To configure, stop the packages from running by utilizing the following two commands in the terminal. 

```
sudo systemctl stop hostapd
sudo systemctl stop dnsmasq
```

4. Modify our dhcpd configuration so that we can take control of the wlan0 interface.

With this file, we will be setting ourselves a static IP Address as well as telling it not to make use of the wpa_supplicant file so we can configure it purely as an access point to our device.

```
sudo nano /etc/dhcpcd.conf
```

5. Add the following line to the bottom, this will set up our wlan0 interface to the way we want it for our tutorial.

```
interface wlan0
    static ip_address=10.11.0.1/24
    nohook wpa_supplicant
```

6. Restart the dhcpd service so it will load in all our configuration changes. 

```
sudo systemctl restart dhcpcd
```

7. Adjust our hostapd configuration.

```
sudo nano /etc/hostapd/hostapd.conf
```

8. Write out the following lines, these basically set up how we want to interact with the wlan device. 

```
interface=wlan0
driver=nl80211

hw_mode=g
channel=6
ieee80211n=1
wmm_enabled=0
macaddr_acl=0
ignore_broadcast_ssid=0

auth_algs=1
wpa=2
wpa_key_mgmt=WPA-PSK
wpa_pairwise=TKIP
rsn_pairwise=CCMP

# This is the name of the network
ssid=ElixyrDisco
# The network passphrase
wpa_passphrase=rauch3nT*tet
```

9. Before hostapd can be used we need to edit two files. These files are what hostapd will read to find our new configuration file.

To begin editing the first of these two files run the following command.

```
sudo nano /etc/default/hostapd
```

10. In this file, we need to find the following line and replace it.

Find:

```
#DAEMON_CONF="" 
```

Replace with:

```
DAEMON_CONF="/etc/hostapd/hostapd.conf"
```

11. Edit the second configuration file, this file is located within the init.d folder. We can edit the file with the following command:

```
sudo nano /etc/init.d/hostapd
```

12. Make sure it has

```
DAEMON_CONF=/etc/hostapd/hostapd.conf
```

13. Set up dnsmasq. Before we begin editing its configuration file we will rename the current one as we don’t need any of its current configurations.

```
sudo mv /etc/dnsmasq.conf /etc/dnsmasq.conf.orig
```

14. Create our own new configuration file.

```
sudo nano /etc/dnsmasq.conf
```

15. To this file add the following lines.

These lines tell the dnsmasq service how to handle all the connections coming through and what interface it should be handling them for.

```
interface=wlan0       # Use interface wlan0  
server=1.1.1.1       # Use Cloudflare DNS  
dhcp-range=10.11.0.51,10.11.0.200,12h # IP range and lease time  
```

16. Next, we need to configure your Raspberry Pi so that it will forward all traffic from our wlan0 connection over to our ethernet connection.

First, we must enable it through the sysctl.conf configuration file, so let’s begin editing it with the following command.

```
sudo nano /etc/sysctl.conf
```

17. Uncomment the following line.

```
net.ipv4.ip_forward=1
```

18. Now since we are impatient and don’t want to wait for it to enable on next boot we can run the following command to activate it immediately.

```
sudo sh -c "echo 1 > /proc/sys/net/ipv4/ip_forward"
```

19. With IPv4 Forwarding now enabled we can configure a NAT between our wlan0 interface and our eth0 interface. Basically, this will forward all traffic from our access point over to our ethernet connection.

```
sudo iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
```

20. The iptable is flushed on every boot of the Raspberry Pi so we will need to save our new rules somewhere so they are loaded back in on every boot.

```
sudo sh -c "iptables-save > /etc/iptables.ipv4.nat"
```

21. Make this file be loaded back in on every reboot. The most simple way to handle this is to modify the rc.local file.

```
sudo nano /etc/rc.local
```

22. We need to add the line below. Make sure this line appears above exit 0. This line basically reads the settings out of our iptables.ipv4.nat file and loads them into the iptables.

Add above “exit 0”:

```
sudo hostapd /etc/hostapd/hostapd.conf &
iptables-restore < /etc/iptables.ipv4.nat
```

23. Start the two services and enable them in systemctl. Run the following commands.

```
sudo systemctl unmask hostapd
sudo systemctl enable hostapd
sudo systemctl start hostapd
sudo service dnsmasq start
```

24. AP-Mode Should already be working. To ensure everything will run smoothly it’s best to try rebooting now. This will ensure that everything will successfully re-enable when the Raspberry Pi is started back up. 

```
sudo reboot
```

## Captive Portal

2. Install packages needed for the captive portal software by running the command below.

The first package is the “git” program that we will use to clone the nodogsplash code and also the “libmicrohttpd-dev” package that contains the code that the nodogsplash code relies on to compile.

```
sudo apt install git libmicrohttpd-dev build-essential
```

3. We will be utilizing the software called nodogsplash.

Nodogsplash is a somewhat lightweight captive portal solution that is easily set up and highly configurable.

```
cd ~
git clone https://github.com/nodogsplash/nodogsplash.git
```

4. Compiling and installing the software.

```
cd ~/nodogsplash
make
sudo make install
```

5. nodogsplash configuration file.

```
sudo nano /etc/nodogsplash/nodogsplash.conf
```

6. Add the following information, this tells what interface the nodogsplash software should show up on and what address it should be listening on.

```
GatewayInterface wlan0
GatewayAddress 10.11.0.1
MaxClients 250
AuthIdleTimeout 480
```

7. Start up the software.

```
sudo nodogsplash
```

8. Now if you connect to your WiFi hotspot, you should be greeted by the captive portal as shown in the screenshot below.

Clicking the splash image in the middle will allow you to browse the internet, but until then the captive portal will be continually shown.
Raspberry Pi Captive Portal

9. Now that we have confirmed that the captive portal is working and the splash page is being displayed, we should now make nodogsplash startup on launch.

We can achieve this by modifying the rc.local file.

Run the following command on your Raspberry Pi to begin editing the file:

```
sudo nano /etc/rc.local
```

Within this file find and add the following line, this makes nodogsplash be called when the Raspberry Pi boots up.

Find:

```
exit 0
```

Add above:

```
nodogsplash
```

10. You should now hopefully have a fully operational wireless access point with a fully working captive portal.

If you want to change what the default captive portal looks like, you can edit it by modifying the file located at “/etc/nodogsplash/htdocs/splash.html“.

To easily modify this file you can utilize the following command to begin editing the file from within your Raspberry Pi’s terminal.

sudo nano /etc/nodogsplash/htdocs/splash.html
[Copy](https://pimylifeup.com/raspberry-pi-captive-portal/#copy)

This file will explain the variables that are automatically available in the file, also take note of the <a link, as this shows what is needs to happen to authenticate your client on the default configuration.

11. You can also further customize Nodogsplash by modifying the configuration file that we added to our Gateway Interface.

You can find documentation on this by going to [Nodogsplash’s documentation website](http://nodogsplash.readthedocs.io/en/latest/customize.html).

You can modify the configuration file by using the following command on your Raspberry Pi.

sudo nano /etc/nodogsplash/nodogsplash.conf
[Copy](https://pimylifeup.com/raspberry-pi-captive-portal/#copy)

Hopefully, by now, you have a fully operational Raspberry Pi Captive Portal that is presenting itself to all traffic through your Wireless Access Point.

If you have any problems or improvements, then feel free to leave feedback by dropping a comment below.