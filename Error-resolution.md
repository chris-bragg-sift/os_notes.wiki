===GlusterFS shared space for vm instances===

Check /var/log/libvirt/libvirtd.log

if there is an error like this...

 2013-09-24 08:53:57.005+0000: 4892: error : qemuProcessReadLogOutput:1474 : internal error Process exited  while reading console log output: chardev: opening backend "file" failed
 2013-09-24 08:53:57.006+0000: 4892: error : virNWFilterDHCPSnoopEnd:2131 : internal error ifname "vnet0" not in key map
 2013-09-24 08:53:57.019+0000: 4892: error : virNetDevGetIndex:653 : Unable to get index for interface vnet0: No such device
 2013-09-24 08:57:34.820+0000: 4894: warning : x86Decode:1338 : Preferred CPU model kvm32 not allowed by hypervisor; closest s

It is the fact SELINUX is enabled. ! disable selinux 

 /etc/selinux/config  
to disabled
 setenforce 0

===Keystone error missing default Member role ===
You just need to create the role if there is an error in apache log.
You can create a demo user as well and assign it to the demo project.
<pre>keystone role-create --name=Member</pre>
Then you can query the keystone db and create a demo user in the demo tenant.
<pre>
keystone role-list
+----------------------------------+----------+
|                id                |   name   |
+----------------------------------+----------+
| 9fe2ff9ee4384b1894a90878d3e92bab | _member_ |
| 0071e346a66e4ba796e849f8b3a147c1 |  admin   |
| cd7debdf447943d9910f3beda2f41dc6 |  member  |
+----------------------------------+----------+

keystone tenant-list
+----------------------------------+-------------+---------+
|                id                |     name    | enabled |
+----------------------------------+-------------+---------+
| 8ac4ea1352da4c2d9aab1d2d0d9caaa5 | SiftDigital |   True  |
| 859f046f10c34897ad56128b15930a1f |    admin    |   True  |
| 25f2f8121a2f4c1e83c14ee67a174d5a |     demo    |   True  |
| 8cbc29e53d8e4651892d6afe6fd53687 |   service   |   True  |
+----------------------------------+-------------+---------+

keystone user-create --name demo --pass "demo" --email ""

keystone user-list
+----------------------------------+--------+---------+-------+
|                id                |  name  | enabled | email |
+----------------------------------+--------+---------+-------+
| d48cd282595d468fa067b7154919dc1b | admin  |   True  |       |
| 5669ba4f0dbc4ef89c482147e2de3d63 | cinder |   True  |       |
| 4670ababa75d4f4c8a001c140d948a8c |  demo  |   True  |       |
| 4a5b12076397413099c70ed764b64b0f |  ec2   |   True  |       |
| a6ae9728ed55437f8815c89557cc85f1 | glance |   True  |       |
| f5a07767b43f48278aa5cf9b85f01a58 |  nova  |   True  |       |
| d5e9ac2e1ac14eb290bc041a0cda9486 | swift  |   True  |       |
+----------------------------------+--------+---------+-------+

keystone user-role-add --user-id 4670ababa75d4f4c8a001c140d948a8c --role-id 607b5fafd7b64b10b52b6ea863383d27 --tenant-id 25f2f8121a2f4c1e83c14ee67a174d5a
</pre>

===Assigning large static networks to flat network===
In order to assign a large network to a flat network using nova.
<pre>nova-manage network create --fixed_range_v4=10.0.0.0/16
                           --bridge_interface=br100
                           --num_networks=1 --label=private
                           --network_size=65536</pre>
BUT
<pre>nova-manage network create --fixed_range_v4=172.25.96.0/20
                           --bridge_interface=br100
                           --num_networks=1 --label=private
                           --network_size=4096 **--multi-host=T**</pre>

Should have assigned the network with multi_host enabled.
<pre>nova network-create test --fixed-range-v4=192.168.0.0/24 
--multi-host=T</pre>

The key to allocation is the --network_size flag.

