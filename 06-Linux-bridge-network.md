# 06. การเชื่อมต่อ คิวอีมู เข้ากับ L2 Network ด้วยลินุกซ์บริดจ์

<p>
<table border="1">
<tr>
<td><a href="https://youtu.be/mR3dm4yhhUg">วิดีโอประกอบคำอธิบายสำหรับเครื่องโฮสต์ที่รัน Ubuntu 20.04</a></td>
</tr>
<tr>
<td><a href="https://youtu.be/jY7wOifLaN4">วิดีโอประกอบคำอธิบายสำหรับเครื่องโฮสต์ที่รัน Ubuntu 22.04/24.04 ตอน 1</a></td>
</tr>
<tr>
<td><a href="https://youtu.be/bdaGf11Fats">วิดีโอประกอบคำอธิบายสำหรับเครื่องโฮสต์ที่รัน Ubuntu 22.04/24.04 ตอน 2</a></td>
</tr>
</table>
<p>
ในกรณีที่ผู้อ่านต้องการเข้าถึงวีเอ็มจากระบบเครือข่ายได้และต้องการให้วีเอ็มมีค่าไอพีแอดเดรสที่อยู่ในระบบเครือข่ายเลเยอร์สอง (L2) เดียวกันกับเครื่องโฮสต์ (10.100.20.151) ผู้อ่าน สามารถกำหนดให้วีเอ็มใช้ระบบเครือข่ายแบบลินุกซ์บริดจ์ (Linux Bridge) ซึ่งมีลักษณะการเชื่อมต่อระหว่างวีเอ็มกับระบบเครือข่ายภายนอกดังภาพที่ 1 ระบบเครือข่ายแบบลินุกซ์บริดจ์เป็นระบบเครือข่ายภายในของระบบปฏิบัติการลินุกซ์ที่อนุญาตให้ผู้ใช้สร้างบริดจ์เสมือนที่ใช้เชื่อมต่อวีเอ็มภายในระบบลินุกซ์ ซึ่งผู้อ่านสามารถเชื่อมต่อเครื่องโฮสต์เข้ากับลินุกซ์บริดจได้ด้วย ซึ่งจะส่งผลให้เครื่องโฮสต์และวีเอ็มภายในโฮสต์ใช้งานระบบเครือข่ายและซับเน็ตเดียวกัน ในภาพ 1 สมมุติว่าเราสร้างบริดจ์ชื่อ br0 ซึ่งจะเชื่อมต่อกับเน็ตเวิร์คอินเตอร์เฟส ens3 ของเครื่องโฮสต์เพื่อติดต่อสื่อสารกับระบบเครือข่ายภายนอกและ เชื่อมต่อกับเครื่องโฮสต์ที่มีไอพีคือ 10.100.20.151 และเครื่องวีเอ็มที่มีค่าไอพีคือ 10.100.20.201
<p>
<table><tr><td>
<img hight=350 width=525 src="https://github.com/kasidit/runQemu/blob/master/documents/qemuBridgenetwork2.png">
</td></tr><tr><td>
ภาพที่ 1 
</td></tr></table>
<p>
<h2>6.1 ติดตั้งลินุกซ์บริดจ์และสร้างบริดจ์เสมือน</h2>
<p>
บนเครื่อง host 10.100.20.151 ผู้เขียนจะใช้คำสั่งต่อไปนี้เพื่อติดตั้ง bridge util tool และ ifupdown แพคเกจ 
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
เนื่องจากระบบ อูบุนตู 20.04 และ 22.04/24.04 ใช้ netplan เพื่อกำหนดค่าไอพีแอดเดรสให้วีเอ็ม ซึ่งระบบ netplan สามารถใช้ลินุกซ์บริดจ์สร้างอุปกรณ์บริดจ์เสมือนขึ้นและเชื่อมต่ออินเตอร์เฟสเข้ากับบริดจ์เสมือนนี้ได้ ในคำอธิบายต่อไปนี้ผู้เขียนจะแยกคำอธิบายเป็น 2 กรณี คือกรณที่เครื่องโฮสต์รัน Ubuntu 20.04 และ 22.04 เนื่องจากทั้งสองใช้ netplan ต่างเวอร์ชั่นกันและมีความแตกต่างในรายละเอียดการกำหนดค่า Mac Address ให้แต่ bridge interfaces
<p>
<details>
<summary>Click ในกรณีที่ OS ของเครื่องโฮสต์คือ Ubuntu 20.04</summary>
<p>
ก่อนที่จะสร้างและกำหนดค่าบริดจ์เสมือนด้วย netplan ผู้อ่านสามารถเรียกดูเนื้อหาของไฟล์ /etc/netplan/00-installer-config.yaml ได้ดังนี้
<p>
<pre>
On host: 
$ cat /etc/netplan/00-installer-config.yaml 
...
network:
  ethernets:
    ens3:
      addresses:
        - 10.100.20.151/24
      gateway4: 10.100.20.1
      nameservers: 
        addresses: 
        - 8.8.8.8
        search: 
        - tu.ac.th
  version: 2
