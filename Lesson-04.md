# Networking and System Management

- [Check out explainshell.com - trust me.](https://explainshell.com/explain?cmd=apt-get+update+%26%26+apt-get+upgrade)
- [Bash hotkeys - yes, please!](https://www.howtogeek.com/howto/ubuntu/keyboard-shortcuts-for-bash-command-shell-for-ubuntu-debian-suse-redhat-linux-etc/)

# Ping and Jobs
- https://www.redhat.com/sysadmin/jobs-bg-fg
```sh
ping 8.8.8.8
# ctrl z (send process to background)

ps
jobs -l
fg 1

kill -l
kill -9 <pid>

fg
# ctrl c

ping -c 4 8.8.8.8
```

# Traceroute
- tracert(windows) will use ICMP echo requests.
- traceroute(linux) defaults to UDP echo requests.
```sh
traceroute google.com
mtr google.com
```

# IP
```sh
# These are all the same
ip a
ip addr
ip address
ip address show

ip link
ip route
ip neigh  # ARP
sudo ip address add 192.168.121.45/24 dev enp0s3
sudo ip address del 192.168.121.45/24 dev enp0s3

ip route get 1.1.1.1
ip link set enp0s3 down
```

# Dhclient
```sh
cd /etc/dhcp
dhclient 
```

# Setting Static IP
- [Set IP in Debian 10](https://linuxconfig.org/how-to-set-a-static-ip-address-on-debian-10-buster)
- [Set IP in Debian 11](https://www.linuxtechi.com/configure-static-ip-address-debian/)
- [Set IP in RHEL/CentOS 8](https://www.tecmint.com/set-static-ip-address-in-rhel-8/)

# Route
```sh
man route # Checkout flags
route

sudo ip route add 192.168.121.0/24 dev enp0s3
sudo ip route del 192.168.121.0/24
```

# DNS
```sh
nslookup example.com 8.8.8.8
watch !!  # Will rerun the last command ever few seconds. Good for waiting for DNS up propagate.

# Replacement for nslookup
dig example.com

# Resolved
cat /etc/resolve.conf
ll /etc/resolve.conf
sudo systemctl status systemd-resolved
systemd-resolve --status
cat /etc/systemd/resolved.conf

# Hosts file
cat /etc/hosts
```

# Netstat and SS
- https://computingforgeeks.com/netstat-vs-ss-usage-guide-linux/
```sh
# see established connections on specified port
ss -n -o state established '( dport = :21 or sport = :21 )'

# List all connections
ss -a 
# List listening sockets
ss -l 

netstat
netstat -naob
# What is running on port 80
netstat -tulpn | grep 80
```

# lsof
- https://www.geeksforgeeks.org/lsof-command-in-linux-with-examples/
```sh
lsof -u <user>
lsof -i # all network connections
lsof -i :80
```

# apt and dpkg
- https://www.tecmint.com/linux-package-managers/
```sh
apt update
apt upgrade
apt search nmap
apt install nmap apache2
apt remove nmap
apt purge nmap

/var/log/apt/history.log  # Find apt history

apt list
apt list --installed

apt show apache2

#####
dpkg --help
dpkg -l
wget http://archive.ubuntu.com/ubuntu/pool/universe/c/cowsay/cowsay_3.03+dfsg2-4_all.deb
dpkg -c cowsay*
dpkg -I <package.deb>  #Info
dpkg -i <package.deb>  #Install
```

# yum and rpm
```sh
yum history
yum updateinfo
yum updateinfo list
yum updateinfo list --sec-severity=Critical

man yum-secuirty
yum update --security

# Signed Packages
rpm --import /tmp/<some key>
rpm -qa gpg-pubkey*
rpm -qi <key>

# Download a package then verify key
rpm -K *.rpm

# Install local package
yum localinstall <package>
rpm -i <package>  # or with rpm
rpm -e <package>  # remove

# Search with RPM
rpm --help
rpm -q cowsay
rpm -ql cowsay  # List all files from that package
rpm -qi cowsay  # Package summary
```

# Services | Daemons
- https://web.yueh.dev/learning/init-vs-systemd-what-is-an-init-daemon
```sh
# Service is SysV
server --status-all
service sshd status
cat /etc/initab

# Systemctl
systemctl list-units
systemctl list-units --type service --state running
systemctl list-units --type service --state running --no-legend
systemctl list-units --type service --state failed --no-legend
systemctl --no-pager | grep service | grep running | column -t
systemd-analyze blame

systemctl status sshd
systemctl start sshd
systemctl enable sshd
systemctl disable sshd
#Disable services for hardening

cat /usr/lib/systemd/system/sshd.service
systmctl cat sshd
systemctl daemon-reload
systemctl --no-pager show --property=UnitPath
```
# Journald
- [Man Page](https://www.freedesktop.org/software/systemd/man/journald.conf.html)
- https://gist.github.com/sergeyklay/f401dbc8286f732783e05072f03ecb61
```sh
# follow the ssh service
journalctl -u ssh -f
```

# dmesg
```sh
dmesg -H
```
# nginx
```sh
cd /etc/nginx/sites-enabled/default
```