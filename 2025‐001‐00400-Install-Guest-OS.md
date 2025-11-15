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

# การติดตั้งเกสท์โอเอสบนฮาร์ดดิสค์เสมือน
<p>
ในขั้นแรก ผู้อ่านต้องดาวน์โหลดไฟล์ iso image ของ ubuntu 24.04 มาจากเก็บใน images ไดเรกทอรี่ 
<p>
ในกรณีที่ใช้ระบบ OpenStack ของสาขา นศ​สามารถ download ได้จาก account localrepo บนเครื่อง 172.31.4.247 โดยใช้ password thammasat123
<pre>
$ cd $HOME/images
$ scp localrepo@172.31.4.247:/home/localrepo/ubuntu-24.04.3-live-server-amd64.iso ubuntu-24.04.3-live-server-amd64.iso
</pre>
หรือจาก 
<pre>
$ cd $HOME/images
$ wget https://releases.ubuntu.com/24.04.3/ubuntu-24.04.3-live-server-amd64.iso
$  
</pre>
<p>

## 1 สร้าง script เพื่อรัน VM
ในอันดับถัดไปผู้อ่านจะต้องสร้างไดเรกทอรี่ใหม่ได้แก่ $HOME/script และใช้ nano หรือ vi สร้างไฟล์ชื่อ runQemu-on-base-qcow2-img-cdrom.sh ในไดเรกทอรี่นั้น 
<p>
<pre>
$ cd $HOME
$ mkdir scripts
$ cd scripts
$ which qemu-system-x86_64
/usr/bin/qemu-system-x86_64
$
</pre>
<p>
ผู้อ่านจะใช้ไฟล์ดังกล่าวเก็บคำสั่งสำหรับรันคิวอีมูเพื่อสร้างเกสท์โอเอส ซึ่งมีเนื้อหาดังนี้
<p>
<pre>
$ nano runQemu-on-base-qcow2-img-cdrom.sh
$ cat runQemu-on-base-qcow2-img-cdrom.sh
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
     -boot d -cdrom ${isoloc}/ubuntu-24.04.3-live-server-amd64.iso \
     -vnc :95 \
     -netdev user,id=mynet0 \
     -device virtio-net-pci,netdev=mynet0 