$
</pre>
หลังจากนั้น ผู้อ่านสามารถเปลี่ยนเนื้อหาของไฟล์ให้เป็นดังต่อไปนี้ 
<p>
<pre>
On host:
$ sudo nano /etc/netplan/00-installer-config.yaml
$ cat /etc/netplan/00-installer-config.yaml
# This is the network config written by 'subiquity'
network:
  ethernets:
    ens3:
      dhcp4: false
  bridges:
    br0: 
      interfaces: [ ens3 ]
      parameters:
        stp: true
        forward-delay: 0
      addresses:
        - 10.100.20.151/24
      gateway4: 10.100.20.1
      nameservers: 
        addresses: 
        - 8.8.8.8
  version: 2
$
</pre>
หลังจากนั้น
ผู้อ่านต้องออกคำสั่ง sudo netplan apply เพื่อปรับข้อกำหนดภายในของเคอร์เนิลให้ตรงกับข้อกำหนดในไฟล์ดังกล่าว
<p>
<pre>
On host: 
$ sudo netplan apply
$
</pre>
<p>
หลังจากนั้น ถ้าผู้อ่านออกคำสั่ง ip addr เพื่อแสดงรายการค่าไอพีแอดเดรสของอินเตอร์เฟสในเครื่องโฮส ผู้อ่านจะเห็นรายการดังนี้
<p>
<pre> 
$ ip addr
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
...
2: ens3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel master br0 state UP group default qlen 1000
    link/ether <b>00:81:50:cf:03:11</b> brd ff:ff:ff:ff:ff:ff
...
x: br0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default qlen 1000
    link/ether <b>00:81:50:cf:03:11</b> brd ff:ff:ff:ff:ff:ff
    inet 10.100.20.151/24 brd 10.100.20.255 scope global br0
...
</pre>
<p>
จากรายการไอพีแอดเดรสข้างต้น ขอให้สังเกตุว่า อินเตอร์เฟส ens3 ไม่มีค่าไอพีแล้ว และค่าไอพี 10.100.20.151 ถูกกำหนดให้เป็นค่าไอพีของอินเตอร์เฟส br0 แทน
แต่ขอให้ ผู้อ่านสังเกตุว่า ใน Ubuntu 20.04 Mac Address ของ br0 จะเป็นค่าเดียวกับ Mac address ของ ens3 (<b>00:81:50:cf:03:11</b) 
ซึ่งไม่เป็นปัญหาเพราะ ens3 กลายเป็น Port หนึ่งของ br0 switch แล้วและ Sys Admin ไม่สามารถกำหนดให้มันมี Ip Address สำหรับสื่อสารบนระบบเครือข่ายได้
<p>
<b>จบ กรณีของ Ubuntu 20.04 </b>
</details>
<p>
<details>
<summary>Click ในกรณีที่ OS ของเครื่องโฮสต์คือ Ubuntu 22.04 หรือ 24.04</summary>
<p>
ก่อนอื่นใน Ubuntu 22.04 และ 24.04 ระบบที่ติดตั้งโฮสต์โอเอสอาจกำหนดค่าเน็ตเวิร์คคอนฟิกูเรชั่นในไฟล์ /etc/netplan/00-installer-config.yaml หรือ 
/etc/netplan/50-cloud-init.yaml ขึ้นอยู่กับซอฟต์แวร์ที่กำหนดค่าเน็ตเวิร์คคอนฟิกูเรชั่น ถ้า Ubuntu ใช้ระบบ subiquity มันจะกำหนดค่าในไฟล์ 
/etc/netplan/00-installer-config.yaml แต่ถ้าใช้ cloud-init มันจะกำหนดค่าเน็ตเวิร์คคอนฟิกูเรชั่นในไฟล์ /etc/netplan/50-cloud-init.yaml 
ผู้อ่านสามารถตรวจสอบได้ว่า Ubuntu ใช้ไฟล์กำหนดเน็ตเวิร์คคอนฟิกูเรชั่นแบบใดโดยใช้คำสั่ง 
<p>
<pre>
$ ls -l /etc/netplan
</pre>
<p>
ในกรณีที่ระบบ Ubuntu ที่ผู้อ่านติดตั้งใช้ /etc/netplan/50-cloud-init.yaml ผู้อ่านจะต้อง modify ไฟล์นี้เพื่อกำหนดค่าให้เครื่องโฮสต์สร้าง bridge interfaces 
แบบเดียวกับที่ทำบนกับไฟล์ /etc/netplan/00-installer-config.yaml ดังที่จะได้กล่าวถึงต่อไป แต่ในกรณีของ 50-cloud-init.yaml หลังจากที่เปลี่ยนแปลงค่าแล้ว
ผู้อ่านต่้องใช่คำสั่งต่อไปนี้ เพื่อป้องกันไม่ให้ net-cloud เปลี่ยนค่าเน็ตเวิร์คคอนฟิกูเรชั่นกลับเป็นของเดิมหลังจาก Reboot เครื่อง
<p>
<pre>
$ sudo su
# echo "network: {config: disabled}" > /etc/cloud/cloud.cfg.d/99-disable-network-config.cfg
# exit
$
</pre>
<p>
การเปลี่ยนแปลงต่อไปนี้จะทำเหมือนกัน ทั้งในไฟล์ /etc/netplan/00-installer-config.yaml และ /etc/netplan/50-cloud-init.yaml
<p>
สำหรับเครื่องโฮสต์ที่ใช้ Ubuntu 22.04/24.04 ระบบจะกำหนดให้ ens3 มีค่า IP Address และ Network configuration เบื้องต้นดังนี้ 
ขอให้ผู้อ่านสังเกตุว่า ระบบ netplan บน Ubuntu 22.04/24.04 เลิกใช้ข้อความคีย์เวิร์ด gateway4: ผู้อ่านต้องกำหนดค่า IP ของเร้าเตอร์เกตุเวย์โดยใช้คีย์เวิร์ด routes: 
แทน
<pre>
On host: 
$
$ sudo cat /etc/netplan/00-installer-config.yaml 
...
network:
  ethernets:
    ens3:
      addresses:
        - 10.100.20.151/24
      routes: 
        - to: default
          via: 10.100.20.1
      nameservers: 
        addresses: 
        - 8.8.8.8
        search: 
        - tu.ac.th
  version: 2
