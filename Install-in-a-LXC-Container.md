**Install in a LXC Container**
* `apt-get install lxc -y`
* `lxc-create -n loki -t ubuntu && lxc-start -n loki &&  lxc-attach -n loki`
* `apt-get install git -y`
* `git clone https://github.com/nwgat/rutorrent-installer.git && cd rutorrent-installer`
* `chmod +x ./rutorrent-installer.sh && ./rutorrent-installer.sh`