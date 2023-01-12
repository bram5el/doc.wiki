## Disk operation

### [How to Extend LVM Partition with lvextend command in Linux](https://www.linuxtechi.com/extend-lvm-partitions/)

### Reduce the file system size Ext4

>[kak-izmenit-razmer-ext4](https://losst.pro/kak-izmenit-razmer-ext4)

>[How do I determine the new size for resize2fs?](https://unix.stackexchange.com/questions/41088/how-do-i-determine-the-new-size-for-resize2fs)

First of all you need to unmount the partition
    
    sudo umount /dev/sda1

And check disk for errors

    sudo e2fsck -f /dev/sda1

For reduce file system size used resize2fs. Pass new partition size in the parameters. For example, 16Gb.
  
    resize2fs /dev/sda1 16G 

Use the `dumpe2fs -h /dev/sda1` command to find out the real size of the partition. The `-h` option makes `dumpe2fs` show super block info without a lot other unnecessary details. From the output, you need the **block count** count and **block size**.

    ...  
    Block count:              **19506168**
    Reserved block count:     975308  
    Free blocks:              13750966  
    Free inodes:              4263842  
    First block:              0  
    Block size:               **4096**
    ...

Multiplicating these values will give the partition size in bytes.

The above numbers happen to be a perfect multiple of 1024, so we can calculate the result in KiB:

    19506168.0 * 4096 / 1024 = 78024672.0

_Use for calculate use `bc` tool for example_

Since you want to shrink the partition by 15 GiB (which is 15 MiB times 1 KiB):

    19506168.0 * 4096 / 1024  -  15 * 1024 * 1024 = 62296032.0

As `resize2fs` accepts several kinds of suffixes, one of them being `K` for "1024 bytes", the command for shrinking the partition to 62296032 KiB becomes:

    resize2fs -p /dev/sda1 62296032K

Without unit, the number will be interpreted as a multiple of the filesystem's blocksize (4096 in this case). See [man resize2fs(8)](http://man7.org/linux/man-pages/man8/resize2fs.8.html)

### Reduce the partition size Ext4

For partition size you need to sure that it value a little bit bigger as file system size for safety reason. If you hook the space where the file system is located, then you will no longer be able to work with it.

Run parted tool and use resizepart command for reduce partition size.

	parted /dev/sda
	(parted) resizepart 1 16,1GB
	
## [X Window System](https://ru.wikipedia.org/wiki/X_Window_System)

### Authorizing X Connections on the Server

To enable X11 connections over SSH, you'll have to enable X11 forwarding on the remote server. This is done using the **/etc/ssh/sshd_config** file.

	X11Forwarding yes

You would have to open this file as the root user to edit it. Scroll down to the "X11Forwarding" option and change it to "yes" if it's not enabled already. To restart the SSH server, use the systemctl command:

	sudo systemctl restart sshd

Make sure you're already able to run graphical program via SSH X tunneling as normal user.

### X11-Forwarding in SSH as root or sudo user

Connect to SSH server with X11-Forwarding enabled.

	ssh -X remote-host
	user@remote-host's password: 
	Welcome to Ubuntu 20.10 (GNU/Linux 5.8.0-26-generic x86_64)
	
	* Documentation:  https://help.ubuntu.com
	* Management:     https://landscape.canonical.com
	* Support:        https://ubuntu.com/advantage
	
	0 updates can be installed immediately.
	0 of these updates are security updates.
	
	Last login: Sun Nov  1 21:17:13 2020 from 192.168.111.27

Get DISPLAY environment variable value.

	$ echo $DISPLAY
	localhost:10.0
	
Switch to root or other user using sudo and/or su.

Generate ~/.Xauthority file using xauth command.

	# xauth add $(xauth -f ~non-root-user-name/.Xauthority list|tail -1)

Add to /root/.bashrc declare DISPLAY variable

	declare -x DISPLAY="localhost:10.0"
	
Run X program.

	# xclock