$
</pre>
<p>
นอกจากนั้น ระบบลินุกซ์บริดจ์ บน Ubuntu 22.04 จะกำหนดค่า Mac Address ของ Bridge Interfaces ใหม่โดยอ้างอิงค่าในไฟล์ /etc/machine-id และชื่อของ 
Bridge Interface ที่ผู้ใช้กำหนด ยกตัวอย่างเช่น ในกรณีที่ผู้อ่านจะกำหนดให้ Host OS ใช้ชื่อของลินุกซ์บริดจ์ (สมมุติว่าชื่อ br0) ระบบลินุกซ์บริดจ์จะสร้าง Mac Address
ใหม่ให้กับ br0 
<p>
การกำหนดค่าเช่นนี้ อาจทำให้เกิดปัญหาขึ้น ในกรณีที่ผู้ใช้ สร้างดิสค์อิมเมจของเครื่องโฮสต์โดยการ copy ดิสค์อิมเมจมาจากดิสค์อิมเมจเริ่มต้นเดียวกัน ซึ่งดิสค์อิมเมจเหล่านั้น
จะมีค่า /etc/machine-id เหมือนกัน ซึ่งเมื่อผู้อ่านสร้าง Bridge Interface ที่มีชื่อเหมือนกัน เช่น br0 บนเครื่องโฮสค์เหล่านั้น จะส่งผลให้ระบบลินุกซ์บริดจ์สร้าง
Mac Address ที่มีค่าเหมือนกันได้ 
<p> 
ด้วยเหตุนี้ เมื่อสร้าง Bridge Interfaces ผู้อ่านจึงต้องตรวจสอบให้มั่นใจว่าค่า MAC Address ของอินเตอร์เฟส (เช่น br0) ไม่ซ้ำกับ MAC Address 
ของเน็ตเวิร์คอินเตอร์เฟสอื่นในระบบ LAN ซึ่งถ้ามี MAC address ซ้ำจะทำให้เครื่อง Host ไม่สามารถสื่อสารกับเครื่องที่มี MAC address ซ้ำกับมันได้ 
<p>
การป้องกันไม่ให้ระบบลินุกซ์บริดจ์กำหนดค่า MAC Address ของ br0 ซ้ำกับเครื่องโฮสต์หรือวีเอ็มอื่นในระบบ LAN มีสองวิธี
<p>
<b>วิธีที่ 1:</b>
<p>
ในกรณีที่ผู้อ่านต้องการให้ระบบลินุกซ์บริดจ์กำหนดค่า MAC Address ให้กับ br0 โดยอัตโนมัติ ระบบลินุกซ์บริดจะพิจารณากำหนดค่า MAC Address โดยใช้
ชื่อของลินุกซ์บริดจ์อินเตอร์เฟสและค่าในไฟล์ /etc/machine-id ถ้าเครื่องโฮสต์สองเครื่องใดๆมีค่า /etc/machine-id เท่ากันและใช้ชื่อลินุกซ์บริดจ์อินเตอร์เฟส
เท่ากับ br0 เหมือนกัน ระบบลินุกซ์บริดจ์จะกำหนดให้ MAC Address ของ br0 บนทั้งสองเครื่องเหมือนกัน (สถานะการณ์นี้สามารถเกิดได้ถ้าผู้อ่านสร้างเครื่องโฮสต์
โดยการ Clone ดิสค์อิมเมจจากโฮสต์เครื่องหนึ่งมายังอีกเครื่องหนึ่ง) ดังนั้นผู้อ่านสามารถป้องกันสถานะการณ์นี้ได้โดยการลบไฟล์ /etc/machine-id นี้แล้วสร้างใหม่
พร้อมทั้งกำหนดค่าตัวเลข Random Number ให้กับไฟล์นี้
<pre>
$ sudo rm /etc/machine-id
$ sudo dbus-uuidgen --ensure=/etc/machine-id
</pre>
ผู้อ่านต้องตรวจสอบด้วยว่า Host OS มีไฟล์ /var/lib/dbus/machine-id หรือไม่ ถ้ามี ค่าของไฟล์ /etc/machine-id และ /var/lib/dbus/machine-id 
จะต้องเหมือนกัน (ใน Ubuntu 22.04 ไฟล์ /var/lib/dbus/machine-id คือ Symbolic link ไปที่ /etc/machine-id) (จากการทดสอบชองผู้เขียน 
ในช่วงเดือน ตุลาคม 2567 ระบบลินุกซ์บริดจ์จำเป็นต้องอ้างอิงไฟล์ /etc/machine-id นี้จึงจะปฏิบัติงานได้)
<p>
หลังจากนั้น กำหนดค่าในไฟล์ 00-installer-config.yaml ดังต่อไปนี้
<p>
<pre>
On host:
$ sudo nano /etc/netplan/00-installer-config.yaml 
$ sudo chmod 600 /etc/netplan/00-installer-config.yaml 
$
$ sudo cat /etc/netplan/00-installer-config.yaml
...
network:
  ethernets:
    ens3:
      dhcp4: false
  bridges:
    br0: 
      interfaces: [ ens3 ]
      parameters:
        stp: true
        forward-delay: 0
      addresses:
      - 10.100.20.151/24
      routes: 
      - to: default
        via: 10.100.20.1
      nameservers: 
        addresses: 
        - 8.8.8.8
  version: 2
