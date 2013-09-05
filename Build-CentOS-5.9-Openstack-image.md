==Create and block file with 1GB size==
<pre>
mkdir ~/centos-image
dd if=/dev/zero of=~/centos-image/centos.img bs=1024 count=1048576
mkfs.ext3 ~/centos-image/centos.img
</pre>

==Initialize the rpm database==
<pre>
mkdir /mnt/centos-image
mount -o loop ~/centos-image/centos.img /mnt/centos-image
mkdir -p /mnt/centos-image/var/lib/rpm
rpm --rebuilddb --root=/mnt/centos-image
rpm -i --root=/mnt/centos-image --nodeps http://mirrors.arsc.edu/centos/6/os/x86_64/Packages/centos-release-6-3.el6.centos.9.x86_64.rpm
</pre>

==Install the OS==
<pre>
yum --installroot=/mnt/centos-image install -y rpm-build yum initscripts kernel passwd dhclient openssh-clients openssh-server
</pre>
If you have a problem with RPM keys.
<pre>
wget http://mirror.centos.org/centos/RPM-GPG-KEY-CentOS-6
rpm --root=/mnt/centos-image --import http://mirror.centos.org/centos/RPM-GPG-KEY-CentOS-6
</pre>
==Configuring the OS==
===Post install configuration===

<li>/mnt/centos-image/etc/fstab</li>
<pre>
/dev/vda                /        ext3   defaults                                0       0
/dev/vdb                /mnt     auto   defaults,nobootwait,comment=cloudconfig 0       2
</pre>

<li>/mnt/centos-image/etc/sysconfig/network</li>
<pre>
NETWORKING=yes
HOSTNAME=vm
NOZEROCONF=yes
PEERDNS=no
PEERNTP=no
PEERNIS=no
</pre>

<li>/mnt/centos-image/etc/sysconfig/network-scripts/ifcfg-eth0</li>
<pre>
DEVICE="eth0"
BOOTPROTO="dhcp"
IPV6INIT="yes"
MTU="1500"
NM_CONTROLLED="yes"
ONBOOT="yes"
TYPE="Ethernet"
</pre>

==Prepare the images for upload==
===Change the root password and create an initram with virtio drivers===
<pre>
chroot /mnt/centos-image/
passwd
mkinitrd --with virtio_pci --with virtio_ring --with virtio_blk --with virtio_net --with virtio_balloon --with virtio -f /boot/initramfs-$(ls /lib/modules/).img $(ls /lib/modules/)
exit
</pre>

===Copy the kernel and initram to image directory===
<pre>
cp /mnt/centos-image/boot/initramfs-$(ls /mnt/centos-image/lib/modules/).img ~/centos-image/
cp /mnt/centos-image/boot/vmlinuz* ~/centos-image/
umount /mnt/centos-image
</pre>

===Use the glance command to send the kernel and initram to the glance server===
<pre>
glance add name="centos-kernel" is_public=true container_format=aki disk_format=aki < ~/centos-image/vmlinuz*
glance add name="centos-ramdisk" is_public=true container_format=ari disk_format=ari < ~/centos-image/initramfs-$(uname -r).img
</pre>

===Get the kernel and initram id with the follow command===
<pre>
glance index
</pre>

===Upload the OS image relating the kenrel id and ramdisk id like follow===
<pre>
glance add name="centos.img" is_public=true container_format=ami disk_format=ami kernel_id=XXX ramdisk_id=XXX <  ~/centos-image/centos.img
</pre>

===Now, you have the images stored in the glance server===
<pre>
glance index
</pre>

==References==
http://www.serverschool.com/dedicated-servers/how-to-build-a-chroot-environment-in-centos/<br>
http://wiki.openstack.org/CreatingRHELImages
https://github.com/globocom/references/wiki/Building-a-CentOS-6.2-image-for-openstack
Password issue resolved by looking here.
http://askubuntu.com/questions/91188/authentication-token-manipulation-error