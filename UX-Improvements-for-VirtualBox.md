## Enabling clipboard b/w host and guest

* In virtual box, Devices>Insert Guest Additions CD Image.
* Under virtual box, Settings>General>Advanced, enable Shared Clipboard. 
* If you run into issues with permissions, go to /etc/fstab and change `/dev/sr0    /media/cdrom0    udf,iso9660    user,noauto         0    0` to `/dev/sr0    /media/cdrom0    udf,iso9660    user,noauto,exec    0    0`. You may need sudo to do this.