$
</pre>
<p>
เนื้อหาของไฟล์ 00-installer-config.yaml ใหม่ข้างต้น มีความหมายดังนี้
<ol>
<li>สั่งให้ bridge utility สร้างบริดจ์เสมือนชื่อ br0 ขึ้น
<li>ยกเลิกการกำหนดค่าไอพีแอดเดรสบน ens3 และกำหนดให้ ens3 เป็นอินเตอร์เฟสพอร์ตหนึ่งของ br0 และ
<li>กำหนดให้บริดจ์ br0 เป็นเน็ตเวิร์คอินเตอร์เฟสหลักสำหรับสื่อสารข้อมูลกับเน็ตเวิร์คเกตเวย์ของเครื่องโฮส และกำหนดค่าไอพีแอดเดรสของ br0 ให้เป็น 10.100.20.151 (แทน ens3)
</ol>
<p>
<p>
หลังจากผู้อ่านดำเนินการตาม <b>วิธีที่ 1 </b>ข้างต้นแล้ว 
ผู้อ่านต้องออกคำสั่ง sudo netplan apply เพื่อปรับข้อกำหนดภายในของเคอร์เนิลให้ตรงกับข้อกำหนดในไฟล์ดังกล่าว
<p>
<pre>
On host: 
$ sudo netplan apply
$
</pre>
<p>
หลังจากนั้น ถ้าผู้อ่านออกคำสั่ง ip addr เพื่อแสดงรายการค่าไอพีแอดเดรสของอินเตอร์เฟสในเครื่องโฮส ผู้อ่านจะเห็นรายการดังนี้
<p>
<pre> 
$ ip addr
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
   link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
...
2: ens3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel master br0 state UP group default qlen 1000
   link/ether <b>00:37:70:67:01:13</b> brd ff:ff:ff:ff:ff:ff
...
x: br0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default qlen 1000
   link/ether <b>12:48:a8:1c:4b:e7</b> brd ff:ff:ff:ff:ff:ff
   inet 10.100.20.151/24 brd 172.16.255.255 scope global br0
