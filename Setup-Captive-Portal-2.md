From [https://pimylifeup.com/raspberry-pi-captive-portal/](https://pimylifeup.com/raspberry-pi-captive-portal/):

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