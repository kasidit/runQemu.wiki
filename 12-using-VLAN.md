# 12. การสร้างและใช้งาน VLAN บนระบบเครือข่ายเสมือน
ระบบเครือข่ายในองค์กรอาจประกอบไปด้วยอุปกรณ์สวิตช์จำนวนมากและแต่ละสวิตช์มีพอร์ตหลายพอร์ต องค์กรมักจะแบ่งพอร์ตเหล่านี้ให้กับหน่วยงานภายในหลายหน่วยงาน ซึ่งแต่ละหน่วยงานอาจมีแอปพลิเคชันของตนเองและมีการบริหารจัดการไอทีของตนเอง

เมื่อแต่ละหน่วยงานติดตั้งแอปพลิเคชันของตนเองบนระบบเครือข่ายขององค์กร แอปพลิเคชันเหล่านั้นไม่ควรรบกวนกันอันอาจทำให้เกิดความผิดพลาดได้ ยกตัวอย่างเช่น ในขณะที่แอปพลิเคชันของฝ่ายการตลาดใช้งานซับเน็ต 10.0.0.0/24 แอปพลิเคชันของแผนกอื่นก็ไม่ควรใช้งานซับเน็ตนี้ ดังนั้นในการใช้งานระบบเครือข่ายร่วมกันจึงต้องมีการประสานงานกันเพื่อป้องกันไม่ให้เกิดปัญหาขึ้น การประสานงานนั้นทำได้ง่ายสำหรับองค์กรขนาดเล็กแต่ทำได้ยากสำหรับองค์กรขนาดกลางและใหญ่ที่มีความต้องการซับซ้อน นอกจากนั้นถึงแม้ว่าจะมีการประสานงานตกลงกัน เช่น ตกลงกันว่าแผนกการตลาดใช้ซับเน็ต 10.0.0.0/24 และแผนกการเงินใช้ซับเน็ต 10.0.1.0/24 เป็นต้น ในกรณีที่เกิดบั้ก (Bugs) ในแอปพลิเคชันอันเนื่องมาจากการกำหนดค่าพารามิเตอร์บางอย่างผิดพลาด การแก้ไขความผิดพลาดก็มักจะทำได้ยากและเสียเวลาเป็นอย่างยิ่ง

<img width="392" alt="Screen Shot 2565-11-22 at 08 52 40" src="https://user-images.githubusercontent.com/3139846/203197578-45a5977d-bf9f-4228-b0d4-7f6967d03690.png">
<br>ภาพที่ 5-7 การใช้งานระบบวีแลนในองค์กร

ด้วยเหตุนี้จึงมีการพัฒนาระบบวีแลน (VLAN) ขึ้น ระบบวีแลนคือระบบเครือข่ายที่อนุญาตให้มีการจัดสรรพอร์ตบนอุปกรณ์สวิตช์แต่ละเครื่องให้กับหน่วยงานใดหน่วยงานหนึ่งขององค์กรและแยกการสื่อสารจากพอร์ตที่ถูกจัดสรรให้กับองค์กรอื่น ระบบวีแลนทำให้หน่วยงานแต่ละหน่วยงานมีอิสระในการใช้งานระบบเครือข่ายของตนโดยไม่ต้องกังวลว่าจะมีการกำหนดค่าไอพีและซับเน็ตซ้ำซ้อนกับหน่วยงานอื่น ภาพ 5-7 แสดงการเชื่อมต่อระบบเครือข่ายวีแลนระหว่างอาคารสองอาคารที่ทั้งสองอาคารมีสำนักงานของแผนกฝ่ายขาย แผนกฝ่ายการตลาด แผนกฝ่ายผลิต (อาจแยกชั้นกันเป็นต้น) บริษัทได้ติดตั้งสวิตช์ทั้งสองอาคารและมีสายแลนเคเบิ้ลเชื่อมต่อสวิตช์ทั้งสองช้ามอาคารเรียกว่าสายทรั้ง (Trunks) และแบ่งพอร์ตในสวิตช์ Switch 1 (ซึ่งตั้งอยู่ที่อาคาร Building 1) ดังนี้คือ พอร์ตที่ 1 ให้ฝ่ายขาย พอร์ตที่ 2 ให้ฝ่ายการตลาด และพอร์ตที่ 3 ให้ฝ่ายผลิต ในขณะเดียวกันบริษัทก็แบ่งพอร์ตของ Switch 2 ที่ Building 2 ดังนี้คือ พอร์ตที่ 1 ให้ฝ่ายการตลาด พอร์ตที่ 2 ให้ฝ่ายผลิตและพอร์ตที่ 3 ให้ฝ่ายขาย สวิตช์ที่รองรับการปฏิบัติงานแบบวีแลนอนุญาตให้ผู้ใช้กำหนดค่าแทก (Tag) ให้กับพอร์ตแต่ละพอร์ตซึ่งในภาพผู้เขียนให้สีประกอบกับค่าแทกแต่ละค่าได้แก่ เขียวคือ 10 เหลืองคือ 20 และฟ้าคือ 30 เป็นต้น ซึ่งระบบเครือข่ายแบบวีแลนมีกฎว่าพอร์ตที่มีค่าแทกเหมือนกันถึงจะส่งข้อมูลถึงกันและกันได้เท่านั้น

