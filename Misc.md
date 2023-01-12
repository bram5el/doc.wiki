## Disk operation

### Redusce the partition size Ext4

>[kak-izmenit-razmer-ext4](https://losst.pro/kak-izmenit-razmer-ext4)

>[How do I determine the new size for resize2fs?](https://unix.stackexchange.com/questions/41088/how-do-i-determine-the-new-size-for-resize2fs)

First of all you need to unmount the partition
    
    sudo umount /dev/sda1

And check disk for errors

    sudo e2fsck -f /dev/sda1

For reduce filesystem size used resize2fs. Pass new partition size in the parameters. For example 16Gb.
  
    resize2fs /dev/sda1 16G 

Use the `dumpe2fs -h /dev/sda1` command to find out the real size of the partition. The `-h` option makes `dumpe2fs` show super block info without a lot other unnecessary details. From the output, you need the **block count **count and **block size**.


## X11