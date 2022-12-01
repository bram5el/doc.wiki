## Подготовка 
Первая команда, которую вы должны выполнить, вызывает пейджер, предназначенный для вывода длинных команд:
> grub> set pager=1  

Введите ls, чтобы перечислить все разделы, которые видит GRUB:  
> grub> ls  
`(hd0) (hd0,msdos2) (hd0,msdos1)` 

Используйте команду ls, чтобы узнать, какие файлы находятся в вашей системе:  
>grub> ls (hd0,1)/  
`lost+found/ bin/ boot/ cdrom/ dev/ etc/ home/  lib/`  
`lib64/ media/ mnt/ opt/ proc/ root/ run/ sbin/ `  
`srv/ sys/ tmp/ usr/ var/ vmlinuz vmlinuz.old `  
`initrd.img initrd.img.old `  

Вы можете прочитать любой файл в системе с помощью команды cat:  
> grub> cat (hd0,1)/etc/issue  
`Ubuntu 14.04 LTS n l` 

## Загрузка из grub>
Выполните эти команды, используя свой собственный корневой раздел, ядро и образ initrd:  
> grub> set root=(hd0,1)  
grub> linux /boot/vmlinuz-3.13.0-29-generic root=/dev/sda1  
grub> initrd /boot/initrd.img-3.13.0-29-generic  
grub> boot 
 
Первая строка задает раздел, на котором находится корневая файловая система. 
Вторая строка указывает GRUB расположение ядра, которое вы хотите использовать. Начните вводить /boot/vmli, а затем используйте завершение табуляции для заполнения остальных строк. Введите root=/dev/sdX, чтобы задать расположение корневой файловой системы. Да, это кажется излишним, но если вы это пропустите, то получите панику ядра. Как узнать правильный раздел? hd0,1 = /dev/sda1. hd1,1 = /dev/sdb1. hd3,2 = /dev/sdd2. Думаю, вы можете экстраполировать остальное.  
Третья строка задает файл initrd, который должен иметь тот же номер версии, что и ядро.  

### Making Permanent Repairs  
When you have successfully booted your system, run these commands to fix GRUB permanently:  

> \# update-grub  
`Generating grub configuration file ...`  
`Found background: /usr/share/images/grub/Apollo_17_The_Last_Moon_Shot_Edit1.tga`  
`Found background image: /usr/share/images/grub/Apollo_17_The_Last_Moon_Shot_Edit1.tga`  
`Found linux image: /boot/vmlinuz-3.13.0-29-generic`  
`Found initrd image: /boot/initrd.img-3.13.0-29-generic`  
`Found linux image: /boot/vmlinuz-3.13.0-27-generic`  
`Found initrd image: /boot/initrd.img-3.13.0-27-generic`  
`Found linux image: /boot/vmlinuz-3.13.0-24-generic`  
`Found initrd image: /boot/initrd.img-3.13.0-24-generic`  
`Found memtest86+ image: /boot/memtest86+.elf`  
`Found memtest86+ image: /boot/memtest86+.bin`  
`done`

> \# grub-install /dev/sda  
`Installing for i386-pc platform.`  
`Installation finished. No error reported.`  

When you run grub-install remember you’re installing it to the boot sector of your hard drive and not to a partition, so do not use a partition number like /dev/sda1.

## Список команд в текущей конфигурации  
> grub> set pager=1  
grub> set root=(hd1,2)  
grub> linux /boot/vmlinuz-4.19.0-22-amd64 root=/dev/sdb2  
grub> initrd /boot/initrd.img-4.19.0-22-amd64  
grub> boot 


