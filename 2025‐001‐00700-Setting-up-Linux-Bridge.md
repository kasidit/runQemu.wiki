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

# สร้างและใช้งานลินุกซ์บริดจ์

<p>
ในกรณีที่ผู้อ่านต้องการเข้าถึงวีเอ็มจากระบบเครือข่ายได้และต้องการให้วีเอ็มมีค่าไอพีแอดเดรสที่อยู่ในระบบเครือข่ายเลเยอร์สอง (L2) เดียวกันกับเครื่องโฮสต์ (10.0.1.88) ผู้อ่าน สามารถกำหนดให้วีเอ็มใช้ระบบเครือข่ายแบบลินุกซ์บริดจ์ (Linux Bridge) ซึ่งมีลักษณะการเชื่อมต่อระหว่างวีเอ็มกับระบบเครือข่ายภายนอกดังภาพที่ 1 ระบบเครือข่ายแบบลินุกซ์บริดจ์เป็นระบบเครือข่ายภายในของระบบปฏิบัติการลินุกซ์ที่อนุญาตให้ผู้ใช้สร้างบริดจ์เสมือนที่ใช้เชื่อมต่อวีเอ็มภายในระบบลินุกซ์ ซึ่งผู้อ่านสามารถเชื่อมต่อเครื่องโฮสต์เข้ากับลินุกซ์บริดจได้ด้วย ซึ่งจะส่งผลให้เครื่องโฮสต์และวีเอ็มภายในโฮสต์ใช้งานระบบเครือข่ายและซับเน็ตเดียวกัน ในภาพ 1 สมมุติว่าเราสร้างบริดจ์ชื่อ br0 ซึ่งจะเชื่อมต่อกับเน็ตเวิร์คอินเตอร์เฟส ens3 ของเครื่องโฮสต์เพื่อติดต่อสื่อสารกับระบบเครือข่ายภายนอกและ เชื่อมต่อกับเครื่องโฮสต์ที่มีไอพีคือ 10.0.1.88 (เป็น Fixed IP Address แจกให้โดย OpenStack) และเครื่องวีเอ็มที่มีค่าไอพีคือ 10.0.1.188
<p>
<table><tr><td>
<img width="525" height="350" alt="Screenshot 2569-04-04 at 00 06 59" src="https://github.com/user-attachments/assets/5dde34ac-9838-420d-a46d-54a622eabd0f" />
</td></tr><tr><td>
ภาพที่ 1 
</td></tr></table>

## 1 ติดตั้ง Linux Bridge บนเครื่องโฮสตฺ์ (OpenStack VM)
<p>
บนเครื่อง host 10.0.1.88 ผู้เขียนจะใช้คำสั่งต่อไปนี้เพื่อติดตั้ง bridge util tool และ ifupdown แพคเกจ 
<p>
<pre>
$ sudo apt update
$ sudo apt install bridge-utils ifupdown net-tools
</pre>
หลังจากนั้น กำหนดให้ เครื่อง host สามารถส่งต่อ IPv4 Packet ได้ ด้วยการกำหนดค่าใน /etc/sysctl.conf 
<pre>
$ sudo nano /etc/sysctl.conf
...เปลี่ยนบรรทัดนี้ดังข้างล่าง
net.ipv4.ip_forward = 1
...save ไฟล์
$ sudo sysctl -p 
</pre> 
<p>
เนื่องจากระบบ อูบุนตู 24.04 ใช้ netplan เพื่อกำหนดค่าไอพีแอดเดรสให้วีเอ็ม ซึ่งระบบ netplan สามารถใช้ลินุกซ์บริดจ์สร้างอุปกรณ์บริดจ์เสมือนขึ้นและเชื่อมต่ออินเตอร์เฟสเข้ากับบริดจ์เสมือนนี้ได้ 
<p>
<p>
ก่อนอื่นใน Ubuntu 24.04 ระบบที่ติดตั้งโฮสต์โอเอสอาจกำหนดค่าเน็ตเวิร์คคอนฟิกูเรชั่นในไฟล์ /etc/netplan/00-installer-config.yaml หรือ 
/etc/netplan/50-cloud-init.yaml ขึ้นอยู่กับซอฟต์แวร์ที่กำหนดค่าเน็ตเวิร์คคอนฟิกูเรชั่น ถ้า Ubuntu ใช้ระบบ subiquity มันจะกำหนดค่าในไฟล์ 
/etc/netplan/00-installer-config.yaml แต่ถ้าใช้ cloud-init มันจะกำหนดค่าเน็ตเวิร์คคอนฟิกูเรชั่นในไฟล์ /etc/netplan/50-cloud-init.yaml 
ผู้อ่านสามารถตรวจสอบได้ว่า Ubuntu ใช้ไฟล์กำหนดเน็ตเวิร์คคอนฟิกูเรชั่นแบบใดโดยใช้คำสั่ง 
<p>
<pre>
$ ls -l /etc/netplan
</pre>
<p>
ในเครื่องวีเอ็มที่สร้างขึ้นโดยระบบ OpenStack การกำหนดค่าจะอยู่ในไฟล์ /etc/netplan/50-cloud-init.yaml 
<p>
<pre>
On host: 
$
$ sudo cat /etc/netplan/50-cloud-init.yaml 
...
network:
  version: 2
  ethernets:
    ens3:
      match:
        macaddress: <b>"fa:16:3e:6b:fc:b8"</b>
      dhcp4: true
      set-name: "ens3"