<img width="489" alt="Screen Shot 2565-11-22 at 08 55 10" src="https://user-images.githubusercontent.com/3139846/203197935-ff2ccdaf-50ff-4c2b-b513-ab17e255ac5b.png">
<br>ภาพ 5-8 การใช้งานวีแลนในระบบเครือข่ายเสมือน

การส่งข้อมูลระหว่างพอร์ตที่มีค่าแทกเหมือนกันภายในสวิตช์เดียวกันกับการส่งข้อมูลข้ามสวิตช์ผ่านสายทรั้งมีรูปแบบของแฟรมของข้อมูลแบบอีเทอร์เนต (Ethernet Frame) ไม่เหมือนกัน ในการสื่อสารระหว่างพอร์ตภายในสวิตช์เดียวกันแฟรมข้อมูลจะถูกส่งระหว่างพอร์ตที่มีค่าแทกเหมือนกันโดยไม่มีการเปลี่ยนเนื้อหาของแฟรมเฮดเดอร์แต่อย่างใด แต่เมื่อมีการสื่อสารผ่านทรั้งพอร์ตค่าแทกของพอร์ตที่นำเข้าข้อมูลจะถูกใส่ลงไปในแฟรมแฮดเดอร์ด้วย เมื่อสวิตช์ผู้รับได้รับข้อมูลก็จะใช้ค่าแทกในแฟรมเฮดเดอร์นี้เพื่อพิจารณาว่าจะนำส่งแฟรมไปที่พอร์ตใดได้บ้าง

ในระบบเครือข่ายเสมือน ซอฟต์แวร์สวิตช์ก็อนุญาตให้มีการกำหนดค่าวีแลนแทกให้กับพอร์ตในสวิตช์เช่นกัน ภาพ 5-8 นำเสนอตัวอย่างการเชื่อมต่อและใช้งานระบบเครือข่ายเสมือนแบบใช้วีแลนแทกและทรั้งพอร์ต ที่ผู้เขียนจะแสดงขั้นตอนการสร้างในอันดับถัดไป

<h2>12.1 กำหนดค่าวีแลนแท็กด้วยโอเพ่นวีสวิชต์</h2>

รูปแบบคำสั่งเกี่ยวกับการกำหนดค่าวีแลนแทกให้กับโอเพนวีสวิตช์พอร์ต เป็นดังนี้

<pre>
ovs-vsctl set port port-name tag=tag-id
ovs-vsctl set port port-name trunks=tag-id1,tag-id2,...
</pre>

ก่อนที่จะกำหนดค่าวีแลนเทก ผู้อ่านจะใช้คำสั่ง ovs-vsctl show แสดงโครงสร้างของระบบเครือข่ายเสมือนบนเครื่อง host1

<pre>
On host1: 
$ sudo ovs-vsctl show
...
    Bridge br-int
        Port gw1
            Interface gw1
                type: internal
        Port xif1
            Interface xif1
                type: internal
        Port tap0
            Interface tap0
        Port ens4
            Interface ens4
        Port tap1
            Interface tap1
        Port br-int
            Interface br-int
                type: internal
...
$ 
</pre>

บนเครื่อง host1 ผู้อ่านใช้คำสั่งต่อไปนี้กำหนดให้ tap1 (ของ vm1) มีค่าแท็กเท่ากับ 1 กำหนดให้ tap0 (ของ vm2) มีค่าแท็กเท่ากับ 2 และอินเตอร์เฟส gw1 มีค่าแท็กคือ 2

<pre>
On host1: 
$ sudo ovs-vsctl set port tap1 tag=1
$ sudo ovs-vsctl set port tap0 tag=2
$ sudo ovs-vsctl set port gw1 tag=2 
</pre>

หลังจากนั้น ผู้อ่านจะเห็นค่าแท็กปรากฏในรายงานโครงสร้างของสวิตช์เสมือน

<pre>
On host1: 
$ sudo ovs-vsctl show
...
    Bridge br-int
        Port gw1
            tag: 2
            Interface gw1
                type: internal
        Port xif1
            Interface xif1
                type: internal
        Port tap0
            tag: 2
            Interface tap0
        Port ens4
            Interface ens4
        Port tap1
            tag: 1
            Interface tap1
        Port br-int
            Interface br-int
                type: internal
...
$ 
</pre>

จากการกำหนดค่าแทกข้างต้น ผู้อ่านจะสามารถ ping จาก host1 ผ่าน gw1 (10.90.0.1) ไปยัง vm2 (10.90.0.12) ได้เพราะพอร์ตทั้งสองมีวีแลนแทกเดียวกัน แต่ไม่สามารถ ping ไปที่ vm1 (10.90.0.11) ได้เนื่องจากมีค่าแทกต่างกัน

