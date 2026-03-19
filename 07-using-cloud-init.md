# 07. การสร้างวีเอ็มโดยใช้อิมเมจที่กำหนดค่าด้วยระบบคลาวด์อินนิต (cloud init)
<p>
<table border="1">
<tr>
<td><a href="https://youtu.be/VIxE6Ub4urg">วิดีโอประกอบคำอธิบาย</a></td>
</tr>
</table>

แทนที่ผู้อ่านจะสร้างอิมเมจและโอเวอร์เลย์อิมเมจด้วยตนเอง ดังที่แสดงในหัวข้อ 3 ผู้อ่านสามารถดาวน์โหลดอิมเมจที่พร้อมใช้งานจากผู้ให้บริการคลาวด์อิมเมจ เช่นจากเว็บไซต์ของระบบอูบุนตูลินุกซ์ หรือของเรดแฮทลินุกซ์ เป็นต้น แล้วนำไปใช้งานได้เลยโดยใช้ระบบคลาวด์อินนิต (cloud-init) เพื่อกำหนดค่าพารามีเตอร์ของวีเอ็มบนอิมเมจเหล่านั้น
<p>
<h2>7.1 แนะนำคลาวด์อินนิต</h2>
<p>
ระบบคลาวด์อินนิต (canonical 2020) เป็นซอฟต์แวร์ที่ถูกสร้างขึ้นเพื่อให้เป็นมาตรฐานอุตสาหกรรมสำหรับกำหนดค่าเริ่มต้นของอินสแตนซ์ในการประมวลผลแบบกลุ่มเมฆ โดยที่ผู้ใช้สามารถใช้วิธีการกำหนดค่าแบบเดียวกันบนแพลตฟอร์มสำหรับประมวลผลกลุ่มเมฆได้หลายแพลตฟอร์ม และสามารถใช้ระบบคลาวด์อินนิตกำหนดค่าเริ่มต้นการประมวลผลบนเครื่องคอมพิวเตอร์จริงได้ด้วย 
<p>
เมื่อวีเอ็มเริ่มต้นการประมวลผลระบบคลาวด์อินนิตจะตรวจสอบว่าระบบกำลังปฏิบัติงานอยู่บนแพลตฟอร์มสำหรับการประมวลผลกลุ่มเมฆแบบใดหรือรันอยู่บนไฮเปอร์ไวเซอร์แบบใดและ หลังจากนั้นระบบจะอ่านข้อมูลที่ผู้ใช้เตรียมไว้ให้ ได้แก่ 
<ol>
<li>เมทาดาตาของระบบประมวลผลกลุ่มเมฆ (Cloud metadata) และ 
<li>ข้อมูลของผู้ใช้ (User data) และ 
<li>ข้อมูลของเวนเดอร์ (Vender data) 
</ol>
ระบบคลาวด์อินนิตจะกำหนดให้ค่าข้อมูลเหล่านั้นเป็นส่วนหนึ่งของอินสแตนซ์ (ซึ่งในที่นี้ ผู้เขียนหมายถึงวีเอ็ม) เมื่อวีเอ็มอินสแตนซ์นั้นถูกบูท (boot) ขึ้นมาประมวลผล ตัวอย่างของการกำหนดค่าเริ่มต้นได้แก่ 
<p>
<ul>
<li>การกำหนดชื่อของวีเอ็ม 
<li>การกำหนดค่าไอพีแอดเดรส 
<li>การสร้างบัญชีผู้ใช้เริ่มต้น 
<li>การกำหนดค่าคีย์สำหรับการเข้าถึงด้วยโปรโตคอลเอสเอสเอช 
<li>การติดตั้งซอฟต์แวร์และการรันสคริปต์หรือโปรแกรมที่ผู้ใช้กำหนด เป็นต้น 
</ul>
<p>
เมื่อผู้อ่านบูทวีเอ็มด้วยดิสค์อิมเมจที่มีระบบคลาวด์อินนิตติดตั้งอยู่ (ผู้อ่านสามารถดาวน์โหลดอิมเมจเหล่านี้ได้จากเว็บไซต์เช่น https://cloud-images.ubuntu.com เป็นต้น) ในกระบวนการบูท วีเอ็มจะเรียกระบบคลาวด์อินนิตขึ้นมาประมวลผล ตามขั้นตอนต่อไปนี้
<p>
<ol>
<li><b>ขั้นตอนดีเท็ค (detect)</b> ระบบคลาวด์อินนิตตรวจสอบชนิดของแพลตฟอร์มการประมวลผลกลุ่มเมฆที่เกสต์โอเอสรันอยู่และประมวลผลต่อบนแพลตฟอร์มที่สามารถรันได้เท่านั้น 
<li><b>ขั้นตอน โลคอล (local)</b> คลาวด์อินนิตยกเลิกการกำหนดค่าระบบเครือข่ายแบบดีฟอลต์ของเกสต์โอเอส (เช่น การกำหนดค่าระบบเครือข่ายด้วยโปรโตคอลดีเอชซีพี) 
และเรียกใช้ระบบซิสเต็มดี (systemd) เพื่อประมวลผล cloud-init.local.service เพื่อปฏิบัติการต่อไปนี้
<ul>
<li>กำหนดค่าระบบเครือข่าย เช่น ค่าไอพีแอดเดรสของเครื่องวีเอ็ม และค่าไอพีของเร้าเตอร์เกตเวย์ เป็นต้น ตามที่ผู้ใช้กำหนด
<li>เม้าท์รูท (root) ไดเรคทอรี่ของไฟล์ซิสเต็ม
</ul>
<li><b>ขั้นตอน เน็ตเวิร์ค (Network)</b> คลาวด์อินนิตประมวลผล cloud-init.service ยกตัวอย่างเช่น
<ul>
<li>รัน ssh-server เพื่อรองรับการเข้าใช้ผ่านระบบเครือข่าบ 
<li>รัน logind เพื่อรอรับการเข้าใช้งานของผู้ใช้
<li>สร้างดิสค์พาร์ทิชั่น (Disk partition) และ ฟอร์แมตดิสค์ (Disk Formatting)
<li>เม้าท์ไดเร็กทอรี่ (นอกจากรูทไดเรคทอรี่) ในไฟล์ซิสเต็มไปยังอุปกรณ์หน่วยเก็บข้อมูลตามที่กำหนดในไฟล์ /etc/fstab (รวมอุปกรณ์ที่สามารถเข้าถึงได้ผ่านระบบเครือข่าย)
</ul>
<li><b>ขั้นตอน คอนฟิก (Config)</b> ประมวลผลโมดูล (module) ที่ผู้ใช้กำหนดในไฟล์ /etc/cloud/cloud.cfg ยกตัวอย่างเช่น 
<ul>
<li>โมดูล apt สำหรับกำหนดค่ายูอาร์แอลของรีโพสิทอรี่ของอูบุนตู (Ubuntu Repository) ในไฟล์ /etc/apt/sources.list
<li>โมดูล ssh-import-id สำหรับกำหนดค่าคีย์ของโปรโตคอลเอสเอสเอช 
<li>โมดูล Set-password สำหรับกำหนดค่าพาสเวิร์ดให้บัญชีผู้ใช้ เป็นต้น
</ul>
ผู้อ่านสามารถดูข้อมูลรายการโมดูลและวิธีการกำหนดค่าในโมดูลเหล่านั้นได้ที่เว็บไซต์ <a href="https://cloudinit.readthedocs.io/en/latest/topics/modules.html">https://cloudinit.readthedocs.io/en/latest/topics/modules.html</a>
<li>สุดท้าย ระบบคลาวด์อินนิตจะปฏิบัติ <b>ขั้นตอน ไฟนอล (Final)</b> ซึ่งจะประมวลผลคำสั่งของผู้ใช้ในยูเซอร์สแปซ (User Space) หลังจากเครื่องบูตเสร็จแล้ว ยกตัวอย่างเช่น 
<ul>
<li>ติดตั้งซอฟต์แวร์แพคเกจ 
<li>รันสคริปต์ของซอฟต์แวร์สำหรับกำหนดค่าตั้งต้นสำหรับประมวลผลแอปพลิเคชัน โดยใช้ ระบบแอนสิเบิ้ล (Ansible) ปั๊บเป็ด (pupet) หรือเชฟ (chef) เป็นต้น 
<li>สร้างไฟล์และรันเชลสคริปต์ของผู้ใช้
</ul>
</ol>
<p>
<h2>7.2 ดาวน์โหลดไฟล์ดิสค์อิมเมจ</h2>
<p>
ก่อนที่จะรันวีเอ็ม ผู้อ่านต้องดาวน์โหลดไฟล์ดิสค์อิมเมจที่ได้รับการติดตั้งระบบคลาวด์อินนิตเรียบร้อยแล้ว ในบทนี้เราจะใช้อิมเมจของอูบุนตูลินุกซ์ซึ่งสามารถดาวน์โหลดได้ที่เว็บไซต์ https://cloud-images.ubuntu.com 
<p>
บนเครื่องโฮสต์ที่ผู้อ่านต้องการจะรันวีเอ็ม ผู้อ่านจะต้องออกคำสั่งดังต่อไปนี้ 
<p>
<pre>
$ cd ${HOME}/images
$ mkdir cloud-images
$ cd cloud-images
$ wget https://cloud-images.ubuntu.com/focal/current/focal-server-cloudimg-amd64.img
$ ls -l 
...
-rw-rw-r-- 1 kasidit kasidit 562692096 Aug  4 05:39 focal-server-cloudimg-amd64.img
...
$
</pre>
<p>
ในกรณีที่ผู้อ่านต้องการใช้ วีเอ็มดิสค์อิมเมจเวอร์ชั่นอื่นของ Ubuntu ผู้อ่านสามารถใช้คำสั่งต่อไปนี้
<p>
สำหรับ Ubuntu 22.04: 
<p> 
โดยทั่วไปผู้อ่านจะใช้อิมเมจ jammy-server-cloudimg-amd64.img 
<pre> 
$ wget https://cloud-images.ubuntu.com/jammy/current/jammy-server-cloudimg-amd64.img
</pre>
แต่ผู้อ่านอาจใช้อิมเมจ jammy-server-cloudimg-amd64-disk-kvm.img ซึ่งเป็นดิสค์อิมเมจที่ใช้ linux-kvm kernel ซึ่งเป็น kernel ซึ่ง
มีข้อดีคือ เป็น kernel ที่ได้รับการ optimize ให้รันวีเอ็ม อย่างประสิทธิภาพ แต่มีข้อเสีย kernel module สำคัญบางอันจะขาดไป 
<pre>
$ wget https://cloud-images.ubuntu.com/jammy/current/jammy-server-cloudimg-amd64-disk-kvm.img
</pre>
<p>
สำหรับ Ubuntu 24.04: 
<p>
<pre>
$ wget https://cloud-images.ubuntu.com/noble/current/noble-server-cloudimg-amd64.img
</pre>
<p>
สำหรับ Ubuntu 24.10: 
<p>
<pre>
$ wget https://cloud-images.ubuntu.com/oracular/current/oracular-server-cloudimg-amd64.img
</pre>
<p>
หมายเหตุ: เนื่องจากวิธีการใช้งานระบบคลาวด์อินนิตบน Ubuntu ทุกเวอร์ชั่น เหมือนกัน ผู้เขียนจะอ้างอิง Ubuntu 20.04 focal-server-cloudimg-amd64.img 
เป็นตัวอย่างในคำอธิบายในบทนี้ ถ้าต้องการใช้ Ubuntu เวอร์ชั่นที่ใหม่กว่า 20.04 ผู้อ่านสามารถเปลี่ยนคลาวด์อินนิตอิมเมจจาก focal-server-cloudimg-amd64.img 
เป็นไฟล์อื่นได้ 
<p>
ผู้อ่านจะเห็นว่าขนาดของไฟล์อิมเมจที่ดาวน์โหลดมีขนาดน้อยกว่าขนาดของดิสค์อิมเมจที่ผู้อ่านสร้างเองจากไอเอสโออิมเมจ (iso image) ของโอเอส สาเหตุที่เป็นเช่นนั้นเนื่องจากคลาวด์อิมเมจได้รับการลดขนาดโดยผู้ให้บริการลินุกซ์โอเอสอิมเมจเช่น อูบุนตู โดยลบแพคเกจที่ไม่สำคัญออกไป และติดตั้งระบบคลาวด์อินนิตที่ทำให้ผู้ใช้สามารถกำหนดค่าเริ่มต้นที่สำคัญในขณะที่บูทวีเอ็มได้
<p>
ก่อนที่จะรันวีเอ็ม ผู้ใช้จะต้องสร้างโอเวอร์เลย์อิมเมจบนคลาวด์อิมเมจ (ซึ่งในที่นี้เราจะเรียกว่าอิมเมจสำหรับใช้งาน) พร้อมทั้งปรับขนาดของอิมเมจใหม่นั้นให้เพียงพอสำหรับการใช้งานโดยใช้คำสั่งดังนี้
<p>
<pre>
$ qemu-img create -F qcow2 -b focal-server-cloudimg-amd64.img -f qcow2 myvm1-v1.ovl 10G
...
$ $ ls -l *.ovl
-rw-r--r-- 1 kasidit kasidit    196768 Aug  7 23:03 myvm1-v1.ovl
$
</pre>
<p>
คำสั่ง qemu-img ข้างต้นประกอบไปด้วยพารามีเตอร์ซึ่งมีความหมายดังต่อไปนี้
<ol>
<li>“create” หมายถึงให้สร้างอิมเมจใหม่ขึ้น
<li>“-F qcow2 -b <file>” หมายความว่าอิมเมจที่จะถูกสร้างขึ้นเป็นโอเวอร์เลย์อิมเมจและมีเบสอิมเมจ (base image) คือไฟล์ชื่อ <file> และเบสอิมเมจมีชนิดของอิมเมจเป็นแบบ “qcow2”
<li>“-f qcow2 <ovl file>” หมายความว่าไฟล์โอเวอร์เลยอิมเมจที่จะสร้างขึ้นมีชื่อว่า <ovl file> และมีชนิดเป็นแบบ “qcow2”
</ol>
ขอให้ผู้อ่านสังเกตุว่าขนาดของอิมเมจ myvm1-v1.ovl นั้นเล็กกว่าของอิมเมจ focal-server-cloudimg-amd64.img มากเนื่องจากเป็นโอเวอร์เลย์อิมเมจ และผู้อ่านจะใช้ไฟล์โอเวอร์เลย์อิมเมจนี้เป็นดิสค์อิมเมจหลักของวีเอ็มที่จะสร้างขึ้นต่อไป
<p>
<h2>7.3 เตรียมไฟล์อิมเมจบรรจุข้อมูลสำหรับระบบ Cloud-init</h2>
<p>
ในอันดับถัดไป ผู้อ่านจะต้องเตรียมไฟล์สำหรับบรรจุค่าข้อมูลที่จะถูกกำหนดให้เป็นค่าพารามีเตอร์ของวีเอ็ม ข้อมูลเหล่านี้มักจะถูกเก็บในไฟล์สามไฟล์ได้แก่ 
<p>
<ol>
<li>ไฟล์เมทาดาตา (meta-data) ที่ระบุข้อมูลจำเพาะของเครื่องวีเอ็ม เช่น ชื่อเครื่อง (hostname) และชื่ออินสแต๊นซ์ (instance) เป็นต้น สำหรับการกำหนดค่าพารามีเตอร์อื่นของเมทาดาตาขอให้ดูเพิ่มเติมที่ (canonical 2020)
<li>ไฟล์กำหนดค่าเริ่มต้นของระบบเครือข่าย (network configuration) 
<li>ไฟล์ข้อมูลผู้ใช้ (user-data) ที่ระบุข้อมูลบัญชีผู้ใช้ที่ผู้อ่านต้องการสร้างในระบบ 
</ol>
<p>
ผู้เขียนจะบรรยายรายละเอียดพร้อมทั้งตัวอย่างของแต่ละไฟล์ดังนี้ 
<p>
การระบุค่าไฟล์เมทาดาตาเป็นการกำหนดค่าสำคัญในระดับโลคอล ก่อนที่จะมีการกำหนดค่าของระบบเครือข่ายของเครื่อง ค่าเหล่านี้ได้แก่ค่าชื่อวีเอ็ม (hostname) และชื่อเต็ม (FQDN) ของวีเอ็ม ระบบคลาวด์อินนิตจะกำหนดค่าเหล่านี้ให้กับวีเอ็มโดยใช้โมดูล Set Hostname ยกตัวอย่างเช่น ในไฟล์ my-meta-data-v1 มีการกำหนดชื่อวีเอ็มให้เป็น myvm1 และชื่อ FQDN เป็น myvm1.cs.tu.ac.th เป็นต้น 
<p>
<pre>
$ cd ${HOME}/images/cloud-images
$ vi my-meta-data-v1
$ cat my-meta-data-v1
instance-id: ins1
local-hostname: vm1
$ 
</pre>
<p>
การกำหนดค่าระบบเครือข่ายของวีเอ็มเป็นกระบวนการในระดับโลคอลของระบบคลาวด์อินนิต ซึ่งระบบจะค้นหาข้อมูลการกำหนดค่าระบบเครือข่ายจากแหล่งข้อมูลได้แก่
(1)  Web Server บนระบบเครือข่าย (2) ไฟล์ที่กำหนดค่าระบบเครือข่าย และ (3) ค่าพารามีเตอร์เมื่อบูทเกสท์โอเอส
<p>
ในคำอธิบายนี้ ผู้เขียนกำหนดให้ระบบคลาวด์อินนิตใช้วิธีการแบบที่ (2) ในภาพที่ 1 กำหนดให้วีเอ็มใหม่เชื่อมต่อเข้ากับบริดจ์ br0 บนเครื่องโฮสต์ โดยที่เครื่อง
โฮสค์มี IP Address คือ 10.100.20.151/24 และเครื่องวีเอ็มมี IP Address คือ 10.100.20.202/24
<p>
<table><tr><td>
<img width="433" alt="Screen Shot 2567-11-05 at 17 34 40" src="https://github.com/user-attachments/assets/59a5e740-151c-468a-b3e6-2745c09a81fe">
</td></tr><tr><td>
ภาพที่ 1 
</td></tr></table>
<p>
สมมุติว่า ผู้อ่านสร้างไฟล์ชื่อ my-network-v1.cfg สำหรับเก็บค่าเน็ตเวิร์คคอนฟิกูเรชั่น
ของวีเอ็มซึ่งมีรายละเอียดดังต่อไปนี้
<p>
<details>
<summary> Click ในกรณีที่วีเอ็มมีเกสต์โอเอสคือ Ubuntu 20.04 </summary>
<pre>
$ vi my-network-v1.cfg
$ cat my-network-v1.cfg
version: 2
ethernets:
  ens3:
     dhcp4: false
     addresses: [ 10.100.20.202/24 ]
     gateway4: 10.100.20.1
     nameservers:
       addresses: [ 8.8.8.8 ]
       search: [ cs.tu.ac.th ]
$ 
</pre>
</details>
<p>
<details>
<summary> Click ในกรณีที่วีเอ็มมีเกสต์โอเอสคือ Ubuntu 22.04 หรือ 24.04</summary>
<pre>
$ vi my-network-v1.cfg
$ cat my-network-v1.cfg
version: 2
ethernets:
  ens3:
     dhcp4: false
     addresses: [ 10.100.20.202/24 ]
     routes: 
       - to: default
         via: 10.100.20.1
     nameservers:
       addresses: [ 8.8.8.8 ]
       search: [ cs.tu.ac.th ]
$ 
</pre>
</details>
<p>
ข้อมูลในไฟล์ my-network-v1.cfg ประกอบไปด้วย 
<p>
<ol>
<li>“version: 2” เป็นการสั่งให้ระบบคลาวด์อินนิตใช้วิธีการกำหนดค่าแบบเน็ตเวิร์คคอนฟิกุเรชันเวอร์ชันสอง ขอให้ผู้อ่านสังเกตว่าเกสท์โอเอสของวีเอ็มที่จะรันคืออูบุนตูเวอร์ชัน 20.04 ซึ่งใช้เนตแพลนเป็นดีฟอลต์
<li>“ethernets: ” เป็นการระบุรายละเอียดว่าเน็ตเวิร์คอินเตอร์เฟส ens3 ของวีเอ็มจะมีค่าไอพีคือ 10.100.20.202/24 มีไอพีของเร้าเตอร์เกตเวย์คือ 10.100.20.1 และกำหนดใช้ดีเอ็นเอสคือ 8.8.8.8 
</ol>
<p>
สุดท้ายระบบคลาวด์อินนิตจะปฏิบัติการในขั้นตอนคอนฟิก ซึ่ง cloud-init จะเรียกใช้โมดูลตามคีย์เวิร์ดที่ปรากฏในไฟล์ที่บรรจุข้อมูลการกำหนดค่าของผู้ใช้ 
ได้แก่ 
<p>
<ol>
<li>การกำหนดคุณลักษณะของบัญชีผู้ใช้ โดยกำหนดค่าภายใต้คีย์เวิร์ด “users:” 
<li>สร้างไฟล์ และระบุเนื้อหาและคุณลักษณะของไฟล์ โดยกำหนดค่าภายใต้คีย์เวิร์ด “write_files:”
<li>กำหนดค่าเซอร์ติฟิเคทออโทริตี้ (Certificate Authority) หรือ ซีเอ (CA) โดยกำหนดค่าภายใต้คีย์เวิร์ด “ca-certs:”
<li>กำหนดข้อมูลดีเอ็นเอส ด้วยไฟล์ resolv.conf โดยกำหนดค่าภายใต้คีย์เวิร์ด “resolv_conf:”
<li>กำหนดคุณลักษณะเริ่มต้นให้เครื่องมือสำหรับบริหารจัดการคอมพิวเตอร์แบบอื่นเช่นปัปเปต (puppet) และเชฟ (chef) โดยกำหนดค่าภายใต้คีย์เวิร์ด “puppet:” และ “chef:” 
<li>กำหนดค่ารีโพสิทอรี่ของระบบจัดการแพคเกจ apt ของอูบุนตู โดยกำหนดค่าภายใต้คีย์เวิร์ด “apt”
<li>รันคำสั่งเชลในการบูททุกครั้งหรือเฉพาะครั้งแรก โดยกำหนดค่าภายใต้คีย์เวิร์ด “bootcmd:” และ “runcmd:” 
<li>การกำหนดให้คลาวด์อินนิตโพสข้อมูลไปที่ยูอาร์แอล (URL) หลังจากปฏิบัติงานเสร็จ โดยกำหนดค่าภายใต้คีย์เวิร์ด “phone_home:”
<li>การกำหนดให้ปิดเครื่องหลังจากที่ระบบคลาวด์อินนิตปฏิบัติงานเสร็จ โดยกำหนดค่าภายใต้คีย์เวิร์ด “power_state:”
<li>การกำหนดค่าการเข้าถึงวีเอ็มโดยใช้คีย์ของเอสเอสเอช โดยกำหนดค่าภายใต้คีย์เวิร์ด “ssh_authorized_keys:”
<li>การอัปเดทและเพิ่มแพคเกจด้วย yum หรือ apt โดยกำหนดค่าภายใต้คีย์เวิร์ด “packages:”
<li>การกำหนดค่าเริ่มต้นสำหรับดิสค์ กำหนดค่าพาร์ติชั่นของดิสค์ จัดการระบบไฟล์ซิสเต็ม และเพิ่มพาร์ติชั่น โดยกำหนดค่าภายใต้คีย์เวิร์ด “disk_setup:” และ “fs_setup:” เป็นต้น
<li>การกำหนดค่าดาต้าซอร์สเมื่อใช้ระบบคลาวด์อินนิตร่วมกัยระบบบริหารจัดการการประมวลผลกลุ่มเมฆเช่น เอดับบลิวเอส (AWS) อาร์ชัว (Azure) และโอเพนสแตก (OpenStack) ป็นต้น โดยกำหนดค่าภายใต้คีย์เวิร์ด “datasource:”
</ol>
<p>
ผู้เขียนจะยกตัวอย่างของไฟล์ข้อมูลผู้ใช้ดังนี้
<p>
<b>ตัวอย่างข้อมูลผู้ใช้ my-user-data-v1: </b>
<p>
ผู้อ่านจะสร้างไฟล์ขึ้นมาหนึ่งไฟล์สมมุติว่าชื่อ my-user-data-v1 ซึ่งเขียนด้วยโครงสร้างแบบ YAML ข้างล่าง 
<p>
<pre>
$ vi my-user-data-v1
$ cat my-user-data-v1
#cloud-config
users:
  - name: ubuntu
    sudo: ALL=(ALL) NOPASSWD:ALL
    groups: users, admin
    home: /home/ubuntu
    primary_group: ubuntu
    shell: /bin/bash
    lock_passwd: false
  - name: foobar
    gecos: Foo B. Bar
    primary_group: foobar
    groups: users
    lock_passwd: false
ssh_pwauth: true
disable_root: false
chpasswd:
  list: |
     ubuntu:thammasat123
     foobar:barfoo
  expire: False
$  
</pre>
<p>
ข้อกำหนดในไฟล์นี้มีความหมายดังต่อไปนี้ 
<p>
ภายใต้หัวข้อ “users:” ซึ่งหมายถึง การกำหนดค่าบัญชีผู้ใช้ มีหัวข้อย่อยดังต่อไปนี้
<p>
<ol>
<li>“name:” คือชื่อบัญชี
<li>“sudo:” คือข้อกำหนดในการใช้คำสั่ง sudo ของบัญชีนี้ ซึ่งในตัวอย่างเป็นการกำหนดค่าให้ผู้ใช้บัญชี “ubuntu” สามารถใช้คำสั่ง sudo ได้โดยไม่ต้องป้อนพาสเวิร์ด 
<li>“primary_group:” คือชื่อ group หลักของบัญชีผู้ใช้ ถ้าไม่ระบุ ระบบคลาวด์อินนิตจะกำหนดให้ค่าดีฟอลต์ของบัญชีผู้ใช้เป็นชื่อเดียวกันกับชื่อบัญชีผู้ใช้ 
<li>“groups:” คือการกำหนดว่าบัญชีผู้ใช้อยู่ใน group ใดบ้างในระบบนอกจาก primary_group
<li>“gecos:” คือชื่อเต็มของบัญชีผู้ใช้ 
<li>“home:” หรือ “home_dir:” คือชื่อแบบ absolute path ของไดเรกทอรี่บ้าน (home directory) ของบัญชีผู้ใช้
<li>“shell:” คือเชลโปรแกรมที่บัญชีผู้ใช้จะเรียกใช้งานเมื่อมีการล็อกอิน
<li>“lock_passwd:” คือการไม่อนุญาตให้ล็อกอินเข้าใช้บัญชีนี้ ถ้าไม่ใส่ข้อกำหนดนี้ค่าดีฟอลต์จะเป็น true คือหมายความว่าไม่อนุญาตให้ล็อกอิน ทั้งจากคอนโซลและโปรแกรมล็อกอินทางไกลเช่น ssh ถ้าจะอนุญาตให้ล็อกอินได้ต้องกำหนดค่าในข้อกำหนดนี้ให้เป็น false
<li>“ssh_pwauth:” คือการกำหนดค่าเพื่ออนุญาตให้ล็อกอินทางไกลด้วยโปรแกรม ssh ถ้ากำหนดค่าเป็น true คืออนุญาตให้ทำได้แต่ถ้าเป็น false ก็คือล็อกอินทางไกลไม่ได้ (แต่อาจล็อกอินทางคอนโซลได้อยู่ขึ้นอยู่กับข้อกำหนด “lock_passwd”)
<li>“disable_root:” คือการระบุว่าสามารถล็อกอินเข้าบัญชีผู้ใช้ root ได้หรือไม่ ค่า true หมายถึงไม่อนุญาต 
<li>“chpasswd:” คือการระบุค่าเกี่ยวกับพาสเวิร์ดของบัญชีผู้ใช้ ประกอบไปด้วยข้อกำหนดย่อยสองอย่างคือ “list:” และ “expire:”
<li>“list:” คือการกำหนดค่ารายการรายชื่อบัญชีและค่ารหัสพาสเวิร์ด
<li>“expire:” คือการระบุว่าต้องเปลี่ยนค่าพาสเวิร์ดทันทีที่ล็อกอินครั้งแรกหรือไม่ ค่าดีฟอลต์คือ true หมายความว่าต้องเปลี่ยนค่าหลังจากล็อกอินทันที ส่วนค่า false หมายถึง ค่าพาสเวิร์ดจะคงเดิมไม่มีการบังคับให้ต้องเปลี่ยนค่า
</ol>
<p>
หลังจากที่กำหนดค่าในไฟล์แล้ว ผู้อ่านจะต้องนำข้อมูลจากไฟล์เมทาดาตา (my-meta-data-v1) ไฟล์ข้อกำหนดเกี่ยวกับระบบเครือข่าย (my-network-v1.cfg) และไฟล์ข้อมูลผู้ใช้ (my-user-data-v1) มาสร้างดิสค์อิมเมจเพื่อเชื่อมต่อให้เป็นอุปกรณ์หนึ่งของวีเอ็ม ซึ่งทำได้หลายวิธีแตผู้เขียนจะนำเสนอ 2 วิธ๊ดังต่อไปนี้
<p>
<details>
<summary><b>วิธีที่ 1: สร้าง config drive ด้วยคำสั่ง cloud-localds</b></summary>
<p>
ผู้อ่านติดตั้งแพคเกจ cloud-image-utils และใช้คำสั่ง cloud-localds สร้างวีเอ็มดิสค์อิมเมจแบบ raw (สมมุติว่าชื่อ my-cicfg.img) เพื่อบรรจุไฟล์ข้อกำหนดทั้งสาม ดังนี้
<p>
<pre>
$ sudo apt install cloud-image-utils
$
$ cloud-localds -v --network-config=my-network-v1.cfg my-cicfg.img <b>my-user-data-v1</b> \
                                                                   my-meta-data-v1
wrote my-cicfg.img with filesystem=iso9660 and diskformat=raw
$
</pre>
<p>
ในคำสั่งข้างต้น ทางเลือก “-v” หมายถึงแสดงข้อมูลประกอบการปฏิบัติงาน “—network-config=” คือการระบุชื่อไฟล์ข้อกำหนดเกี่ยวกับระบบเครือข่ายซึ่งก็คือไฟล์ชื่อ my-network-v1.cfg คำสั่งข้างต้นจะสร้างดิสค์อิมเมจชื่อ my-cicfg.img โดยที่คำสั่ง cloud-localds จะนำข้อมูลจากไฟล์ข้อมูลผู้ใช้คือ my-user-data-v1 และไฟล์เมทาดาตา my-meta-data-v1 มาใช้สร้างดิสค์อิมเมจดังกล่าว
</details>
<p>
<details>
<summary><b>วิธีที่ 2: สร้าง config drive ด้วยคำสั่ง genisoimage</b></summary>
<p>
ผู้อ่านติดตั้งแพคเกจ genisoimage และใช้คำสั่ง genisoimage สร้างดิสค์อิมเมจแบบ ISO (สมมุติว่าชื่อ seed.iso) เพื่อบรรจุไฟล์ข้อกำหนดทั้งสาม ดังนี้
<p>
<pre>
$
$ sudo apt install genisoimage
$
$ genisoimage -output seed.img  -volid cidata -rational-rock -joliet my-user-data-v1 my-meta-data-v1 my-network-v1.cfg
I: -input-charset not specified, using utf-8 (detected in locale settings)
Total translation table size: 0
Total rockridge attributes bytes: 417
Total directory bytes: 0
Path table size(bytes): 10
Max brk space used 0
184 extents written (0 MB)
$ 
$ ls -l seed.img
-rw-rw-r-- 1 kasidit kasidit 376832 Oct 31 09:51 seed.img
$
</pre>
คำสั่ง genisoimage เป็นคำสั่งสำหรับสร้าง ISO อิมเมจสำหรับ burn ลงบน CD หรือ DVD หรือใช้เป็นไฟล์ CD/DVD เสมือนสำหรับวีเอ็ม มันจะสร้าง ISO อิมเมจ
ชื่อ seed.img พารามีเตอร์อื่นของคำสั่งนี้ประกอบไปด้วย
<ul>
<li> -volid cidata หมายถึงกำหนดชื่อชองอิมเมจโวลุ่มให้ชื่อ cidata 
<li> -rational-rock หมายถึงเนื้อหาของอิมเมจ compatible กับลินุกซ์และยูนิกซ์ 
<li> -joliet หมายถึงอิมเมจสามารถรองรับไฟล์ที่มีชื่อยาวและเก็บเนื้อหาที่เป็นตัวอักษร Unicode ได้ 
<li> ที่เหลือคือชื่อไฟล์ที่เก็บค่าคอนฟิกูเรชั่นทั้งสาม
</ul>
</details>
<p>
<h2>7.4 การรันวีเอ็มและกำหนดค่าข้อกำหนดคลาวด์อินนิตให้กับวีเอ็ม</h2>
<p>
<details>
<summary><b>ในกรณีที่ผู้อ่านใช้วิธีที่ 1 สร้างดิสค์อิมเมจด้วยคำสั่ง cloud-localds:</b></summary>
<p>
ผู้อ่านจะต้องสร้างสคริปต์ (สมมุติว่าชื่อ vm-cloud-init1.sh) เพื่อรันวีเอ็มดังนี้ 
<p>
<pre>
$ cd $HOME/scripts
$ vi vm-cloud-init1.sh
$ cat vm-cloud-init1.sh
#!/bin/bash
numsmp="4"
memsize="4G"
etcloc=${HOME}/etc
imgloc=${HOME}/images/cloud-images
imgfile="myvm1-v1.ovl"
ciimg="my-cicfg.img"
#
exeloc="/usr/bin"
#
sudo -b ${exeloc}/qemu-system-x86_64 \
     -enable-kvm \
     -smp ${numsmp} \
     -m ${memsize} \
     -drive file=${imgloc}/${imgfile},format=qcow2 \
     <b>-drive file=${imgloc}/${ciimg},format=raw</b> \
     -boot c \
     -vnc :81 \
     -netdev type=tap,script=${etcloc}/qemu-ifup,downscript=${etcloc}/qemu-ifdown,id=hostnet1 \
     -device virtio-net-pci,romfile=,netdev=hostnet1,mac=00:81:11:00:01:81 \
     -rtc base=localtime,clock=vm 
$
</pre>
<p>
ในสคริปต์ผู้อ่านจะต้องเพิ่มบรรทัดพารามีเตอร์ของคิวอีมู (ที่เป็นตัวหนา) เพื่อเพิ่มดิสค์อิมเมจชื่อ my-cicfg.img ให้กับวีเอ็ม ซึ่งเมื่อผู้อ่านรันวีเอ็มในคำสั่งถัดไป เมื่อวีเอ็มบูทวีเอ็มจะบูทอูบุนตู 20.04 (focal) จากดิสค์หลักซึ่งก็คือ my-vm1-v1.ovl ที่เป็นดิสค์ที่สร้างมาจากอิมเมจพื้นฐานที่ถูกสร้างขึ้นโดยผู้พัฒนาระบบอูบุนตูและมีระบบคลาวด์อินนิตติดตั้งอยู่ 
<p>
คลาวด์อินนิตจะถูกเรียกขึ้นมาปฏิบัติงานเพื่อกำหนดค่าในขณะที่วีเอ็มบูท โดยที่ระบบคลาวด์อินนิตจะมองหาไฟล์กำหนดค่าที่มีข้อความตามรูปแบบที่คลาวด์อินนิตกำหนดในดิสค์ของวีเอ็ม ซึ่งจะพบอยู่ในดิสค์ my-cicfg.img และจะดำเนินการกำหนดค่าตามขั้นตอนที่ได้อธิบายไปแล้วก่อนหน้า
<p>
<pre>
$ ./vm-cloud-init1.sh
$
</pre>
</details>
<p>
<details>
<summary><b>ในกรณีที่ผู้อ่านใช้วิธีที่ 2 สร้างดิสค์อิมเมจด้วยคำสั่ง genisoimage:</b></summary>
<p>
ผู้อ่านจะต้องสร้างสคริปต์ (สมมุติว่าชื่อ vm-cloud-init2.sh) เพื่อรันวีเอ็มดังนี้ 
<p>
<pre>
$ cd $HOME/scripts
$ vi vm-cloud-init2.sh
$ cat vm-cloud-init2.sh
#!/bin/bash
numsmp="4"
memsize="4G"
etcloc=${HOME}/etc
imgloc=${HOME}/images/cloud-images
imgfile="myvm1-v1.ovl"
ciimg="seed.img"
#
exeloc="/usr/bin"
#
#
sudo -b ${exeloc}/qemu-system-x86_64 \
     -enable-kvm \
     -smp ${numsmp} \
     -m ${memsize} \
     -drive file=${imgloc}/${imgfile},format=qcow2 \
     <b>-drive file=${imgloc}/${seedfile},index=1,media=cdrom \</b> \
     -boot c \
     -vnc :81 \
     -netdev type=tap,script=${etcloc}/qemu-ifup,downscript=${etcloc}/qemu-ifdown,id=hostnet1 \
     -device virtio-net-pci,romfile=,netdev=hostnet1,mac=00:81:11:00:01:81 \
     -rtc base=localtime,clock=vm 
$
</pre>
<p>
ในสคริปต์ผู้อ่านจะต้องเพิ่มบรรทัดพารามีเตอร์ของคิวอีมู (ที่เป็นตัวหนา) เพื่อเพิ่ม CR อิมเมจชื่อ seed.img ให้กับวีเอ็ม ซึ่งเมื่อผู้อ่านรันวีเอ็มในคำสั่งถัดไป เมื่อวีเอ็มบูทวีเอ็มจะบูทอูบุนตู 20.04 (focal) จากดิสค์หลักซึ่งก็คือ my-vm1-v1.ovl มันจะรันระบบคลาวด์อินนิตเพื่อกำหนดค่าให้วีเอ็ม
<p>
คลาวด์อินนิตจะถูกเรียกขึ้นมาปฏิบัติงานเพื่อกำหนดค่าในขณะที่วีเอ็มบูท โดยที่ระบบคลาวด์อินนิตจะมองหาไฟล์กำหนดค่าที่มีข้อความตามรูปแบบที่คลาวด์อินนิตกำหนดในดิสค์ของวีเอ็ม ซึ่งจะพบอยู่ในดิสค์ seed.img และจะดำเนินการกำหนดค่าตามขั้นตอนที่ได้อธิบายไปแล้วก่อนหน้า
<p>
<pre>
$ ./vm-cloud-init2.sh
$
</pre>
</details>
<p>
<b>เมื่อผู้ใช้ใช้ cloud-init เพื่อกำหนดค่าเริ่มต้นให้วีเอ็ม ระบบคลาวด์อินนิตจะกำหนดค่าในการบูทครั้งแรกครั้งเดียวเท่านั้น 
หลังจากการบูทครั้งแรกแล้วคลาวด์อินนิตจะถูก disable และจะไม่ถูกเรียกใช้ในการบูทครั้งถัดไป</b> (ระบบคลาวด์อินนิตจะเขียน 
Semaphore files ไว้ที่ไดเรกทอรี่ /var/lib/cloud/instance/sem หลังจากการบูทครั้งแรก 
เพื่อบันทึกว่าการติดตั้งบริการใดได้ถูกทำไปแล้วและไม่ต้องทำอีกในการบูทครั้งถัดไป) 
ดังนั้นหลังจากการบูทครั้งแรก ผู้ใช้สามารถรันวีเอ็มโดยตัดพารามีเตอร์ที่เกี่ยวข้องกับดิสค์อิมเมจ my-cicfg.img ออกได้ (แต่ถ้าไม่นำออกก็ไม่มีผลอะไร) 
<p>
ผู้อ่านสามารถล็อกอินไปยังเครื่องวีเอ็มด้วย ssh จากเครื่องโฮสต์คอมพิวเตอร์หรือเครื่องวีเอ็มที่มี NIC ที่มีค่าไอพีอยู่ในซับเน็ต 10.100.20.0/24 
<p>
<pre>
$ ssh ubuntu@10.100.20.202
password: 
...
ubuntu@vm1$ hostname
vm1
ubuntu@vm1$ sudo apt update 
...
ubuntu@vm1$ sudo poweroff
$
</pre>
<p>
เมื่อล็อกอินผู้อ่านจะป้อนพาสเวิร์ด thammasat123 ตามที่กำหนดในไฟล์ my-user-data-v1 และตรวจสอบชื่อวีเอ็มด้วยคำสั่ง hostname และทดสอบว่าบัญชีผู้ใช้นี้สามารถใช้คำสั่ง sudo ได้โดยไม่ต้องใส่พาสเวิร์ดและใช้คำสั่ง apt update และคำสั่ง poweroff ซึ่งทำให้วีเอ็มจบการทำงาน 
<p>
<h2>7.5 ตัวอย่างของข้อกำหนดของผู้ใช้ (user data) แบบอื่น </h2>
<p>
ในโอกาสนี้ เราจะทดลองเปลี่ยนแปลงข้อกำหนดของผู้ใช้สำหรับระบบคลาวด์อินนิตซึ่งมีขั้นตอนดังนี้
<ol>
<li>ผู้อ่านต้อง<b>ยกเลิกการกำหนดค่าของระบบคลาวด์อินนิตที่วีเอ็มใช้อยู่ในปัจจุบัน และสั่งให้คลาวด์อินนิตประมวลผลอีกครั้งเมื่อวีเอ็มรีบูท</b> 
ผู้อ่านสามารถทำได้สองวิธีดังต่อไปนี้ 
<ul>
<li><b>วิธีที่ 1:</b>
<p>
ออกคำสั่งในวีเอ็มเพื่อลบการกำหนดค่าทั้งหมดที่ระบบคลาวด์อินนิตทำและรันคลาวด์อินนิตเมื่อเครื่องรีบูท แล้วออกคำสั่ง poweroff เพื่อปิดวีเอ็ม
<pre>
vm$ sudo cloud-init clean --config all
vm$ sudo poweroff
</pre>
วิธีการนี้มีข้อดีข้อเสียดังนี้
<ul> 
<li><b>ข้อดี:</b> ผู้อ่านสามารถอัพเดทวีเอ็มดิสค์อิมเมจ my-vm1-v1.ovl ตามที่ต้องการแล้วนำกลับมาใช้เป็นดิสค์อิมเมจตั้งต้น 
แล้วใช้ระบบคลาวด์อินนิตกำหนดค่าคอนฟิกูเรชั่นให้ดิสค์อิมเมจนั้นใหม่ได้ 
<li><b>ข้อเสีย:</b> คอนฟิกูเรชั่นบางอย่างบนไฟล์ดิสค์อิมเมจ my-vm1-v1.ovl ที่<b>ไม่ถูกทับ</b>ด้วยค่าคอนฟิกูเรชั่นใหม่จะยังคงปรากฎอยู่ในไฟล์อิมเมจ
หลังจากที่ระบบคลาวด์อินนิตประมวลผล ยกตัวอย่างเช่น (1) ถ้าระบบคลาวด์อินนิตในอดีตสร้างไดเรกทอรี่ /home/xyz บน my-vm1-v1.ovl แล้ว หลังจาก
ผู้อ่านใช้คำสั่ง cloud-init clean การรันคลาวด์อินนิตครั้งที่สองก็จะมีไดเรกทอรี่ /home/xyz อยู่บน my-vm1-v1.ovl อีก หรือ (2) ระบบคลาวด์อินนิต
จะไม่สร้างไฟล์ /etc/machine-id ใหม่ในการรันครั้งที่สอง เนื่องจากไฟล์นั้นมีอยู่แล้ว เป็นต้น
</ul>
<p>
หลังจากนั้น บนเครื่องโฮสต์ ผู้อ่านสามารถลบไฟล์ my-cicfg.img ปัจจุบัน เพื่อสร้างไฟล์ config drive ใหม่ต่อไป
<pre>
$ cd $HOME/images/cloud-images
$ rm my-cicfg.img
</pre>
<li><b>วิธีที่ 2:</b>
<p> 
ลบดิสค์อิมเมจ my-vm1-v1.ovl และ ไฟล์ my-cicfg.img แล้วสร้างดิสค์อิมเมจหลักสำหรับวีเอ็มใหม่ 
(ภายใต้ชื่อเดิมเนื่องจากเราต้องการใช้สคริปต์สำหรับรันวีเอ็มสคริปต์เดิม)
<pre>
$ cd $HOME/images/cloud-images
$ <b>rm my-cicfg.img myvm1-v1.ovl</b>
$ qemu-img create -F qcow2 -b focal-server-cloudimg-amd64.img -f qcow2 myvm1-v1.ovl 10G
...
$
</pre>
วิธีการนี้มีข้อดีข้อเสียดังนี้
<ul> 
<li><b>ข้อดี:</b> การรันคลาวด์อินนิตจะเป็นการรันครั้งแรกบนดิสค์อิมเมจ my-vm1-v1.ovl อย่างแท้จริง ในกรณีนี้จะไม่มีผลของการรันคลาวด์อินนิตในอดีตปรากฎ
ซึ่งอาจทำใฟ้ผู้ใช้เกิดความสับสน ยิ่งไปกว่านั้นไฟล์สำคัญ เช่น /etc/machine-id จะถูกสร้างใหม่และเป็นค่าเฉพาะสำหรับวีเอ็มนั้นอย่างแท้จริง
<li><b>ข้อเสีย:</b> my-vm1-v1.ovl ใหม่ไม่มีซอฟต์แวร์หรือข้อมูลที่เคยติดตั้งไว้แล้วในอดีต 
</ul>
</ol>
<p>
<b>ตัวอย่างข้อมูลผู้ใช้ my-user-data-v2: </b>
<p>
หลังจากทำวิธีที่ 1 หรือ 2 ข้างต้นแล้ว ผู้อ่านจะสร้างไฟล์ my-user-data-v2 ในไดเรกทอรี่ $HOME/images/cloud-images ข้างล่าง
<p>
<pre>
$ cd $HOME/images/cloud-images
$ vi my-user-data-v2
$ cat my-user-data-v2
#cloud-config
users:
  - name: ubuntu
    sudo: ALL=(ALL) NOPASSWD:ALL
    groups: users, admin
    home: /home/ubuntu
    shell: /bin/bash
    lock_passwd: false
  - name: foobar
    gecos: Foo B. Bar
    primary_group: foobar
    groups: users
    lock_passwd: false
ssh_pwauth: true
disable_root: false
chpasswd:
  list: |
     ubuntu:thammasat123
     foobar:barfoo
  expire: True
$  
</pre>
<p>
ในไฟล์ my-user-data-v2 จะมีเนื้อหาต่างจากไฟล์ my-user-data-v1 สองประการดังนี้ 
<p>
<ol>
<li>ผู้อ่านลบข้อกำหนด “primary_group:” ออกเนื่องจากชื่อกรุ๊ปหลักของบัญชีผู้ใช้เป็นชื่อเดียวกันกับชื่อบัญชีผู้ใช้
<li>ผู้อ่านเปลี่ยนค่าข้อมกำหนด “expire:” ให้เป็น True ซึ่งหมายความว่าเมื่อผู้อ่านล็อกอินเข้าใช้บัญชีผู้ใช้ ubuntu หรือ foobar ผู้อ่านจะถูกบังคับให้เปลี่ยนค่าพาสเวิร์ดทันที
</ol>
<p>
ถัดจากนั้น ผู้อ่านจะสร้างไฟล์ my-cicfg.img ใหม่ดังคำสั่ง cloud-localds ข้างล่างซึ่งขอให้สังเกตว่าผู้อ่านจะต้องเปลี่ยนชื่อไฟล์ my-user-data-v1 เดิมให้เป็น my-user-data-v2 (ที่เป็นตัวหนา) 
<p>
<pre>
$ cloud-localds -v --network-config=my-network-v1.cfg my-cicfg.img <b>my-user-data-v2</b> \
                                                                     my-meta-data-v1
wrote my-cicfg.img with filesystem=iso9660 and diskformat=raw
$ 
</pre>
<p>
ผู้อ่านสามารถรันวีเอ็มด้วยสคริปต์ ./vm-cloud-init1.sh ดังเดิม และทดสอบการล็อกอินดังนี้ 
<p>
<pre>
$ cd $HOME/scripts
$ ./vm-cloud-init1.sh
$
$ ssh foobar@10.100.20.202
ssh foobar@10.100.20.202
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
@    WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!     @
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
IT IS POSSIBLE THAT SOMEONE IS DOING SOMETHING NASTY!
...
  remove with:
  ssh-keygen -f "/home/kasidit/.ssh/known_hosts" -R "10.100.20.202"
ECDSA host key for 10.100.20.202 has changed and you have requested strict checking.
Host key verification failed.
$
$ ssh-keygen -f "/home/kasidit/.ssh/known_hosts" -R "10.100.20.202"
# Host 10.100.20.202 found: line 64
/home/kasidit/.ssh/known_hosts updated.
Original contents retained as /home/kasidit/.ssh/known_hosts.old
$ 
</pre>
<p>
จากชุดคำสั่งข้างต้น หลังจากรันวีเอ็มใหม่ด้วยดิสค์อิมเมจใหม่ทั้งหมด ผู้อ่านจะพบว่าโปรแกรม ssh จะตรวตพบว่าค่าโฮสต์คีย์ (Host key) ของเครื่องคอมพิวเตอร์ปลายทางที่มีไอพีแอดเดรสนั้นเปลี่ยนไปจากเดิมที่โปรแกรม ssh บนเครื่องโลคอลคอมพิวเตอร์ที่ผู้อ่านใช้อยู่จดจำค่าไว้ ดังนั้นโปรแกรม ssh จะแจ้งคำเตือนข้างต้น และขอให้ผู้อ่านลบค่าโฮสต์คีย์เก่าที่เคยบันทึกไว้ในไฟล์ "$HOME/.ssh/known_hosts" บนเครื่องโลคอลโฮสต์ออกก่อนด้วยคำสั่ง ssh-keygen -R 
<p>
เมื่อผู้อ่านต้องการล็อกอินเข้าสู่เครื่องวีเอ็มซึ่งถูกกำหนดค่าด้วยระบบคลาวด์อินนิตให้มีค่าไอพีเป็น 10.100.20.202 อีกครั้งหนึ่ง โปรแกรม ssh จะสอบถามผู้ใช้ให้แน่ใจว่าเครื่องเซอร์ฟเวอร์มีค่าโฮสต์คีย์ดังที่โปรแกรมได้รับแจ้งมาจริงและจะจดจำค่าโฮสต์คีย์ใหม่นั้นในไฟล์ known_hosts แล้วหลังจากนั้นโปรแกรม ssh จะให้ผู้อ่านป้อนพาสเวิร์ดเพื่อล็อกอิน
<p>
<pre>
$ cd $HOME/scripts
$ ssh foobar@10.100.20.202
The authenticity of host '10.100.20.202 (10.100.20.202)' can't be established.
ECDSA key fingerprint is SHA256:5BsqbDUpn9XtBoKcoVzR//5wandDFXmNpvrPQ7nwBUM.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added '10.100.20.202' (ECDSA) to the list of known hosts.
foobar@10.100.20.202's password: 
Welcome to Ubuntu ....
...
WARNING: Your password has expired.
You must change your password now and login again!
Changing password for foobar.
Current password: 
New password: 
Retype new password: 
passwd: password updated successfully
Connection to 10.100.20.202 closed.
$
$ ssh foobar@10.100.20.202
foobar@10.100.20.202's password: 
Welcome to Ubuntu ...
...
vm1$ sudo poweroff
$
</pre>
<p>
จากคำสั่งล็อกอินเข้าสู่บัญชีผู้ใช้ foobar บนเครื่อง 10.100.20.202 ข้างต้น ผู้อ่านจะสังเกตเห็นว่าโปรแกรม ssh จะให้ป้อนพาสเวิร์ดซึ่งหลังจากที่ผู้อ่านป้อนข้อความ barfoo ตามที่กำหนดในไฟล์ my-user-data-v2 แล้ว ระบบจะแจ้งว่าผู้อ่านจะต้องเปลี่ยนพาสเวิร์ดใหม่ทันทีและเมื่อเปลี่ยนเสร็จแล้วโปรแกรม ssh จะล็อกเอ้าและให้ผู้อ่านล็อกอินเข้ามาใหม่ ในการเปลี่ยนพาสเวิร์ดผู้อ่านจะต้องใส่ค่าพาสเวิร์ดเดิมแล้วจึงป้อนค่าพาสเวิร์ดใหม่สองครั้ง ท้ายที่สุดผู้อ่านจะสามารถล็อกอินเข้าสู่บัญชีผู้ใช้ foobar ด้วยพาสเวิร์ดใหม่ได้ และในตัวอย่างข้างต้นผู้อ่านจะปิดเครื่องวีเอ็มด้วยคำสั่ง poweroff
<p>
<b>ตัวอย่างข้อมูลผู้ใช้ my-user-data-v3: </b>
<p>
ในอันดับถัดไป ผู้เขียนจะแสดงการกำหนดค่าของวีเอ็มด้วยคลาวด์อินนิตอีกตัวอย่างหนึ่ง ซึ่งผู้เขียนจะเปลี่ยนข้อมูลผู้ใช้ดังไฟล์ my-user-data-v3 ที่จะได้กล่าวถึงต่อไป
<p>
ก่อนอื่น ผู้อ่านจะต้องใช้คำสั่ง "cloud-init clean" 
เพื่อยกเลิกการกำหนดค่า หรือลบไฟล์ my-vm1-v1.ovl และ my-cicfg.img ก่อน ดังที่กล่าวไปแล้วต้นบทที่ 7.5
<p>
เนื่องจากในตัวอย่างนี้ ผู้อ่านจะล็อกอินเข้าสู่วีเอ็มด้วยเอสเอสเอชคีย์ (ssh key) ดังนั้นผู้อ่านจะต้องใช้คำสั่ง ssh-keygen -t เพื่อสร้างคู่ไฟรเวท (private key) และพับลิกคีย์ (public key) ซึ่งในที่นี่เราเลือกใช้คีย์ชนิด ed22519 ซึ่งมีขนาดเล็กแต่มีความปลอดภัยสูง ผู้อ่านสามารถสร้างคีย์ดังกล่าวด้วยคำสั่งดังต่อไปนี้ 
<p>
<pre>
$ ssh-keygen -t ed25519 -f my_ed25519
Generating public/private ed25519 key pair.
Enter passphrase (empty for no passphrase): 
Enter same passphrase again: 
Your identification has been saved in my_ed25519
Your public key has been saved in my_ed25519.pub
The key fingerprint is:
SHA256:/bmsOtKgZ+N6WHnT+iFjv/AiV8/JRv9tvKB+3DSjNnE kasidit@flyvm
The key's randomart image is:
+--[ED25519 256]--+
|                 |
|                 |
|                 |
|         .       |
|       .S..      |
|      + o o..o E |
|     + +=+.=++*.o|
|    o B.** oBBo.+|
|    .*.=.=B*= .++|
+----[SHA256]-----+
$
</pre>
<p>
ในคำสั่งข้างต้น พารามีเตอร์ “-f my_ed25519” จะทำโปรแกรม ssh-keygen จะสร้างไฟล์คีย์ขึ้นสองไฟล์คือ my_ed25519 ซึ่งบรรจุไพรเวทคีย์ และไฟล์ my_ed25519.pub ซึ่งเก็บค่าพับลิกคีย์
<p>
ในอันดับถัดไป ผู้อ่านจะสร้างไฟล์ my-user-data-v3 เพื่อระบุข้อกำหนดให้กับระบบคลาวด์อินนิต ซึ่งในตัวอย่างนี้ผู้อ่านนำค่าพับลิกคีย์ที่ได้มาใช้เป็นส่วนประกอบหนึ่งของไฟล์นี้ด้วย เนื้อหาของไฟล์ my-user-data-v3 เป็นดังต่อไปนี้ 
<p>
<pre>
$ cd $HOME/images/cloud-images
$ vi my-user-data-v3
$ cat my-user-data-v3
#cloud-config
users:
  - name: ubuntu
    sudo: ALL=(ALL) NOPASSWD:ALL
    groups: users, admin
    home: /home/ubuntu
    shell: /bin/bash
    lock_passwd: false
    ssh-authorized-keys:
      - ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIKuDkaBn73qOXAksRQDJfsawuY44hqtYbgkMtw+4Ji4L kasidit@flyvm
  - name: foobar1
    groups: users
    inactive: '3'
    lock_passwd: false
  - name: foobar2
    groups: users
    expiredate: '2021-09-13'
    lock_passwd: false
ssh_pwauth: false
disable_root: false
chpasswd:
  list: |
     ubuntu:thammasat123
     foobar1:barfoo1
     foobar2:barfoo2
  expire: False
apt:
  primary:
    - arches: [default]
      uri: http://th.archive.ubuntu.com/ubuntu/
package_update: true
packages:
  - nginx
runcmd: 
  - [ ls, -l, / ]
  - ls -l /tmp
  - mkdir /run/mytestdir
  - [ wget, "http://www.google.com", -O, /run/mytestdir/index.html ]
write_files:
  - content: |
      # Test /etc/mytest file
      //
      TESTVAR="1"
    path: /etc/mytest
    owner: root:root
    permissions: '0644'  
final_message: "The system is finally up, after $UPTIME seconds"
$ 
</pre>
<p>
หัวข้อในไฟล์ my-user-data-v3 และความหมายของหัวข้อที่ต่างจากไฟล์ข้อกำหนดของผู้ใช้ที่เคยอธิบายไปแล้วดังนี้ 
<p>
<ol>
<li>“ssh-authorized-keys:” เป็นหัวข้อที่อนุญาตให้ผู้อ่านระบุรายการของพับลิกคีย์ที่ผู้ที่มีไพรเวทคีย์ที่เป็นคู่กันสามารถใช้ไพรเวทคีย์นั้นล็อกอินเข้าสู่บัญชีผู้ใช้ที่ระบุในหัวข้อ “name:” ที่ครอบคลุมหัวข้อ “ssh-authorized-keys:” นี้อยู่ (หมายถึงบัญชีผู้ใช้ “ubuntu” ในตัวอย่างข้างต้น) ผู้อ่านสามารถระบุรายการของพับลิกคีย์มากกว่าหนึ่งคีย์ภายใต้หัวข้อนี้ก็ได้ ระบบคลาวด์อินนิตจะกำหนดค่าเล่านี้ในการบูทครั้งแรก แต่ผลของการกำหนดค่าจะคงอยู่และอนุญาตให้ผู้ใช้ล็อกอินทางไกลสู่วีเอ็มได้โดยใช้คีย์ที่ระบุในครั้งถัดไปด้วย
<li>“inactive:” ตามด้วยข้อความตัวเลข เช่น ‘3’ ในตัวอย่างหมายถึงบัญชีผู้ใช้ระบุในหัวข้อ “name:” ที่ครอบคลุมหัวข้อนี้อยู่จะหมดอายุการใช้งานในเวลาสามวันนับตั้งแต่ถูกสร้างขึ้น 
<li>“expiredate:” หมายถึงบัญชีผู้ใช้ที่ครอบคลุมหัวข้อนี้อยู่จะหมดอายุการใช้งานในวันที่ที่กำหนด ยกตัวอย่างเช่น '2021-09-13' ในตัวอย่างข้างต้นหมายความว่าบัญชีผู้ใช้ foobar2 ในวันที่ 13 สิงหาคม 2021
<li>“ssh_pwauth: false” หัวข้อ “ssh_pwauth:” ถูกกำหนดค่าให้เป็น false หมายความว่าระบบคลาวด์อินินตจะกำหนดค่าให้โปรแกรมเอสเอสเอชดีมอนด์ (sshd) ไม่อนุญาตให้ผู้ใช้ล็อกอินทางไกลด้วยโปรโตคอลเอสเอสเอชโดยใช้พาสเวิร์ด ผู้ใช้จะสามารถล็อกอินทางไกลได้โดยใช้คู่คีย์เท่านั้น ระบบคลาวด์อินนิตจะกำหนดค่านี้ครั้งเดียวในการบูทั้งแรกแต่ผลของการกำหนดค่าจะคงอยู่ในคอนฟิกุเรชันไฟล์ของเอสเอสเอชดีมอนด์และมีผลต่อการใช้งานวีเอ็มในการบูทครั้งถัดไปด้วย
<li>หัวข้อ “apt:” และหัวข้อ “uri:” ภายใต้ “apt:” หมายถึงการกำหนดค่ายูอาร์ไอของอูบุนตูรีโพสิทอรี่ของวีเอ็ม ในตัวอย่างกำหนดให้เป็น http://th.archive.ubuntu.com/ubuntu/ ซึ่งระบบคลาวด์อินนิตจะกำหนดค่าในการบูทครั้งแรกแต่คาจะคงอยู่ในไฟล์ /etc/apt/sources.list ตลอดไปหลังจากนั้น (จนกว่าผู้อ่านจะเปลี่ยนค่า)
<li>“package_update: true” หมายถึงการให้มีการอัพเดทรายการแพคเกจจากอูบุนตูรีโพสิทอรี่ในการบูทครั้งแรกของวีเอ็ม
<li>“packages:” คือการกำหนดรายการแพคเกจที่จะได้รับการติดตั้งในการบูทครั้งแรกของวีเอ็ม ซึ่งในตัวอย่างจะติดตั้ง nginx
<li>“runcmd:” คือการประมวลผลคำสั่งในรายการที่ระบุทีละคำสั่งในการบูทครั้งแรก ในตัวอย่างระบบคลาวด์อินนิตจะประมวลผลคำสั่ง ls แบบต่างๆแล้วสุดท้ายจะดาวน์โหลดเว็บไซต์ www.google.com มาเก็บไว้ที่ไฟล์ index.html ในไดเรกทอรี่ /run/mytestdir ซึ่งจะถูกสร้างขึ้นในการบูทครั้งแรกเท่านั้น แต่ในการบูทครั้งถัดไปได้เรกทอรี่นี้จะถูกลบไปเพราะไดเรกทอรี่ /run เป็นไดเรกทอรี่ชั่วคราวสำหรับเก็บข้อมูลชั่วคราวในการบูทแต่ละครั้งที่ค่าจะได้รับการรีเซต (reset) เมื่อมีการรีบูท
<li>“write_files:” คือหัวข้อที่กำหนดให้ระบบคลาวด์อินนิตเขียนไฟล์ในการบูทครั้งแรก ในตัวอย่างข้างต้น ระบบคลาวด์อินนิตจะเขียนเนื้อหาภายใต้หัวข้อ “content:” ในไฟล์ /etc/mytest และกำหนดให้ไฟล์มีเจ้าของคือบัญชีผู้ใช้ root และมีเพอร์มิสชั่นแฟลกคือ 644 
<li>“final_message:” หัวข้อนี้จะพิมพ์ข้อความสู่หน้าจอคอนโซลหลังจากที่ระบบคลาวด์อินนิต ในตัวอย่างจะพิมพ์ข้อความและรายงานว่าใช้เวลาเท่าไรในการรันคลาวด์อินนิต
</ol>
<p>
เมื่อเขียนไฟล์ my-user-data-v3 เสร็จ ผู้อ่านจะใช้คำสั่ง cloud-localds ข้างล่างเพื่อนำค่าในไฟล์ my-network-v1.cfg และ my-user-data-v3 และ my-meta-data-v1 ไปใส่ในไฟล์ดิสค์อิมเมจ my-cicfg.img
<p>
<pre>
$ cloud-localds -v --network-config=my-network-v1.cfg my-cicfg.img <b>my-user-data-v3</b> \
                                                                     my-meta-data-v1
wrote my-cicfg.img with filesystem=iso9660 and diskformat=raw
$ 
</pre>
<p>
เมื่อเสร็จแล้ว ผู้อ่านจะรันวีเอ็มด้วยสคริปต์ ./vm-cloud-focal-vm1.sh อีกครั้งหนึ่ง แต่ก่อนที่ผู้อ่านจะสามารถล็อกอินทางไกลเข้าสู่วีเอ็มได้ผู้อ่านจะต้องลบค่าโฮสต์คีย์เดิมที่เข้าคู่กับค่าไอพี 10.100.20.202 ในไฟล์ $HOME/.ssh/known_hosts ก่อน 

<p>
<pre>
$ cd $HOME/scripts
$ ./vm-cloud-init1.sh
$ 
$ ssh-keygen -f "/home/kasidit/.ssh/known_hosts" -R "10.100.20.202"
...
</pre>
<p>
ในการล็อกอินทางไกลครั้งนี้ผู้อ่านจะออกคำสั่ง ssh โดยใช้พารามีเตอร์ “-i” ตามด้วยชื่อไฟล์ไพรเวทคีย์ที่เป็นคู่กันกับคีย์ที่ผู้อ่านกำหนดในไฟล์ข้อมูลผู้ใช้ของระบบคลาวด์อินนิต ดังตัวอย่างข้างล่าง ซึ่งโปรแกรม ssh จะให้ผู้ใช้ป้อนพาสเฟรสเพื่อถอดรหัสไฟล์ไพรเวทคีย์และล็อกอินเข้าสู่บัญชีผู้ใช้ ubuntu ในที่สุด 
<p>
<pre>
$ ssh -i my_ed25519 ubuntu@10.100.20.202
The authenticity of host '10.100.20.202 (10.100.20.202)' can't be established.
ECDSA key fingerprint is SHA256:eQeC7l2R713RubgKjTakErJ+xdrelHfK0V0yCEmLZXs.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added '10.100.20.202' (ECDSA) to the list of known hosts.
Enter passphrase for key 'my_ed25519': 
Welcome to Ubuntu 20.04.2 LTS (GNU/Linux 5.4.0-80-generic x86_64)
...
ubuntu@vm1:~$
ubuntu@vm1:~$ sudo apt update
Hit:1 http://th.archive.ubuntu.com/ubuntu focal InRelease
...
ubuntu@vm1:~$ $ cat /etc/mytest
# Test /etc/mytest file
//
TESTVAR="1"
ubuntu@vm1:~$ ls -l /etc/mytest
-rw-r--r-- 1 root root 37 Aug 13  2021 /etc/mytest
ubuntu@vm1:~$ ls -l /run/mytestdir/index.html
-rw-r--r-- 1 root root 16031 Aug 12 17:16 /run/mytestdir/index.html
ubuntu@vm1:~$
</pre>
<p>
เมื่อผู้อ่านล็อกอินเข้าสู่วีเอ็มแล้วผู้อ่านสามารถทดสอบว่าระบบคลาวด์อินนิตปฏิบัติงานตามที่สั่งหรือไม่ ดังนี้
<ul>
<li>ในอันดับแรกผู้ใช้สามารถใช้คำสั่ง “sudo apt update” เพื่อดูว่าโปรแกรม apt ดาวน์โหลดรายการแพคเกจมาจากยูอาร์ไอ th.archive.ubuntu.com หรือไม่ และ
<li>ผู้อ่านสามารถตรวจสอบว่าไฟล์ /etc/mytest และ /run/mytestdir/index.html ได้ถูกสร้างขึ้นและมีเนื้อหาตามที่กำหนดในไฟล์ my-user-data-v3 หรือไม่ 
</ul>
<p>
ซึ่งจากตัวอย่างข้างต้นจะเห็นว่าทุกอย่างถูกต้อง
<p>
ผู้อ่านสามารถใช้คำสั่ง “cloud-init analyze blame” เพื่อเรียกดูเวลาที่ระบบคลาวด์อินนิตใช้ในแต่ละขั้นตอนย่อยในการกำหนดค่าเริ่มต้นของวีเอ็ม
<p>
<pre>
ubuntu@vm1:~$ sudo cloud-init analyze blame 
-- Boot Record 01 --
     02.36900s (init-network/config-users-groups)
     01.04800s (init-network/config-growpart)
     01.02000s (init-network/config-resizefs)
     00.78600s (init-local/search-NoCloud)
     00.57500s (modules-config/config-grub-dpkg)
     00.32500s (init-network/config-ssh)
...
     00.00000s (init-network/config-migrator)
     00.00000s (init-network/config-disk_setup)
     00.00000s (init-network/config-bootcmd)
     00.00000s (init-local/check-cache)

1 boot records analyzed
ubuntu@vm1:~$
</pre>
<p>
ผู้อ่านสามารถใช้คำสั่ง “cloud-init analyze boot” เพื่อดูข้อมูลเกี่ยวกัยการบูทวีเอ็มได้ด้วย
<p>
<pre>
ubuntu@vm1:~$ sudo cloud-init analyze boot
-- Most Recent Boot Record --
    Kernel Started at: 2021-08-12 17:15:54.736857
    Kernel ended boot at: 2021-08-12 17:15:57.729996
    Kernel time to boot (seconds): 2.9931390285491943
    Cloud-init activated by systemd at: 2021-08-12 17:16:00.548323
    Time between Kernel end boot and Cloud-init ... (seconds): 2.818326950073242
    Cloud-init start: 2021-08-13 00:16:00.719000
successful
ubuntu@vm1:~$
</pre>
<p>
สุดท้ายผู้อ่านสามารถใช้คำสั่ง “cloud-init query –all” เพื่อดูข้อมูลรายละเอียดข้อกำหนดทุกอย่างที่ระบบคลาวด์อินนิตใช้ในการกำหนดค่าเริ่มต้นของวีเอ็ม ขอให้ผู้อ่านสังเกตว่าข้อมูลที่ผู้อ่านกำหนดในไฟล์ my-user-data-v3 จะถูกนำมาไว้ในไฟล์ /var/lib/cloud/instance/user-data.txt
<p>
<pre>
ubuntu@vm1:~$ cloud-init query --all 
{
 "_beta_keys": [
  "subplatform"
 ],
...
 "system_platform": "Linux-5.4.0-80-generic-x86_64-with-glibc2.29",
 "userdata": "<redacted for non-root user> file:/var/lib/cloud/instance/user-data.txt",
...
  "instance_id": "ins1",
  "kernel_release": "5.4.0-80-generic",
  "local_hostname": "vm1",
  "machine": "x86_64",
...
  "subplatform": "config-disk (/dev/sdb)",
  "system_platform": "Linux-5.4.0-80-generic-x86_64-with-glibc2.29",
  "variant": "ubuntu"
 },
 "variant": "ubuntu",
 "vendordata": "<redacted for non-root user> file:/var/lib/cloud/instance/vendor-data.txt"
}
ubuntu@vm1:~$
</pre>
<p>

