# JFET Analyzer (ENG29 2121 - Lab 05)

## ▶ เปิดเว็บแอป (ไม่ต้องติดตั้ง)

**[คลิกเปิด JFET Analyzer บนเบราว์เซอร์](https://htmlpreview.github.io/?https://github.com/Pormor1010/Lab-JFET/blob/main/web/index.html)**

หรือเปิดไฟล์ในเครื่อง: [`web/index.html`](web/index.html) (ดับเบิลคลิกไฟล์)

> เว็บแอปเป็นไฟล์ HTML เดียว ใช้สมการเดียวกับ Python CLI — ไม่ต้องติดตั้งและไม่ต้องใช้ server

โปรเจกต์เดี่ยว (Individual) สำหรับวิเคราะห์ **N-channel JFET (DC)**:
- Transfer characteristic (Shockley model)
- Self-bias Q-point solver + model validity checks

> Lab scope: N-channel JFET, DC transfer characteristic, DC self-bias only.  
> ไม่รวม AC analysis, MOSFET, SPICE/ngspice, Web/GUI

## Repository
- GitHub: https://github.com/Pormor1010/Lab-JFET

## Requirements
- Python 3.x (tested with Python 3.14.2 on Windows using `py -3`)
- `matplotlib` (for plotting)

Install dependency:
```powershell
py -3 -m pip install matplotlib
```

## Project Structure
```text
Lab-JFET/
├── README.md
├── .gitignore
├── src/
│   ├── main.py         # CLI (transfer / self-bias / plot)
│   ├── jfet_model.py   # Shockley transfer model + validation
│   └── self_bias.py    # Self-bias Q-point solver + checks
├── docs/
│   ├── ideas.md        # Step 1-2 (Before AI + AI Review)
│   ├── design.md       # Step 3-4 (requirements + architecture)
│   └── validation.md   # Step 7 (manual verification cases)
└── outputs/
    └── transfer_curve.png
```

## Units Convention (must be consistent)
- `IDSS`, `ID`, `IDQ` : mA
- `VP`, `VGS`, `VGSQ`, `VDD`, `VDS` : V
- `RD`, `RS` : kOhm

With this convention, `V = mA * kOhm` (convenient for calculations).

## Web demo (optional, local file)

มีหน้าเว็บสาธิตแบบไฟล์เดียว (`web/index.html`) ที่ใช้สมการและเงื่อนไขเดียวกับ CLI — ไม่ต้องติดตั้งอะไรเพิ่มและไม่ต้องใช้ server

เปิดได้ 2 วิธี:
1. ดับเบิลคลิก `web/index.html` ใน File Explorer
2. หรือใช้คำสั่ง:
```powershell
start web/index.html
```

หน้าเว็บมี 3 ส่วน:
- **Transfer Characteristic** — กรอก `IDSS`, `VP` แล้วดูกราฟ `ID (mA)` vs `VGS (V)` พร้อมจุดสำคัญ และ **เส้นไบแอสตัวเอง `ID = −VGS/RS`** ที่ตัดกับเส้นโค้งที่จุด Q — กรอก **`VGS`** เพื่อคำนวณ `ID` ที่จุดนั้นทีละจุด (เช่น `VGS=−2 V` → `ID=2 mA`) และแสดงจุดนั้นบนกราฟ
- **Self-Bias Q-point** — กรอก `VDD`, `RD`, `RS` แล้วกด **Solve Q-point** เพื่อดู `IDQ, VGSQ, VS, VD, VDS` และสถานะ `VALID / WARNING`
- **Output Characteristic & DC Load Line** — กราฟ `ID (mA)` vs `VDS (V)` แสดงเส้นคุณลักษณะที่ `VGS = 0 … 0.75VP` พร้อม **เส้นโหลด DC `ID = (VDD − VDS)/(RD + RS)`** และจุด Q

## How to Run

### 1) Transfer characteristic (sample points)
```powershell
py -3 src/main.py transfer --idss 8 --vp -4
```

### 2) Self-bias Q-point (valid saturation case)
```powershell
py -3 src/main.py self-bias --vdd 15 --rd 2 --rs 1 --idss 8 --vp -4
```

### 3) Self-bias case that triggers warning (model not applicable)
```powershell
py -3 src/main.py self-bias --vdd 6 --rd 2 --rs 1 --idss 8 --vp -4
```

### 4) Plot transfer curve (PNG)
```powershell
py -3 src/main.py plot --idss 8 --vp -4 --out outputs/transfer_curve.png
```

## Example Output (actual)

### Transfer (`IDSS=8 mA, VP=-4 V`)
```text
VGS (V)      ID (mA)             Region Note
-4            0        cutoff            Cutoff: VGS <= VP, so ID is approximately 0 mA.
-2            2        shockley_active   OK (Shockley model).
0             8        shockley_active   OK (Shockley model).
```

### Self-bias valid case (`VDD=15V, RD=2k, RS=1k, IDSS=8mA, VP=-4V`)
```text
IDQ  = 2 mA
VGSQ = -2 V
VDS  = 9 V
Status: valid_saturation_q_point
```

### Self-bias warning case (`VDD=6V` same others)
```text
IDQ  = 2 mA
VGSQ = -2 V
VDS  = 0 V
Status: warning_model_not_applicable
Message: ... VDS=0 V < VGS-VP=2 V; saturation-model assumption may not hold.
```

## Engineering Notes
- Shockley equation used: `ID = IDSS * (1 - VGS/VP)^2` for `VP <= VGS <= 0`
- `VGS <= VP` is treated as cutoff (`ID ~ 0`)
- `VGS > 0` is rejected as out of lab scope
- Self-bias uses `VGS = -ID*RS` and solves for a **physical root** in range `VP <= VGS <= 0`
- Saturation check (N-channel): `VDS >= VGS - VP`; if not satisfied, program reports warning (not a fake "valid" result)

## Validation
See `docs/validation.md` for manual calculations and PASS/FAIL cases (J1, J3, J4, J5 + extras).

## Submission (Git commands)
```powershell
git status
git add .
git commit -m "lab5: jfet transfer and self-bias analyzer"
git rev-parse HEAD
git remote -v
git push -u origin main
```
(ถ้า remote ชื่อ origin ตั้งไว้แล้ว ไม่ต้อง `git remote add` ซ้ำ)
