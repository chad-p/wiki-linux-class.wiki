# CLI Fundamentals

# Additional CLI trainings
- https://linuxjourney.com/
- https://www.linuxcommand.org/lc3_learning_the_shell.php
- https://www.reddit.com/r/linuxupskillchallenge/
- https://overthewire.org/wargames/bandit/
- https://cmdchallenge.com

# Cheatsheet
- https://cheatography.com/davechild/cheat-sheets/linux-command-line/
- [Crazy Big Linux Mindmap Command Cheatsheet](resources/pdfs/linux_mindmap_command_cheatsheet.pdf)

# Gathering System Information
`ls -lah`
![](resources/images/ls_command.jpg)

```bash
# What user is running
whoami

# List block devices
lsblk
fdisk -l

# System Resources
lscpu  # or cat /proc/cpuinfo
lsmem  # or cat /proc/meminfo

# What distro am I on
cat /etc/os-release

# Processes that are running
ps aux

# What services are running
service --status-all
systemctl list-units --type service --state running

# Open ports
ss -atu

# Network Information
ifconfig
ip -c a

# Kernel info
uname -vr
```

# Shell
![](https://upload.wikimedia.org/wikipedia/commons/8/8f/Ken_Thompson_%28sitting%29_and_Dennis_Ritchie_at_PDP-11_%282876612463%29.jpg)
![](https://steemitimages.com/DQmaLG5aMZJwwEEayyUCE1GW36r2KvimNjgQxduNFYbjS8i/LearADA3.jpg)
![](https://developer.ibm.com/developer/tutorials/l-linux-shells/images/figure1.gif)

```sh
# Find what shell you are using
echo $0
```
- [ZFS vs Bash](https://www.educba.com/zsh-vs-bash/)


# Command Help
- `<command> --help`
- `man <command>`
- `info <command>`
- `type <command>`

# Working with files
```sh
# Remove everything but one file
rm -v !("file_to_keep")
```

# Using Find
- https://www.tecmint.com/35-practical-examples-of-linux-find-command/
- https://linuxconfig.org/locate-vs-find-what-is-the-difference
```sh
find . -name myfile.txt
```


## Input/Output
![](https://www.putorius.net/wp-content/uploads/2019/02/standard-streams.jpg)
- https://linuxhandbook.com/redirection-linux/

```sh
echo "redirect this to a file" > file.txt
echo "append this to a file" > file.txt

ls zepplin 2>errors.txt
ls zepplin 2>/dev/null

tr a-z A-Z < filename.txt
```

# Vim
![](resources/images/chatgpt-exit-vim.png)

# Globbing
- https://linuxhint.com/bash_globbing_tutorial/
```sh
ls ????.*

egrep '*-0[56]-*'  # Find all dates in May or Jone
grep '[Mm]ate' file  # Match lines with Mate or mate
```


# Brace Expansion
- https://sodocumentation.net/bash/topic/3351/brace-expansion
```sh
echo {1..10}
echo {0001..10}
echo {0..10..2}
mkdir 20{09..11}-{01..12}

mkdir -p toplevel/sublevel_{01..09}/{child1,child2,child3}
```