<pre>
On host1: 
$ ping 10.90.0.11
PING 10.90.0.11 (10.90.0.11) 56(84) bytes of data.
^C
--- 10.90.0.11 ping statistics ---
2 packets transmitted, 0 received, 100% packet loss, time 1023ms
 
$ ping -c 1 10.90.0.12
PING 10.90.0.12 (10.90.0.12) 56(84) bytes of data.
64 bytes from 10.90.0.12: icmp_seq=1 ttl=64 time=0.941 ms
 
--- 10.90.0.12 ping statistics ---
1 packets transmitted, 1 received, 0% packet loss, time 0ms
rtt min/avg/max/mdev = 0.941/0.941/0.941/0.000 ms
$
</pre>
 
ผู้อ่านสามารถเปลี่ยนค่าแทกของ gw1 ให้เป็น 1 โดยใช้คำสั่งต่อไปนี้

<pre>
On host1: 
$ sudo ovs-vsctl remove port gw1 tag 2
$ sudo ovs-vsctl set port gw1 tag=1
$ sudo ovs-vsctl show
...
    Bridge br-int
        Port gw1
            tag: 1
            Interface gw1
                type: internal
        Port xif1
            Interface xif1
                type: internal
        Port tap0
            tag: 2
            Interface tap0
        Port ens4
            Interface ens4
        Port tap1
            tag: 1
            Interface tap1
        Port br-int
            Interface br-int
                type: internal
...
$ 
</pre>

หลังจากนั้น ผู้อ่านก็จะสามารถ ping vm1 ได้ แต่จะไม่สามารถ ping vm2 ได้

<pre>
On host1: 
$ ping -c 1 10.90.0.11
PING 10.90.0.11 (10.90.0.11) 56(84) bytes of data.
64 bytes from 10.90.0.11: icmp_seq=1 ttl=64 time=1.79 ms
 
--- 10.90.0.11 ping statistics ---
1 packets transmitted, 1 received, 0% packet loss, time 0ms
rtt min/avg/max/mdev = 1.789/1.789/1.789/0.000 ms
$ ping -c 1 10.90.0.12
PING 10.90.0.12 (10.90.0.12) 56(84) bytes of data.
^C
--- 10.90.0.12 ping statistics ---
1 packets transmitted, 0 received, 100% packet loss, time 0ms
</pre>

ผู้อ่านใช้วีเอ็นซีเข้าไปใช้งานคอนโซลของ vm2

<pre>
On any host in 10.100.20.0/24 subnet: 
$ 
$ xtightvncviewer 10.100.20.151:12 &
$
</pre>



และเปลี่ยนค่าไอพีแอดเดรสของ vm2 ให้เป็น 10.90.0.11 ให้เหมือนกับของ vm1 เพื่อแสดงว่าวีแลนสามารถรองรับวีเอ็มที่ไอพีแอดเดรสซ้ำซ้อนได้ และผู้อ่านสามารถแยกเข้าถึงแต่ละวีเอ็มโดยการกำหนดค่าแทกที่แตกต่าง

<pre>
On vm2: 
$ cat /etc/netplan/00-installer-config.yaml
...
network:
  ethernets:
    ens3:
      addresses:
        - 10.90.0.12/24
      gateway4: 10.90.0.1
      nameservers: 
        addresses: 
        - 8.8.8.8
        search: 
        - tu.ac.th
  version: 2
$
$ cat /etc/netplan/00-installer-config.yaml | grep 10.90.0.12
        - 10.90.0.12/24
$ sudo sed -i "s/10.90.0.12/10.90.0.11/g" /etc/netplan/00-installer-config.yaml
$ cat /etc/netplan/00-installer-config.yaml | grep 10.90.0.11
        - 10.90.0.11/24
$ sudo netplan apply
</pre>

เมื่อผู้อ่านใช้ ssh (สมมุติว่าผู้อ่านมี account บนเครื่อง vm1 คือ "openstack") เรียกดู hostname ของเครื่อง 10.90.0.11 จาก host1 จะได้คำตอบเป็น vm1 เพราะ gw1 และ vm1 ใช้แทกค่าเดียวกัน

<pre>
On host1: 
$ ssh openstack@10.90.0.11 hostname
vm1
$
</pre>

ผู้อ่านจะใช้คำสั่งต่อไปนี้กำหนดค่าของวีแลนแทกของอินเตอร์เฟสบนเครื่อง host2 ดังนี้
<ol>
<li>      กำหนดค่าให้ xif2 มีค่าแทกเท่ากับ 2
<li>      กำหนดให้ค่าแทกของอินเตอต์เฟส tap0 ของ vm3 เท่ากับ 1 และ
<li>      กำหนดให้ค่าแทกของ tap1 ของ vm4 เท่ากับ 2
</ol>
และใช้คำสั่ง ovs-vsctl แสดงรายการของพอร์ตทั้งหมด