<h2>7.6 การ commit การเปลี่ยนแปลงจาก overlay ลงสู่ base cloud-init template</h2>

ในกรณีที่ผู้อ่านประสงค์จะสรุปการเปลี่ยนแปลงที่เกิดขึ้นบนไฟล์ myvm1-v1.ovl ลงสู่ไฟล์ base image ของมันคือ focal-server-cloudimg-amd64.img ซึ่งเป็น cloud-init template เพื่อให้การใช้งานวีเอ็มเกิดอยู่บนไฟล์เดียว แทนที่จะต้องจัดการสองไฟล์ ผู้อ่านสามารถ commit การเปลี่ยนแปลงจาก overlay image ลงสู่ไฟล์ base image ได้โดยใช้คำสั่งต่อไปนี้ โดยที่เพื่อความสะดวก ผู้เขียนจะเปลี่ยนชื่อไฟล์ myvm1-v1.ovl เป็น vm.ovl และเมื่อจบการ commit แล้วผู้อ่านจะเปลียนชื่อไฟล์ focal-server-cloudimg-amd64.img ที่รวมการเปลี่ยนแปลงทุกอย่างแล้วเป็น vm.img

<pre>
On host1: 
$ cd ${HOME}/images
$ mv myvm1-v1.ovl vm.ovl
$ ls -l 
...
-rw-rw-r-- 1 openstack openstack  578355200 Nov 23 15:06 focal-server-cloudimg-amd64.img
-rw-r--r-- 1 openstack openstack 2301493248 Nov 23 15:05 vm.ovl
$
</pre>

