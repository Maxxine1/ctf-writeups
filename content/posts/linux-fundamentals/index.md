---
title: "Linux Fundamentals: A Command Reference"
date: 2026-11-20
draft: false
summary: "A structured reference to the Linux commands I rely on day to day, from basic navigation through networking, system administration and bash scripting."
ShowToc: true
TocOpen: false
cover:
  image: "image.png"
  alt: "Linux terminal"
  relative: true
---

## A Short History of Linux

Linux began in 1991, when Finnish student Linus Torvalds created the Linux kernel as a personal project, aiming to build a free operating system for computer enthusiasts and developers. Inspired by UNIX and combined with tools from the GNU Project, it grew into a complete operating system through contributions from developers around the world. Today Linux runs on servers, supercomputers, personal computers, and — through Android — the majority of the world's smartphones, thanks to its security, stability, and flexibility.

A **distribution (distro)** is a packaged version of Linux that bundles the kernel with its own software, tools, settings and defaults. There are hundreds of distros available; the examples below use Ubuntu.

![Linux terminal](image.png)

This guide collects the commands I use most, organized from basic navigation up to advanced system administration and scripting.

## 1. Essential Commands

| Command | Purpose | Example |
|---|---|---|
| `pwd` | Show the current directory | `pwd` |
| `ls` | List files | `ls -l` |
| `cd` | Change directory | `cd /home` |
| `mkdir` | Create a directory | `mkdir projects` |
| `rmdir` | Remove an empty directory | `rmdir projects` |
| `touch` | Create an empty file | `touch file.txt` |
| `cat` | Display file contents | `cat file.txt` |
| `clear` | Clear the terminal | `clear` |
| `whoami` | Show the current user | `whoami` |
| `date` | Show the date and time | `date` |
| `echo` | Print text | `echo "Hello Linux"` |
| `history` | Show command history | `history` |
| `man` | Open a command's manual page | `man ls` |
| `exit` | Exit the terminal | `exit` |

Example session:

```text
learner@ade9b8f2dc80:~$ pwd
/home/learner
learner@ade9b8f2dc80:~$ mkdir projects
learner@ade9b8f2dc80:~$ ls
Desktop  bashrc  projects
learner@ade9b8f2dc80:~$ touch file.txt
learner@ade9b8f2dc80:~$ echo "Hello Linux"
Hello Linux
learner@ade9b8f2dc80:~$ whoami
learner
```

## 2. File Management

Creating, copying, moving, deleting, and inspecting files.

| Command | Purpose | Example |
|---|---|---|
| `cp` | Copy files | `cp a.txt b.txt` |
| `mv` | Move or rename files | `mv old.txt new.txt` |
| `rm` | Delete files | `rm file.txt` |
| `rm -r` | Delete directories recursively | `rm -r folder` |
| `find` | Search for files | `find /home -name "*.txt"` |
| `locate` | Find files by name (indexed) | `locate file.txt` |
| `file` | Identify a file's type | `file image.png` |
| `stat` | Show file metadata | `stat file.txt` |
| `tree` | Display a directory tree | `tree /home` |
| `du` | Show directory size | `du -sh folder` |
| `df` | Show disk space usage | `df -h` |
| `ln` | Create links | `ln -s file link` |

## 3. Reading and Editing Files

| Command | Purpose | Example |
|---|---|---|
| `less` | Page through a file | `less file.txt` |
| `more` | Page through a file (legacy) | `more file.txt` |
| `head` | Show the first lines | `head -n 10 file.txt` |
| `tail` | Show the last lines | `tail -n 10 file.txt` |
| `tail -f` | Follow a file as it grows | `tail -f app.log` |
| `nano` | Edit text files (beginner-friendly) | `nano file.txt` |
| `vim` | Edit text files (advanced) | `vim file.txt` |
| `grep` | Search text | `grep "error" app.log` |
| `cut` | Extract columns | `cut -d: -f1 /etc/passwd` |
| `sort` | Sort lines | `sort names.txt` |
| `uniq` | Remove adjacent duplicate lines | `sort names.txt \| uniq` |
| `wc` | Count lines, words, bytes | `wc -l file.txt` |
| `diff` | Compare two files | `diff a.txt b.txt` |
| `sed` | Transform text with a stream editor | `sed 's/old/new/g' file.txt` |
| `awk` | Process structured text | `awk '{print $1}' file.txt` |