$
</pre>
หลังจากนั้น กำหนดค่าในไฟล์ /etc/netplan/50-cloud-init.yaml  ดังต่อไปนี้
<p>
<b>ขัอควรระวัง: </b><br>
<i>ในตัวอย่างข้างล่างค่า IP Address และ Mac Address ของวีเอ็มของ นศ อาจต่างจากนี้ 
<ol>
<li>นศ​ต้องจำ <b>IP Address</b> จาก
OpenStack Web interface dashboard 
(ซึ่งเป็น Fixed IP Address ของ network ภายในที่ นศ สร้างขึ้นก่อนหน้า ไม่ไช่ Floating IP Address) ในตัวอย่างข้างล่าง 
สมมุติว่า network มีค่าพารามีเตอร์ดังนี้ นศ ต้องเปลี่ยนเป็นของ network ภายในของ นศ เอง
<ul>
<li>Fixed IP Address ของวีเอ็มคือ 10.0.1.88/24
<li>Gateway IP Address คือ 10.0.1.1
<li>DNS: 8.8.8.8
</ul>
<li>ส่วน <b>Mac Address</b> ให้ใช้ค่าที่ OpenStack กำหนดให้กับวีเอ็ม ที่อยู่ในไฟล์ /etc/netplan/50-cloud-init.yaml 
</ol>
</i>
<p>
<pre>
On host:
$ sudo nano /etc/netplan/50-cloud-init.yaml  
$ sudo chmod 600 /etc/netplan/50-cloud-init.yaml  
$
$ sudo cat /etc/netplan/50-cloud-init.yaml 
...
network:
  version: 2
  ethernets:
    ens3:
      dhcp4: false
  bridges:
    br0:
      macaddress: <b>"fa:16:3e:6b:fc:b8"</b>
      interfaces: [ ens3 ]
      parameters: 
        stp: true
        forward-delay: 0
      addresses: 
      - 10.0.1.88/24
      routes: 
      - to: default
        via: 10.0.1.1
      nameservers:
        addresses: 
        - 8.8.8.8