...
</pre>
<p>
จากรายการไอพีแอดเดรสข้างต้น ขอให้สังเกตุว่า อินเตอร์เฟส ens3 ไม่มีค่าไอพีแล้ว และค่าไอพี 10.100.20.151 ถูกกำหนดให้เป็นค่าไอพีของอินเตอร์เฟส br0 แทน 
ขอให้สังเกตุว่า Mac Address ของ br0 และ ens3 จะไม่เหมือนกัน
<b>จบวิธีที่ 1</b>
<p>
<b>วิธีที่ 2:</b>
<p>
ผู้อ่านกำหนดค่า macaddress ในไฟล์ 00-installer-config.yaml ของ netplan ซึ่งในกรณีนี้ ผู้อ่านต้องเป็นผู้กำหนดค่าของ MAC Address เองและมั่นใจว่าไม่ซ้ำ
กับของเครื่องอื่น ดังตัวอย่างต่อไปนี้
<pre>
On host:
$ sudo nano /etc/netplan/00-installer-config.yaml
$ sudo chmod 600 /etc/netplan/00-installer-config.yaml 
$
$ sudo cat /etc/netplan/00-installer-config.yaml
...
network:
  ethernets:
    ens3:
      dhcp4: false
  bridges:
    br0: 
      macaddress: <b>00:37:70:ef:ef:13</b>
      interfaces: [ ens3 ]
      parameters:
        stp: true
        forward-delay: 0
      addresses:
        - 10.100.20.151/24
      routes: 
      - to: default
        via: 10.100.20.1
      nameservers: 
        addresses: 
        - 8.8.8.8
  version: 2
$
</pre>
<p>
หลังจากผู้อ่านดำเนินการตาม <b>วิธีที่ 2</b> ข้างต้นแล้ว 
ผู้อ่านต้องออกคำสั่ง sudo netplan apply เพื่อปรับข้อกำหนดภายในของเคอร์เนิลให้ตรงกับข้อกำหนดในไฟล์ดังกล่าว
<p>
<pre>
On host: 
$ sudo netplan apply
$
</pre>
<p>
หลังจากนั้น ถ้าผู้อ่านออกคำสั่ง ip addr เพื่อแสดงรายการค่าไอพีแอดเดรสของอินเตอร์เฟสในเครื่องโฮส ผู้อ่านจะเห็นรายการดังนี้
<p>
<pre> 
$ ip addr
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
   link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
...
2: ens3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel master br0 state UP group default qlen 1000
   link/ether <b>00:37:70:67:01:13</b> brd ff:ff:ff:ff:ff:ff
...
x: br0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default qlen 1000
   link/ether <b>00:37:70:ef:ef:13</b> brd ff:ff:ff:ff:ff:ff
   inet 10.100.20.151/24 brd 172.16.255.255 scope global br0
...
</pre>
<p>
จากรายการไอพีแอดเดรสข้างต้น ขอให้สังเกตุว่า อินเตอร์เฟส ens3 ไม่มีค่าไอพีแล้ว และค่าไอพี 10.100.20.151 ถูกกำหนดให้เป็นค่าไอพีของอินเตอร์เฟส br0 แทน 
ขอให้สังเกตุว่า Mac Address ของ br0 และ ens3 จะไม่เหมือนกัน (<b>00:37:70:67:01:13</b> v.s. <b>00:37:70:ef:ef:13</b>)
<b>จบวิธีที่ 2</b>
<p>
<b>จบ กรณีของ Ubuntu 22.04/24.04 </b>
</details>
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
<p>
<h2>6.2 การกำหนดให้ คิวอีมู เชื่อมต่อและใช้งานลินุกซ์บริดจ์</h2>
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
/sbin/ifconfig $1 0.0.0.0 promisc up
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
ในสคริปต์ที่เรียกคิวอีมูให้สร้างและรันวีเอ็ม มีพารามีเตอร์ของโปรแกรม qemu-system-x86_64 ที่ผู้อ่านจะต้องเปลี่ยนแปลงดังนี้
<ol>
<li>ผู้อ่านต้องระบุชื่อสคริปต์ทั้งสองในออปชั่น -netdev "script" และ "downscript" ดังแสดงในสคริปต์ตัวอย่างข้างล่าง และในสคริปต์ตัวอย่างข้างล่าง เราจะระบุค่าไอดี (id) ของอุปกรณ์เครือข่ายเสมือน (network device) ของวีเอ็มให้ชื่อ “hostnet10” (ผู้อ่านสามารถกำหนดเป็นข้อความอื่นก็ได้) ค่าไอดีนี้จะเป็นตัวเชื่อมข้อกำหนดเกี่ยวกับอุปกรณ์แทปอินเตอร์เฟสที่สร้างขึ้นด้วยออปชั่น -netdev เข้ากับข้อกำหนดเกี่ยวกับไดรเวอร์และค่าแมคแอดเดรส (MAC Address เช่น "00:43:80:00:01:51") ในออปชั่น -device เข้าด้วยกัน
<li>พารามีเตอร์ "-device virtio-net-pci" หมายความว่า ผู้อ่านแจ้งให้เกสท์โอเอสทราบว่าต้องการใช้ virtio ไดร์เวอร์ ซึ่งเป็นไดร์เวอร์แบบ driver-level I/O virtualization ซึ่งเกสท์โอเอสจะเรียกใช้พร้อนเอ็นด์ไดรเวอร์ (front-end driver) เพื่อส่งผ่านข้อมูลมายังแบคเอ็นด์ไดร์เวอร์ (backend-driver) ของโฮสโอเอสโดยตรงแทนที่จะส่งผ่านข้อมูลให้เน็ตเวิร์คอินเตอร์เฟสไดร์เวอร์ของเกสท์โอเอสประมวลผลแล้วส่งต่ออินเตอร์เน็ตแพคเกตให้ไดร์เวอร์ของโฮสโอเอสประมวลผลอีกครั้งหนึ่ง การใช้ virtio เป็นการประมวลผลวีเอ็มแบบพาราเวอร์ชวลไลเซชั่นแบบหนึ่ง
</ol>
<p>
<pre>
$ cd
$ cd scripts
$ cp runQemu-on-base-qcow2-ovl.sh runQemu-on-br-network.sh
$ nano runQemu-on-br-network.sh
$ cat runQemu-on-br-network.sh
#!/bin/bash
numsmp="4"
memsize="4G"
imgloc=${HOME}/images
isoloc=${HOME}/images
imgfile="ubuntu2204qcow2.ovl" # or ubuntu2004qcow2.ovl or any other guest OS images
exeloc="/usr/bin"
#
sudo -b ${exeloc}/qemu-system-x86_64 \
     -enable-kvm -smp ${numsmp} \
     -m ${memsize} \
     -drive file=${imgloc}/${imgfile},format=qcow2 \
     -boot c \
     -vnc :95 \
     -netdev type=tap,script=${HOME}/etc/qemu-ifup,downscript=${HOME}/etc/qemu-ifdown,id=hostnet10 \
     -device virtio-net-pci,romfile=,netdev=hostnet10,mac=<b>00:43:80:00:01:51</b>
