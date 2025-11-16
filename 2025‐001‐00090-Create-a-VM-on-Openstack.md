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

# สร้าง VM บน OpenStack และใช้เป็นเครื่องโฮสต์

<a href="https://youtu.be/BwQBrUVO3CI">ดูวิดีโอประกอบ</a>
<p>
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