<pre>
On host2: 
$ sudo ovs-vsctl set port xif2 tag=2
$ sudo ovs-vsctl set port tap0 tag=1
$ sudo ovs-vsctl set port tap1 tag=2
$ sudo ovs-vsctl show
...
    Bridge br-int
        Port tap1
            tag: 2
            Interface tap1
        Port xif2
            tag: 2
            Interface xif2
                type: internal
        Port br-int
            Interface br-int
                type: internal
        Port tap0
            tag: 1
            Interface tap0
        Port ens4
            Interface ens4
...
$
</pre>

จากค่าแทกที่กำหนด ผู้อ่านจะสามารถ ping vm4 จากเครื่อง host2 (ผ่าน xif2) ได้ แต่จะไม่สามารถ ping vm3 ได้ ในชุดคำสั่งข้างล่าง ผู้อ่านสามารถใช้คำสั่ง route เพื่อแสดงตารางการเลือกเส้นทางส่งต่อข้อมูล (routing table) ในเคอร์เนิลของโอเอสของเครื่อง host2 ซึ่งจะเห็นว่า ถ้าแพคเกตมีค่าไอพีปลายทางอยู่ในซับเน็ต 10.90.0.0/24 แพคเกตจะถูกส่งต่อไปยังอินเตอร์เฟส xif2 ส่วนในคำสั่งถัดไปจะเห็นได้ว่า ผู้อ่านสามารถ ping 10.90.0.14 (vm4) ได้ (แต่ vm3 ไม่ได้)

ในคำสั่ง ping 10.90.0.11 (ขีดเส้นใต้) ผู้อ่านสามารถ ping จากเครื่อง host2 ไปยัง vm2 ซึ่งอยู่บนเครื่อง host1 ได้เพราะสาเหตุสองประการ
<ol>
<li>      ในภาพ 5-8 สวิตช์ br-int บนเครื่อง host2 เชื่อมต่อกับอินเตอร์เฟส ens4 ซึ่งจะส่งต่อข้อความ ARP จาก br-int บน host2 ข้ามเครื่องไปยัง br-int บนเครื่อง host1 และส่งต่อไปที่ tap0 ของ vm2 ในที่สุด
<li>      แทกของ xif2 และ tap0 บนเครื่อง host1 มีค่าเท่ากับ 2 เท่ากัน ส่วนอินเตอร์เฟส ens4 บนทั้งสองเครื่องยังไม่ได้รับการกำหนดค่าแทก และโดยดีฟอลต์เมื่ออินเตอร์เฟสไม่ได้รับการกำหนดค่าแทกอินเตอร์เฟสจะสามารถส่งข้อมูลที่มีค่าแทกได้ทุกแทก
</ol>

<pre>
On host2: 
$ route -n
Kernel IP routing table
Destination     Gateway         Genmask         Flags Metric Ref    Use Iface
0.0.0.0         10.100.20.1     0.0.0.0         UG    0      0        0 br0
10.90.0.0       0.0.0.0         255.255.255.0   U     0      0        0 xif2
10.100.20.0     0.0.0.0         255.255.255.0   U     0      0        0 br0
$
$ ping -c 1 10.90.0.13
PING 10.90.0.13 (10.90.0.13) 56(84) bytes of data.
^C
--- 10.90.0.13 ping statistics ---
1 packets transmitted, 0 received, 100% packet loss, time 0ms
$ ping -c 1 10.90.0.14
PING 10.90.0.14 (10.90.0.14) 56(84) bytes of data.
64 bytes from 10.90.0.14: icmp_seq=1 ttl=64 time=0.920 ms
 
--- 10.90.0.14 ping statistics ---
1 packets transmitted, 1 received, 0% packet loss, time 0ms
rtt min/avg/max/mdev = 0.920/0.920/0.920/0.000 ms
$ ping -c 1 10.90.0.11
PING 10.90.0.11 (10.90.0.11) 56(84) bytes of data.
64 bytes from 10.90.0.11: icmp_seq=1 ttl=64 time=1.62 ms
 
--- 10.90.0.11 ping statistics ---
1 packets transmitted, 1 received, 0% packet loss, time 0ms
rtt min/avg/max/mdev = 1.615/1.615/1.615/0.000 ms
$
</pre>

บนเครื่อง host1 ผู้อ่านสามารถ ping ข้ามเครื่องมายัง vm3 บน host2 ได้แต่ไม่สามารถ ping vm4 ได้ เพราะวีแลนแท็กของ gw1 เท่ากับของ vm3 แต่ไม่เท่ากับของ vm4

<pre>
On host1: 
$ route -n
Kernel IP routing table
Destination     Gateway         Genmask         Flags Metric Ref    Use Iface
0.0.0.0         10.100.20.1     0.0.0.0         UG    0      0        0 br0
10.0.0.0        0.0.0.0         255.255.255.0   U     0      0        0 xif1
10.90.0.0       0.0.0.0         255.255.255.0   U     0      0        0 gw1
10.100.20.0     0.0.0.0         255.255.255.0   U     0      0        0 br0
$
$ ping -c 1 10.90.0.13
PING 10.90.0.13 (10.90.0.13) 56(84) bytes of data.
64 bytes from 10.90.0.13: icmp_seq=1 ttl=64 time=1.67 ms
 
