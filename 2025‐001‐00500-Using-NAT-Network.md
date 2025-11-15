<p>
<b>Assignment 5</b>: คำแนะนำในการทำ Assignment
<p>
<ol>
  <li><a href="https://github.com/kasidit/runQemu/wiki/2025%E2%80%90001%E2%80%9000090-Create-a-VM-on-Openstack">รัน OpenStack VM</a></li>
  <li><a href="https://github.com/kasidit/runQemu/wiki/2025%E2%80%90001%E2%80%9000200-Install-QEMU%E2%80%90KVM">ติดตั้ง qemu</a></li>
  <li><a href="https://github.com/kasidit/runQemu/wiki/2025%E2%80%90001%E2%80%9000300-Create-an-image-with-qemu%E2%80%90img">สร้าง storage อิมเมจ</a></li>
  <li><a href="https://github.com/kasidit/runQemu/wiki/2025%E2%80%90001%E2%80%9000400-Install-Guest-OS">ติดตั้ง Guest OS</a></li>
  <li><a href="https://github.com/kasidit/runQemu/wiki/2025%E2%80%90001%E2%80%9000500-Using-NAT-Network">ใช้ NAT network</a></li>
  <li><a href="https://github.com/kasidit/runQemu/wiki/2025%E2%80%90001%E2%80%9000600-Create-and-use-qcow2-overlay-image">สร้าง Overlay Image</a></li>
  <li><a href="https://github.com/kasidit/runQemu/wiki/2025%E2%80%90001%E2%80%9000700-Setting-up-Linux-Bridge">ติดตั้ง Linux Bridge</a></li>
  <li><a href="https://github.com/kasidit/runQemu/wiki/2025%E2%80%90001%E2%80%9000800-Run-VM-using-cloud%E2%80%90init">ใช้ cloud-init</a></li>
</ol>

# การประมวลผลวีเอ็มและใช้ระบบเครือข่ายแบบ NAT เฉพาะเครื่อง
<p>
ในการประมวลผลวีเอ็ม ผู้อ่านต้องสร้างสคริปต์ไฟล์ใหม่ชื่อ runQemu-on-base-qcow2-img.sh ซึ่งมีเนื้อหาส่วนใหญ่เหมือนกับไฟล์ runQemu-on-base-qcow2-img-cdrom.sh แต่แตกต่างจากไฟล์แรกคือ 
<ol>
<li>ทางเลือก "-boot c" หมายถึงบูทวีเอ็มจากฮาร์ดดิสค์อิมเมจ (แทนที่จะเป็น "boot d" ซึ่งหมายถึงบูทจาก cdrom) 
<li>ในพารามีเตอร์ "-netdev user..." สตริง "hostfwd=tcp::11022-:22" หมายถึงการกำหนดค่า port forwarding เพื่อแมปพอร์ต 11022 ของเครื่อง 10.100.20.151 เข้ากับพอร์ต 22 ของเครื่องวีเอ็ม ทำให้ผู้อ่านสามารถล็อกอินทางไกลเข้าสู่เครื่องวีเอ็มโดยล็อกอินด้วย ssh protocol ไปยังเครื่อง 10.100.20.151 ที่พอร์ต 11022 
<li>ในพารามีเตอร์ "-netdev user..." สตริง "hostfwd=tcp::11080-:80" คือการทำ port forwarding เพื่อแมปพอร์ต 11080 ของเครื่อง 10.100.20.151 เข้ากับพอร์ต 80 ของเครื่องวีเอ็ม ดังนั้นผู้อ่านสามารถติดตั้งเว็บเซิร์ฟเวอร์โปรแกรม เช่น apache2 หรือ nginx บนวีเอ็มและเข้าถึงเว็บเพจในวีเอ็มได้ที่ URL http://10.100.20.151:11080
</ol>
<p>
<pre>
$ cd $HOME/script
$ cp runQemu-on-base-qcow2-img-cdrom.sh runQemu-on-base-qcow2-img.sh
$ nano runQemu-on-base-qcow2-img.sh
$ cat runQemu-on-base-qcow2-img.sh
#!/bin/bash
numsmp="2"
memsize="2G"
imgloc=${HOME}/images
isoloc=${HOME}/images
imgfile="ubuntu2404qcow2.img"
exeloc="/usr/bin"
#
sudo -b ${exeloc}/qemu-system-x86_64 \
     -enable-kvm -smp ${numsmp} \
     -m ${memsize} \
     -drive file=${imgloc}/${imgfile},format=qcow2 \
     -boot c \
     -vnc: 95 \
     -netdev user,id=mynet0,hostfwd=tcp::11022-:22,hostfwd=tcp::11080-:80 \
     -device virtio-net-pci,netdev=mynet0 