$
</pre>
<p>
หลังจากนั้นให้รันวีเอ็ม
<p>
<pre>
$ ./runQemu-on-br-network.sh
</pre>
<p>
เมื่อวีเอ็มเริ่มต้นการทำงาน เกสท์โอเอส คืออูบุนตู ในที่นี้จะกำหนดค่าไอพีของวีเอ็ม ตามปกติแล้วการกำหนดค่าไอพีโดยดีฟอลต์ของอูบุนตู จะใช้ดีเอชซีพีโปรโตคอล (DHCP Protocol) ดังนั้นการกำหนดค่าไอพีเมื่อวีเอ็มเริ่มต้นการทำงานจะทำให้เกิดสถานการณ์ที่เป็นไปได้สองสถานการณ์ขึ้นอยู่กับระบบเครือข่าย L2 ที่วีเอ็มเชื่อมต่อด้วย ดังต่อไปนี้ 
<ol>
<li>ในกรณีที่ระบบเครือข่ายใช้ดีเอชซีพีโปรโตคอลเพื่อแจกค่าไอพีเกสท์โอเอส (ซึ่งรันดีเอชซีพีไคลเอนต์โดยดีฟอลต์) วีเอ็มจะได้รับการกำหนดค่าไอพีจากดีเอชซีพีเซิร์ฟเวอร์โดยอัตโนมัติ 
<li>แต่ในกรณีที่ระบบเครือข่ายไม่ได้ใช้ดีเอชซีพีโปรโตคอล เกสท์โอเอสจะไม่สามารถติดต่อกับดีเอชซีพีเซิร์ฟเวอร์ได้และจะรอประมาณ 5 นาที ก่อนที่จะข้ามการกำหนดระบบเครือข่าย เข้าสู่การล็อกอิน หลังจากผู้ใช้ล็อกอินแล้วผู้ใช้ต้องกำหนดค่าไอพีแอดเดรสให้วีเอ็มด้วยตนเอง (สมมุตอว่าระบบเครือข่ายที่ผู้อ่านใช้ในการทดลองนี้เป็นระบบเครือข่ายประเภทนี้)
</ol>
อย่างไรก็ตามไม่ว่าจะเป็นกรณีใดข้างต้น หลังจากรันวีเอ็ม ผู้อ่านจะต้องใช้วีเอ็นซีคอนโซลเพื่อล็อกอินเข้าสู่วีเอ็ม (ซึ่งสามารถเข้าถึงที่ vnc endpoint 10.100.20.151:95) และกำหนดค่าไอพีให้กับวีเอ็ม ในตัวอย่างข้างล่าง 
<p>
<details>
<summary>Click ในกรณีที่ Guest OS ของเครื่องวีเอ็มคือ Ubuntu 20.04</summary>
<p>
<pre>
On vm: 
vm$ cat /etc/netplan/00-installer-config.yaml
...
network:
  ethernets:
    ens3:
      dhcp4: true
  version: 2
$
$ sudo nano /etc/netplan/00-installer-config.yaml
$ cat /etc/netplan/00-installer-config.yaml
...
network:
  ethernets:
    ens3:
      dhcp4: false
      addresses:
        - 10.100.20.201/24
      gateway4: 10.100.20.1
      nameservers: 
        addresses:
          - 8.8.8.8
        search:
          - tu.ac.th
  version: 2