$
</pre>
<p>
ในการเรียกใช้คิวอีมู ผู้อ่านต้องใช้คำสั่ง which เพื่อเช็คว่าไฟล์ qemu-system-x86_64 ซึ่งเป็น executable ไฟล์ได้รับการติดตั้งอยู่ในไดเรกทอรี่ใด ในกรณีที่ผู้อ่านคอมไพล์คิวอีมูจากซอร์สโค๊ด ไดเรกทอรี่ที่ติดตั้งคิวอีมูอาจไม่ไช่ดีฟ้อลต์ไดเรกทอรี่ 
ในตัวอย่างของสคริปต์ข้างต้นพารามีเตอร์ของคำสั่ง qemu-system-x86_64 มีความหมายดังนี้
<p>
<ol>
<li>"-enable-kvm" : เรียกคิวอีมูใน mode "kvm" คือให้คิวอีมูใช้ kvm driver บน linux เพื่อใช้ Hardware-assisted virtualization supports ของซีพียู ก่อนที่ผู้อ่านจะใช้พารามีเตอร์นี้ได้ ผู้อ่านต้องเช็คว่าเครื่องโฮสต์ที่ใช้มีความสามารถดังกล่าวหรือไม่โดยการคำสั่งเพื่อค้นหาคีย์เวิร์ด “vmx” ข้างล่างสำหรับเครื่องโฮสต์ที่ใช้ซีพียูของบริษัทอินเทลและค้นหาคีย์เวิร์ด “svm” สำหรับเครื่องโฮสต์ที่ใช้ซีพียูของบริษัทเอเอ็มดี ถ้ามีบรรทัดที่มีคำว่า “vmx” หรือ “svm” แสดงขึ้นมาก็หมายความว่ามี Hardware-assisted virtualization แต่ถ้าว่างเปล่าก็แสดงว่าไม่มี 
<pre>
$ sudo grep --color vmx /proc/cpuinfo
… vmx … 
$
</pre>
การใช้พารามีเตอร์นี้ มีเงื่อนไขเพิ่มเติมดังต่อไปนี้
<ul>
<li>ในกรณีที่ผู้อ่านรันคิวอีมูบนวีเอ็ม ผู้อ่านสามารถใช้ -enable-kvm ได้เมื่อเครื่องโฮสต์จริงสนับสนุนการประมวลผลแบบเสมือนหลายชั้น (Nested Virtualization) เท่านั้น
<li>ในกรณีที่ซีพียูไม่มี Hardware-assisted virtualization ผู้อ่านจะต้องไม่ใส่พารามีเตอร์นี้และคิวอีมูจะประมวลผลแบบจำลอง (emulate) การประมวลผลชุดคำสั่งของวีเอ็ม แทนที่จะส่งให้ซีพียูประมวลผลผ่าน /dev/kvm
</ul>
ในกรณีที่ซีพียูไม่มี Hardware-assisted virtualization ผู้อ่านสามารถละการใส่พารามีเตอร์นี้และคิวอีมูจะประมวลผลแบบจำลอง (emulate) การประมวลผลชุดคำสั่งของวีเอ็มแทนที่จะส่งให้ซีพียูประมวลผลโดยตรง 
<li>"-cpu host" : ออกคำสั่งประมวลผลวีเอ็มนี้บน CPU ของเครื่อง host จริง (physical machine) เท่านั้น (ในสคริปต์จะละไว้เพื่อความยืดหยุ่นในการใช้งาน) (หมายเหตุ: ถ้าผู้อ่านรันวีเอ็มภายในวีเอ็ม หรือ Nested VM ขอให้ละ Option นี้)
<li>"-smp 4" : ให้วีเอ็มเครื่องนี้มีซีพียูคอร์เสมือนจำนวน 4 cores (คิวอีมู จะสร้างเทรด (threads) ขึ้น 4 เทรดเพื่อรองรับการประมวลผลของวีเอ็ม)
<li>"-m 4G" : กำหนดให้วีเอ็มมีหน่วยความจำจำลองขนาด 4 GiB
<li>"-drive file=${imgloc}/${imgfile},format=qcow2" : กำหนดให้วีเอ็มใช้ไฟล์ที่ชื่อไฟล์คือค่าตัวแปร ${imgloc}/${imgfile}  ซึ่งในสคริปต์หมายถึงไฟล์ ${HOME}/images/ubuntu2404qcow2.img เป็นฮาร์ดดิสค์อิมเมจเสมือน ผู้ใช้ต้องระบุฟอร์เมตของไฟล์ format=qcow2 หมายถึงไฟล์นี้เป็นดิสค์อิมเมจแบบ qcow2 (ในกรณีที่ผู้อ่านใช้ดิสค์อิมเมจแบบ raw ก็ให้เปลี่ยนเป็น format=raw)
<li>"-boot d" : บูทวีเอ็มโดยอ่านโอเอสอิมเมจจาก cdrom จำลอง
<li>"-cdrom " : ระบุไฟล์ iso ที่ใช้เป็น cdrom จำลอง ถ้าผู้ใช้จะใช้ cdrom drive จริงของเครื่องโฮสต์ ผู้ใช้ต้องระบุชื่อ อุปกรณ์ (device) บนเครื่อง host ของ cdrom นั้น
<li>"-vnc :95" : วีเอ็มนี้จะประมวลผล vnc server ซึ่งจะทำหน้าที่เป็นคอนโซล (console) ให้ผู้ใช้เข้าใช้งานด้วยซอฟต์แวร์ vnc client ที่ vnc port 95 (ซึ่งหมายถึง port จริง 5900+95)
<li>"-netdev user,id=mynet0 -device virtio-net-pci,netdev=mynet0" : กำหนดให้ network interface ที่ 1 ของวีเอ็มใช้ระบบเครือข่ายแบบโปรโตคอล Slirp ซึ่งจะสร้างระบบเครือภายในข่ายแบบ NAT ให้กับเครื่องวีเอ็มนี้เท่านั้น และกำหนดให้วีเอ็มใช้เครื่องโฮสต์เป็นเร้าเตอร์เกตเวย์สำหรับติดต่อกับระบบเครือข่ายภายนอกได้ ขอให้ผู้อ่านสังเกตุว่า qemu-kvm ใช้พารามีเตอร์ "-netdev" และ "-device" ร่วมกันเพื่อเป็นตัวแทนของ NIC ของวีเอ็ม 1 NIC โดยที่ทั้งสองพารามีเตอร์จะต้องมีค่าสตริงไอดีเหมือนกันเท่ากับ "mynet0" ในตัวอย่างนี้
</ol>
<p>
ขอให้ผู้อ่านสังเกตุว่าสคริปต์นี้ออกคำสั่งประมวลผลคำสั่ง qemu-system-x86_64 ด้วย sudo ซึ่งเรากำหนดไว้ตั้งแต่แรกแล้วว่าให้ใช้ได้โดยไม่ต้องป้อน password สาเหตุที่ต้องใช้ sudo สำหรับการประมวลผลของคิวอีมูก็เพราะผู้อ่านเรียกใช้คิวอีมูไฮเปอร์ไวเซอร์ด้วยพารามีเตอร์ --enable-kvm ที่เรียกใช้ เควีเอ็ม (kvm) เคอร์เนิลโมดูลซึ่งต้องใช้สิทธิการเข้าถึงอุปกรณ์ /dev/kvm แบบรูท
<p>
สุดท้ายให้ผู้อ่านเปลี่ยน permission flag ของไฟล์สคริปต์และสั่งให้คิวอีมูประมวลผลด้วยคำสั่งข้างล่าง
<p>
<pre>
$ chmod 755 runQemu-on-base-qcow2-img-cdrom.sh
$ ./runQemu-on-base-qcow2-img-cdrom.sh 
[2] 1728
$
</pre>
<p>
ไม่ต้องกังวลถ้าเห็น warning ต่อไปนี้ คำเตือนเกิดจาก CPU ที่ใช้เก่า แต่ไม่มีปัญหาในการรันโปรแกรม
<pre>
qemu-system-x86_64: warning: host doesn't support requested feature: CPUID.80000001H:ECX.svm [bit 2]
qemu-system-x86_64: warning: host doesn't support requested feature: CPUID.80000001H:ECX.svm [bit 2]
</pre>