## 4. Users and Permissions

Core to Linux administration.

| Command | Purpose | Example |
|---|---|---|
| `sudo` | Run a command as administrator | `sudo apt update` |
| `su` | Switch user | `su username` |
| `id` | Show user and group IDs | `id` |
| `who` | Show logged-in users | `who` |
| `w` | Show active users and their activity | `w` |
| `passwd` | Change a password | `passwd` |
| `useradd` | Create a user | `sudo useradd john` |
| `usermod` | Modify a user | `sudo usermod -aG sudo john` |
| `userdel` | Delete a user | `sudo userdel john` |
| `groupadd` | Create a group | `sudo groupadd developers` |
| `chmod` | Change permissions | `chmod 755 script.sh` |
| `chown` | Change file owner | `sudo chown john file.txt` |
| `chgrp` | Change file group | `chgrp developers file.txt` |
| `umask` | Set the default permissions mask | `umask 022` |

### Understanding `chmod`

Linux permissions are split into three categories: `u` (owner), `g` (group), and `o` (others). Each can be granted a combination of read, write and execute, expressed as a single digit:

- `7` — read + write + execute
- `6` — read + write
- `5` — read + execute
- `4` — read only
- `0` — no permission

Common examples: `chmod 755 script.sh`, `chmod 644 file.txt`, `chmod +x script.sh`, `chmod u+w file.txt`.

## 5. Process Management

| Command | Purpose | Example |
|---|---|---|
| `ps` | Display running processes | `ps aux` |
| `top` | Monitor processes in real time | `top` |
| `htop` | Interactive process monitor | `htop` |
| `kill` | Send a signal to a process | `kill PID` |
| `pkill` | Signal processes by name | `pkill firefox` |
| `killall` | Signal processes by name | `killall firefox` |
| `jobs` | Show background jobs | `jobs` |
| `bg` | Resume a job in the background | `bg %1` |
| `fg` | Bring a job to the foreground | `fg %1` |
| `nice` | Start a process with a given priority | `nice -n 10 command` |
| `renice` | Change a running process's priority | `renice 10 -p PID` |
| `free` | Show memory usage | `free -h` |
| `uptime` | Show system uptime and load | `uptime` |

## 6. Package Management

**Ubuntu / Debian**

```text
sudo apt update
sudo apt upgrade
sudo apt install nginx
sudo apt remove nginx
sudo apt purge nginx
sudo apt autoremove
apt search firefox
```

**Fedora / RHEL**

```text
sudo dnf update
sudo dnf install nginx
sudo dnf remove nginx
dnf search nginx
```

**Arch Linux**

```text
sudo pacman -Syu
sudo pacman -S nginx
sudo pacman -R nginx
pacman -Ss nginx
```

## 7. Networking

| Command | Purpose | Example |
|---|---|---|
| `ip` | Configure and inspect networking | `ip addr` |
| `ifconfig` | Show network interfaces (legacy) | `ifconfig` |
| `ping` | Test connectivity | `ping google.com` |
| `traceroute` | Trace a network route | `traceroute google.com` |
| `tracepath` | Trace a network path (no root needed) | `tracepath google.com` |
| `ss` | Show sockets | `ss -tulnp` |
| `netstat` | Show network statistics (legacy) | `netstat -tulnp` |
| `curl` | Make HTTP requests | `curl https://example.com` |
| `wget` | Download files | `wget https://example.com/file` |
| `dig` | DNS lookup | `dig google.com` |
| `nslookup` | DNS lookup (legacy) | `nslookup google.com` |
| `hostname` | Show the system hostname | `hostname` |
| `ssh` | Connect to a remote machine | `ssh user@192.168.1.10` |
| `scp` | Copy files over SSH | `scp file.txt user@server:/tmp/` |
| `rsync` | Synchronize files and directories | `rsync -av source/ destination/` |

