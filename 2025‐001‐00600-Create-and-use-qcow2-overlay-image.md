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

# การสร้างดิสค์อิมเมจแบบ qcow2 overlay
<p>
ที่ผ่านมาเราได้ติดตั้ง ubuntu 24.04 บน image ในดิสค์อิมเมจ ubuntu2404qcow2.img ซึ่งเป็นอิมเมจแบบ qcow2 ในตอนนี้ ผู้อ่านจะสร้าง image ชนิด qcow2 แบบที่เรียกว่า <b>overlay image</b> ซึ่งเป็นไฟล์ที่<b>เก็บเฉพาะข้อมูลที่แตกต่างจากข้อมูลที่เก็บอยู่ใน base image ของมัน</b> เมื่อผู้อ่านกำหนดให้วีเอ็มใช้ overlay image เนื้อหาของ base image จะเหมือนเดิมและไม่เปลี่ยนแปลง การเปลี่ยนแปลงจะเกิดขึ้นที่ overlay image เท่านั้น ผู้อ่านสามารถกำหนดให้รูปแบบ (format) (ดู option -f ในตัวอย่างคำสั่ง) ของ base image เป็น qcow2 หรือ raw ก็ได้ แต่รูปแบบของ overlay image (ดู option -F ในตัวอย่างคำสั่ง)  ต้องเป็นแบบ qcow2 เท่านั้น 
<p>