$
</pre>
<p>
หลังจากนั้นให้ ผู้อ่านสามารถประมวลผล คิวอีมู ด้วยคำสั่ง
<p>
<pre>
$ ./runQemu-on-base-qcow2-img.sh
</pre>
<p>
หลังจากรันวีเอ็ม ผู้อ่านสามารถล็อกอินเข้าใช้งานวีเอ็มได้ด้วยโปรแกรมวีเอ็ซีไคลเอ้นท์ หรือโปรแกรม ssh ในกรณีที่ผู้อ่านจะล้อกอินทางไกลด้วยโปรแกรม ssh ผู้อ่านสามารถใช้คำสั่งข้างล่างจากเครื่องโอส 10.100.20.151 <b>หมายเหตุ:</b> จากการติดตั้งก่อนหน้าวีเอ็มเครื่องนี้มีบัญชีผู้ใช้ชื่อ openstack และชื่อเครื่องคือ openstack 
<p>
ในอันดับถัดไป ในกรณีที่ผู้อ่านต้องการเปลี่ยนชื่อวีเอ็ม (ถ้าไม่ต้องการเปลี่ยนชื่อผู้อ่านสามารถข้ามขั้นตอนนี้ไปได้) ผู้อ่านจะล็อกอินเข้าสู่เครื่องวีเอ็มจากเครื่องโฮสคอมพิวเตอร์ และใช้คำสั่งต่อไปนี้เพื่อเปลี่ยน hostname ของเครื่องจากชื่อ "openstack" ให้เป็น "vm"
<p>
<pre>
$ ssh openstack@localhost -p 11022
...
openstack$ 
openstack$ sudo nano /etc/hosts
...
ให้เปลี่ยนชื่อวีเอ็มจาก openstack ให้เป็น "vm" ในไฟล์นี้ แล้ว save ไฟล์
...
openstack$ cat /etc/hosts
127.0.0.1 localhost
127.0.1.1 vm
... ตัด ...
ff00::0 ip6-mcastprefix
ff02::1 ip6-allnodes
ff02::2 ip6-allrouters
openstack$
openstack$ sudo nano /etc/hostname
...
ให้เปลี่ยนชื่อวีเอ็มจาก openstack ให้เป็น "vm" ในไฟล์นี้ แล้ว save ไฟล์
...
openstack$ cat /etc/hostname
vm
openstack$ sudo reboot
Connection to localhost closed by remote host.
Connection to localhost closed.
$ 
</pre>
<p>
หลังจากนั้น เมื่อเครื่องรีบูทเสร็จแล้วและผู้อ่านล็อกอินอีกครั้งหนึ่ง ผู้อ่านจะพบว่าชื่อเครื่องของวีเอ็มเปลี่ยนเป็น "vm"
<p>
สำหรับการเชื่อมต่อวีเอ็มกับระบบเครือข่าย โปรแกรม qemu-system-x86_64 จะอ่านพารามีเตอร์ "-net nic -net user,hostfwd=tcp::11022-:22" ซึ่งเป็น
ค่าพารามีเตอร์ที่กำหนดให้วีเอ็มเชื่อมต่อเข้ากับระบบเครือข่ายด้วยโปรโตคอล SLIRP และจะมีการแมปพอร์ต 11022 ของเครื่องโฮสคอมพิวเตอร์เข้ากับพอร์ต 22 ของเครื่องวีเอ็ม 
<p>
<p>
<table><tr><td>
<img hight=350 width=525 src="https://github.com/kasidit/runQemu/blob/master/documents/qemuNATnetwork2.png"> <br>
</td></tr><tr><td>
ภาพที่ 1
</td></tr></table>
<p>
ภาพที่ 1 แสดงการเชื่อมต่อของวีเอ็มกับโฮสต์คอมพิวเตอร์ ด้วย Slirp protocol ซึ่งจะสร้างระบบเครือข่ายที่มีแต่เครื่องวีเอ็มและเครื่องโฮสต์เป็นสมาชิกเท่านั้น โดยที่ระบบเครือข่ายนี้มีค่าซับเน็ต (subnet) คือวง 10.0.2.0 ซึ่งเครื่องโฮสต์จะมีค่าไอพีคือ 10.0.2.2 และวีเอ็มจะมีค่าไอพีแอดเดรสคือ 10.0.2.15 ซับเน็ต 10.0.2.0 นี้เป็น subnet ที่ถูกสร้างขึ้นภายใต้ลินุกซ์เน็ตเวิร์คเนมสแปซ (Network Namespace) เฉพาะสำหรับวีเอ็มแต่ละเครื่องโดยที่ภายในเนมสแปซ คิวอีมูจะกำหนดให้เครื่องโฮสต์เป็นเร้าเตอร์เกตเวย์ที่ใช้กระบวนการแปลงค่าไอพีแอดเดรส (Network Address Translation) (NAT) สำหรับส่งต่อข้อมูลระหว่างวีเอ็มกับระบบเครือข่ายภายนอก ในกรณีที่ผู้อ่านรันวีเอ็มมากกว่าหนึ่งวีเอ็มพร้อมกัน แต่ละวีเอ็มจะได้รับค่าไอพีเหมือนกัน (10.0.2.15) แต่จะไม่รบกวนกัน เนื่องจาก QEMU hypervisor ของแต่ละวีเอ็มจะสร้างระบบเครือข่ายภายในให้แต่ละวีเอ็ม
<p>
ภายใต้ระบบเครือข่ายแบบ NAT ของ Slirp protocol ไคลเอ้นท์โปรแกรมภายในวีเอ็มสามารถสร้างช่องทางการสื่อสารด้วยทีซีพีโปรโตคอลกับเซิร์ฟเวอร์โปรแกรมที่รันอยู่บนเซิร์ฟเวอร์คอมพิวเตอร์ในระบบเครือข่ายภายนอกได้ แต่ไคลเอ้นท์โปรแกรมจากคอมพิวเตอร์ในระบบเครือข่ายภายนอกจะไม่สามารถสร้างช่องทางการสื่อสารเพื่อส่งข้อมูลมายังเซิร์ฟเวอร์โปรแกรมที่รันอยู่ในวีเอ็มได้
<p>
คิวอีมูสนับสนุนการส่งต่อ (forward) แพคเกตของทีซีพีโปรโตคอลจากพอร์ต X บนเครื่องโฮสคอมพิวเตอร์ ไปยังพอร์ต Y บนเครื่องวีเอ็มได้ วีธีการนี้ทำให้ทีซีพีไคลเอ้นท์โปรแกรมบนเครื่องคอมพิวเตอร์ในระบบเครือข่ายสามารถสร้างช่องทางการสื่อสารด้วยทีซีพีโปรโตคอลกับเซิร์ฟเวอร์โปรแกรมที่รันอยู่บนเครื่องวีเอ็ม โดยสร้างช่องทางการสื่อสารกับพอร์ต X ของเครื่องโฮสคอมพิวเตอร์แทนได้ ในสคริปต์ตัวอย่าง เมื่อผู้อ่านกำหนดค่าพารามีเตอร์ "-net nic -net user,hostfwd=tcp::11022-:22" คิวอีมูจะส่งต่อทีซีพีแพคเกตที่ส่งมาที่พอร์ต 11022 ของเครื่องโฮสคอมพิวเตอร์ไปยังพอร์ต 22 ของวีเอ็ม 
<p>
ผู้อ่านสามารถตรวจสอบสถานะของระบบเครือข่ายภายในวีเอ็มได้สองวิธี 
<ol>
<li>ผู้อ่านใช้โปรแกรม VNC client ล็อกอินเข้าใช้งานวีเอ็มที่สร้างขึ้นแล้วออกคำสั่ง ifconfig เพื่อดูสถานะของระบบเครือข่าย 
<li>ผู้อ่านใช้โปรแกรม ssh ล็อกอินเข้าสู่วีเอ็มผ่านพอร์ต 11022 ของเครื่องโฮส (10.100.20.151) 
<p>
<pre>
On host: 
$ ssh openstack@localhost -p 11022
...
On vm:
vm$ $ ip address
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
...
2: ens3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether 52:54:00:12:34:56 brd ff:ff:ff:ff:ff:ff
    inet <b>10.0.2.15/24</b> brd 10.0.2.255 scope global dynamic ens3
       valid_lft 40146sec preferred_lft 40146sec
...
vm$
</pre>
</ol>
ก่อนที่จะศึกษาหัวข้อถัดไป ให้ผู้อ่านปิดวีเอ็ม โดยที่ผู้อ่านอาจใช้คำสั่งดังนี้
<p>
<pre>
On vm: 
vm$ sudo poweroff
</pre>