**Install in a LXC Container**
* `apt-get install lxc -y`
* `lxc-create -n loki -t ubuntu && lxc-start -n loki &&  lxc-attach -n loki`
* `apt-get install git curl ca-certificates -y`
* `git clone https://github.com/nwgat/rutorrent-installer.git`
* `chmod +x ./rutorrent-installer/rutorrent-installer.sh && ./rutorrent-installer/rutorrent-installer.sh`
* `exit`

**Firewall**
* `sysctl net.ipv4.ip_forward=1`
* `iptables -t nat -A PREROUTING -p tcp -d host-ip --dport 80 -j DNAT --to-destination loki-ip:80`
* `iptables -t nat -A POSTROUTING -j MASQUERADE`