--- 10.90.0.13 ping statistics ---
1 packets transmitted, 1 received, 0% packet loss, time 0ms
rtt min/avg/max/mdev = 1.673/1.673/1.673/0.000 ms
$ ping -c 1 10.90.0.14
PING 10.90.0.14 (10.90.0.14) 56(84) bytes of data.
^C
--- 10.90.0.14 ping statistics ---
1 packets transmitted, 0 received, 100% packet loss, time 0ms
$ 
</pre>

ประโยชน์ประการหนึ่งของระบบเครือข่ายแบบวีแลนคือ ผู้อ่านสามารถกำหนดให้ กลุ่มของพอร์ต (ช่องทางที่อินเตอร์เฟสเชื่อมต่อเข้ากับสวิตช์) บนระบบเครือข่ายเสมือนที่มีค่าวีแลนแทกแตกต่างกันให้ใช้ซับเน็ตและไอพีแอดเดรสที่มีค่าซ้ำกันได้   ในภาพ 5-8 จะเห็นว่า ในกลุ่มของพอร์ตที่ค่าแทกของอินเตอร์เฟสเท่ากับ 2 ค่าไอพีของอินเตอร์เฟส xif2 ของ tap1 ของ vm4 และของ tap0 ของ vm2 อยู่ในซับเน็ต 10.90.0.0/24 และในกลุ่มของพอร์ตที่ค่าแทกของอินเตอร์เฟสเท่ากับ 1 ในภาพก็อยู่ในซับเน็ต 10.90.0.0/24 เช่นเดียวกัน นอกจากนั้นค่าไอพีของ vm1 และ vm2 ก็ซ้ำกันได้ด้วย

ในอันดับถัดไป เพื่อกำหนดค่าให้เหมือนในภาพ 5-8 ผู้อ่านจะเปลี่ยนค่าไอพีของ vm4 ให้เป็น 10.90.0.13 โดยใช้วีเอ็นซีเข้าคอนโซลของ vm4

<pre>
On any host in 10.100.20.0/24 subnet: 
$ 
$ xtightvncviewer 10.100.20.152:14 &
$
</pre>

เมื่อล็อกอินแล้วให้เปลี่ยนค่าไอพีแอดเดรสของ vm4 เป็น 10.90.0.13 (ด้วยคำสั่ง sed ข้างล่าง และผู้อ่านต้องไม่ลืมที่จะใช้คำสั่ง netplan apply ทุกครั้งที่มีการเปลี่ยนแปลง) เพื่อแสดงให้เห็นว่าวีแลนสามารถรองรับไอพีแอดเดรสซ้ำซ้อนได้ (ตอนนี้ไอพีของ vm3 และ vm4 ก็จะเท่ากันเช่นกัน)

<pre>
On vm4: 
$ 
$ cat /etc/netplan/00-installer-config.yaml
...
network:
  ethernets:
    ens3:
      addresses:
        - 10.90.0.14/24
      gateway4: 10.90.0.1
      nameservers: 
        addresses: 
        - 8.8.8.8
        search: 
        - tu.ac.th
  version: 2
$
$ cat /etc/netplan/00-installer-config.yaml | grep 10.90.0.14
        - 10.90.0.14/24
$ sudo sed -i "s/10.90.0.14/10.90.0.13/g" /etc/netplan/00-installer-config.yaml
$ cat /etc/netplan/00-installer-config.yaml | grep 10.90.0.13
        - 10.90.0.13/24
$ sudo netplan apply
</pre>

<h2>12.2 การกำหนดค่าวีแลนแท็กให้กับทรั้งค์พอร์ต</h2>

ในระบบเครือข่ายวีแลนเสมือน ผู้อ่านสามารถกำหนดค่าทรั้งค์พอร์ต trunk port ซึ่งหมายถึงพอร์ตที่เชื่อมต่อระหว่างสวิตช์ ซึ่งในที่นี้หมายถึงอาเตอร์เฟส ens4 บนเครื่อง host1 และ host2 ที่ทำหน้าที่เชื่อมต่อสวิตช์เสมือน br-int ของเครื่องโฮสต์ทั้งสองเข้าด้วยกัน ในคำสั่งถัดไป ผู้อ่านจะกำหนดให้ทรั้งพอร์ตมีค่าแทกเท่ากับ 1 บนเคื่อง host1

<pre>
On host1: 
$ sudo ovs-vsctl set port ens4 trunks=1
$ sudo ovs-vsctl show
    Bridge br-int
        Port gw1
            tag: 1
            Interface gw1
                type: internal
        Port xif1
            Interface xif1
                type: internal
        Port tap0
            tag: 2
            Interface tap0
        Port ens4
            trunks: [1]
            Interface ens4
        Port tap1
            tag: 1
            Interface tap1
        Port br-int
            Interface br-int
                type: internal
