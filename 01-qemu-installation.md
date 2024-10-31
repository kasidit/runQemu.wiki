<h1>01. การติดตั้งคิวอีมู</h1>
ผู้อ่านสามารถติดตั้ง คิวอีมู ได้สองวิธีได้แก่ 1) ติดตั้งโดยใช้ซอฟต์แวร์เอพีที (apt utility) และ 2) ติดตั้งโดยการคอมไพล์จากซอร์สโค้ด ซึ่งผู้เขียนจะแสดงการติดตั้งทั้งสองวิธีในตอนนี้ 
<p>
ในอันดับแรกสมมุติว่า ผู้อ่านมีบัญชีล็อกอิน (login) ชื่อ openstack บนเครื่องโฮสต์คอมพิวเตอร์ที่รัน อูบุนตู 20.04 (หรือ 16.04 ดังที่ได้กล่าวก่อนหน้า) ขอให้ผู้อ่านล็อกอินเข้าสู่เครื่องโฮสต์เและกำหนดค่าในไฟล์ /etc/sudoers ให้ผู้ใช้ openstack บนเครื่องโฮสต์คอมพิวเตอร์นี้ สามารถใช้คำสั่ง sudo ได้โดยไม่ต้องใส่พาสเวิร์ด (password) ดังนี้
<p>
<pre>
$ sudo cat /etc/sudoers
#
# This file MUST be edited with the 'visudo' command as root.
#
# Please consider adding local content in /etc/sudoers.d/ instead of
# directly modifying this file.
#
# See the man page for details on how to write a sudoers file.
#
Defaults        env_reset
Defaults        mail_badpass
Defaults        secure_path="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/snap/bin"

... 
ไม่เปลี่ยนแปลง ละไว้ไม่นำมาแสดงในที่นี้

#User privilege specification
root    ALL=(ALL:ALL) ALL
#Members of the admin group may gain root privileges
%admin ALL=(ALL) ALL

#Allow members of group sudo to execute any command
%sudo   ALL=(ALL:ALL) ALL

openstack ALL=(ALL) NOPASSWD:ALL

#See sudoers(5) for more information on "#include" directives:
#includedir /etc/sudoers.d
$
</pre>
<p>
ผู้อ่านต้องเพิ่ม openstack ALL=(ALL) NOPASSWD:ALL เข้าไปในบรรทัดใต้ “# Allow members of group sudo to execute any command” และเซฟ (save) ไฟล์ 
<p>
<h2>1.1 ติดตั้งคิวอีมูจากแพคเกจรีโพสิทอรี่ของอูบุนตู</h2>
<p>
ในกรณีติดตั้งโดยใช้เอพีที ผู้อ่านสามารถใช้คำสั่งต่อไปนี้ <b>ข้อแนะนำ</b> เพื่อความรวดเร็วในการติดตั้งผู้เขียนขอแนะนำให้กำหนดค่า รีโพสิทอรี่ของอูบุนตูใน (repository) ในไฟล์ /etc/apt/sources.list ให้ใช้ “th.archive.ubuntu.com” 
<p>
ในกรณีที่ โฮสโอเอสของผู้อ่านคือระบบ อูบุนตู 20.04 ผู้อ่านสามารถใช้คำสั่งข้างล่าง (ในตัวอย่างคำสั่ง ผู้เขียนได้ติดตั้งเพจเกจของ libvirt และ virt-manager ด้วยเพื่อที่ผู้อ่านจะได้ใช้ได้เมื่อต้องการ ถ้าไม่ใช้ผู้อ่านสามารถติดตั้งเพียง qemu-kvm ได้) 
<p>
<pre>
$ sudo apt update
$ sudo apt install qemu-kvm 
$
$ which qemu-system-x86_64
/usr/bin/qemu-system-x86_64
$ 
$ qemu-system-x86_64 --version
QEMU emulator version 4.2.1 (Debian 1:4.2-3ubuntu6.18)
Copyright (c) 2003-2019 Fabrice Bellard and the QEMU Project developers
$
</pre>
สำหรับ Ubuntu 22.04 หรือใหม่กว่า ใช้คำสั่ง 
<pre>
$ sudo apt install qemu-system-x86
$
$ qemu-system-x86_64 --version
QEMU emulator version 6.2.0 (Debian 1:6.2+dfsg-2ubuntu6.23)
Copyright (c) 2003-2021 Fabrice Bellard and the QEMU Project developers
$
</pre>
<p>
ผู้อ่านอาจติดตั้ง packages ต่อไปนี้เพิ่มเติม ถ้าต้องการใช้ libvirt utility 
<p>
<pre>
$ sudo apt update
$ sudo apt install libvirt-daemon-system libvirt-clients \
           bridge-utils virtinst virt-manager
