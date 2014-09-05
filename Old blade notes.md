<p>We currently have four blades in operation:</p> <pre>* farmbl01 172.22.0.11
* farmbl02 172.22.0.12
* farmbl03 172.22.0.13
* farmbl04 172.22.0.14
</pre> <p>Some VM's</p> <ul> <li> JV devel 172.22.0.61 </li> </ul> <p>Blade routing hint</p> <pre> 
172.22.0.0/16 dev eth0
</pre> <table id="toc" class="toc" border="0" summary="Contents"><tbody><tr><td><div id="toctitle"><h2>Contents</h2></div> <ul> <li class="toclevel-1"><a href="#SAN"><span class="tocnumber">1</span> <span class="toctext">SAN</span></a> <ul> <li class="toclevel-2"><a href="#RAID_Controllers"><span class="tocnumber">1.1</span> <span class="toctext">RAID Controllers</span></a></li> <li class="toclevel-2"><a href="#Targets"><span class="tocnumber">1.2</span> <span class="toctext">Targets</span></a></li> </ul> </li> <li class="toclevel-1"><a href="#Blade_ILO"><span class="tocnumber">2</span> <span class="toctext">Blade ILO</span></a></li> <li class="toclevel-1"><a href="#Blade_Installation"><span class="tocnumber">3</span> <span class="toctext">Blade Installation</span></a></li> <li class="toclevel-1"><a href="#Partitions"><span class="tocnumber">4</span> <span class="toctext">Partitions</span></a></li> <li class="toclevel-1"><a href="#Network_Interfaces"><span class="tocnumber">5</span> <span class="toctext">Network Interfaces</span></a></li> <li class="toclevel-1"><a href="#Routing"><span class="tocnumber">6</span> <span class="toctext">Routing</span></a></li> <li class="toclevel-1"><a href="#Heartbeat"><span class="tocnumber">7</span> <span class="toctext">Heartbeat</span></a></li> <li class="toclevel-1"><a href="#Squid"><span class="tocnumber">8</span> <span class="toctext">Squid</span></a></li> <li class="toclevel-1"><a href="#HAProxy"><span class="tocnumber">9</span> <span class="toctext">HAProxy</span></a></li> <li class="toclevel-1"><a href="#Memcache"><span class="tocnumber">10</span> <span class="toctext">Memcache</span></a></li> <li class="toclevel-1"><a href="#mySQL"><span class="tocnumber">11</span> <span class="toctext">mySQL</span></a></li> <li class="toclevel-1"><a href="#iscsi"><span class="tocnumber">12</span> <span class="toctext">iscsi</span></a></li> <li class="toclevel-1"><a href="#VM_creation_on_Sift_Media_San"><span class="tocnumber">13</span> <span class="toctext">VM creation on Sift Media San</span></a> <ul> <li class="toclevel-2"><a href="#Create_a_new_volume_for_the_virtual_machine"><span class="tocnumber">13.1</span> <span class="toctext">Create a new volume for the virtual machine</span></a></li> </ul> </li> <li class="toclevel-1"><a href="#multipathd"><span class="tocnumber">14</span> <span class="toctext">multipathd</span></a></li> </ul></td></tr></tbody></table> <p><!--  if (window.showTocToggle) { var tocShowText = "show"; var tocHideText = "hide"; showTocToggle(); } // --></p> <div class="editsection" style="float:right;margin-left:5px;">[<a title="Edit section: SAN" href="/index.php?title=SMBlades&amp;action=edit&amp;section=1">edit</a>]</div> <p><a name="SAN"></a></p> <h2>SAN</h2> <p>The SAN can be managed by connecting to <tt><a title="https://172.18.7.181" class="external free" href="https://172.18.7.181" rel="nofollow">https://172.18.7.181</a></tt> using domain password. The panel allows you to manage both physical and virtual volumes that make up the SAN.</p> <div class="editsection" style="float:right;margin-left:5px;">[<a title="Edit section: RAID Controllers" href="/index.php?title=SMBlades&amp;action=edit&amp;section=2">edit</a>]</div> <p><a name="RAID_Controllers"></a></p> <h3>RAID Controllers</h3> <p>There are 2 raid controllers A and B for redundancy on the SAN device.</p> <div class="editsection" style="float:right;margin-left:5px;">[<a title="Edit section: Targets" href="/index.php?title=SMBlades&amp;action=edit&amp;section=3">edit</a>]</div> <p><a name="Targets"></a></p> <h3>Targets</h3> <p>The current SAN network is the default <tt>10.0.0.0/255.255.255.0</tt>.</p> <pre>* 10.0.0.63
* 10.0.0.64
* 10.0.0.65
* 10.0.0.66
</pre> <p>You can see the network settings under</p> <pre>Manage - General Config - host port configuration
</pre> <div class="editsection" style="float:right;margin-left:5px;">[<a title="Edit section: Blade ILO" href="/index.php?title=SMBlades&amp;action=edit&amp;section=4">edit</a>]</div> <p><a name="Blade_ILO"></a></p> <h2>Blade ILO</h2> <pre>* <a title="http://172.18.7.190" class="external free" href="http://172.18.7.190" rel="nofollow">http://172.18.7.190</a> 
</pre> <p>The blade comes with ILOs to manage all aspects of the blade center. The main ILO for the enclosure connects seamlessly with each blade. This allows for managing the blade assets (DVD media) and networking by access to the switch modules installed in the enclosure.</p> <div class="editsection" style="float:right;margin-left:5px;">[<a title="Edit section: Blade Installation" href="/index.php?title=SMBlades&amp;action=edit&amp;section=5">edit</a>]</div> <p><a name="Blade_Installation"></a></p> <h2>Blade Installation</h2> <p>Until we have a PXE permanently in place, a basic kickstart should show the basics required.</p> <pre> 
network --device eth0 
--bootproto static 
--ip 172.22.0.14 
--netmask 255.255.0.0 
--gateway 172.22.0.1
--hostname farmbl99.farm.siftmedia.co.uk
...
bootloader --location=mbr --driveorder=cciss/c0d0
...
%packages
@editors
@text-internet
@dialup
@core
@base
device-mapper-multipath
heartbeat
bridge-utils
iscsi-initiator-utils
</pre> <div class="editsection" style="float:right;margin-left:5px;">[<a title="Edit section: Partitions" href="/index.php?title=SMBlades&amp;action=edit&amp;section=6">edit</a>]</div> <p><a name="Partitions"></a></p> <h2>Partitions</h2> <pre> 
part / --fstype ext3 --size=1024 --asprimary
part /var --fstype ext3 --size=6144
part /usr --fstype ext3 --size=6144
part swap --size=2048
part swap --size=2048
</pre> <div class="editsection" style="float:right;margin-left:5px;">[<a title="Edit section: Network Interfaces" href="/index.php?title=SMBlades&amp;action=edit&amp;section=7">edit</a>]</div> <p><a name="Network_Interfaces"></a></p> <h2>Network Interfaces</h2> <pre> 
DEVICE=br0
BOOTPROTO=none
IPADDR=172.22.0.14
NETMASK=255.255.0.0
GATEWAY=172.22.0.254
ONBOOT=yes
NO_ALIASROUTING=yes
TYPE=bridge
 