## 1 สร้างและใช้โอเวอร์เลย์อิมเมจ
ในคำสั่งถัดไปผู้อ่านจะสร้าง overlay image ชื่อว่า ubuntu2404qcow2.ovl ที่มีฟอร์แมตแบบ qcow2 ขึ้นมาบน base image ชื่อ "ubuntu2404qcow2.img" โดยกำหนดให้ ubuntu2404qcow2.ovl มีขนาด 10 GiB (ซึ่งแตกต่างจากขนาดของ base image)
<p>
<pre>
$ cd $HOME/images
$ qemu-img create -f qcow2 -b ubuntu2404qcow2.img -F qcow2 ubuntu2404qcow2.ovl 10G
Formatting 'ubuntu2404qcow2.ovl', fmt=qcow2 size=32212254720 backing_file=ubuntu2404qcow2.img backing_fmt=qcow2 ... lazy_refcounts=off refcount_bits=16
$ 
$ qemu-img info ubuntu2404qcow2.ovl
image: ubuntu2404qcow2.ovl
file format: qcow2
virtual size: 10 GiB 
disk size: 196 KiB
cluster_size: 65536
backing file: ubuntu2404qcow2.img
backing file format: qcow2
...
$ 
</pre>
<p>
ในการใช้งานดิสค์อิมเมจแบบโอเวอร์เลย์ คิวอีมู จะปฏิบัติงานตามกฎต่อไปนี้ (ขอให้ผู้อ่านดูหัวเรื่องในภาพที่ 1 ประกอบ)
<p>
<table><tr><td>
<img hight=350 width=525 src="https://github.com/kasidit/runQemu/blob/master/documents/overlay4.png"> <br>
</td></tr><tr><td>
ภาพที่ 1
</td></tr></table>
<p>
<ol>
<li>เมื่อวีเอ็มต้องการอ่านค่าบล็อกของข้อมูล (data block) (สมมุติว่าเป็น block1 ในภาพ) คิวอีมูจะอ่านข้อมูลจากโอเวอร์เลย์อิมเมจ Overlay ถ้าไม่พบบล็อกข้อมูลที่ต้องการ คิวอีมูจะอ่านข้อมูลบล็อกนั้นจากเบสอิมเมจ Base (หัวเรื่อง “(1)” ในภาพ)
<li>ในกรณีที่วีเอ็มเขียนบล็อกข้อมูลใหม่ (สมมุติว่าเป็น block2 ในภาพ) คิวอีมูจะเขียนข้อมูลบล็อกใหม่บนโอเวอร์เลย์ดิสอิมเมจเท่านั้น (หัวเรื่อง “(2)” ในภาพ)
<li>ในกรณีที่วีเอ็มเปลี่ยนแปลงข้อมูลในบล็อกข้อมูลที่มีอยู่ในเบสอิมเมจแต่ไม่อยู่ในโอเว่อเลย์อิมเมจ (สมมุติว่าคือ block3 ในภาพ) คิวอีมูจะทำสำเนา (หัวเรื่อง “(3.copy)” ในภาพ) ของบล็อกข้อมูลในเบสอิมเมจมาไว้ที่โอเวอร์เลย์อิมเมจ และแก้ไขข้อมูลในบล็อกข้อมูลของโอเวอร์เลย์อิมเมจ (“(3.write)” ในภาพ) แต่จะไม่เปลี่ยนแปลงข้อมูลบนเบสอิมเมจ
<li>ในกรณีที่วีเอ็มอ่านบล็อกข้อมูลที่เขียนใหม่ (ตามกฎข้อ 2) หรือเป็นข้อมูลเก่าที่ได้รับการเปลี่ยนแปลง (ตามกฎข้อ 3) คิวอีมูจะอ่านบล็อกข้อมูลจากโอเวอร์เลย์อิมเมจให้วีเอ็ม (หัวเรื่อง “(4)” ในภาพ)
</ol>
<p>
การใช้งานโอเวอร์เลย์อิมเมจอนุญาตให้ผู้อ่านแยกข้อมูลที่เกิดจากความเปลี่ยนแปลงข้อมูลจากข้อมูลเก่าที่ต้องการสงวนไว้ ผู้อ่านสามารถเก็บข้อมูลที่ไม่ต้องการให้ถูกเปลี่ยนแปลงใน base image และเก็บข้อมูลการเปลี่ยนแปลงในโอเวอร์เลย์อิมเมจ นอกจากนั้น คิวอีมูยังอนุญาตให้ผู้อ่านสร้างและใช้งาน overlay ซ้อนกันได้หลายชั้น โดยที่ผู้อ่านสามารถกำหนดให้โอเวอร์เลย์อิมเมจเดิมเป็นเบสอิมเมจของโอเวอร์เลย์อิมเมจใหม่ได้ ในเวลาที่วีเอ็มประมวลผล คิวอีมูจะเปิดไฟล์โอเวอร์เลย์และเบสอิมเมจที่มีความสัมพันธ์กันทุกไฟล์ และอ่านข้อมูลจากไฟล์โอเวอร์อิมเมจล่าสุดก่อน ถ้าไม่พบจึงจะพยายามหาข้อมูลจากไฟล์เบสอิมเมจลงมาทีละชั้นจนกระทั่งถึงไฟล์เบสอิมเมจแรกสุด สำหรับการเขียนและเปลี่ยนแปลงข้อมูล คิวอีมูจะเขียนบล็อกข้อมูลใหม่และบล็อกข้อมูลที่เปลี่ยนแปลงในโอเว่อเลย์อิมเมจล่าสุดเท่านั้น
<p>
การใช้โอเว่อเลย์อิมเมจมีข้อเสียสองประการ <br>
<p>
<ol>
<li>ถ้าผู้อ่านใช้คิวอีมูเปลี่ยนแปลงข้อมูลบนไฟล์อิมเมจที่เป็นเบสอิมเมจของโอเวอร์เลย์อิมเมจอื่นโดยไม่ตั้งใจ หรือลบไฟล์เบสอิมเมจนั้นโดยไม่ตั้งใจ โอเวอร์เลย์อิมเมจที่ใช้เบสอิมเมจนั้นทั้งหมดไม่ว่าจะเป็นการอ้างอิงใช้งานโดยตรงหรืออ้างอิงโอเวอร์เลย์อิมเมจอื่นที่ใช้เบสอิมเมจนี้จะไม่สามารถใช้งานได้ 
<li>ยิ่งจำนวนชั้นของการใช้งานเบสอิมเมจและโอเวอร์เลย์อิมเมจมีประสิทธิภาพของการอ่านข้อมูลของวีเอ็มก็จะช้าลง เนื่องคิวอีมูลต้องเปิดใช้งานไฟล์อิมเมจหลายไฟล์และต้องค้นหาบล็อกข้อมูลหลายครั้ง
</ol>
<p>
ในอันดับถัดไป ผู้อ่านจะสร้างสคริปต์ใหม่เพื่อรันวีเอ็มบนโอเวอร์เลย์อิมเมจ เริ่มต้นจากการสร้างสคริปต์ไฟล์ใหม่ชื่อ runQemu-on-base-qcow2-ovl.sh
<p>
<pre>
$ cd $HOME/scripts
$ ls
runQemu-on-base-qcow2-img-cdrom.sh  runQemu-on-base-qcow2-img.sh
$ cp runQemu-on-base-qcow2-img.sh runQemu-on-base-qcow2-ovl.sh
</pre>
<p>
หลังจากนั้นให้แก้ไขข้อมูลในสคริปต์ให้คิวอีมูใช้อิมเมจ "ubuntu2404qcow2.ovl" และรันวีเอ็ม
<p>
<pre>
$ nano runQemu-on-base-qcow2-ovl.sh
$ cat runQemu-on-base-qcow2-ovl.sh
#!/bin/bash
numsmp="2"
memsize="2G"
imgloc=${HOME}/images
isoloc=${HOME}/images
imgfile="ubuntu2404qcow2.ovl"
exeloc="/usr/bin"
#
sudo -b ${exeloc}/qemu-system-x86_64 \
     -enable-kvm -smp ${numsmp} \
     -m ${memsize} \
     -drive file=${imgloc}/${imgfile},format=qcow2 \
     -boot c \
     -vnc :95 \
     -net nic \
     -net user,hostfwd=tcp::11022-:22
