# 10. การเชื่อมต่อเครื่องโฮสต์เข้ากับซอฟต์แวร์สวิตช์แบบโอเพนวีสวิตช์
ในขั้นตอนนี้ ผู้เขียนจะสมมุติว่าเราได้ชัตดาวน์วีเอ็ม vm.sh ที่สร้างขึ้นในตอนก่อนหน้า และสร้างวีเอ็มชุดใหม่ ได้แก่ vm1.sh vm2.sh vm3.sh และ vm4.sh  

<h2>10.1 สร้าง vm1</h2>
<p>
<p>
เราจะสร้างอิมเมจและสคริปต์ของ vm1 ดังนี้
<ol>
<li> เราจะเปลี่ยนชื่อ vm.img ให้เป็น vm1.img 
<pre>
$ cd ${HOME}/images
$ mv vm.img vm1.img
</pre>
<li>      ไดเรกทอรี่ ${HOME}/scripts เก็บสคริปต์สำหรับเรียกวีเอ็มขึ้นมาประมวลผลบนเครื่องโฮสต์ จาก<a href="https://github.com/kasidit/runQemu/wiki/08.-%E0%B8%81%E0%B8%B2%E0%B8%A3%E0%B9%80%E0%B8%8A%E0%B8%B7%E0%B9%88%E0%B8%AD%E0%B8%A1%E0%B8%95%E0%B9%88%E0%B8%AD%E0%B8%A7%E0%B8%B5%E0%B9%80%E0%B8%AD%E0%B9%87%E0%B8%A1%E0%B9%80%E0%B8%82%E0%B9%89%E0%B8%B2%E0%B8%81%E0%B8%B1%E0%B8%9A%E0%B8%8B%E0%B8%AD%E0%B8%9F%E0%B8%95%E0%B9%8C%E0%B9%81%E0%B8%A7%E0%B8%A3%E0%B9%8C%E0%B8%AA%E0%B8%A7%E0%B8%B4%E0%B8%95%E0%B8%8A%E0%B9%8C%E0%B9%80%E0%B8%AA%E0%B8%A1%E0%B8%B7%E0%B8%AD%E0%B8%99%E0%B8%94%E0%B9%89%E0%B8%A7%E0%B8%A2%E0%B9%82%E0%B8%AD%E0%B9%80%E0%B8%9E%E0%B8%99%E0%B8%A7%E0%B8%B5%E0%B8%AA%E0%B8%A7%E0%B8%B4%E0%B8%95%E0%B8%8A%E0%B9%8C">ตอนที่ผ่านมา (สร้าง vm.sh)</a> เราจะเปลี่ยนแปลงสคริปต์ vm.sh ให้เป็น vm1.sh ซึ่งจะเป็นสคริปต์สำหรับรันวีเอ็ม vm1 ที่มีเนื้อหาดังนี้

<pre>
On host1: 
 
$ cd ${HOME}/scripts
$ cat vm1.sh
#!/bin/bash
numsmp="2"
memsize="2G"
etcloc=${HOME}/etc
imgloc=${HOME}/images/
<b>imgfile="vm1.img"</b>
#
exeloc="/usr/bin"
#
sudo -b ${exeloc}/qemu-system-x86_64 \
     -enable-kvm \
     -cpu host,kvm=off \
     -smp ${numsmp} \
     -m ${memsize} \
     -drive file=${imgloc}/${imgfile},format=qcow2 \
     -boot c \
     -vnc :11 \
     -netdev type=tap,script=${etcloc}/ovs-ifup,downscript=${etcloc}/ovs-ifdown,id=hostnet1 \
     -device virtio-net-pci,romfile=,netdev=hostnet1,mac=<b>00:81:50:b0:01:94</b> \
     -rtc base=localtime,clock=vm 
