# سرفصل آزمون LPIC-1 102-500

مرجع رسمی: https://www.lpi.org/our-certifications/exam-101-102-objectives

## موضوع 105: Shell و Shell Scripting

### 105.1 شخصی‌سازی و استفاده از محیط Shell

- Bash و shellهای رایج
- متغیرهای محیطی و local
- `PATH`، `HOME`، `SHELL` و `PS1`
- فایل‌های `.bashrc`، `.profile` و `.bash_profile`
- alias و function
- history و history expansion
- quoting و escaping
- command substitution
- wildcard و pathname expansion
- محیط login و non-login

### 105.2 شخصی‌سازی یا نوشتن اسکریپت‌های ساده

- ساختار اسکریپت Bash
- shebang و permission اجرا
- positional parameterها
- `$0`، `$1`، `$#`، `$?` و `$@`
- `if` و `test`
- `for`، `while` و `until`
- `case`
- `read`
- توابع Shell
- exit status
- ترکیب `find`، `xargs` و loopها
- استفاده از `set` و `shift` در حد مقدماتی

## موضوع 106: رابط‌ها و Desktop

### 106.1 نصب و پیکربندی X11

- معماری X Window System
- X server و X client
- فایل‌های تنظیمات پایه X11
- display و `DISPLAY`
- دسترسی به X از راه دور در حد مفهومی
- شناخت Wayland و تفاوت کلی آن با X11

### 106.2 تنظیم Desktop گرافیکی

- محیط‌های GNOME و KDE Plasma
- session و display manager
- تنظیمات زبان، keyboard و mouse
- مدیریت پنجره‌ها و workspaceها
- دسترسی‌پذیری
- مدیریت فونت‌ها
- remote desktop در حد شناخت

### 106.3 دسترسی و استفاده از داده‌های محلی

- دسترسی برنامه‌ها به فایل‌ها و deviceها
- مفهوم desktop session
- ابزارهای پایه گرافیکی در محیط Linux
- مدیریت ساده چاپگر با CUPS

## موضوع 107: وظایف مدیریتی

### 107.1 مدیریت حساب‌های کاربری و گروهی

- `useradd`، `usermod` و `userdel`
- `groupadd`، `groupmod` و `groupdel`
- `passwd` و `chage`
- فایل‌های `/etc/passwd`، `/etc/shadow` و `/etc/group`
- UID، GID و گروه اصلی
- گروه‌های ثانویه
- `/etc/skel`
- انقضای حساب و رمز عبور

### 107.2 زمان‌بندی کارهای مدیریتی

- `cron` و `crontab`
- فرمت cron fieldها
- `/etc/cron.*`
- `at` و `atq`
- `atrm`
- systemd timer در حد شناخت
- محدودیت دسترسی با `cron.allow` و `cron.deny`

### 107.3 محلی‌سازی و timezone

- locale و متغیرهای `LANG` و `LC_*`
- `locale` و `localectl`
- timezone
- `timedatectl`
- قالب تاریخ، زبان و encoding

### 107.4 مدیریت چاپگر و print jobها

- CUPS
- مفهوم print queue
- مشاهده و کنترل jobها
- `lp`، `lpstat` و `cancel`
- فایل‌ها و سرویس‌های اصلی چاپ

### 107.5 مدیریت دسترسی با sudo

- مفهوم privilege escalation
- تنظیم `/etc/sudoers`
- `visudo`
- تعریف کاربر و گروه در sudoers
- `sudo -l`
- تفاوت sudo و su
- ثبت رخدادهای sudo

## موضوع 108: سرویس‌های ضروری سیستم

### 108.1 نگهداری زمان سیستم

- ساعت سخت‌افزاری و ساعت سیستم
- `date` و `hwclock`
- `timedatectl`
- NTP
- chrony و `chronyc`
- تنظیم timezone

### 108.2 system logging