DEVICE=eth0
BOOTPROTO=static
BROADCAST=10.0.0.255
IPADDR=10.0.0.14
NETMASK=255.255.255.0
NETWORK=10.0.0.0
ONBOOT=yes
TYPE=Ethernet
HWADDR=00:23:7d:a1:4c:2c
 
DEVICE=eth1
HWADDR=00:23:7D:A1:8C:2A
IPADDR=172.21.1.4
NETMASK=255.255.255.0
NETWORK=172.21.1.0
BROADCAST=172.21.1.255
ONBOOT=yes
BOOTPROTO=none
TYPE=Ethernet
 
DEVICE=eth2
HWADDR=00:23:7D:38:81:E0
ONBOOT=yes
BOOTPROTO=none
TYPE=Ethernet
NETWORK=10.0.10.0
NETMASK=255.255.255.0
IPADDR=10.0.10.14
BROADCAST=10.0.10.255
 
DEVICE=eth3
HWADDR=00:23:7D:38:81:E1
ONBOOT=no
BOOTPROTO=none
TYPE=Ethernet
DEVICE=eth4
HWADDR=00:23:7D:38:81:E2
ONBOOT=yes
BOOTPROTO=none
BRIDGE=br0
 
DEVICE=eth5
HWADDR=00:23:7D:38:81:E3
ONBOOT=no
BOOTPROTO=dhcp
TYPE=Ethernet
</pre> <div class="editsection" style="float:right;margin-left:5px;">[<a title="Edit section: Routing" href="/index.php?title=SMBlades&amp;action=edit&amp;section=8">edit</a>]</div> <p><a name="Routing"></a></p> <h2>Routing</h2> <pre> 
10.0.0.0/24 dev eth0  proto kernel  scope link  src 10.0.0.14 
10.0.10.0/24 dev eth2  proto kernel  scope link  src 10.0.10.14 
172.21.1.0/24 dev eth1  proto kernel  scope link  src 172.21.1.4 
192.168.122.0/24 dev virbr0  proto kernel  scope link  src 192.168.122.1 
169.254.0.0/16 dev eth2  scope link 
172.22.0.0/16 dev br0  proto kernel  scope link  src 172.22.0.14 
172.20.0.0/16 via 172.22.0.254 dev br0 
172.16.0.0/12 via 172.22.0.1 dev br0 
default via 172.22.0.254 dev br0 
</pre> <div class="editsection" style="float:right;margin-left:5px;">[<a title="Edit section: Heartbeat" href="/index.php?title=SMBlades&amp;action=edit&amp;section=9">edit</a>]</div> <p><a name="Heartbeat"></a></p> <h2>Heartbeat</h2> <p>Configuration at <tt>/etc/ha.d/ha.cf</tt></p> <div class="editsection" style="float:right;margin-left:5px;">[<a title="Edit section: Squid" href="/index.php?title=SMBlades&amp;action=edit&amp;section=10">edit</a>]</div> <p><a name="Squid"></a></p> <h2>Squid</h2> <div class="editsection" style="float:right;margin-left:5px;">[<a title="Edit section: HAProxy" href="/index.php?title=SMBlades&amp;action=edit&amp;section=11">edit</a>]</div> <p><a name="HAProxy"></a></p> <h2>HAProxy</h2> <div class="editsection" style="float:right;margin-left:5px;">[<a title="Edit section: Memcache" href="/index.php?title=SMBlades&amp;action=edit&amp;section=12">edit</a>]</div> <p><a name="Memcache"></a></p> <h2>Memcache</h2> <div class="editsection" style="float:right;margin-left:5px;">[<a title="Edit section: mySQL" href="/index.php?title=SMBlades&amp;action=edit&amp;section=13">edit</a>]</div> <p><a name="mySQL"></a></p> <h2>mySQL</h2> <div class="editsection" style="float:right;margin-left:5px;">[<a title="Edit section: iscsi" href="/index.php?title=SMBlades&amp;action=edit&amp;section=14">edit</a>]</div> <p><a name="iscsi"></a></p> <h2>iscsi</h2> <pre>/etc/iscsi/iscsid.conf
</pre> <pre>service iscsi start
</pre> <pre>iscsiadm -m discovery -t sendtargets -p 10.0.0.63
iscsiadm -m discovery -t sendtargets -p 10.0.0.64
iscsiadm -m discovery -t sendtargets -p 10.0.0.65
iscsiadm -m discovery -t sendtargets -p 10.0.0.66
</pre> <pre>service iscsi restart
</pre> <pre>fdisk -l
</pre> <div class="editsection" style="float:right;margin-left:5px;">[<a title="Edit section: VM creation on Sift Media San" href="/index.php?title=SMBlades&amp;action=edit&amp;section=15">edit</a>]</div> <p><a name="VM_creation_on_Sift_Media_San"></a></p> <h2>VM creation on Sift Media San</h2> <div class="editsection" style="float:right;margin-left:5px;">[<a title="Edit section: Create a new volume for the virtual machine" href="/index.php?title=SMBlades&amp;action=edit&amp;section=16">edit</a>]</div> <p><a name="Create_a_new_volume_for_the_virtual_machine"></a></p> <h3>Create a new volume for the virtual machine</h3> <p>Currently each new virtual machine is being assigned 16 GB of space.</p> <p>Reference documentation for SAN  <a title="http://bizsupport2.austin.hp.com/bc/docs/support/SupportManual/c01755995/c01755995.pdf" class="external text" href="http://bizsupport2.austin.hp.com/bc/docs/support/SupportManual/c01755995/c01755995.pdf" rel="nofollow">SAN cli</a></p> <p>Log into the SAN console.</p> <pre>telnet 172.18.7.181 or 180
 
