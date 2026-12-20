# นักสืบ Software Failure

Facebook (2021)

## 1 เกิดอะไรขึ้น

รอเขียน

## 2 ผลกระทบ

รอเขียน

## 3 Error, Defect และ Failure

### Error

ความผิดพลาดของคน: วิศวกรดำเนินการบำรุงรักษาระบบเครือข่าย Backbone ผิดพลาด
ทำให้การเชื่อมต่อเครือข่ายหลักถูกตัดขาด

### Defect

ข้อบกพร่องของระบบ: Audit Tool มี Bug
ทำให้ไม่สามารถตรวจสอบและป้องกันคำสั่งที่ผิดพลาดได้
จึงปล่อยให้คำสั่งที่อาจทำให้เครือข่ายเสียหายทำงาน

### Failure

ความล้มเหลวที่เกิดขึ้นกับผู้ใช้งาน: ระบบเครือข่ายขัดข้อง ส่งผลให้ Facebook, Instagram
และ WhatsApp ไม่สามารถใช้งานได้ทั่วโลกประมาณ 6--7 ชั่วโมง

### ความสัมพันธ์ของเหตุการณ์

**Error → Defect → Failure**

-   **Error:** วิศวกรดำเนินการบำรุงรักษาระบบเครือข่ายผิดพลาด
-   **Defect:** Audit Tool มีข้อบกพร่อง
    ไม่สามารถตรวจสอบและป้องกันคำสั่งที่ผิดพลาดได้
-   **Failure:** บริการ Facebook, Instagram และ WhatsApp ล่มทั่วโลก
    ผู้ใช้งานไม่สามารถเข้าใช้งานได้

### ข้อสังเกต

Defect ใน Audit Tool อาจมีอยู่ก่อนเกิดเหตุการณ์ แต่ยังไม่กลายเป็น Failure
จนกระทั่งมีคำสั่งที่ผิดพลาดถูกส่งผ่านระบบตรวจสอบและทำให้เครือข่ายล่ม

### แหล่งอ้างอิง

Meta Engineering (2021), [More details about the October 4
outage](https://engineering.fb.com/2021/10/05/networking-traffic/outage-details/).


## 4 หลุดจากขั้นไหนของ V-Model

รอเขียน

## 5 การทดสอบระดับใดควรจับได้

รอเขียน

## แหล่งอ้างอิง

- Meta Engineering. (2021). More details about the October 4 outage. เผยแพร่วันที่ 5 ตุลาคม 2021.
https://engineering.fb.com/2021/10/05/networking-traffic/outage-details/

- Cloudflare. (2021). Understanding how Facebook disappeared from the Internet. เผยแพร่วันที่ 4 ตุลาคม 2021.
https://blog.cloudflare.com/october-2021-facebook-outage/

## การใช้ AI

ใช้ AI ช่วยค้นหาข้อมูลตามชื่อรายงานต้นทาง และช่วยแปลเนื้อหาให้เป็นภาษาไทย เพื่อให้ง่ายต่อการอ่านและสรุปข้อมูลจากแหล่งอ้างอิง