$
</pre>
<p>
เนื้อหาของไฟล์มีความหมายดังนี้
<ol>
<li>สั่งให้ bridge utility สร้างบริดจ์เสมือนชื่อ br0 ขึ้น
<li>ยกเลิกการกำหนดค่าไอพีแอดเดรสบน ens3 และกำหนดให้ ens3 เป็นอินเตอร์เฟสพอร์ตหนึ่งของ br0 และ
<li>กำหนดให้บริดจ์ br0 เป็นเน็ตเวิร์คอินเตอร์เฟสหลักสำหรับสื่อสารข้อมูลกับเน็ตเวิร์คเกตเวย์ของเครื่องโฮส และกำหนดค่าไอพีแอดเดรสของ br0 ให้เป็น 10.0.1.88 และมี MAC address คือ fa:16:3e:6b:fc:b8 (แทน ens3)
</ol>
<p>
ผู้อ่านต้องออกคำสั่ง sudo netplan apply เพื่อปรับข้อกำหนดภายในของเคอร์เนิลให้ตรงกับข้อกำหนดในไฟล์ดังกล่าว
<p>
<pre>
On host: 
$ sudo netplan apply
$
</pre>
<p>
<b>Trouble Shooting: </b><br>
<i>ถ้า นศ ใช้คำสั่งนี้แล้ว หน้าจอค้างแสดงว่าการกำหนดค่า ในไฟล์ /etc/netplan/50-cloud-init.yaml 
ผิดพลาด ทำให้ไม่สามารถ login เข้าใช้งานผ่านระบบเครือข่ายได้ ดังนั้น นศ ต้องใช้ OpenStack console เพื่อ login เข้าวีเอ็ม 
</i>
<p>
หลังจากนั้น ถ้าผู้อ่านออกคำสั่ง ip addr เพื่อแสดงรายการค่าไอพีแอดเดรสของอินเตอร์เฟสในเครื่องโฮส ผู้อ่านจะเห็นรายการดังนี้
<p>
<pre> 
$ ip addr
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
   link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
...
2: ens3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel master br0 state UP group default qlen 1000
   link/ether <b>fa:16:3e:6b:fc:b8</b> brd ff:ff:ff:ff:ff:ff
...
x: br0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default qlen 1000
   link/ether <b>fa:16:3e:6b:fc:b8</b> brd ff:ff:ff:ff:ff:ff
   inet 10.0.1.88/24 brd 10.0.1.255 scope global br0
...
</pre>
<p>
จากรายการไอพีแอดเดรสข้างต้น ขอให้สังเกตุว่า อินเตอร์เฟส ens3 ไม่มีค่าไอพีแล้ว และค่าไอพี 10.0.1.88 ถูกกำหนดให้เป็นค่าไอพีของอินเตอร์เฟส br0 แทน 
ขอให้สังเกตุว่า Mac Address ของ br0 และ ens3 จะเหมือนกัน
<p>
ผู้อ่าน สามารถใช้คำสั่ง brctl เพื่อจัดการ bridge network บนเครื่อง host และ
<p>
<pre>
$ brctl 
Usage: brctl [commands]
commands:
	addbr     	<bridge>		add bridge
	delbr     	<bridge>		delete bridge
	addif     	<bridge> <device>	add interface to bridge
	delif     	<bridge> <device>	delete interface from bridge
	hairpin   	<bridge> <port> {on|off}	turn hairpin on/off
	setageing 	<bridge> <time>		set ageing time
	setbridgeprio	<bridge> <prio>		set bridge priority
	setfd     	<bridge> <time>		set bridge forward delay
	sethello  	<bridge> <time>		set hello time
	setmaxage 	<bridge> <time>		set max message age
	setpathcost	<bridge> <port> <cost>	set path cost
	setportprio	<bridge> <port> <prio>	set port priority
	show      	[ <bridge> ]		show a list of bridges
	showmacs  	<bridge>		show a list of mac addrs
	showstp   	<bridge>		show bridge stp info
	stp       	<bridge> {on|off}	turn stp on/off
</pre>
<p>
ใช้คำสั่ง "brctl show" เพื่อแสดงว่ามี virtual switch (หรือ Linux bridge) อะไรอยู่บนเครื่อง host ของ ผู้อ่านบ้างซึ่งในตัวอย่างจะเห็นว่ามี br0 อยู่ และมี ens3 เป็นอินเตอร์เฟสพอร์ตหนึ่งของ br0
<p>
<pre>
$ brctl show
bridge name	bridge id		STP enabled	interfaces
br0		8000.008150cf0311	yes		ens3
</pre>