</pre> <p>To list current volumes and status at console line</p> <pre># show volumes
</pre> <p>To list physical partitions of native disks on SAN</p> <pre># show vdisks
</pre> <p>To show physical disk status</p> <pre># show disks
</pre> <p>To show the overall enclosure status run the following.</p> <pre># show enclosure-status
</pre> <p>Sometimes it is worth restarting the controllers which often fail.</p> <pre># restart mc (a|b)
</pre> <p>You can restart both at the same time with</p> <pre># restart mc
</pre> <p><br /> To create a new volume of 16GB on the Webserver vdisk "0-1.22" is mc 0 and 1 with a lun id of 22.</p> <pre># create volume vdisk Webservers size 16GB mapping 0-1.22 farmvm22
</pre> <p>To delete a volume [ be careful ]</p> <pre># delete volume farmvm22
</pre> <p>Exit the SAN your work is done.</p> <p>Once you have created your new volumes on the SAN you must scan the SAN from the client servers to load the new lun identifiers</p> <pre># iscsiadm -m session -R
</pre> <p>You must run this on all blades in the cluster.</p> <p>Run the multipath command to see the new volumes listed</p> <pre># multipath -ll | grep mpath
mpath14 (3600c0ff000d77531ff35b04c01000000) dm-92 HP,MSA2012i
mpath13 (3600c0ff000d77531f535b04c01000000) dm-91 HP,MSA2012i
mpath12 (3600c0ff000d77531e735b04c01000000) dm-90 HP,MSA2012i
mpath11 (3600c0ff000d775318d35b04c01000000) dm-89 HP,MSA2012i
</pre> <p>On officest01 /data/siftmedia/blade-configs/etc edit the multipath.conf config file.</p> <p>Add a new entry for each id giving it the name of your vm. Example</p> <pre>multipath {
       wwid                    3600c0ff000d775318d35b04c01000000
       alias                   "farmvm27"
       path_grouping_policy    multibus
       path_checker            tur
       path_selector           "round-robin 0"
}
</pre> <p><br /> Sync your new changes down to all 4 blades.</p> <pre>./sync-to-blades sync all
</pre> <p>On each blade you need to restart multipathd</p> <pre>service multipathd restart
</pre> <p>Run the multipath query again and you will see the new named volumes. It is essential to name the volumes meaningfully because new volumes are added to /dev/mapper/ which your xen vm configs will have to relate to.</p> <p>Now to create the partition struct for your new server.</p> <pre>echo -e -n "n\np\n1\n\n521\nn\np\n2\n\n652\nn\np\n3\n\n\nt\n2\n82\nw\nq\n" | fdisk /dev/mapper/farmvm28</pre> <p>Get the partitions loaded into system mapper.</p><p>partprobe /dev/mapper/farmvm28</p><p>will produce you partitions as created in /dev/mapper/farmvm28p1 farmvm28p2 farmvm28p3 etc</p><p>set up journal natively on blade before vm mounts the partitions.</p><p>mkfs.ext3 /dev/mapper/farmvm28p3</p><p>If creating new volumes on SAN</p> <pre>fdisk /dev/sdd
mke2fs -j -m 0 -o dir_index /dev/sdd1
</pre> <div class="editsection" style="float:right;margin-left:5px;">[<a title="Edit section: multipathd" href="/index.php?title=SMBlades&amp;action=edit&amp;section=17">edit</a>]</div> <p><a name="multipathd"></a></p> <h2>multipathd</h2> <pre>* /etc/multipath.conf
</pre> <p>Multipath is a way of assigning paths to physical LUNs on the san storage system. This way the storage paths are ALWAYS consistent when a system is restarted or joined to the SAN. This is especially useful for XEN and virtualisation and migration of virtual machines across physical servers. Everything must be consistent across all physical servers when attempting migration.</p> <p>Multipathd is also used to pair together the 2 raid controllers for resilience – and ease management as each raid card publishes its own volume assigned letter ie /dev/sdc /dev/sdd one and the same.</p> <p>Make sure the following RPMs are installed</p> <pre> 
# rpm –qa | grep device-mapper
device-mapper-1.02.24-1.el5
device-mapper-multipath-0.4.7-17.el5
device-mapper-1.02.24-1.el5
device-mapper-event-1.02.24-1.el5
</pre>

