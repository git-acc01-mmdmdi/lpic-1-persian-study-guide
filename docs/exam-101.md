# سرفصل آزمون LPIC-1 101-500

مرجع رسمی: https://www.lpi.org/our-certifications/exam-101-102-objectives

## موضوع 101: معماری سیستم

### 101.1 تعیین و پیکربندی تنظیمات سخت‌افزار

- شناسایی سخت‌افزار و منابع سیستم
- دستگاه‌های PCI و USB
- بررسی اطلاعات سخت‌افزار با `lspci`، `lsusb` و `dmesg`
- آشنایی با فایل‌های `/proc` و `/sys`
- تنظیمات پایه دستگاه‌ها و ماژول‌های کرنل

### 101.2 بوت سیستم

- مراحل بوت Linux
- BIOS و UEFI
- نقش bootloader، کرنل و initramfs
- تنظیمات و عیب‌یابی GRUB2
- پارامترهای کرنل در زمان بوت
- مشاهده پیام‌های بوت با `dmesg` و journal
- شناخت initrd و initramfs

### 101.3 تغییر runlevel یا boot target و خاموش/راه‌اندازی مجدد سیستم

- SysVinit و runlevelها
- systemd و targetها
- single-user، rescue و emergency mode
- `systemctl get-default`
- `systemctl set-default`
- `systemctl isolate`
- خاموش‌کردن و reboot
- هشدار به کاربران پیش از shutdown با `wall` و `shutdown`
- شناخت Upstart در حد آشنایی

## موضوع 102: نصب Linux و مدیریت پکیج‌ها

### 102.1 طراحی layout هارددیسک

- پارتیشن‌بندی MBR و GPT
- پارتیشن‌های `/`، `/boot`، `/home`، `/var` و swap
- تفاوت پارتیشن استاندارد و LVM
- ملاحظات نصب روی سیستم‌های فیزیکی، مجازی و cloud

### 102.2 نصب boot manager

- نصب و پیکربندی GRUB2
- فایل‌های اصلی GRUB
- مفهوم boot entry
- بازسازی تنظیمات GRUB
- نصب bootloader روی دیسک یا پارتیشن

### 102.3 مدیریت shared libraryها

- کتابخانه‌های استاتیک و اشتراکی
- `ldd`
- `ldconfig`
- `/etc/ld.so.conf`
- `/etc/ld.so.conf.d/`
- متغیر `LD_LIBRARY_PATH`

### 102.4 استفاده از Debian package management

- ساختار پکیج‌های `.deb`
- `dpkg`
- `apt`
- `apt-cache`
- repository و dependency
- نصب، حذف، ارتقا و بررسی پکیج‌ها
- `/etc/apt/sources.list`
- نگهداری cache پکیج‌ها

### 102.5 استفاده از RPM و YUM package management

- ساختار پکیج‌های `.rpm`
- `rpm`
- `yum`
- `dnf`
- repository و dependency
- نصب، حذف، ارتقا و بررسی پکیج‌ها
- query کردن اطلاعات پکیج و فایل‌ها

### 102.6 Linux به‌عنوان guest مجازی

- مفهوم hypervisor و virtual machine
- تفاوت guest و host
- driver و ابزارهای integration
- resource allocation
- آشنایی با cloud instance و image
- نکات نصب Linux در محیط مجازی

## موضوع 103: دستورات GNU و Unix

### 103.1 کار در خط فرمان

- shell و command line
- متغیر `PATH`
- `man`، `info`، `help`، `type` و `which`
- quoting و escaping
- command history
- alias
- wildcard و pathname expansion
- استفاده از `env` و `export`

### 103.2 پردازش text stream با filterها

- `cat`، `head`، `tail`
- `cut`، `paste`، `join`
- `sort`، `uniq`، `wc`
- `tr`
- `split`
- `sed`
- ترکیب چند filter در pipeline

### 103.3 مدیریت پایه فایل‌ها

- `ls`، `cp`، `mv`، `rm`، `touch`
- `mkdir` و `rmdir`
- `find` و `locate`
- `file` و `stat`
- wildcardها
- آرشیو با `tar`
- فشرده‌سازی با `gzip`، `bzip2` و `xz`
- `dd` در حد کاربردهای پایه

### 103.4 stream، pipe و redirection

- stdin، stdout و stderr
- `>`، `>>`، `<` و `2>`
- `2>&1`
- pipe با `|`
- here document و here string
- `/dev/null`
- exit status و `echo $?`

### 103.5 ساخت، مشاهده و خاتمه پردازش‌ها

- foreground و background
- `ps`، `top`، `pgrep` و `pidof`
- `kill`، `pkill` و `killall`
- `jobs`، `bg` و `fg`
- سیگنال‌ها
- process tree و `pstree`

### 103.6 تغییر اولویت پردازش

- مفهوم priority و nice value
- `nice`
- `renice`
- مشاهده اولویت در `ps` و `top`

### 103.7 جست‌وجو در فایل متنی با Regular Expression

- regex پایه و extended
- `grep`
- `egrep` یا `grep -E`
- `fgrep` یا `grep -F`
- anchorها، character class و repetition
- ترکیب grep با pipe و redirection

### 103.8 ویرایش پایه فایل‌ها

- vi و vim
- حالت command، insert و command-line
- حرکت، جست‌وجو و جایگزینی
- کپی، حذف و undo
- ذخیره و خروج

## موضوع 104: دستگاه‌ها، فایل‌سیستم‌های Linux و FHS

### 104.1 ساخت پارتیشن و فایل‌سیستم

- `fdisk` و `gdisk`
- `parted`
- `mkfs` و `mke2fs`
- ext2، ext3، ext4
- XFS و Btrfs در حد شناخت
- swap با `mkswap` و `swapon`
- LVM: PV، VG و LV

### 104.2 حفظ integrity فایل‌سیستم

- `fsck`
- `e2fsck`
- `dumpe2fs` و `tune2fs`
- بررسی فضای آزاد با `df`
- بررسی مصرف دایرکتوری با `du`
- inode و محدودیت آن
- مفهوم journal در فایل‌سیستم

### 104.3 mount و umount فایل‌سیستم

- `mount` و `umount`
- mount optionها
- `/etc/fstab`
- UUID و label
- bind mount
- فایل‌سیستم‌های pseudo مانند proc، sysfs و tmpfs
- mount خودکار در systemd

### 104.4 حذف شده در نسخه جاری

این هدف در نسخه 5.0 حذف شده است.

### 104.5 مدیریت permission و ownership

- user، group و other
- مجوزهای read، write و execute
- `chmod`، `chown` و `chgrp`
- حالت symbolic و numeric
- SUID، SGID و sticky bit
- `umask`
- hard link و symbolic link
- ACL در حد آشنایی

### 104.6 ایجاد و تغییر hard و symbolic link

- `ln`
- `ln -s`
- تفاوت hard link و symbolic link
- inode و محدودیت hard link
- broken symbolic link

### 104.7 پیدا کردن فایل‌ها و قرار دادن آن‌ها در محل مناسب

- ساختار FHS
- `/bin`، `/sbin`، `/usr/bin` و `/usr/sbin`
- `/etc`، `/var`، `/home`، `/tmp` و `/opt`
- `find` با شرط‌های مختلف
- `locate` و به‌روزرسانی database
- `xargs`
- مدیریت فایل‌های موقت