...
$
</pre>

คำสั่งข้างต้นส่งผลให้ Host2 ไม่สามารถ ping vm2 ได้ เพราะค่าแทกของ xif2 ไม่เท่ากับค่าแทกของทรั้งพอร์ต

<pre>
On host2: 
$ ping -c 1 10.90.0.11
PING 10.90.0.11 (10.90.0.11) 56(84) bytes of data.
^C
--- 10.90.0.11 ping statistics ---
1 packets transmitted, 0 received, 100% packet loss,….
</pre>

แต่ในทางกลับกัน Host1 สามารถ ping vm3 ได้ เพราะวีแทนแทกของ gw1 และของทรั้งพอร์ตตรงกัน

<pre>
On host1: 
$ ping -c 1 10.90.0.13
PING 10.90.0.13 (10.90.0.13) 56(84) bytes of data.
64 bytes from 10.90.0.13: icmp_seq=1 ttl=64 time=1.87 ms
 
--- 10.90.0.13 ping statistics ---
1 packets transmitted, 1 received, 0% packet loss, time 0ms
rtt min/avg/max/mdev = 1.865/1.865/1.865/0.000 ms
$
</pre>

ผู้อ่านสามารถกำหนดให้ทรั้งพอร์ตรองรับแพคเกตที่มีค่าวีแลนแทกที่แตกต่างกันได้ คำสั่งข้างล่างเปลี่ยนค่าแทกของทั้งพอร์ต ens4 ให้ส่งต่อแพคเกจที่มีค่าแทกเท่ากับ 1 หรือ 2 ก็ได้ หลังจากนั้น ผู้อ่านก็จะสามารถก็จะสามารถ ping vm ข้ามเครื่องจากเครื่องโฮสต์ทั้งสองเครื่องได้เหมือนเดิม

<pre>
On host1: 
$ sudo ovs-vsctl set port ens4 trunks=1,2
$ sudo ovs-vsctl show
    Bridge br-int
        Port gw1
            tag: 1
            Interface gw1
                type: internal
        Port xif1
            Interface xif1
                type: internal
        Port tap0
            tag: 2
            Interface tap0
        Port ens4
            trunks: [1, 2]
            Interface ens4
        Port tap1
            tag: 1
            Interface tap1
        Port br-int
            Interface br-int
                type: internal
...
$
</pre>

ในคำสั่งข้างต้น ผู้อ่านกำหนดค่าแทกสำหรับทรั้งพอร์ตบนเครื่อง host1 ซึ่งผู้อ่านสามารถกำหนดค่าแทกให้ทรั้งพอร์ตของ br-int บน host2 ได้เช่นเดียวกัน ซึ่งแพคเกตที่จะสามารถส่งผ่านทรั้งพอร์ตทั้งสองได้ต้องเป็นแพกเกตที่มีคุณสมบัติตรงตามเงื่อนไขของทรั้งพอร์ตบนทั้งสองเครื่อง คำสั่งต่อไปนี้เป็นการกำหนดค่าแทกของทรั้งพอร์ตบนเครื่อง host2 ให้เหมือนกับค่าแทกของทรั้งพอร์ตของ host1

<pre>
On host2: 
$ sudo ovs-vsctl set port ens4 trunks=1,2
</pre>

<h2>12.3 การกำหนดค่าวีแลนแทกด้วยเฟกบริดจ์</h2>

เนื่องจากการกำหนดค่าวีแลนแทกให้กับพอร์ตของวีเอ็มหลังจากรันวีเอ็มแล้วทำได้ยาก เพราะเราจะไม่รู้ว่าชื่อแทบอินเตอร์เฟสใดเป็นของวีเอ็มใด ดังนั้นผู้ออกแบบระบบเครือข่ายวีแลนเสมือนจึงได้สร้างสิ่งที่จะช่วยให้ผู้อ่านสามารถกำหนดค่าวีแลนแทกให้กับอินเตอร์เฟสของวีเอ็มเรียกว่าเฟกบริดจ์ขึ้น (fake bridge)

เฟกบริดจ์คือการกำหนดชื่อสวิตช์ใหม่ให้กับสวิตช์เสมือนที่มีอยู่แล้ว แต่ชื่อสวิตช์ใหม่นี้จะถูกแนบด้วยค่าวีแลนแทกค่าใดค่าหนึ่งโดยเฉพาะ เมื่อวีเอ็มสร้างแทปอินเตอร์เฟสและเชื่อมต่อแทปอินเตอร์เฟสเข้ากับเฟกบริดจ์ แทปอินเตอร์เฟสนั้นก็จะได้รับการกำหนดค่าวีแลนแทกของเฟก์บริดจ์โดยอัตโนมัติ คำสั่งสร้างเฟกบริดจ์มีรูปแบบดังนี้

<pre>
ovs-vsctl add-br fake-bridge parent-bridge VLAN 
</pre>

