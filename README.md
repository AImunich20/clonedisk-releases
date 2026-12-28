<p align="center"><img src="src/CloneDisk/icon.png" width="96" alt="CloneDisk"></p>
<h1 align="center">CloneDisk</h1>
<p align="center">
  <b>ย้าย Windows ทั้งระบบไป SSD ใหม่ ขณะที่เครื่องยังใช้งานอยู่</b><br>
  ไฟล์เดียว · ฟรี · Windows 10 และ 11 (64-bit) · อัปเดตผ่าน GitHub
</p>
<p align="center">
  <a href="https://github.com/AImunich20/clonedisk-releases/releases/latest/download/CloneDisk.exe">ดาวน์โหลด CloneDisk.exe</a> ·
  <a href="https://github.com/AImunich20/clonedisk-releases/releases">ทุกเวอร์ชัน</a> ·
  <a href="#english">English</a>
</p>

![CloneDisk ขณะตรวจข้อมูล](docs/verify.png)

<sub>ภาพจากโหมดสาธิต (`CloneDisk.exe --demo`) ความเร็วในภาพเป็นค่าจำลอง</sub>

จอกลางคือดิสก์ปลายทางทั้งลูก แบ่งเป็น 3,840 ช่อง กรอบสีส้มคือจุดที่แต่ละ worker กำลังทำงาน แบบเดียวกับ bucket ในโปรแกรมเรนเดอร์

| สี | ความหมาย |
|---|---|
| เทา | มีข้อมูล รอคัดลอก |
| น้ำเงิน | เขียนลงปลายทางแล้ว |
| เขียว | อ่านกลับมาเทียบแล้ว ตรงกับต้นทาง |
| แดง | ต้นทางมีเซกเตอร์ที่อ่านไม่ได้ |

## ทำอะไรได้

| งาน | รายละเอียด |
|---|---|
| โคลนดิสก์ | ไปดิสก์ที่ใหญ่กว่า เท่ากัน หรือเล็กกว่า ขอแค่ข้อมูลที่ใช้จริงใส่พอ พาร์ทิชันต้นทางไม่ถูกแก้ |
| ทำต่อจากเดิม | หยุดเอง สายหลุด หรือปิดโปรแกรมกลางทาง ก็ทำต่อจากบล็อกที่ค้างได้ |
| กู้ไดรฟ์ใกล้เสีย | อ่านส่วนที่ยังดีก่อน เก็บจุดที่เสียไว้ลองท้ายสุด แล้วบอกชื่อไฟล์ที่เสียหาย |
| สำรองเป็นไฟล์ | ทั้งดิสก์เป็น `.vhdx` ไฟล์เดียว เปิดดูไฟล์ข้างในจาก Windows ได้ ตั้งเวลารายวันหรือรายสัปดาห์ได้ |
| USB กู้ระบบ | บูตเครื่องเพื่อกู้คืนอิมเมจหรือโคลน เมื่อ Windows เปิดไม่ขึ้น ใช้ได้โดยไม่ต้องปิด Secure Boot |
| จัดการพาร์ทิชัน | สร้าง ลบ ฟอร์แมต ย่อ ขยาย เปลี่ยนชื่อ เปลี่ยนตัวอักษรไดรฟ์ ซ่อน ตั้ง active ตรวจระบบไฟล์ และสร้างตาราง GPT หรือ MBR |

![หน้าสำรองข้อมูล](docs/backup.png)

## พาร์ทิชัน

![หน้าจัดการพาร์ทิชัน](docs/partitions.png)

ทุกคำสั่งเข้าคิวก่อน และผังด้านบนแสดงผลลัพธ์ให้ดูทันที ดิสก์จริงเปลี่ยนเมื่อกด **ลงมือทำ** และพิมพ์เลขดิสก์ยืนยันแล้วเท่านั้น

- ก่อนเริ่มจะเทียบดิสก์กับผังที่วางแผนไว้ ถ้าไม่ตรงจะไม่ทำ และถ้าขั้นไหนไม่สำเร็จจะหยุดตรงนั้น
- พาร์ทิชันที่เครื่องใช้เปิด Windows อยู่ ลบ ฟอร์แมต หรือซ่อนไม่ได้
- การย่อและขยายใช้ตัวปรับขนาดของ Windows เอง

## ใช้งาน

1. ต่อ SSD ใหม่ แล้วเปิด `CloneDisk.exe`
2. เลือกดิสก์ต้นทางและปลายทาง โปรแกรมไม่เดาปลายทางให้ เพราะดิสก์นั้นจะถูกลบทั้งลูก
3. กด **เริ่มโคลน** แล้วพิมพ์เลขดิสก์ปลายทางเพื่อยืนยัน
4. รีสตาร์ต เข้าเมนูบูต แล้วเลือก SSD ใหม่ เก็บดิสก์เดิมไว้จนกว่าจะแน่ใจ

ไฟล์ยังไม่มีใบรับรอง code signing ครั้งแรก SmartScreen อาจเตือน ให้กด **More info** แล้ว **Run anyway**

## ลำดับการทำงาน