## 2 การใช้ vnc console
<p>
ขอให้ผู้อ่าน ติดตั้ง vnc client บนเครื่อง โลคอลคอมพิวเตอร์ (Local computer) ที่ผู้อ่านใช้และกำหนดค่าไอพีแอดเดรส (IP address) ของเครื่องโฮสต์คอมพิวเตอร์ (ในตัวอย่างของเราคือ 10.100.20.151/24) และ vnc port (จากที่กำหนดใน option "-vnc" ในตัวอย่างคือ 95) ดังภาพที่ 1  
<p>
<table><tr><td>
<img hight=350 width=525 src="https://github.com/kasidit/runQemu/blob/master/documents/installvnc.png">
</td></tr><tr><td>
ภาพที่ 1 
</td></tr></table>
<p>
หลังจากกด continue แล้ว ผู้อ่านจะเห็นวีเอ็นซีคอนโซล (vnc console) ดังภาพที่ 2 ให้ผู้อ่านเลือกภาษาเป็นภาษาอังกฤษ
<p>
<table><tr><td>
<img hight=350 width=525 src="https://github.com/kasidit/runQemu/blob/master/documents/installstart.png"> <br>
</td></tr><tr><td>
ภาพที่ 2 
</td></tr></table>
<p>
ถัดจากนั้นคิวอีมูจะแสดงหน้าจอดังภาพที่ 3 ให้ผู้อ่านเลือกคีย์บอร์ดเลย์เอ้าท์เป็นภาษาอังกฤษดังภาพและกด Done
<p>
<table><tr><td>
<img hight=350 width=525 src="https://github.com/kasidit/runQemu/blob/master/documents/install02.png"> <br>
</td></tr><tr><td>
ภาพที่ 3 
</td></tr></table>
<p>
ในภาพที่ 4 ระบบจะเชื่อมต่อกับระบบเครือข่ายและได้รับการกำหนดค่าไอพีแอดเดรสเป็น 10.0.2.15 ให้ผู้อ่านเลือก Done 
<p>
<table><tr><td>
<img hight=350 width=525 src="https://github.com/kasidit/runQemu/blob/master/documents/install03.png"> <br>
</td></tr><tr><td>
ภาพที่ 4
</td></tr></table>
ในภาพที่ 5 ให้ผู้อ่านกด enter และกด Done
<p>
<table><tr><td>
<img hight=350 width=525 src="https://github.com/kasidit/runQemu/blob/master/documents/install04.png"> <br>
</td></tr><tr><td>
ภาพที่ 5 
</td></tr></table>
ถัดไปในภาพที่ 6 ให้ผู้อ่านเลือก th.archive.ubuntu.com เป็นอูบุนตูรีโพสิทอรี่ ให้รอจนดาวน์โหลด update เสร็จก่อน แล้วจึงกดกด Done  
<p>
<table><tr><td>
<img hight=350 width=525 src="https://github.com/kasidit/runQemu/blob/master/documents/install05.png"> <br>
</td></tr><tr><td>
ภาพที่ 6 
</td></tr></table>
ในการกำหนดดิสค์พาร์ทิชั่นสำหรับติดตั้งระบบ อูบุนตู ในภาพที่ 7 ขอให้ผู้อ่านเลือก "Use an entire disk" และ<b>ยกเลิก</b>การเลือก "Set up this disk as an LVM group" และกด Done
<p>
<table><tr><td>
<img hight=350 width=525 src="https://github.com/kasidit/runQemu/blob/master/documents/install06.png"> <br>
</td></tr><tr><td>
ภาพที่ 7 
</td></tr></table>
ภาพที่ 8 แสดงสรุป Storage configuration ให้กด Done
<p>
<table><tr><td>
<img hight=350 width=525 src="https://github.com/kasidit/runQemu/blob/master/documents/install07.png"> <br>
</td></tr><tr><td>
ภาพที่ 8 
</td></tr></table>
<p>
ในภาพที่ 9 เลือก Continue 
<table><tr><td>
<img hight=350 width=525 src="https://github.com/kasidit/runQemu/blob/master/documents/install08.png"> <br>
</td></tr><tr><td>
ภาพที่ 9 
</td></tr></table>
<p>
ในหน้าจอในภาพที่ 10 ป้อนข้อมูลบัญชีผู้ใช้และพาสเวิร์ด ในตัวอย่างนี้เรากำหดให้บัญชีผู้ใช้คือ ubuntu และชื่อเครื่องคือ vm1 กำหนด password แล้วกด Done 
<p>
<table><tr><td>
<img hight=350 width=525 src="https://github.com/user-attachments/assets/ed5b0215-069c-42fa-b458-0fdd75c810d3" /><br>
</td></tr><tr><td>
ภาพที่ 10 
</td></tr></table>
<p>
ในหน้าจอในภาพที่ 11 ผู้อ่านเลือกติดตั้ง OpenSSH Server ด้วยเพื่อที่จะได้ใช้ SSH สำหรับล็อกอินทางไกลในอนาคต
<p>
<table><tr><td>
<img hight=350 width=525 src="https://github.com/kasidit/runQemu/blob/master/documents/install10.png"> <br>
</td></tr><tr><td>
ภาพที่ 11 
</td></tr></table>
<p>
ในหน้าจอในภาพที่ 12 ไม่ต้องเลือกซอฟต์แวร์อื่นใดแล้วเลือก Done
<p>
<table><tr><td>
<img hight=350 width=525 src="https://github.com/kasidit/runQemu/blob/master/documents/install11.png"> <br>
</td></tr><tr><td>
ภาพที่ 12 
</td></tr></table>
<p>
เมื่อติดตั้งเสร็จผู้อ่านจะเห็นหน้าจอดังภาพที่ 13 ให้ผู้อ่านใช้คิวอีมูมอนิเตอร์เพื่อปิดเครื่องวีเอ็ม ดังที่จะได้กล่าวถึงในหัวข้อถัดไป 
<p>
<table><tr><td>
<img hight=350 width=525 src="https://github.com/kasidit/runQemu/blob/master/documents/install12.png"> <br>
</td></tr><tr><td>
ภาพที่ 13 
</td></tr></table>
<p>
<p>
หลังจากนั้น ให้ผู้อ่านเลือก Reboot Now ซึ่งถ้าเป็นเครื่องจริงมันจะ CDROM และรันเครื่องใหม่จาก Hard Disk แต่ เมื่อเป็นวีเอ็มมันจีง eject CDROM ไม่ได้และเกิด error ขึ้น ในการแก้ปัญหา ผู้อ่านต้องปิดเครื่องโดยใช้ คิวอีมูมอนิเตอร์ ใน Section 2 เพื่อปิดเครื่องวีเอ็ม (ขอให้ดูคำอธิบายใน Section 2 ข้างล่างเพื่อปิดเครื่องวีเอ็มแล้วกลับมา ณ จุดนี้อีกทีหนึ่ง)
<p> 
หลังจากกลับมาจากการปิดเครื่องแล้ว ผู้อ่านต้องกลับไปดูที่เครื่องโฮสต์แล้ว สร้างสคริปต์ไฟล์ใหม่ชื่อ runQemu-on-base-qcow2-img.sh ด้วยคำสั่ง 
<p>
<pre>
$ cp runQemu-on-base-qcow2-img-cdrom.sh runQemu-on-base-qcow2-img.sh
</pre>
<p>
แล้วเข้าไปเปลี่ยนแปลงไฟล์นั้น โดยเปลี่ยน -boot d เป็น -boot c แทน (ผู้อ่านจะลบ option -cdrom ออกหรือไม่ก็ได้) option -boot c คือการสั่งให้วีเอ็มบูต เกสต์โอเอสต์จาก Hard Disk 
<p> 
<pre>
$ nano runQemu-on-base-qcow2-img.sh
$ cat runQemu-on-base-qcow2-img.sh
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
     -vnc :95 \
     -netdev user \
     -device virtio-net-pci,netdev=mynet0 
