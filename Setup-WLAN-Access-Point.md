### Installation Instructions
```bash
# Install dependencies
sudo apt-get install hostapd dnsmasq iptables-persistent

# Edit config files (samples below)
sudo nano /etc/network/interfaces
sudo nano /etc/hostapd/hostapd.conf
sudo nano /etc/dnsmasq.d/dnsmasq.conf
sudo nano /etc/sysctl.d/50-hostapd.conf

# Configure iptables
sudo iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
sudo iptables -A FORWARD -i eth0 -o wlan0 -m state --state RELATED,ESTABLISHED -j ACCEPT
sudo iptables -A FORWARD -i wlan0 -o eth0 -j ACCEPT
sudo dpkg-reconfigure iptables-persistent

# Reboot system
sudo reboot
```


### /etc/network/interfaces
```
# interfaces(5) file used by ifup(8) and ifdown(8)

# Please note that this file is written to be used with dhcpcd
# For static IP, consult /etc/dhcpcd.conf and 'man dhcpcd.conf'

# Include files from /etc/network/interfaces.d:
source-directory /etc/network/interfaces.d

auto lo
iface lo inet loopback

iface eth0 inet manual

#allow-hotplug wlan0
#iface wlan0 inet manual
#    wpa-conf /etc/wpa_supplicant/wpa_supplicant.conf

allow-hotplug wlan0
iface wlan0 inet static
    address 192.168.42.1
    netmask 255.255.255.0

allow-hotplug wlan1
iface wlan1 inet manual
    wpa-conf /etc/wpa_supplicant/wpa_supplicant.conf
```


### /etc/hostapd/hostapd.conf
```
# Interface Settings
interface=wlan0
driver=nl80211

# Wifi AP Settings
ssid=hackallthethings
wpa_passphrase=hackallthethings
hw_mode=g
channel=6
ieee80211n=1

# Encryption Settings
auth_algs=1
wpa=2
wpa_key_mgmt=WPA-PSK
wpa_pairwise=TKIP
rsn_pairwise=CCMP

# Accept all MAC addresses
macaddr_acl=0

# Require clients to know the network name (0)
ignore_broadcast_ssid=1

# Enable WMM (QoS)
wmm_enabled=1
```


### /etc/dnsmasq.d/dnsmasq.conf
```
interface=wlan0      # Use interface wlan0
bind-interfaces      # Bind to the interface to make sure we aren't sending things elsewhere
#server=8.8.8.8       # Forward DNS requests to Google DNS
domain-needed        # Don't forward short names
bogus-priv           # Never forward addresses in the non-routed address spaces.
dhcp-range=192.168.42.100,192.168.42.150,12h
```


### /etc/sysctl.d/50-hostapd.conf
```
net.ipv4.ip_forward=1
net.ipv6.conf.all.forwarding=1
```

### Links
* https://learn.adafruit.com/setting-up-a-raspberry-pi-as-a-wifi-access-point?view=all
* https://frillip.com/using-your-raspberry-pi-3-as-a-wifi-access-point-with-hostapd/
* http://elinux.org/RPI-Wireless-Hotspot
* http://www.heise.de/ct/ausgabe/2016-10-Raspberry-Pi-als-Hacking-Werkzeug-fuer-SSL-und-Man-in-the-Middle-Angriffe-3184891.html
* http://www.heise.de/ct/ausgabe/2016-10-Raspberry-Pi-als-Hacking-Werkzeug-fuer-SSL-und-Man-in-the-Middle-Angriffe-3184891.html