```
 scan --> plan --> snapshot --> copy --> verify --> patch --> commit --> boot
          |        |            |        |          |         |          |
          checks   VSS +        6 par-   64-bit     boot      partition  BCD, C:,
          layout   bitmap       allel    hash       sectors   table      WinRE
 [---- target untouched ----]   [---- target has no partitions ----]
```

| หลักการ | วิธีทำ |
|---|---|
| ล้มเหลวแล้วต้องเห็นชัด | เขียนตารางพาร์ทิชันหลังตรวจข้อมูลครบแล้ว ถ้าไฟดับกลางทาง ปลายทางจะเป็นดิสก์ว่าง ไม่ใช่ดิสก์ที่ดูเหมือนใช้ได้ |
| ไม่เชื่อหมายเลขดิสก์ | เทียบรุ่น ซีเรียล ขนาด และผังพาร์ทิชันอีกครั้งก่อนเขียน ถ้าไม่ตรงจะหยุด |
| เตือนก่อนสาย | อ่านสถานะสุขภาพไดรฟ์ และเตือนเมื่อต้นทางหรือปลายทางแจ้งว่าใกล้เสีย |
| อ่านระบบที่กำลังทำงาน | ใช้ Volume Shadow Copy ได้ภาพ ณ เวลาเดียวของแต่ละไดรฟ์ |
| คัดลอกเท่าที่จำเป็น | อ่าน cluster bitmap ของ NTFS และข้าม pagefile, swapfile, hiberfil |
| เชื่อเมื่ออ่านกลับแล้วเท่านั้น | hash 64 บิตทุกบล็อก ไม่ตรงจะเขียนซ้ำหนึ่งครั้ง ถ้ายังไม่ตรงจะหยุด |
| ต่อสองดิสก์พร้อมกันได้ | โคลนได้ disk ID และ partition ID ใหม่ แล้วแก้ BCD, MountedDevices และ ReAgent.xml ให้ตรงกัน |

## ข้อจำกัด

- ปลายทางที่เล็กกว่าต้องเหลือที่ว่างราว 4% ของข้อมูลบวก 512 MB และย่อได้เฉพาะพาร์ทิชัน NTFS
- ข้อมูลที่ถูกเขียนระหว่างโคลนกินพื้นที่ snapshot ถ้าดิสก์ต้นทางใกล้เต็ม โปรแกรมจะเตือนก่อนเริ่ม
- ไฟล์อิมเมจไม่เข้ารหัส และเป็นการสำรองเต็มทุกครั้ง ยังไม่มีแบบ incremental
- งานตั้งเวลาทำงานเมื่อผู้ใช้ล็อกอินอยู่
- USB กู้ระบบบูตแบบ UEFI เมนูเป็นภาษาอังกฤษ และต้องเปิด Windows Recovery ในเครื่องที่ใช้สร้าง ควรลองบูตสักครั้งก่อนถึงวันที่ต้องใช้จริง
- ไดรฟ์ BitLocker ที่ปลดล็อกอยู่จะถูกโคลนเป็นแบบไม่เข้ารหัส ให้เปิด BitLocker ใหม่บนดิสก์ใหม่
- ไม่รองรับ Dynamic disk, Storage Spaces, Extended partition และการโคลนระหว่างดิสก์ที่ขนาดเซกเตอร์ต่างกัน
- ระบบไฟล์อื่น เช่น ext4 จะคัดลอกทุกเซกเตอร์
- ย่อและขยายพาร์ทิชันได้เฉพาะ NTFS และขยายได้เมื่อมีที่ว่างติดกันทางขวา ยังย้ายพาร์ทิชันไม่ได้
- คำสั่งพาร์ทิชันที่ทำไปแล้วย้อนกลับไม่ได้ ควรสำรองข้อมูลก่อน
- การโคลนไม่ใช่การสำรองข้อมูล ควรมีสำเนาไฟล์สำคัญแยกไว้เสมอ

## ระบบอัปเดต

แอปอ่าน `appcast.xml` จาก release ล่าสุด ดาวน์โหลดไฟล์ใหม่เข้าหน่วยความจำ แล้วตรวจลายเซ็น RSA-3072 กับ public key ที่ฝังในตัวแอปก่อนเขียนลงดิสก์ ไฟล์ที่ลายเซ็นไม่ตรงหรือไม่ใหม่กว่าเดิมจะไม่ถูกติดตั้ง แอปไม่ส่งข้อมูลการใช้งานออกไป

## English

CloneDisk copies a running Windows installation to another drive. It reads from a Volume Shadow Copy snapshot, copies only clusters in use, re-reads every copied block and compares hashes, grows the Windows partition to fill the new disk, and rewrites boot configuration for the clone's own disk IDs. The partition table is written only after the data has been verified, so an interrupted clone looks empty rather than usable, and can be continued from where it stopped.

It can also clone to a smaller disk, read a failing drive with its damaged areas last, save a disk as a `.vhdx` image on a schedule, and make a rescue USB that starts with Secure Boot on.

The Partitions tab creates, deletes, formats, shrinks, extends, renames, hides and checks partitions. Changes are queued against a preview of the disk and written only after you confirm. Partitions the running computer starts from cannot be deleted or formatted.

The target disk is erased completely. You choose it yourself and confirm by typing its number. After cloning, boot from the new disk once before reusing the old one.