$
</pre>
<p>
หลังจากสร้างไฟล์แล้วก็รันวีเอ็มด้วยคำสั่ง 
<pre>
$ sudo ./runQemu-on-base-qcow2-img.sh 
</pre>
<p>
ผู้อ่านจะได้วีเอ็มที่มี ubuntu 24.04 ที่ติดตั้งไป รันขึ้นมา และเข้าใช้งานได้ทาง VNC client
<p>
<b>เมื่อทุกอย่างถูกต้องแล้ว ให้ลบไฟล์ iso image ออกเพื่อประหยัดพื้นที่</b>
<pre>
$ rm $HOME/images/ubuntu-24.04.3-live-server-amd64.iso
</pre>

## 3 การใช้คิวอีมูมอนิเตอร์
<p>
คิวอีมูมอนิเตอร์ (qemu monitor) เป็นหน้าจอคอนโซลพิเศษของคิวอีมูที่ใช้รอรับคำสั่งเพื่อจัดการวีเอ็ม โดยที่ผู้อ่าน สามารถเข้าถึงหน้าจอนี้ได้โดย กดปุ่ม ctrl-alt-2 (ctrl-command-2 บนเครื่อง mac) บนวีเอ็นซีคอนโซลและหลังจากใช้งานคิวอีมูมอนิเตอร์เสร็จแล้ว ผู้อ่านสามารถกดปุ่ม ctrl-alt-1 (ctrl-command-1 บนเครื่อง mac) เพื่อเปลี่ยนหน้าจอกลับไปยังวีเอ็นซีคอนโซลของเกสท์โอเอส คำสั่งที่ผู้อ่านสามารถออกคำสั่งบนคิวอีมูมอนิเตอร์มีหลายคำสั่ง ยกตัวอย่างเช่น 
<ol>
<li>quit: ปิดเครื่อง 
<li>stop: หยุดการประมวลผลชั่วคราว
<li>info: สอบถามสถานะการทำงานและสถิติต่างๆ 
<li>migrate: สั่งให้เครื่อง migrate หรือย้ายไปยังเครื่องอื่น และ 
<li>savevm: เก็บ snapshot ของ CPU และ Memory State ลงสู่ฮาร์ดิสค์เสมือน เป็นต้น 
</ol>
ผู้อ่านสามารถใช้คำสั่ง help และ info ในคิวอีมูมอนิเตอร์เพื่อดูคำสั่งทั้งหมดได้
<p>
<pre>
QEMU ... monitor - type 'help' for more information
(qemu) help
...
(qemu) info
...
(qemu) กด ctrl-alt-1 เพื่อ switch กลับไปหน้าจอปกติ
</pre>
<p>
หลังจากติดตั้งเกสท์โอเอสเสร็จให้ผู้อ่านกด ctrl-alt-2 เข้าสู่คิวอีมูมอนิเตอร์และใช้คำสั่ง "quit" เพื่อปิดวีเอ็ม (ในกรณีที่วีเอ็นซีวิโดว์ไม่ปิดตาม ให้ปิดวีเอ็นซีไคลเอ้นท์วินโดวด้วย)
<p>
<pre>
QEMU ... monitor - type 'help' for more information
(qemu) quit
quit
</pre>