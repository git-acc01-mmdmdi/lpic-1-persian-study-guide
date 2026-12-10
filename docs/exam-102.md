# LPIC-1 Exam 102-500

Official objectives:
https://www.lpi.org/our-certifications/exam-101-102-objectives

## 105 Shells and Shell Scripting

### 105.1 Customize and Use the Shell Environment

- Bash and common shells
- Environment and local variables
- `PATH`, `HOME`, `SHELL`, `PS1`
- `.bashrc`, `.profile`, `.bash_profile`
- Aliases and functions
- History and history expansion
- Quoting and escaping
- Command substitution
- Wildcards and pathname expansion
- Login and non-login shells

### 105.2 Customize or Write Simple Scripts

- Bash script structure
- Shebang and executable permissions
- Positional parameters
- `$0`, `$1`, `$#`, `$?`, `$@`
- `if` and `test`
- `for`, `while`, `until`
- `case`
- `read`
- Shell functions
- Exit status
- `find`, `xargs` and loops
- `set` and `shift`

## 106 Interfaces and Desktops

### 106.1 Install and Configure X11

- X Window System architecture
- X server and X client
- X11 configuration
- `DISPLAY`
- Remote X access
- Wayland awareness

### 106.2 Set Up a Display Manager

- GNOME and KDE Plasma
- Sessions and display managers
- Language, keyboard and mouse settings
- Window managers and workspaces
- Accessibility
- Fonts
- Remote desktop awareness

### 106.3 Accessibility

- Desktop accessibility features
- Assistive technologies
- Local and remote desktop access

## 107 Administrative Tasks

### 107.1 Manage User and Group Accounts

- `useradd`, `usermod`, `userdel`
- `groupadd`, `groupmod`, `groupdel`
- `passwd`, `chage`
- `/etc/passwd`, `/etc/shadow`, `/etc/group`
- UID, GID and primary groups
- Supplementary groups
- `/etc/skel`
- Account and password expiration

### 107.2 Automate System Administration Tasks by Scheduling Jobs

- `cron` and `crontab`
- Cron fields
- `/etc/cron.*`
- `at`, `atq`, `atrm`
- systemd timers
- `cron.allow` and `cron.deny`

### 107.3 Localisation and Internationalisation

- Locales
- `LANG` and `LC_*`
- `locale` and `localectl`
- Time zones
- `timedatectl`
- Date formats, languages and encoding

### 107.4 Manage Printers and Print Jobs

- CUPS
- Print queues
- `lp`, `lpstat`, `cancel`
- Printer services and configuration

### 107.5 Manage Access Rights

- Privilege escalation
- `/etc/sudoers`
- `visudo`
- User and group rules
- `sudo -l`
- `sudo` and `su`
- Sudo logging

## 108 Essential System Services

### 108.1 Maintain System Time

- Hardware and system clocks
- `date`, `hwclock`
- `timedatectl`
- NTP
- chrony and `chronyc`
- Time zones

### 108.2 System Logging

- syslog and rsyslog
- Facilities and priorities
- `/var/log`
- `logger`
- rsyslog configuration
- log rotation

### 108.3 Mail Transfer Agent Basics

- MTA, MDA and MUA
- Postfix and Exim awareness
- Mail queues
- Local delivery
- Mail logs

### 108.4 Manage Printers and Print Jobs

- CUPS daemon
- Printers and queues
- Print jobs
- Basic troubleshooting

## 109 Networking Fundamentals

### 109.1 Fundamentals of Internet Protocols

- TCP/IP model
- Ethernet
- IPv4 and IPv6
- TCP and UDP
- Ports and sockets
- DNS, DHCP and HTTP concepts
- Private and public addresses

### 109.2 Basic Network Configuration

- Interfaces and links
- `ip addr`, `ip link`
- Gateways and routes
- `ip route`
- Hostnames
- `/etc/hosts`
- `/etc/resolv.conf`
- NetworkManager and `nmcli`
- Temporary and persistent configuration

### 109.3 Basic Network Troubleshooting

- `ping`
- `traceroute`, `tracepath`
- `ss`
- `netstat` awareness
- `host`, `dig`, `nslookup`
- Route and DNS troubleshooting
- Link, address and name resolution problems

### 109.4 Configure Client-Side DNS

- Resolver configuration
- Lookup order
- Nameservers
- Search domains
- `/etc/nsswitch.conf`
- `dig` and `host`

### 109.5 Configure and Use SSH

- `ssh`
- `ssh-keygen`
- `ssh-agent`, `ssh-add`
- `~/.ssh/config`
- `scp`, `sftp`
- Public key authentication
- `known_hosts` and host keys
- Tunneling and port forwarding awareness

### 109.6 Transfer Files Using rsync

- File synchronization
- Common `rsync` options
- Local and SSH transfers
- Archive and mirror behavior
- Destination deletion precautions

## 110 Security

### 110.1 Perform Security Administration Tasks

- Principle of least privilege
- User account security
- Permissions and ownership
- SUID, SGID and sticky bit
- Finding sensitive files
- Password aging
- `who`, `w`, `last`, `lastb`
- Active processes and services

### 110.2 Set Up Host Security

- Public and private keys
- `.ssh` permissions
- `known_hosts`
- Root login restrictions
- Authentication methods
- User and group restrictions
- SSH logs

### 110.3 Securing Data with Encryption

- Symmetric and asymmetric encryption
- Hashes and digests
- Public and private keys
- GPG
- Key generation, import and export
- Signing and encrypting files
- OpenSSL basics
- Certificates and certificate authorities

### 110.4 Configure User and Host-Level Security

- PAM concepts
- `/etc/pam.d/`
- Authentication, account, session and password modules
- PAM module awareness

### 110.5 Manage Security Using Firewalls

- Packet filtering
- iptables
- nftables
- firewalld and zones
- ufw
- Open ports and listening services
- Default-deny policy
- Host firewalls and cloud security groups