Quick reference: `ip addr`, `ip route`, `ss -tuln`, `ping -c 4 8.8.8.8`, `dig example.com`, `curl -I https://example.com`.

## 8. System Administration

| Command | Purpose | Example |
|---|---|---|
| `systemctl` | Manage services | `systemctl status ssh` |
| `journalctl` | Read system logs | `journalctl -xe` |
| `dmesg` | Show kernel messages | `dmesg` |
| `lsblk` | List block devices | `lsblk` |
| `blkid` | Show filesystem UUIDs | `sudo blkid` |
| `mount` | Mount a filesystem | `mount` |
| `umount` | Unmount a filesystem | `sudo umount /mnt` |
| `fdisk` | Manage disk partitions | `sudo fdisk -l` |
| `parted` | Partition management | `sudo parted -l` |
| `lscpu` | Show CPU information | `lscpu` |
| `lsusb` | List USB devices | `lsusb` |
| `lspci` | List PCI devices | `lspci` |
| `crontab` | Schedule recurring tasks | `crontab -e` |
| `timedatectl` | Manage system time | `timedatectl` |

Managing a service end-to-end:

```text
sudo systemctl start nginx
sudo systemctl stop nginx
sudo systemctl restart nginx
sudo systemctl enable nginx
sudo systemctl disable nginx
sudo systemctl status nginx
```

## 9. Bash Scripting Essentials

Building blocks for automating Linux tasks: `bash`/`sh` to run a script, `read` to accept input, `export` to set environment variables, `source` to load a file into the current shell, `alias` for shortcuts, `which`/`type`/`command` to resolve executables, `xargs` to build commands from input, `tee` to write output to a file and the terminal simultaneously, `trap` to handle signals, and `set -e` to exit a script on the first failing command. Combine commands with `&&` (run next on success), `||` (run next on failure), and `|` (pipe output between commands).

Running a script:

```text
chmod +x script.sh
./script.sh
```

## 10. Advanced and Expert Commands

Useful for experienced administrators, DevOps engineers and troubleshooters: `strace` and `ltrace` trace system and library calls; `tcpdump` and `nmap` cover network capture and discovery; `lsof` and `fuser` show what has a file or port open; `iotop`, `iostat`, `vmstat` and `sar` report on I/O, memory and CPU activity; `perf` profiles performance; `systemd-analyze` inspects boot time; `chroot`, `nsenter`, `unshare` and `lsns` work with isolated root directories and namespaces; `cgroups` and `ulimit` manage resource limits; `getfacl`/`setfacl` manage access control lists; and `restorecon` restores SELinux file contexts.

Examples:

```text
sudo lsof -i                   # inspect open files and sockets
vmstat 1                       # monitor system performance
iostat -xz 1                   # monitor disk activity
systemd-analyze blame          # view boot performance
sudo dmesg -T                  # view kernel messages with timestamps
strace -p PID                  # inspect a running process's system calls
ulimit -a                      # check resource limits
lsns                           # view namespaces
```

## 11. Shell Operators

| Operator | Purpose | Example |
|---|---|---|
| `>` | Redirect output, overwriting the file | `echo hello > file.txt` |
| `>>` | Redirect output, appending to the file | `echo hello >> file.txt` |
| `<` | Redirect input from a file | `sort < names.txt` |
| `\|` | Pipe output into another command | `ls \| grep txt` |
| `&&` | Run the next command only if the previous succeeded | `mkdir test && cd test` |
| `\|\|` | Run the next command only if the previous failed | `ping -c 1 host \|\| echo failed` |
| `;` | Run commands sequentially, regardless of success | `pwd; ls; date` |
| `*` | Wildcard matching any characters | `ls *.txt` |
| `?` | Wildcard matching a single character | `ls file?.txt` |
| `$()` | Command substitution | `echo "$(date)"` |

## Closing Notes

This is a living reference rather than a finished list — the Linux command surface is large, and most of it is learned by using it on real problems rather than memorizing it up front. I'll keep extending this page as I pick up new tools while working through CTF machines and day-to-day administration.
