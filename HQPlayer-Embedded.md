插入u盘  
`fdisk -l`
<pre>Disk /dev/sdd: 28.82 GiB, 30943995904 bytes, 60437492 sectors
Disk model: DataTraveler 3.0
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disklabel type: gpt
Disk identifier: 0E0121B2-F340-4E3C-B0C6-DE9FD467B895

Device     Start     End Sectors  Size Type
/dev/sdd1   2048   54047   52000 25.4M Microsoft basic data
/dev/sdd2  55296 4646957 4591662  2.2G Linux filesystem</pre>
`parted -l`  
`mkdir -p /tmp/hqplayer`  
`mount /dev/sdd2 /tmp/hqplayer`  
`cp -av /tmp/hqplayer /mnt/hqplayer`

systemd-nspawn  
<pre>
rm /mnt/hqplayer/etc/resolv.conf
rm /mnt/hqplayer/var/lock
rm /mnt/hqplayer/var/log
rm /mnt/hqplayer/var/tmp
rm /mnt/hqplayer/etc/systemd/system/sockets.target.wants/sshd.socket
</pre>

启动  
`systemd-nspawn -b -D /mnt/hqplayer`  
  
http://192.168.1.9:8088/config  
  
自动启动   
`systemd-nspawn -b -D /mnt/hqplayer`  