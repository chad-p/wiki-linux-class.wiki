# Services and Hardening

# Services
- https://www.techrepublic.com/article/linux-101-a-comprehensive-list-of-available-linux-services/

- Firewall - ipatables, firewalld, ufw
- DNS - named, dnsmasq, unbound
- Email - sendmail, mail, mailx, postfix
- Time - ntpd, timesyncd

```sh
# Service is SysV
server --status-all
service sshd status
service sshd start

# Systemctl
systemctl list-units
systemctl list-units --type service --state running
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

## Journalctl
- https://gist.github.com/sergeyklay/f401dbc8286f732783e05072f03ecb61

```sh
# follow the ssh service
journalctl -u sshd -f
```

# Protocols
- [Common Ports](https://web.mit.edu/rhel-doc/4/RH-DOCS/rhel-sg-en-4/ch-ports.html)

## SSH
- [Putty](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html)
- Client configs - /ect/ssh/ssh_config, ~/.ssh/config
- Server config - /etc/ssh/sshd_config
```sh
ssh user@hostname_or_ip
```

```sh
cd ~/.ssh
ssh-keygen
ssh-copy-id
```
## SCP
- https://linuxhandbook.com/scp-command/
- https://www.linuxscrew.com/rsync

## FTP
- https://kinsta.com/knowledgebase/ftp-vs-sftp/
- /etc/vsftpd.conf

## SAMBA
- /etc/samba/smb.conf
- https://www.looklinux.com/configure-samba-server-in-linux/
- https://medium.com/@melvinshb/how-to-use-eternalblue-to-exploit-smb-port-using-public-wi-fi-79a996821767
- https://www.samba.org/samba/docs/
```
[Files]: The name of the share  
comment = my files: Brief comment describing the share  
path = /home/<your user>: Absolute path to the share  
browsable = yes: If users can browse to the share  
read only = no: If users can write to the share  
guest ok = yes: If guests can access the share  
Save and exit the file.
```

## NFS
- https://linuxconfig.org/how-to-configure-nfs-on-linux
- https://cloudinfrastructureservices.co.uk/nfs-vs-smb/
- https://www.educba.com/nfs-vs-smb/


# SED
- https://quickref.me/sed
- https://www.educba.com/sed-command-in-linux/