$
</pre>
<details>
<summary>กด ในกรณีที่ติดตั้งบน Ubuntu 16.04</summary>
<p>
แต่ถ้าโฮสโอเอสของผู้อ่านคือระบบ อูบุนตู 16.04 ผู้อ่านสามารถใช้คำสั่ง 
<pre>
$ sudo apt-get update
$ sudo apt-get install qemu-kvm libvirt-bin ubuntu-vm-builder 
</pre>
</details>
<p>
<p>
<h2>1.2 ติดตั้งคิวอีมูโดยคอมไพล์จากซอร์สโค้ด</h2>
<p>
ในการคอมไพล์ซอร์สโค้ดและติดตั้งคิวอีมูนั้น ในขั้นแรกผู้ใช้จะต้องติดตั้งซอฟต์แวร์เพกเกจที่จำเป็นต้องมี (required packages) ได้แก่ git glib2.0-dev และ libfdt ดังนี้
<p>
<pre>
$ sudo apt install gcc build-essential
$ sudo apt-get install git libglib2.0-dev libfdt-dev libpixman-1-dev zlib1g-dev
$ sudo apt-get install python3-venv python3-pip python-tomli sphinx
$ sudo apt install ninja-build
</pre>
ในกรณีของ เวอร์ชั่น 9.1.0 ผู้อ่านต้องติดตั้ง package ต่อไปนี้
<pre>
$ pip install sphinx-rtd-theme
</pre>
ในกรณีของ เวอร์ชั่น 8.1.0 ผู้อ่านต้องติดตั้ง package ต่อไปนี้
<pre>
$ export LC_ALL="en_US.UTF-8"
$ export LC_CTYPE="en_US.UTF-8"
$ sudo dpkg-reconfigure locales
</pre>
<p>
ถัดจากนั้นก็ติดตั้งซอฟต์แวร์แพกเกจแนะนำ (recommended packages) ดังนี้
<p>
<pre>
$ sudo apt-get install git-email libaio-dev libbluetooth-dev \
  libbrlapi-dev libbz2-dev \
  libcap-dev libcap-ng-dev libcurl4-gnutls-dev libgtk-3-dev \
  libibverbs-dev libjpeg8-dev libncurses5-dev libnuma-dev \
  librbd-dev librdmacm-dev \
  libsasl2-dev libsdl1.2-dev libseccomp-dev libsnappy-dev libssh2-1-dev \
  libvde-dev libvdeplug-dev libvte-dev libxen-dev liblzo2-dev \
  valgrind xfslibs-dev