ในหัวข้อนี้ ผู้อ่านจะสร้างเฟกบริด์และใช้เฟกบริดจ์ประกอบการรัน vm1 ซึ่งผู้อ่านจะต้องปิดเครื่อง vm1 ที่รันอยู่แต่เดิมดังนี้ (สมมุติว่าคอมมานด์ไลน์พร๊อม vm1$ หมายถึงการออกคำสั่งคอมมานด์ไลน์ในเชลของเครื่อง vm1)

<pre>
On host1: 
$ ssh openstack@10.90.0.11
vm1$ sudo poweroff
</pre>

ผู้อ่านจะต้องทำดังนี้เพื่อสร้างและรันวีเอ็มแบบใช้เฟกบริดจ์

<b>ขั้นที่ 1:</b> สร้างเฟกบริดจ์ ในตัวอย่างข้างล่าง ผู้อ่านจะสร้างเฟกบริดจ์ชื่อ vlan1 ให้มีค่าวีแลนแทกเท่ากับ 1

<pre>
On host1: 
$ sudo ovs-vsctl add-br vlan1 br-int 1
</pre>

หลังจากสร้างแล้ว ผู้อ่านสามารถใช้คำสั่ง ovs-vsctl show ดูโครงสร้างของสวิตช์เสมือนซึ่งจะเห็นว่ามีพอรต์ชื่อ vlan1 เกิดขึ้นและพอร็ตนี้มีค่าแทกเท่ากับ 1 ขอให้ผู้อ่านสังเกตว่าในลิสต์ของพอร์ต มีพอร์ตชื่อ tap0 (ค่าแทก 2) ซึ่งเป็นชื่ออินเตอร์เฟสของวีเอ็มเพียงเครื่องเดียวที่รันอยู่บนเครื่อง host1 อยู่

<pre>
On host1: 
$ sudo ovs-vsctl show
    Bridge br-int
        Port gw1
            tag: 1
            Interface gw1
                type: internal
        Port xif1
            Interface xif1
                type: internal
        Port tap0
            tag: 2
            Interface tap0
        Port vlan1
            tag: 1
            Interface vlan1
                type: internal
        Port ens4
            trunks: [1, 2]
            Interface ens4
        Port br-int
            Interface br-int
                type: internal
...
$
</pre>

<b>ขั้นที่ 2 :</b> สร้างสคริปต์ไฟล์สองไฟล์เพื่อให้คิวอีมูไฮเปอร์ไวเซอร์เรียกเพื่อเชื่อมต่อแทปอินเตอร์เฟสเข้าสูเฟกบริดจ์ vlan1 เมื่อคิวอีมูเริ่มรันวีเอ็มและเพื่อลบพอร์ตและแทปอินเตอร์เฟสออกจาก vlan1 เมื่อวีเอ็มจบการทำงาน สคริปต์ทั้ง สองจะต้องเป็นแบบ executable (ในตัวอย่างนี้เรากำหนดให้ permission flag คือ 755) ไฟล์ทั้งสองได้แก่
<ul>
<li>      ovs-vlan1-ifup ซึ่งจะใช้คำสั่ง ovs-vsctl add-port เข้ากับสวิตช์ vlan1
<li>      ovs-vlan1-ifdown ซึ่งจะใช้คำสั่ง ovs-vsctl del-port ออกจาก vlan1
</ul>

<pre>
On host1: 
$ cd ${HOME}/etc
$ cp ovs-ifup ovs-vlan1-ifup
$ cp ovs-ifdown ovs-vlan1-ifdown
$
$ vi ovs-vlan1-ifup
$ cat ovs-vlan1-ifup
#!/bin/sh
switch='vlan1'
/usr/sbin/ifconfig $1 0.0.0.0 up
/usr/bin/ovs-vsctl add-port ${switch} $1
$
$ vi ovs-vlan1-ifdown
$ cat ovs-vlan1-ifdown
#!/bin/sh
switch='vlan1'
/usr/sbin/ifconfig $1 0.0.0.0 down
/usr/bin/ovs-vsctl del-port ${switch} $1
$
</pre>

<b>ขั้นที่ 3 :</b> ผู้อ่านใช้คำสั่งข้างล่างเขียนสคริปต์สำหรับรันวีเอ็มชื่อ vm1-fb.sh โดยที่สคริปต์จะเรียกใช้ ovs-vlan1-ifup และ ovs-vlan1-ifdown ในบรรทัดออปชั่นที่ขีดเส้นใต้

<pre>
On host1: 
$ cd ${HOME}/scripts
$ cp vm1.sh vm1-fb.sh
$ vi vm1-fb.sh 
$
$ cat vm1-fb.sh 
#!/bin/bash
numsmp="2"
memsize="2G"
etcloc=${HOME}/etc
imgloc=${HOME}/images/
imgfile="vm1.ovl"
#
exeloc="/usr/bin"
#
sudo ${exeloc}/qemu-system-x86_64 \
     -enable-kvm \
     -cpu host,kvm=off \
     -smp ${numsmp} \
     -m ${memsize} \
     -drive file=${imgloc}/${imgfile},format=qcow2 \
     -boot c \
     -vnc :11 \
     -netdev type=tap,script=${etcloc}/ovs-vlan1-ifup,\
                       downscript=${etcloc}/ovs-vlan1-ifdown,id=hostnet1 \
     -device virtio-net-pci,romfile=,netdev=hostnet1,mac=00:81:50:b0:01:94 \
     -rtc base=localtime,clock=vm 