===Console hangs openstack nova compute stops working===
This can be caused by the order of restarting nova services.
openstack-nova-conductor must always be restart before openstack-nova-compute.
Error log example in nova/compute.log
<pre>
2013-09-25 09:44:32.813 11810 TRACE nova.openstack.common.threadgroup Timeout: Timeout while waiting on RPC response - topic: "conductor", RPC method: "security_group_get_by_instance" info: "<unknown>"
</pre>

===Live migration issues with glusterfs===
Notes here to remind me of the stupid issues with live migration on Havana.



===Formatting drives with 1% of reserved space===

<pre># mkfs.ext3 -m 1/dev/sda1 (replace sda1 with your partition name)</pre>
The above command creates a file system with only 1% of its space reserved for the root user.
2) After creation of file-system:
You can use tune2fs utility to reduce reserved blocks in ext2, ext3 as well as ext4 file-systems. To reduce reserved blocks to 1% use the following command:
 # tune2fs -m 1 /dev/sda1 (replace sda1 with your partition name)

=== Cinder issues after reboot ===
If cinder is not working after reboot you will be unable to start vms with attached drives.

Run the following on the cinder host to see what is going on.

    tgtadm --lld iscsi --mode target --op show

you should see the iscsi mount of each cinder volume as thus.

   Target 1: iqn.2010-10.org.openstack:volume-b4f875de-2cb0-496d-a46c-6ab78d02dce2
    System information:
        Driver: iscsi
        State: ready
    I_T nexus information:
        I_T nexus: 1
            Initiator: iqn.1994-05.com.redhat:cc3137a13f3
            Connection: 0
                IP Address: 172.25.0.14
    LUN information:
        LUN: 0
            Type: controller
            SCSI ID: IET     00010000
            SCSI SN: beaf10
            Size: 0 MB, Block size: 1
            Online: Yes
            Removable media: No
            Prevent removal: No
            Readonly: No
            Backing store type: null
            Backing store path: None
            Backing store flags:
        LUN: 1
            Type: disk
            SCSI ID: IET     00010001
            SCSI SN: beaf11
            Size: 2147 MB, Block size: 512
            Online: Yes
            Removable media: No
            Prevent removal: No
            Readonly: No
            Backing store type: rdwr
            Backing store path: /dev/cinder-volumes/volume-b4f875de-2cb0-496d-a46c-6ab78d02dce2
            Backing store flags:
    Account information:
    ACL information:
        ALL
If there is no backing store path you have a problem probably the lvm didnt is not active.

Check the existing volumes by running 
   lvscan
If they are inactive bring them up.
   vgchange -ay
You will then have to stop tgtd by using kill command then start again.
Cinder should then work after this.

===Fix virtual machine disk issues===
You get a horrible error.
     EXT3-fs error (device dm-0): ext3_readdir: bad entry in directory #5556142: rec_len is smaller than minimal - offset=0, inode=2553887680, rec_len=0, name_len=0

find your guest vm by id from openstack.

You can shutdown vm and mount the disk image locally on the host.
mount the image remove files or fsck.

     guestmount -a disk -m /dev/sda /mnt/tmp


===TOTAL shutdown - loss of backend storage - power cut===

If you need to close the system down - we need to follow these steps.

In the event of iscsi crash and loss of images...
log into server and manually shut down everything in virsh.

   virsh destroy vm

This ensures the vm is completely dead and does not corrupt any system data -
do NOT attempt to run any restart or hard reboot options in OS interface.

Stop all openstack services 

unmount the /var/lib/nova/instances volume

Stop glusterfs on on all nodes

stop iscsi - reboot system.

follow the start up order as follows.

===Upgrading OpenStack===


===Checksum instance boot error===
This is only caused when a glance image file in /var/lib/glance/images
has changed and is an AMI or AKI file which is linked into all
running systems.

This has to be fixed in the glance database image table 
<pre>md5sum diskimage</pre>
for new checksum.

===Reset a vm in ERROR state===
Several options for a vm in error state- once you have established the problem in compute.log

<pre>nova reset-state --active instanceid</pre>
you should then be able to hard reboot the instance
<pre>nova reboot --hard instanceid</pre>

{|
|  Orange    ||   Apple   ||   more
|-
|   Bread    ||   Pie     ||   more
|-
|   Butter   || Ice cream ||  and more
|}