<h2>attaching a hard drive without reboot</h2>
attach the disk to Dom0

The command "xm block-attach" is used to hot plug a disk to a DomU.

Command Syntax: xm block-attach [BackDomain]
Example command:
<pre>
xm block-attach farmvm12-cpd tap:aio:/var/lib/xen/images/SLES10/disk0 xvdb w

xm block-attach farmvm12-cpd tap:aio:/data/images/farmvm12-disk2 sdb w

NOT 0 </pre>

The backdev is the device/file that will be attached to the domain. You can use "file:" "tap:aio","phy:" and others that Xen supports. It would be recommended to use the backend device specified in the configuration for the Xen DomU.

The frontdev device is where what the device will be presented to the domain as. In our example, we used "xvda", which is the first device. When attaching, you can see what devices are attached. This can be done using the "xm block-list 0" command.

<h3>mount and chroot</h3>

Once the disk has been attached, you may mount disk and follow normal rescue procedures.
Discover the attached disk
<pre>fdisk -l /dev/xvda</pre>
Mount the root file system. In this TID, the root file system is on the second partition of /dev/xvda
<pre>mount /dev/xvda2 /mnt</pre>
Check to make sure that the file system mount on /mnt is the one that you want
Mount any other needed file system under mount. Typical examples are /var and /home
<pre>mount /dev/xvda3 /mnt/home</pre>
"chroot" is a command that changes the root for the current shell to the specific directory. This is useful because all commands run under a chrooted environment see the chrooted directory as root.
<pre>chroot /mnt</pre>
After you are done, exit the chrooted environment
exit
cleanup
<h3>Unmount partitions on the disk</h3>
If you are using LVM or EVMS in Dom0 you may have to remove the device mapper mappings
<pre>kpartx -d /dev/xvda</pre>
Detach the disk from Dom0
<pre>xm block-detach 0 xvda</pre>
</pre> <!-- Saved in parser cache with key siftwikidb:pcache:idhash:3542-0!1!0!!en!2 and timestamp 20110223120942 --> <div class="printfooter">Retrieved from "<a href="http://wiki.uk.sift.com/index.php/SMBlades">http://wiki.uk.sift.com/index.php/SMBlades</a>"</div> <div id="catlinks"><p class="catlinks"><a title="Special:Categories" href="/index.php?title=Special:Categories&amp;article=SMBlades">Category</a>: <span><a title="Category:Operations" class="new" href="/index.php?title=Category:Operations&amp;action=edit">Operations</a></span></p></div>