## Create backup
####  Command create tar.gz archive of root directory without exclude files specified in backup-exclude.txt with current date in name of archive

    tar -cvpPzf /`printf "%(%F)T\n" $EPOCHSECONDS`-backup.tar.gz --exclude-from /home/dummy/backup-exclude.txt /


#### Sample list of excluded fliles

    /backup.tar.gz
    /proc
    /tmp
    /mnt
    /dev
    /sys
    /run
    /media
    /var/log
    /var/cache/apt/archives
    /usr/src/linux-headers*
    /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Media/localhost/
    /home/*/.cache
    "/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Media/localhost/*"
    /var/lib/plexmediaserver/Library/Application\ Support/Plex\ Media\ Server/Media/localhost/*

## Restoring backup

    sudo tar -xvpzf /path/to/backup.tar.gz -C /media/whatever --numeric-owner

>-x - Tells tar to extract the file designated by the f option immediately after. In this case, the archive is /home/test/backup.tar.gz

>-C <directory> - This option tells tar to change to a specific directory before extracting. In this example, we are restoring to the root (/) directory.

>--numeric-owner - This option tells tar to restore the numeric owners of the files in the archive, rather than matching to any user names in the environment you are restoring from. This is due to that the user id:s in the system you want to restore don't necessarily match the system you use to restore (eg a live CD).

Allow the restoration the time it needs to complete. Once extraction is completed, you may need to recreate directories that were not included in the original archive because you excluded them with --exclude. This does not apply to filesystems excluded with --one-file-system. This can be done with the following command:

    mkdir /proc /sys /mnt /media 

#### Restoring GRUB

For the system to boot, you will need to restore grub. To do this, you will need to reconfigure it in a chroot:

    sudo -s
    for f in dev dev/pts proc ; do mount --bind /$f /media/whatever/$f ; done
    chroot /media/whatever
    dpkg-reconfigure grub-pc
    
    mkdir /mnt/chrootdir
    mount /dev/sda1 /mnt/chrootdir
    for dir in proc dev sys etc bin sbin var usr lib lib64 tmp; do
    mkdir /mnt/chrootdir/$dir && mount --bind /$dir /mnt/chrootdir/$dir; done
    chroot /mnt/chrootdir
    grub-install /dev/sda # May not be required
    update-grub2

You will get a menu asking you what drive(s) grub should be installed on. Choose whatever drive(s) the computer will be booting from.