- syslog و rsyslog
- facility و severity
- فایل‌های `/var/log`
- `logger`
- پیکربندی rsyslog
- چرخش log با logrotate

### 108.3 Mail Transfer Agent پایه

- نقش MTA
- تفاوت MTA، MDA و MUA
- آشنایی با Postfix و Exim
- mail queue و local delivery
- فایل‌های log مرتبط با mail

### 108.4 مدیریت چاپگرها و print jobها

- CUPS daemon
- افزودن و مشاهده printer
- queue و job
- troubleshooting ساده چاپ

## موضوع 109: مبانی شبکه

### 109.1 مبانی پروتکل‌های اینترنت

- مدل TCP/IP
- Ethernet
- IPv4 و IPv6
- TCP و UDP
- port و socket
- DNS، DHCP و HTTP در حد مفاهیم
- private و public address

### 109.2 پیکربندی شبکه پایه

- interface و link
- `ip addr` و `ip link`
- gateway و route
- `ip route`
- hostname
- `/etc/hosts`
- `/etc/resolv.conf`
- NetworkManager
- `nmcli`
- تنظیم موقت و دائمی شبکه

### 109.3 عیب‌یابی پایه شبکه

- `ping`
- `traceroute` و `tracepath`
- `ss`
- `netstat` در حد شناخت
- `host`، `dig` و `nslookup`
- بررسی route و DNS
- تشخیص مشکل link، address، route و name resolution

### 109.4 پیکربندی DNS client

- resolver
- ترتیب lookup
- nameserver
- search domain
- `/etc/nsswitch.conf`
- بررسی پاسخ DNS با `dig` و `host`

### 109.5 پیکربندی و استفاده از SSH

- `ssh`
- `ssh-keygen`
- `ssh-agent` و `ssh-add`
- فایل `~/.ssh/config`
- `scp` و `sftp`
- احراز هویت با کلید عمومی
- known_hosts و host key
- tunnel و port forwarding در حد مفهومی

### 109.6 انتقال فایل با rsync

- همگام‌سازی فایل‌ها
- گزینه‌های پرکاربرد `rsync`
- انتقال محلی و روی SSH
- تفاوت archive و mirror
- حذف فایل‌های مقصد با احتیاط

## موضوع 110: امنیت

### 110.1 وظایف امنیتی مدیریتی

- اصل حداقل دسترسی
- مدیریت حساب‌های کاربری
- permission و ownership
- SUID، SGID و sticky bit
- جست‌وجوی فایل‌های حساس با `find`
- مدیریت password aging
- بررسی loginها با `who`، `w`، `last` و `lastb`
- بررسی پردازش‌ها و سرویس‌های فعال

### 110.2 امن‌سازی SSH

- کلید عمومی و خصوصی
- permissionهای `.ssh`
- مدیریت known_hosts
- غیرفعال‌کردن login مستقیم root در حد پیکربندی
- انتخاب روش احراز هویت
- محدودکردن کاربران و گروه‌ها
- بررسی logهای SSH

### 110.3 رمزنگاری و حریم خصوصی

- رمزنگاری متقارن و نامتقارن
- hash و digest
- کلید عمومی و خصوصی
- GPG
- ساخت، واردکردن و export کلیدها
- امضا و رمزگذاری فایل
- OpenSSL در حد مقدماتی
- مفهوم certificate و CA

### 110.4 کنترل دسترسی با PAM

- مفهوم PAM
- فایل‌های `/etc/pam.d/`
- authentication، account، session و password
- آشنایی با ماژول‌های PAM
- خطر تغییر نادرست تنظیمات PAM

### 110.5 فایروال و امنیت شبکه

- مفهوم packet filtering
- iptables در حد اهداف آزمون
- nftables در حد آشنایی و کاربرد پایه
- firewalld و zoneها
- ufw در توزیع‌های Debian-based
- پورت‌های باز و سرویس‌های در حال listen
- سیاست default deny در حد مفهوم
- تفاوت firewall محلی و cloud security group