$ 
</pre>
ในสคริปต์​ ขอให้ผู้อ่านสังเกตุว่า vm1.sh ต่างจาก vm.sh คือ 1) เปลี่ยนชื่อไฟล์อิมเมจ "vm1.img" และ 2) เปลี่ยน MAC address (ถ้าผู้อ่านจะไม่เก็บ vm.sh ไว้ใช้อีก ผู้อ่านสามารถใช้ MAC address เดิมของ vm.sh เดิมได้ และลบไฟล์ vm.sh ทิ้งไป)
</ol>
<p>
<p>
ในอันดับถัดไป  หลังจากเตรียมไฟล์ต่างๆข้างต้นเรียบร้อยแล้ว ผู้อ่านจะต้องสั่งให้ ufw เปิด port 5911 และรัน vm1 บนเครื่องโฮสต์ด้วยคำสั่ง

<pre>
$ cd ${HOME}/scripts
$ sudo ufw allow 5911
$ chmod 755 vm1.sh
$ ./vm1.sh
</pre>

<h2>10.2 ทดสอบการเชื่อมต่อระหว่างเครื่อง host1 และ host2 ผ่าน ens4</h2>

<img width="684" alt="Screen Shot 2565-11-27 at 00 03 47" src="https://user-images.githubusercontent.com/3139846/204100372-262795b2-283a-4e67-a3cc-1c56f7f63d23.png">

<br>ภาพที่ 5-3 แสดงโครงสร้างของเครื่องโฮสต์และการเชื่อมต่อบนสวิตช์ br-int​
<p>
<p>
ในภาพที่ 5-3 ผู้อ่านจะเห็นว่าบนเครื่อง host1 เราได้สร้างสวิตช์เสมือน br-int ที่เชื่อมต่อกับเร้าเตอร์เสมือนด้วยอินเตอร์เฟส gw1  และได้สร้างวีเอ็ม vm1 เชื่อมต่อกับสวิตช์ br-int เรียบร้อยแล้ว ในอันดับถัดไปผู้อ่านจะเชื่อมต่อเน็ตเวิร์คอินเตอร์เฟสจริงของเครื่อง host1 เข้ากับ br-int และจะแสดงว่าวีเอ็มสามารถสื่อสารกับโฮสต์เครื่องอื่นผ่านการเชื่อมต่อนี้ได้

เรากำหนดให้เครื่องโฮสต์แต่ละเครื่องมีเน็ตเวิร์คอินเตอร์เฟส 2 อินเตอร์เฟสได้แก่ ens3 และ ens4 และกำหนดให้ ens3 ของแต่ละเครื่องเชื่อมต่อกับระบบเครือข่ายที่สามารถติดต่ออินเตอร์เน็ตได้ และกำหนดให้อินเตอร์เฟส ens4 ของโฮสต์แต่ละเครื่องจะเชื่อมต่อกับระบบเครือข่ายที่เชื่อมต่อกับระบบเครือข่ายภายในที่จัดเตรียมไว้เพื่อเชื่อมต่อเครื่องโฮสต์เพียงสองเครื่องนี้เท่านั้น

ในภาพกำหนดให้เครื่อง host1 มีเน็ตเวิร์คอินเตอร์เฟส ens4 เชื่อมต่อกับระบบเครือข่ายและเครื่อง host2 มีเน็ตเวิร์คอินเตอร์เฟส ens4 เชื่อมต่อกับระบบเครือข่ายเดียวกัน เพื่อตรวจสอบว่าเครื่องทั้งสองสามารถสื่อสารกันผ่านอินเตอร์เฟสเหล่านี้ได้ ผู้อ่านจะใช้คำสั่งต่อไปนี้เพื่อกำหนดให้ ens4 บนเครื่อง host1 มีค่า IP address คือ 10.0.0.10

<pre>
On host1: 
$ sudo ip address add 10.0.0.10/24 dev ens4
$ sudo ip link set ens4 up
</pre>

และใช้คำสั่งข้างล่างบนเครื่อง host2 เพื่อกำหนดให้ ens4 บนเครื่อง host2 มีค่า IP address คือ 10.0.0.11 หลังจากนั้นให้ ping ไอพีแอดแดรสทั้งสองข้ามเครื่อง

