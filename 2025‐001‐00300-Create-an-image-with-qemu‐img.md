# สร้างฮาร์ดดิสค์อิมเมจแบบเสมือนด้วยคำสั่ง qemu img
## 1 การสร้างฮาร์ดดิสค์เสมือนแบบ qcow2 
<p>
คำสั่ง qemu-img เป็นคำสั่งหนึ่งของคิวอีมูสำหรับสร้างฮาร์ดิสค์อิมเมจเสมือนแบบก๊อปปี้ออนไร้ท์ (copy on write) (เรียกว่า qcow2 format) คำสั่งนี้จะสร้างไฟล์ที่ประกอบไปด้วยโครงสร้างข้อมูล (data structures) สำหรับจัดเก็บข้อมูลที่ถูกเขียนลงบนฮาร์ดดิสค์เสมือนบนฮาร์ดดิสค์จริง 
<p>
<pre>
$ mkdir images
$ cd images
$ qemu-img create -f qcow2 ubuntu2404qcow2.img 8G
Formatting 'ubuntu2404qcow2.img', fmt=qcow2 size=32212254720 cluster_size=65536 lazy_refcounts=off refcount_bits=16
$ 
$ ls -l
...
-rw-r--r-- 1 openstack openstack     197088 Nov 16 14:48 ubuntu2404qcow2.img
$ 
</pre>
<p>
ดิสค์อิมเมจแบบ qcow2 มีฟีทเจอร์ที่เราจะกล่าวถึงอีกประการคือการสร้างฮาร์ดดิสค์อิมเมจแบบ qcow2 overlay ซึ่งผู้เขียนจะกล่าวถึงภายหลัง
<p>
<h2>2.2 การสร้างฮาร์ดดิสค์เสมือนแบบ raw </h2>
<p>
คำสั่งสั่ง qemu-img สามารถใช้สร้างดิสค์อิมเมจอีกแบบหนึ่งคือแบบ raw ซึ่งจะใช้พื้นที่บนหน่วยเก็บข้อมูลจริงบนเครื่องโฮสต์คอมพิวเตอร์เท่ากับปริมาณที่ต้องการจับจองตั้งแต่แรก 
<p>
<pre>
$ qemu-img create -f raw ubuntu2404raw.img 8G
Formatting 'ubuntu2404raw.img', fmt=raw size=8589934592
$
$ ls -l
...
-rw-r--r-- 1 openstack openstack 8589934592 Nov 15 10:09 ubuntu2404raw.img
-rw-r--r-- 1 openstack openstack     197088 Nov 16 14:48 ubuntu2404qcow2.img
$
$ rm ubuntu2404raw.img
</pre>


