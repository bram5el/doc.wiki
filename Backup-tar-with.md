####  Command create tar.gz archive of root directory without exclude files specified in backup-exclude.txt with current date in name of archive

    tar -cvpPzf /`printf "%(%F)T\n" $EPOCHSECONDS`-backup.tar.gz --exclude-from /home/dummy/backup-exclude.txt /`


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