$
</pre>

<b>ขั้นที่ 4 :</b> สุดท้าย ผู้อ่านจะรันวีเอ็ม vm1-fb และตรวจสอบการเชื่อมต่อ

<pre>
On host1: 
$ ./vm1-fb.sh &
</pre>

และเมื่อรันแล้ว ผู้อ่านสามารถลิสต์ดูรายการพอร์ตและจะเห็นว่ามีพอร์ตชื่อ tap1 (เชื่อมต่อกับแทปอินเตอร์เฟสชื่อเดียวกัน) ถูกสร้างขึ้นและพอร์ตนี้มีค่าวีแลนแทกคือ 1

<pre>
On host1: 
$ sudo ovs-vsctl show
...
    Bridge br-int
...
        Port tap0
            tag: 2
            Interface tap0
        Port vlan1
            tag: 1
            Interface vlan1
                type: internal
        Port ens4
            trunks: [1, 2]
            Interface ens4
        Port tap1
            tag: 1
            Interface tap1
        Port br-int
            Interface br-int
                type: internal
...
</pre>

ขอให้ผู้อ่านสังเหตุว่า พอร์ต vlan1 นั้นเป็นเหมือนสวิตช์แบบบริดจ์จำลองที่วีเอ็มอ้างอิงเพื่อใช้สร้างพอร์ต tap0 เพื่อเชื่อมต่อแทบอินเตอร์เฟสของตนเท่านั้น เมื่อพิจารณาจากโครงสร้างจะเห็นว่า tap0 เป็นพอร์ตภายในสวิตช์ br-int ไม่ไช่ vlan1 (ซึ่งจริงๆแล้วเป็นเพียงแค่พอร์ตหนึ่งของ br-int เช่นกัน)

จากภาพ 5-8 วีเอ็มที่มีค่าไอพี 10.90.0.11 มีอยู่สองวีเอ็ม คือ vm1 และ vm2 ซึ่งมีค่าวีแลนแท็กคือ 1 และ 2 ตามลำดับ ผู้อ่านสามารถทดสอบความถูกต้องของ vm1 ที่เพิ่งรันได้ โดยออกคำสั่งประมวลผลคำสั่งทางไกลข้างล่างให้เครื่องที่มีไอพี 10.90.0.11 รันคำสั่ง hostname จากเครื่อง host1 ซึ่งมีอินเตอร์เฟส gw1 ที่มีค่าวีแลนแท็กคือ 1 เหมือนกัน ถ้าทุกอย่างถูกต้อง ผู้อ่านจะได้ผลลัพธ์ข้างล่าง

<pre>
On host1: 
$ ssh openstack@10.90.0.11 hostname
vm1
$
</pre>

<h2>12.3 การลบค่าวีแลนแทกออกจากพอร์ตและทรั้งพอร์ต</h2>

ในขณะที่วีเอ็มรันอยู่ ผู้อ่านสามารถลบค่าวีแลนแท็กออกจากพอร์ตได้เสมอ ซึ่งพอร์ตที่ถูกลบค่าแท็กออกจะกลับไปอยู่ในสถานะดีฟอลต์คือยอมรับแพคเกตที่มีค่าหรือไม่มีค่าแทกก็ได้ และหลังจากลบค่าวีแลนแท็กไปแล้ว ผู้อ่านจะกำหนดค่าแท็กให้ใหม่ภายหลังโดยใช้คำสั่งที่ได้บรรยายไปก่อนหน้าก็ได้

ในการลบค่าวีแลนแท็กออกจากโอเพนวีสวิตช์พอร์ตและทรั้งพอร์ตบนเครื่อง host1 ผู้อ่านสามารถออกคำสั่งต่อไปนี้

<pre>
On host1: 
$ sudo ovs-vsctl remove port gw1 tag 1
$ sudo ovs-vsctl remove port tap0 tag 2
$ sudo ovs-vsctl remove port tap1 tag 1
$ sudo ovs-vsctl del-br vlan1
$ sudo ovs-vsctl remove port ens4 trunks 1
$ sudo ovs-vsctl remove port ens4 trunks 2
$ sudo ovs-vsctl show
...
    Bridge br-int
        Port gw1
            Interface gw1
                type: internal
        Port xif1
            Interface xif1
                type: internal
        Port tap0
            Interface tap0
        Port ens4
            Interface ens4
        Port tap1
            Interface tap1
        Port br-int
            Interface br-int
                type: internal
...
$
</pre>

บนเครื่อง host2 ผู้อ่านจะออกคำสั่งแบบเดียวกัน ซึ่งผู้เขียนจะขอให้ทำเป็นแบบฝึกหัด