$
$ ./runQemu-on-base-qcow2-ovl.sh 
[1] 5296
$
</pre>
<p>
ถัดจากนั้นผู้อ่าน สามารถล็อกอินเข้าใช้เครื่องวีเอ็มได้สามทางได้แก่ 1) ใช้ VNC client 2) ล็อกอินจากเครื่องโฮสด้วยคำสั่ง ssh openstack@localhost -p 11022 และ 3) ผู้อ่านสามารถเปิดวินโดว์จากเครื่องโลคอลคอมพิวเตอร์ของผู้อ่านแล้วล็อกอินเข้าสู่วีเอ็มด้วยคำสั่ง ssh openstack@10.100.20.151 -p 11022 ในตัวอย่างถัดไปสมมุติว่าผู้อ่านใช้วิธีที่ 3 
<p>
<pre>
On local computer: 
MacBook-Pro ~ % ssh openstack@10.100.20.151 -p 11022
The authenticity of host '[10.100.20.151]:11022 ([10.100.20.151]:11022)' can't be established.
ECDSA key fingerprint is SHA256:N17f7zMIJNIPMF/2b2IbtICsuebSutDKBtUz65DLXZk.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added '[10.100.20.151]:11022' (ECDSA) to the list of known hosts.
openstack@10.100.20.151's password: 
...
vm$ 
</pre>
บนเครื่องโฮสต์ที่รันวีเอ็ม ผู้อ่านสามารถใช้คำสั่ง ls -l เพื่อดูขนาดของไฟล์ ubuntu2404qcow2.ovl ที่เพิ่มขึ้นเนื่องจากเกสท์โอเอสเขียนข้อมูลลงโอเวอร์เลย์บนอิมเมจ 
<pre>
On host: 
$ ls -l 
...
-rw-r--r-- 1 openstack openstack 3869179904 Nov 17 08:00 ubuntu2404qcow2.img
-rw-r--r-- 1 openstack openstack   14024704 Nov 17 10:22 ubuntu2404qcow2.ovl
$
</pre>
<p>

## 2 การคอมมิตการเปลี่ยนแปลงจากโอเวอร์เลย์อิมเมจไปยังเบสอิมเมจ
<p>
สมมุติว่าหลังจากที่ทำงานเสร็จ ผู้อ่านพอใจกับเนื้อหาใหม่ในโอเวอร์เลย์อิมเมจไฟล์ และอยากเขียนข้อมูลใหม่นั้นลงในเบสอิมเมจ ผู้อ่านสามารถทำได้ดังนี้
<p>
ก่อนอื่นเพื่อความปลอดภัยในการใช้งานไฟล์อิมเมจทุกไฟล์ที่คิวอีมูใช้ ผู้อ่านต้องหยุดการทำงานของวีเอ็มก่อน 
<pre>
On vm:
$ sudo poweroff
</pre>
<p>
ขอให้ผู้อ่านรอให้โพรเซสคิวอีมูหยุดการประมวลผลจริง (เช็คได้โดยใช้คำสั่ง ps) หลังจากนั้น ผู้อ่านออกคำสั่ง qemu-img commit บนคอมมานด์ไลน์ของเครื่องโฮสต์เพื่อผสมผสาน (merge) เนื้อหาของเว่อเลย์อิมเมจ เข้ากับเบสอิมเมจแล้ว ซึ่งจะส่งผลให้มีการเขียนข้อมูลลงสู่เบสอิมเมจ และข้อมูลการเปลี่ยนแปลงของโอเวอร์เลย์อิมเมจจะถูกลบไป (ขนาดของโอเวอร์เลย์อิมเมจจะลดลง)
<p>
<pre>
On host: 
$ cd $HOME/images
$ ls -l
...
-rw-r--r-- 1 openstack openstack 3869179904 Nov 17 08:00 ubuntu2404qcow2.img
-rw-r--r-- 1 openstack openstack   18284544 Nov 17 10:31 ubuntu2404qcow2.ovl
$ 
$ qemu-img commit ubuntu2404qcow2.ovl
Image committed.
$ ls -l
...
-rw-r--r-- 1 openstack openstack 3870031872 Nov 17 10:36 ubuntu2404qcow2.img
-rw-r--r-- 1 openstack openstack     262144 Nov 17 10:36 ubuntu2404qcow2.ovl
$
</pre>