$
</pre>
<p>
ขอให้ผู้อ่านดาวน์โหลด คิวอีมู ซอร์สโค้ด (source code) ของคิวอีมู เวอร์ชันที่ต้องการ จาก เว็บไซต์ https://www.qemu.org/download/ โดยใช้คำสั่งต่อไปนี้ (สมมุติว่าต้องการติดตั้งเวอร์ชั่น 9.1.1) 
<pre>
$ wget https://download.qemu.org/qemu-9.1.1.tar.xz
$ ls -l
-rw-rw-r-- 1 ubuntu ubuntu 132584840 Oct 27 00:53 qemu-9.1.1.tar.xz
$
$ tar xvf qemu-9.1.1.tar.xz
$ ls -l
drwxrwxr-x 60 ubuntu ubuntu      4096 Oct 21 12:41 qemu-9.1.1
-rw-rw-r--  1 ubuntu ubuntu 132584840 Oct 27 00:53 qemu-9.1.1.tar.xz
$
</pre> 
<p>
ถัดไปผู้ใช้ต้องใช้คำสั่ง configure และ make และ make install เพื่อคอมไพล์และติดตั้งคิวอีมู เริ่มต้นขอให้ผู้อ่าน cd เข้าสู่ไดเรกทอรี่ qemu-6.1.0 และ สร้างไดเรกทอรี่ย่อย (subdirectory) ชื่อ build เพื่อเก็บออปเจคต์ (object) ไฟล์ และไฟล์ชั่วคราวที่ใช้ในการสร้างคิวอีมู และ cd เข้าสู่ไดเรกทอรี่ย่อย build เพื่อออกคำสั่ง configure เพื่อกำหนดค่าพารามีเตอร์ สำหรับการติดตั้ง
<p>
<pre>
$ cd qemu-9.1.1
$ mkdir build
$ cd build
$ ../configure -h
Usage: configure [options]
Options: [defaults in brackets after descriptions]
...
ละรายละเอียด
...
$
</pre>
<p>
คำสั่ง “configure -h” ข้างต้น แสดงให้เห็นว่าคิวอีมูอนุญาตให้ ผู้อ่าน กำหนดค่าทางเลือก (options) ต่างๆสำหรับการติดตั้งได้มากมาย โดยที่เราจะกล่างถึงทางเลือกที่สำคัญต่อการติดตั้งในบทนี้เท่านั้น ได้แก่
<ul>
<li>prefix: เป็นตัวแปรสำหรับกำหนดตำแหน่งของไดเรกทอรี่สำหรับเก็บไบนารี่ไฟล์ของซอฟต์แวร์ (installation directory) ที่หลังจาก compile เสร็จแล้ว เมื่อผู้อ่านออกคำสั่ง make install โปรแกรม make จะติดตั้งไบนารี่ไฟล์ของคิวอีมูที่ไดเรกทอรี่นี้ ในกรณีที่ไม่กำหนดค่า prefix ค่าดีฟอลต์ (default) ของไดเรกทอรี่นี้คือ /usr/local/bin
<li>target-list: เป็นพารามีเตอร์ที่ใช้ระบุรายการของไอเอสเอที่ผู้อ่าน ต้องการให้คิวอีมูประมวลผลได้ ยกตัวอย่างเช่นถ้า ผู้อ่าน ต้องการให้คิวอีมูรันวีเอ็มที่มีเกสท์โอเอสและแอปพลิเคชันที่มีชุดคำสั่งเป็นแบบ เออาร์เอ็ม (ARM) ผู้ใช้ก็ต้อง ระบุ aarch64-softmmu เป็น target-list เป็นต้น
<li>enable: เป็นพารามีเตอร์ที่ใช้ระบุว่าผู้อ่านจะให้คิวอีมูซอฟต์แวร์ที่สร้างขึ้นใช้ความสามารถพิเศษอย่างไรที่โฮสต์คอมพิวเตอร์มีเพื่อสนับสนุนการประมวลผลแบบเสมือน ยกตัวอย่างเช่น enable-kvm หมายถึง ซอฟต์แวร์คิวอีมูที่สร้างขึ้นจะใช้อุปกรณ์ /dev/kvm เพื่อเข้าถึงความสามารถของซีพียูที่สนับสนุนการประมวลผลแบบเสมือน (hardware-assisted virtualization)
</ul>
สำหรับตัวอย่างในบทนี้ เราจะกำหนดให้ติดตั้งไบนารี่ไฟล์ของคิวอีมูที่ไดเรกทอรี่ $HOME/bin และเราจะสร้างคิวอีมูซอฟต์แวร์เพื่อรองรับวีเอ็มที่มีลักษณะการประมวลผลชุดคำสั่งไอเอสเอต่อไปนี้ 
<p>
<ul>
<li>ไอเอสเอแบบ x86_64 (64 bits) ที่ใช้ความสามารถของซีพียูที่สนับสนุนการประมวลผลแบบเสมือน (Hardware-Assisted Virtualization) (Intel VT-x หรือ AMD svm) ผู้อ่านต้องทดสอบว่าซีพียูของเครื่องโฮสที่จะรันสนับสนุนการประมวลผลของคิวอีมูในโหมดนี้หรือไม่โดยใช้คำสั่ง (สำหรับ Intel CPU) 
<pre>
$ sudo grep --color vmx /proc/cpuinfo
… vmx … 
$
</pre>
ถ้ามีข้อความ vmx ปรากฏขึ้นบนหน้าจอเป็นคุณสมบัติหนึ่งของซีพียู เครื่องโฮสก็สามารถประมวลผลในโหมดนี้ได้
<li>แบบที่ออกคำสั่งประมวลผล เกสท์โอเอส ที่เป็นไอเอสเอแบบ x86_64 โดยออกคำสั่งประมวลผลแบบจำลองการประมวลผล (Emulation) ในยูสเซอร์โหมด (User Mode) ที่ไม่ใช้ความสามารถของซีพียูที่สนับสนุนการประมวลผลแบบเสมือน
</ul>
หลังจากนั้นผู้อ่านต้องคอมไพล์ซอร์สโค้ดด้วยคำสั่ง "make" ซึ่งจะใช้เวลาพอสมควร และติดตั้งสู่ prefix ไดเรกทอรี่ ด้วย "make install" (ในกรณีที่ installation ไดเรกทอรี่ เป็นไดเร็กตอรี่ที่ต้องใช้ root access ผู้อ่านต้องใช้คำสั่ง sudo)
<p>
<pre>
$ mkdir $HOME/qemu
$
$ ../configure --prefix=$HOME/qemu --target-list=x86_64-softmmu,x86_64-linux-user \
               --enable-kvm 
...
$
$ make
...
$ make install
...
$
</pre>
<p>
หลังจากการเสร็จสิ้นการคอมไพล์และติดตั้ง ผู้อ่านสามารถเรียกใช้ไฟล์เช่น qemu-system-x86_64 และ qemu-img อยู่ที่ prefix ไดเรกทอรี่ได้ ผู้อ่านอาจกำหนดค่าในตัวแปรสภาพแวดล้อม (Environment Variables) $PATH ของคอมมานด์ไลน์เชลที่ผู้อ่านใช้เพื่อเรียกใช้ไบนารี่ไฟล์เหล่านั้นโดยอัตโนมัติ ยกตัวอย่างเช่น
<pre>
$ export PATH=$HOME/qemu/bin;$PATH
</pre>