$ 
</pre>
<p>
ในคำสั่งข้างต้น ผู้อ่านจะกำหนดค่าไอพีแบบ static คือกำหนดให้การใช้ DHCP protocol เป็น false และกำหนดให้อินเตอร์เฟส ens3 มีค่าไอพีแอดเดรสเป็น 10.100.20.201/24 (ซึ่งเป็นไอพีที่อยู่ในซับเน็ตเดียวกันกับเครื่องโฮสต์) พร้อมทั้งกำหนดค่าเกตเวย์และเนมเซิร์ฟเวอร์ 
<p>
หลังจากนั้นในคำสั่งข้างล่าง ผู้อ่านจะออกคำสั่งให้เคอร์เนิลเปลี่ยนข้อมูลเน็ตเวิร์คสแตกให้เหมือนกับที่กำหนดในไฟล์ /etc/netplan/00-installer-config.yaml ซึ่งเมื่อผู้อ่านใช้คำสั่ง ip addr เช็คค่าไอพีแอดเดรสของอินเตอร์เฟสในวีเอ็ม ผู้อ่านจะพบว่าไอพีแอดเดรสของ ens3 คือ 10.100.20.201
<p>
<pre>
$ <b>sudo netplan apply</b>
$ 
$ ip addr
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
...
2: ens3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether 00:43:80:00:01:51 brd ff:ff:ff:ff:ff:ff
    inet <b>10.100.20.201/24</b> brd 10.100.20.255 scope global ens3
...
$
</pre>
<p>
จากเครื่องโฮส 10.100.20.151 (หรือเครื่องคอมพิวเตอร์อื่นที่สามารถเข้าถึงสับเน็ต 10.100.20.0/24 ได้) ผู้อ่านสามารถใช้ ssh ล็อกอินเข้าสู่เครื่องวีเอ็มได้โดยตรงด้วยคำสั่ง 
<p>
<pre>
$ ssh openstack@10.100.20.201
</pre>
<b>จบกรณี Ubuntu 20.04</b>
</details>
<details>
<summary>Click ในกรณีที่ Guest OS ของเครื่องวีเอ็มคือ Ubuntu 22.04/24.04</summary>
<p>
สำหรับ กรณีที่ Guest OS ของวีเอ็มคือ Ubuntu 22.04/24.04 <br>
<p>
เมื่อใช้ Ubuntu 22.04 ระบบ netplan อาจกำหนดค่าเน็ตเวิร์คคอนฟิกูเรชั่นในไฟล์ /etc/netplan/00-installer-config.yaml หรือไฟล์ 
/etc/netplan/50-cloud-init.yaml (ระบบ cloud-init เป็นผู้กำหนด) 
<p>
<b>ในกรณีที่ 1</b> ที่ netplan ใช้ไฟล์ /etc/netplan/00-installer-config.yaml
<p>
<pre>
On vm: 
vm$ cat /etc/netplan/00-installer-config.yaml
...
network:
  ethernets:
    ens3:
      dhcp4: true
  version: 2
$
$ sudo nano /etc/netplan/00-installer-config.yaml
$ sudo chmod 600 /etc/netplan/00-installer-config.yaml 
$
$ cat /etc/netplan/00-installer-config.yaml
...
network:
  ethernets:
    ens3:
      dhcp4: false
      addresses:
        - 10.100.20.201/24
      routes: 
        - to: default
          via: 10.100.20.1    
      nameservers: 
        addresses:
          - 8.8.8.8
        search:
          - tu.ac.th
  version: 2
$ 
</pre>
<p>
ในคำสั่งข้างต้น ผู้อ่านจะกำหนดค่าไอพีแบบ static คือกำหนดให้การใช้ DHCP protocol เป็น false และกำหนดให้อินเตอร์เฟส ens3 มีค่าไอพีแอดเดรสเป็น 10.100.20.201/24 (ซึ่งเป็นไอพีที่อยู่ในซับเน็ตเดียวกันกับเครื่องโฮสต์) พร้อมทั้งกำหนดค่าเกตเวย์และเนมเซิร์ฟเวอร์ 
<p>
หลังจากนั้นในคำสั่งข้างล่าง ผู้อ่านจะออกคำสั่งให้เคอร์เนิลเปลี่ยนข้อมูลเน็ตเวิร์คสแตกของเครื่องวีเอ็มให้เหมือนกับที่กำหนดในไฟล์ /etc/netplan/00-installer-config.yaml ซึ่งเมื่อผู้อ่านใช้คำสั่ง ip addr เช็คค่าไอพีแอดเดรสของอินเตอร์เฟสในวีเอ็ม ผู้อ่านจะพบว่าไอพีแอดเดรสของ ens3 คือ 10.100.20.201
<p>
<pre>
$ <b>sudo netplan apply</b>
$ 
$ ip addr
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
...
2: ens3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether <b>00:43:80:00:01:51</b> brd ff:ff:ff:ff:ff:ff
    inet <b>10.100.20.201/24</b> brd 10.100.20.255 scope global ens3
