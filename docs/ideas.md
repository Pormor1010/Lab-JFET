# JFET Analyzer — Ideas (Lab 05)

## Before AI
(เขียนเองก่อนเปิด AI)

- **ผู้ใช้ (User):** นาย ๓มินทร์ ชินแสง นักศึกษาไฟฟ้าปี 2 / คนที่ต้องการตรวจคำตอบโจทย์ N-channel JFET
- **ปัญหา (Problem):** การคำนวณมือเรื่องกราฟ Transfer และจุดทำงาน Q-point ของ JFET ค่อนข้างยุ่งและผิดพลาดง่าย เช่น แทนค่าผิด, เลือกรากผิด, หรือสับสนเรื่องหน่วย
- **Inputs:** `IDSS (mA)`, `VP (V, ค่าลบ)`, `VGS (V)`, `VDD (V)`, `RD (kOhm)`, `RS (kOhm)`
- **Outputs:** ตาราง/กราฟ `ID-VGS`, ค่า `IDQ, VGSQ, VDS`, และสถานะผลลัพธ์ `Valid / Warning / Error`
- **ข้อควรระวังทาง Engineering Electronics:** ใช้สมการ Shockley ได้ในช่วง `VP <= VGS <= 0`; ถ้า `VGS <= VP` เป็น cutoff (`ID≈0`); ถ้า `VGS > 0` อยู่นอกขอบเขตแลบนี้; ต้องตรวจเงื่อนไข saturation `VDS >= VGS - VP`; หน่วยต้องสอดคล้องกัน (mA, kOhm, V)

### ร่างขอบเขต (ทำเอง)
- **ชื่อโปรเจกต์:** Lab-JFET (JFET Transfer & Self-Bias Analyzer)
- **Problem Statement (2–3 ประโยค):** โปรแกรมนี้ช่วยคำนวณ Transfer characteristic ของ N-channel JFET ตามสมการ Shockley และหาจุดทำงาน Q-point ของวงจร self-bias แบบ DC ผู้ใช้กรอกพารามิเตอร์ JFET และค่าของวงจร แล้วโปรแกรมจะแสดงผลลัพธ์พร้อมหน่วยและตรวจสอบว่าผลลัพธ์อยู่ในช่วงที่แบบจำลองใช้ได้ เพื่อลดความผิดพลาดจากการคำนวณด้วยมือ
- **Minimum Features (ทำในคาบนี้):**
  1. คำนวณและแสดงกราฟ/ตาราง Transfer (`ID-VGS`) จาก `IDSS, VP`
  2. คำนวณค่า Self-bias Q-point (`IDQ, VGSQ, VDS`) จาก `VDD, RD, RS, IDSS, VP`
  3. ตรวจ validation และแสดง Warning/Error เมื่อค่าผิดหรือโมเดลไม่ครอบคลุม
- **Out of Scope:** AC analysis, MOSFET/BJT อื่น, Web GUI, SPICE/ngspice
- **เหตุผลที่เลือกขอบเขตนี้:** ขอบเขตตรงตามโจทย์ Lab 5 ทำได้ทันในคาบ และสามารถตรวจคำตอบด้วยสมการมือได้ง่าย

## AI Review (เติมใน Step 2 หลังให้ AI รีวิว)
- **ข้อเสนอ/คำถามจาก AI:**
  1. (จะเติมตอน Step 2)
  2. (จะเติมตอน Step 2)
- **การตัดสินใจของฉัน (เห็นด้วย/ไม่เห็นด้วย + เหตุผล):**
  - (จะเติมตอน Step 2)
  - (จะเติมตอน Step 2)