ผู้อ่านจะเห็นว่าไฟล์ vm.ovl มีขนาดใหญ่กว่า focal-server-cloudimg-amd64.img 

ในอันดับถัดไป ผู้อ่านจะใช้คำสั่ง qemu-img commit เพื่อสรุปการเปลี่ยนแปลงในไฟล์ vm.ovl ลงสู่ base image

<pre>
On host1: 
$ qemu-img commit vm.ovl
Image committed.
$ ls -l
...
-rw-rw-r-- 1 openstack openstack 2806906880 Nov 23 15:13 focal-server-cloudimg-amd64.img
-rw-r--r-- 1 openstack openstack     262144 Nov 23 15:13 vm.ovl
$
$ mv focal-server-cloudimg-amd64.img vm.img
$
</pre>
ผู้อ่านจะเห็นว่าขนาดของไฟล์ vm.ovl ในขณะที่ขนาดของไฟล์ focal-server-cloudimg-amd64.img เพิ่มขึ้นมาก 

สุดท้ายผู้เขียนจะเปลี่ยนชื่อ focal-server-cloudimg-amd64.img เป็น vm.img เพื่อนำไปใช้งานต่อไป

<h2>7.7 ตัวอย่าง cloud-init configuration สำหรับใช้กับ Configuration script ของ OpenStack </h2>