<pre>
On host2: 
$ sudo ip address add 10.0.0.11/24 dev ens4
$ sudo ip link set ens4 up
</pre>

<h2>10.3 เชื่อมต่อ ens4 เข้าเป็น port หนึ่งของ br-int</h2>

<img width="678" alt="Screen Shot 2565-11-22 at 05 00 41" src="https://user-images.githubusercontent.com/3139846/203166717-2bfb8a8a-6365-4027-b5df-b52701e666c1.png">
<br>ภาพที่ 5-4 การเชื่อมต่อจากเครื่องโฮสต์ host2 ไปยัง br-int 
<p>
<p>
ในภาพ 5-4 ผู้อ่านจะใช้คำสั่งต่อไปนี้เพื่อเชื่อมต่ออินเตอร์เฟส ens4 บนเครื่อง host1 เข้ากับ br-int
<pre>
On host1: 
$ 
$ sudo ip address del 10.0.0.10/24 dev ens4
$ sudo ovs-vsctl add-port br-int ens4
</pre>
ในคำสั่งข้าวต้น เราจะลบ IP 10.0.0.10 ออกจาก ens4 เนื่องจากเราจะกำหนดให้ ens4 เป็น port หนึ่งของสวิชต์ br-int 
ผู้อ่านสามารถตรวจสอบโครงสร้างการเชื่อมต่อของซอฟต์แวร์สวิตช์​ br-int ด้วยคำสั่ง <c>ovs-vsctl show </c>
<pre>
On host1: 
$ sudo ovs-vsctl show
...
    Bridge br-int
        Port "gw1"
            Interface "gw1"
                type: internal
        Port "tap0"
            Interface "tap0"
        Port ens4
            Interface ens4
        Port br-int
            Interface br-int
                type: internal
 …
$
</pre>

<h2>10.4 สร้าง xif interface บน br-int เพื่อทดสอบการเชื่อมต่อกับ host2</h2>

เมื่อ add ens4 เข้ากับ br-int แล้ว ผู้อ่านจะไม่สามารถ ping 10.0.0.10 จากเครื่อง host2 ได้เนื่องจากอินเตอร์เฟส ens4 บนเครื่อง host1 ได้กลายเป็น port หนึ่งของ br-int แล้ว ดังนั้น ping packet จาก host2 จะถูก forward ไปที่ br-int แทนที่จะส่งไปให้โอเอสเคอร์เนิลของเครื่อง host1

ในภาพที่ 5-4 เพื่อให้ ผู้อ่านสามารถส่งข้อมูลจากเครื่อง host2  (ผ่าน ens4) มายังเครื่อง host1 และส่งข้อมูลจากเครื่อง host1 มายัง host2 ได้ ผู้อ่านจะต้องสร้างอินเตอร์เฟสภายในขึ้นหนึ่งอินเตอร์เฟสชื่อว่า xif1 บนเครื่อง host1 เชื่อมต่ออินเตอร์เฟสนี้เข้ากับ br-int และกำหนดให้ xif1 มีค่าไอพีแอดแดรสเป็น 10.0.0.10/24 โดยใช้คำสั่งต่อไปนี้

<pre>
On host1:
$ sudo ovs-vsctl add-port br-int xif1 -- set interface xif1 type=internal
$ sudo ip address add 10.0.0.10/24 dev xif1
$ sudo ifconfig xif1 up
</pre>

การเพิ่มอินเตอร์เฟสและกำหนดค่าไอพีแอดเดรสข้างต้นส่งผลให้ เมื่อผู้อ่านออกคำสั่ง ping 10.0.0.10 แพคเกตจากเครื่อง host2 จะถูกส่งไปที่ br-int และถูกส่งต่อไปที่ xif1 ในที่สุด

<pre>
On host2: 
$ ping -c 1 10.0.0.10
PING 10.0.0.10 (10.0.0.10) 56(84) bytes of data.
64 bytes from 10.0.0.10: icmp_seq=1 ttl=64 time=0.745 ms …
</pre>

