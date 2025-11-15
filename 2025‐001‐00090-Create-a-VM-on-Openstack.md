# สร้าง VM บน OpenStack และใช้เป็นเครื่องโฮสต์

สร้าง VM บน OpenStack และใช้เป็นเครื่องโฮสต์สำหรับทำ Assignment โดยมี Spec ดังนี้ 
<ol>
  <li>Guest OS คือ ubuntu-24.04-server
  <li>กำหนดชื่อวีเอ็มโดย <b>เริ่มต้นด้วย vm แล้วต่อ (ติดกับ vm) ด้วยเลข 4 ตัวสุดท้ายชองรหัส นศ ที่เป็นตัวแทนกลุ่ม</b>
  <li>รันวีเอ็มบน image ไม่ต้องสร้าง volume 
  <li>ใช้ Flavor <b>t2.asg4</b>
  <li>เชื่อมต่อกับ Local Network ที่ นศ สร้างขึ้น ซึ่ง OpenStack Neutron (component ของ OpenStack สำหรับจัดการระบบเครือข่าย) จะแจก IP Address (Fixed IP Address) ให้กับ VM instance ที่ นศ สร้างขึ้น (นศ ต้องจำค่านี้ไว้ใช้ต่อไป)
  <li>กำหนด security group โดยที่ นศ ต้องสร้าง security group ต่อไปนี้ และ attach เข้ากับวีเอ็ม 
      <ul>
        <li>sshicmp: เปิด SSH Port (22) และ รับ ALL ICMP packages
        <li>vncports: เปิด port 5981 อละ 5995 สำหรับ ให้ VNC console client ส่งข้อมูลให้ VNC server ที่รันบน VM ที่นศจะสร้างขึ้น
      </ul>
  <li>กำหนด configuration คือ 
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
   <li>ให้ allocate และ Associate Floating IP เข้ากับวีเอ็ม 
   <li> หลังจากนั้นให้ ssh login เข้าสู่วีเอ็มทาง Floating IP 
</ol>