<img width="642" height="404" alt="Screenshot 2569-03-19 at 10 28 49" src="https://github.com/user-attachments/assets/4ebe8616-2027-4072-8f23-10734aef3308" />
<p>
ผู้ใช้ระบบ OpenStack อาจกำหนดค่าดังต่อไปนี้ในช่อง Configuration Script
<p>
<b>ตัวอย่างที่ 1:</b>
<p>
<pre>
#cloud-config
users:
  - name: ubuntu
    sudo: ALL=(ALL) NOPASSWD:ALL
    groups: users, admin
    home: /home/ubuntu
    shell: /bin/bash
    lock_passwd: false
ssh_pwauth: true
disable_root: false
chpasswd:
  list: |
     ubuntu:thammasat123
  expire: False
</pre>
<p>
<b>ตัวอย่างที่ 2:</b>
<pre>
#cloud-config
users:
  - name: ubuntu
    sudo: ALL=(ALL) NOPASSWD:ALL
    groups: users, admin
    home: /home/ubuntu
    shell: /bin/bash
    lock_passwd: false
ssh_pwauth: true
disable_root: false
chpasswd:
  list: |
     ubuntu:thammasat123
  expire: False
apt:
  primary:
    - arches: [default]
      uri: http://th.archive.ubuntu.com/ubuntu/
package_update: true
</pre>
<p>
<b>ตัวอย่างที่ 3:</b>
<p>
<pre>
#cloud-config
users:
  - name: ubuntu
    sudo: ALL=(ALL) NOPASSWD:ALL
    groups: users, admin
    home: /home/ubuntu
    shell: /bin/bash
    lock_passwd: false
    ssh-authorized-keys:
      - ssh-ed25519 ....<b>snip</b>... examplename@mail.com
ssh_pwauth: true
disable_root: false
chpasswd:
  list: |
     ubuntu:thammasat123
  expire: False
apt:
  primary:
    - arches: [default]
      uri: http://th.archive.ubuntu.com/ubuntu/
package_update: true
</pre>
<p>