...
$
</pre>
<p>
จากเครื่องโฮส 10.100.20.151 (หรือเครื่องคอมพิวเตอร์อื่นที่สามารถเข้าถึงสับเน็ต 10.100.20.0/24 ได้) ผู้อ่านสามารถใช้ ssh ล็อกอินเข้าสู่เครื่องวีเอ็มได้โดยตรงด้วยคำสั่ง 
<p>
<pre>
$ ssh openstack@10.100.20.201
</pre>
<p>
<b>จบกรณีที่ 1</b>
<p>
<b>ในกรณีที่ 2</b> ที่ netplan ใช้ไฟล์ /etc/netplan/50-cloud-init.yaml 
<p>
ข้อความดั้งเดิมในไฟล์ได้แก่
<pre>
$ sudo cat /etc/netplan/50-cloud-init.yaml 
# This file is generated from information provided by the datasource.  Changes
# to it will not persist across an instance reboot.  To disable cloud-init's
# network configuration capabilities, write a file
# <b>/etc/cloud/cloud.cfg.d/99-disable-network-config.cfg</b> with the following:
# network: {config: disabled}
network:
    ethernets:
        ens3:
            dhcp4: true
    version: 2
$ 
</pre>
ผู้อ่านจะต้องเปลี่ยนให้เป็น Static IP address คือ 
<p>
<pre>
$
$ sudo nano /etc/netplan/50-cloud-init.yaml 
$ sudo chmod 600 /etc/netplan/50-cloud-init.yaml 
$
$ sudo cat /etc/netplan/50-cloud-init.yaml 
# This file is generated from information provided by the datasource.  Changes
# to it will not persist across an instance reboot.  To disable cloud-init's
# network configuration capabilities, write a file
# /etc/cloud/cloud.cfg.d/99-disable-network-config.cfg with the following:
# network: {config: disabled}
network:
    ethernets:
        ens3:
            dhcp4: false
            addresses: 
              - 10.100.20.201/24
            routes: 
              - to: default
                via: 10.100.20.1 
            nameservers:
              addresses:
                - 8.8.8.8
    version: 2
</pre>
<p>
ในคำสั่งข้างต้น ผู้อ่านจะกำหนดค่าไอพีแบบ static คือกำหนดให้การใช้ DHCP protocol เป็น false และกำหนดให้อินเตอร์เฟส ens3 มีค่าไอพีแอดเดรสเป็น 10.100.20.201/24 (ซึ่งเป็นไอพีที่อยู่ในซับเน็ตเดียวกันกับเครื่องโฮสต์) พร้อมทั้งกำหนดค่าเกตเวย์และเนมเซิร์ฟเวอร์ และหลังจากนั้น ผู้อ่านต้องรันคำสั่ง netplan apply เพื่อสั่งให้โอเอสกำหนดค่า IP Address 
<p>
<pre>
$ sudo netplan apply
</pre>
<b>ตราบใดที่ผู้อ่านยังไม่ Reboot เครื่องวีเอ็ม</b> หลังจากรันคำสั่งข้างต้น เครื่องวีเอ็มจะมีค่า IP Address ตามที่ผู้อ่านกำหนดในไฟล์ /etc/netplan/50-cloud-init.yaml แต่เมื่อผู้อ่าน Reboot เครื่อง netplan จะเปลี่ยนค่าในไฟล์ /etc/netplan/50-cloud-init.yaml กลับไปเป็นค่าดั้งเดิมก่อนที่ผู้อ่านจะเปลี่ยนแปลง (ซึ่งอาจเป็นค่าที่ใช้ DHCP หรือ static IP address ที่ผู้อ่านกำหนดตอนติดตั้ง Linux บนดิสค์อิมเมจครั้งแรก) ดังนั้นผู้อ่านจะต้องออกคำสั่งต่อไปนี้เพื่อเปลี่ยนค่า /etc/netplan/50-cloud-init.yaml แบบถาวร 
<p>
<pre>
$ ls /etc/cloud/cloud.cfg.d
05_logging.cfg               90_dpkg.cfg               99-installer.cfg             README
20-disable-cc-dpkg-grub.cfg  90-installer-network.cfg  curtin-preserve-sources.cfg
$ 
$ sudo su
# echo "network: {config: disabled}" > /etc/cloud/cloud.cfg.d/99-disable-network-config.cfg
# exit
$
</pre>
หลังจากนั้น ให้ Reboot เครื่องวีเอ็ม 
<p>
<pre>
$ sudo reboot
</pre>
เสร็จแล้วให้ผู้อ่านลอง login ด้วยคำสั่ง 
<p>
<pre>
$ ssh openstack@10.100.20.201
</pre>
<p>
ก็จะสามารถ login เข้าสู่เครื่องวีเอ็มได้
<b>จบกรณี Ubuntu 22.04/24.04</b>
</details>