## 2 สร้าง script ให้ VM เชื่อมต่อ 
<p>
ในอันดับถัดไป ผู้อ่านจะได้เรียนรู้การเชื่อมต่อเน็ตเวิร์คอินเตอร์เฟสของวีเอ็มเข้ากับลินุกซ์บริดจ์ แต่ก่อนอื่นผู้เขียนขอแจ้งว่าเครื่องมือที่เราจะใช้ต่อไปในบทนี้เป็นซอฟต์แวร์ของแพคเกจ ifupdown ในระบบ อูบุนตู 16.04 แพคเกจ ifupdown จะถูกใช้เป็นแพคเกจหลักในการกำหนดค่าพารามีเตอร์สำหรับการเชื่อมต่อกับระบบเครือข่ายให้กับเน็ตเวิร์คอินเตอร์เฟสของเครื่อง แต่ในระบบ อูบุนตู 20.04 ซอฟต์แวร์สำหรับกำหนดค่าพารามีเตอร์ดังกล่าวถูกเปลี่ยนให้เป็น netplan แทน การที่ผู้อ่านติดตั้งแพคเกจ ifupdown บนระบบ อูบุนตู 20.04 ทำให้ผู้อ่านสามารถใช้เครื่องมือสำหรับกำหนดค่าพารามีเตอร์สำหรับเชื่อมต่อระบบเครือข่ายของทั้งสองแพคเกจร่วมกันได้ ดังที่เราจะใช้ในบทนี้และบทถัดไป
<p>
ก่อนอื่นผู้อ่านต้องติดตั้ง net-tools แพคเกจ เพื่อติดตั้ง ifconfig utility และเช็คว่าโปรแกรมอยู่ที่ใด ซึ่งในที่นี้จะมีสองที่คือ /usr/sbin/ifconfig และ /sbin/ifconfig
<p>
<pre>
$ sudo apt install net-tools
$ which ifconfig
/usr/sbin/ifconfig
$ ls /sbin/ifconfig
/sbin/ifconfig
</pre>
<p>
หลังจากนั้นทำต่อไปนี้ 
<p>
<pre>
$ mkdir ${HOME}/etc
$ cd ${HOME}/etc
$ nano qemu-ifup
$ chmod 755 qemu-ifup
$
$ cat qemu-ifup
#!/bin/sh
#
switch=br0
/sbin/ifconfig $1 up
/sbin/brctl addif ${switch} $1
$
$ nano qemu-ifdown
$ chmod 755 qemu-ifdown
$ cat ${HOME}/etc/qemu-ifdown
#!/bin/sh
# 
switch=br0
/sbin/ifconfig $1 down
/sbin/brctl delif ${switch} $1
$
</pre>
<p>
เราจะกำหนดให้ qemu เรียกใช้ script เหล่านี้ในตอนต่อไป

## 3 กำหนดค่า Allowed Pairs ใน OpenStack

<a href="https://youtu.be/oCPlSxSR_yw">ดูวิดีโอประกอบ</a>
<p>
เนื่องจาก ใน OpenStack ในกรณีที่ผู้อ่านต้องการรันวีเอ็มายในวีเอ็ม วีเอ็มที่อยู่ภายในจะส่ง packets ซึ่งมีค่า IP address และ Mac Address 
ของวีเอ็มาภายในผ่าน NIC ของวีเอ็มภายนอก ซึ่งปกติแล้ว OpenStack Neutron จะไม่ยอมให้วีเอ็มส่งหรือรับข้อมูล ที่มี IP Address และ Mac Address 
ไม่ตรงกับค่าที่ Assign ให้กับ NIC ของวีเอ็มนั้น ดังนั้นตามปกติแล้ววีเอ็มภายนอกจะไม่ส่งหรือรับข้อมูลต่อให้วีเอ็มภายใน 
<p>
แต่ OpenStack อนุญาตให้ผู้ใช้ทำเช่นนั้นได้ โดยผู้ใช้ต้องกำหนดค่าคู่ของ IP address และ Mac Address ของวีเอ็มภายในแล้ว แจ้งให้ OpenStack Neutron
ทราบและกำหนดค่าไว้ในรายการ Allowed Pairs ของวีเอ็มภายนอก โดยมีขั้นตอนดังต่อไปนี้
<ul>
  <li> Step 1:<br>
