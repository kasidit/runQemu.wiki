# การสร้าง Bonding
ในกรณีที่มี Network Interface Cards เชื่อมต่อกับ LAN เดียวกันมากว่า 1 NIC 
ผู้อ่านสามารถ Bond NIC ทั้งสองเข้าด้วยกันดังนี้
สมมุติว่ามี NIC ได้แก่ eno1 และ eno2 
ให้แก้ไขไฟล์ netplan เช่นใน /etc/netplan/50-cloud-init.yaml
ที่แต่เดิมเป็น 
<pre>
$ sudo vi /etc/netplan/50-cloud-init.yaml
network:
    ethernets:
        eno1:
            addresses:
            - 172.18.33.4/25
            nameservers:
                addresses:
                - 8.8.8.8
                search: []
            routes:
            -   to: default
                via: 172.18.33.1
    version: 2
</pre>
ให้ติดตั้ง package ดังนี้
<pre>
$ sudo apt update
$ sudo apt install ifenslave
</pre>
หลังจากนั้นให้เปลี่ยนไฟล์ /etc/netplan/50-cloud-init.yaml ดังนี้
<pre>
$ sudo cp /etc/netplan/50-cloud-init.yaml backup/50-cloud-init.yaml.orig
$ sudo vi /etc/netplan/50-cloud-init.yaml
... tba ...
</pre>