<p>
<img width="700" height="350" alt="Screen Shot 2568-11-16 at 03 07 05" src="https://github.com/user-attachments/assets/043f3621-64d6-4838-90b9-dcdc36904eb5" /><p>
กด Instance Name "vm0384" (หรือชื่อวีเอ็มของ นศ)<br><p>
  <li> Step 2:<br>
<p>
<img width="700" height="350" alt="Screen Shot 2568-11-16 at 03 09 47" src="https://github.com/user-attachments/assets/a455cf5b-76df-4fa6-847c-18a371f65e02" />
<p>เลือก Tab interface และเลือก name (ae92325e-5f44) ในภาพ (ของ นศ จะต่างจากตัวอย่างนี้)<br><p>
  <li> Step 3:<br>
<p>
<img width="700" height="350" alt="Screen Shot 2568-11-16 at 03 14 17" src="https://github.com/user-attachments/assets/0a0e9ebb-ca3d-4c15-9616-41408b9a5bb5" />
<p>ให้สังเกตว่า tab ด้ายซ้ายเปลี่ยนเป็น network <br><p>
<img width="700" height="320" alt="Screenshot 2569-04-03 at 23 29 32" src="https://github.com/user-attachments/assets/fccc4780-00d2-4b04-8487-307e47f614d1" />
<p>เลือก tab Allowed Pairs และกด "Add Allowed Address Pair"<br><p>
  <li> Step 4:<br>
<p>
<img width="700" height="350" alt="Screen Shot 2568-11-16 at 03 19 05" src="https://github.com/user-attachments/assets/2fe41a65-0aef-49a9-b135-296fa4f931fb" />
<p> กำหนดค่า Fixed IP Address และ Mac Address ของวีเอ็มภายในที่ นศ​จะสร้างขึ้น (ในตอนถัดไป) <b>นศ จะต้องกำหนดค่าเหล่านี้เอง ในส่วน IP Address ให้เลือกค่า Fixed IP Address ค่าหนึ่งที่ยังไม่ถูกใช้ เช่น 10.0.1.188 ส่วน Mac Addrsss ให้กำหนดค่าที่ไม่ซ้ำกับ Mac Address อื่นใน network ภายใน ซึ่งวีธีง่ายๆวิธีหนึ่งคือ สมมุติว่า OPenStack แจก Fixed IP Address ให้วีเอ็มของมันคือ "fa:16:3e:6b:fc:b8" เราอาจเปลี่ยนค่า 16 bits เริ่มต้นจาก ของที่ OpenStack แจกให้เป็น "00:02" (หรือ "00:01" หรือแบบอื่น หรือจะเปลี่ยนส่วนอื่นด้วยก็ได้) ดังนั้นจะได้ MAC address ที่จะให้กับวีเอ็มภายในคือ "00:02:3e:6b:fc:b8" เป็นต้น</b> เสร็จแล้วให้กด กด Submit<br><p>
  <li> Step 5:<br>
<p>
<img width="871" height="434" alt="Screen Shot 2568-11-16 at 03 25 27" src="https://github.com/user-attachments/assets/83d3a31f-7304-419a-8b0d-3ec394c18765" />
ได้ค่า Allowed Pair ดังภาพ (ตัวอย่าง) <br><p>
</ul>
<b>ผู้อ่านต้องจำค่า IP address และ MAC address ใน Allowed Pair นี้เพื่อใช้กำหนดให้เป็นค่า IP และ MAC address ของ NIC ของวีเอ็มที่จะรันภายใน วีเอ็มที่สร้างโดย OpenStack</b>