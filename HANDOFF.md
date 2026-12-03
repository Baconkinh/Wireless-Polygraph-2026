# HANDOFF — Wireless Polygraph (ส่งต่องานให้ Claude อีก account)

> เขียนเมื่อ 3 ธ.ค. 2026 โดย Claude (Cowork) สรุปจากบทสนทนาช่วง 6–12 ต.ค. 2026 และตรวจกับไฟล์จริงในวันที่เขียน
> ไฟล์นี้อยู่ที่ root ของ repo: `D:\New folder\Wireless-Polygraph-2026\HANDOFF.md` (สำเนาอยู่ที่ `C:\Users\user\Desktop\เครื่องจับเท็จไร้สาย\HANDOFF.md`)
>
> ป้ายกำกับในไฟล์นี้
> - **[ยืนยัน]** = ตรวจกับโค้ด/ไฟล์/ผลการรันจริงแล้ว
> - **[ตีความ]** = เหตุผลหรือความเห็นของผู้เขียน
> - **[ยังไม่ยืนยัน]** = สมมติฐานหรือค่าประมาณ ต้องวัดหรือเช็คเอง
>
> ไฟล์นี้ตั้งใจไม่ใส่: รหัสผ่าน WiFi/OTA (อยู่ใน `config.h`), อีเมล, ชื่อ-รหัสนักศึกษา (อยู่ใน `README.md` และสไลด์หน้า 2)

---

## 0. สรุปใน 1 นาที

- **โปรเจกต์:** นาฬิกาข้อมือจับเท็จไร้สาย ใช้ ESP32-C3 SuperMini วัดสัญญาณร่างกาย 5 ชนิด (ชีพจร HR, แรงชีพจร AMP, ความนำไฟฟ้าผิว GSR, มือสั่น TRM, อุณหภูมิผิว TMP) แล้วตัดสิน "จริง / โกหก / ไม่แน่ชัด" **บนนาฬิกาเอง** ส่งค่าสดผ่าน WiFi ให้โปรแกรม **Polygraph Studio** บนคอม และหน้าเว็บในนาฬิกาสำหรับมือถือ
- **3 ส่วน:** Hardware (PCB ออกแบบเอง) · Firmware C++ / FreeRTOS 6 task (PlatformIO, Arduino-ESP32) · Polygraph Studio (Python FastAPI + HTML/vanilla JS)
- **วิชาเดิม:** 03603323 Introduction to Embedded Systems, วิศวกรรมคอมพิวเตอร์ มก. ศรีราชา, ภาคต้น 2569 — **นำเสนอไปแล้ว 12 ต.ค. 2026**
- **ตอนนี้:** ผู้ใช้จะ "ทำต่อให้ดีกว่าเดิม" ในวิชาใหม่ (มี Google Sheet ชื่อ `Project_RTOS69` ให้ลงหัวข้อ) — ร่างข้อความกรอกอยู่ส่วนที่ 13
- **สถานะจริง:** ระบบทำงานครบ pipeline (วัด → ตัดสิน → บันทึก → เทรน → ส่งโมเดลกลับนาฬิกา) แต่ **ความแม่นยำยังไม่ดีกว่าการเดา** (AI 52.1% เทียบเดาคำตอบที่พบบ่อยสุด 54.5%, สูตรมาตรฐาน 45.0%) **[ยืนยัน]** — ห้ามอ้างเกินจริง
- **repo หลัก:** `D:\New folder\Wireless-Polygraph-2026` (git, branch `main`) — สำเนาเก่าที่ `D:\Coding\Embedded project\` **ห้ามแก้**
- **เริ่มอ่านต่อที่:** `README.md` → `PROJECT_MAP.md` → `TECHNIQUES.md` → ไฟล์นี้ส่วนที่ 9–12

---

## 1. วิธีทำงานกับผู้ใช้ (อ่านก่อนตอบ)

ผู้ใช้เป็นนักศึกษาวิศวกรรมคอมพิวเตอร์ ตั้งค่าความชอบไว้ชัดเจน:

- **ภาษา:** ตอบภาษาไทย แต่คงศัพท์เทคนิคเป็นภาษาอังกฤษ ไม่แปลศัพท์วิชาการ
- **ความแม่นยำสำคัญที่สุด:** แยกให้ชัดว่าอะไร "ยืนยันได้ / ตีความ / เดา" · ห้ามแต่งชื่อเปเปอร์ ผู้แต่ง ปี DOI ตัวเลข · ข้อมูลที่เปลี่ยนตามเวลาให้ค้นเว็บก่อน · ไม่มั่นใจให้บอกระดับความมั่นใจ
- **วิธีคิด:** วิจารณ์ตรง ไม่เออออ ชี้จุดอ่อนร้ายแรงที่สุดก่อน · ถ้าผู้ใช้แย้งแต่เรามีหลักฐาน ให้ยืนยันพร้อมหลักฐาน · คำถามกำกวมให้ถามกลับ 1 คำถาม
- **รูปแบบ:** เข้าเรื่องเลย ไม่เกริ่น ไม่ชมคำถาม ไม่สรุปซ้ำตอนท้าย · สั้นเป็นค่าเริ่มต้น · ไม่ใช้ emoji · bullet เมื่อช่วยให้อ่านง่ายเท่านั้น
- **โค้ด:** อ่านง่าย comment อธิบาย why ไม่ใช่ what · บอก edge case ที่อาจพัง
- **งานวิชาการ:** ช่วย "คิด" ไม่ใช่เขียนแทน · งานสถิติ/โมเดลต้องบอกสมมติฐานและเคสที่ใช้ไม่ได้

ข้อตกลงที่เกิดระหว่างทำงาน:

- **git:** อย่ารันคำสั่งที่ "เขียน" git เอง (เคยทำให้ค้าง `index.lock`) — ให้คำสั่งให้ผู้ใช้รันเอง · อ่านสถานะใช้ `git --no-optional-locks ...`
- **เฟิร์มแวร์:** sandbox ของ Claude ต่อ PlatformIO registry ไม่ได้ จึงตรวจได้แค่ syntax ด้วย g++ + stub · ผู้ใช้ต้องกด Build/Upload ใน VS Code + PlatformIO เอง
- **สไลด์:** ห้ามเขียนว่าเนื้อหาอ้างอิงสไลด์วิชาบทไหน
- **ไฟล์:** ลบ/แก้ไฟล์ในโฟลเดอร์โปรเจกต์ได้ (ผู้ใช้เคยอนุญาต) แต่สำรองก่อนเสมอ (เช่นเก็บใน `presentation\old\`)
- ไม่แสดง path ภายใน sandbox ให้ผู้ใช้เห็น · ไม่ส่งอีเมลผู้ใช้ไปบริการภายนอก

---

## 2. บริบทและไทม์ไลน์

| ช่วง (2026 / พ.ศ. 2569) | เหตุการณ์ | ที่มา |
|---|---|---|
| 6–13 ก.ค. | เสนอหัวข้อโครงงาน | สไลด์หน้า 16 |
| 27 ก.ค. | ความคืบหน้า 1: เลือกและสั่งอุปกรณ์ | สไลด์หน้า 16 |
| 10 ส.ค. | ความคืบหน้า 2: ออกแบบ PCB + enclosure | สไลด์หน้า 16 |
| 30 ส.ค. | BOM ฉบับตรวจสอบ, PCB ผ่าน DRC และสั่งผลิตที่ JLCPCB | `Desktop\เครื่องจับเท็จไร้สาย\รายการอุปกรณ์ทั้งหมด_ฉบับตรวจสอบ.md` |
| 14 ก.ย. | ความคืบหน้า 3: เฟิร์มแวร์ + ทดสอบเซนเซอร์ | สไลด์หน้า 16 |
| 24 ก.ย. | ทดสอบ WiFi ส่งข้อมูลสดเข้าคอม | สไลด์หน้า 16 |
| 6–11 ต.ค. | ทำเฟิร์มแวร์ v2.x + Studio + เอกสาร + สไลด์ร่วมกับ Claude (รายละเอียดส่วนที่ 8) | บทสนทนา |
| 12 ต.ค. | นำเสนอ/สาธิต/ส่งงาน | สไลด์หน้า 16 |
| ปลาย ต.ค. | (คนละงาน) เตรียมสอบ final วิชา Embedded — โพยอยู่ใน `D:\Embedded เนื้อหาทั้งหมดที่เคยเรียนมา\` | วันที่ไฟล์ |
| 3 ธ.ค. | ทำ handoff นี้ + ร่างข้อความลง Sheet `Project_RTOS69` | บทสนทนา |

---

## 3. แผนที่โฟลเดอร์

| Path | คืออะไร | หมายเหตุ |
|---|---|---|
| `D:\New folder\Wireless-Polygraph-2026\` | **repo หลัก** (git `main`, มี remote บน GitHub — ดูด้วย `git remote -v`) | แก้ที่นี่เท่านั้น |
| ├ `Wireless Polygraph\` | เฟิร์มแวร์ (PlatformIO project) | ส่วนที่ 5 |
| ├ `Polygraph-Studio\` | โปรแกรมบนคอม | ส่วนที่ 6 |
| ├ `presentation\` | สไลด์ 50 หน้า (`.pptx` + `.pdf`), รูปการต่อขา (`.png`/`.svg`), `old\` = เวอร์ชันสำรอง, `flowcharts\`, `generators\` = สคริปต์สร้างสไลด์/PDF/รูป | ส่วนที่ 11 |
| ├ `README.md`, `PROJECT_MAP.md`, `TECHNIQUES.md`, `FLOWCHARTS.md`, `TRAINING_GUIDE.md` | เอกสารหลัก | ส่วนที่ 11 |
| ├ `คู่มือการใช้งาน_Wireless_Polygraph.md` | คู่มือใช้งานฉบับเต็ม (ส่วน 5.0 = สูตรตัดสิน 2 แบบ) | |
| ├ `คู่มือเตรียมสอบ_Wireless_Polygraph.pdf` | คู่มือเตรียมสอบ 38 หน้า 107 คำถาม-คำตอบ | |
| └ `todopls\1.txt` | รายการแก้ไขที่ผู้ใช้จดไว้ 9 ต.ค. | ทำครบแล้ว |
| `D:\Coding\Embedded project\` (และ `...\Wireless Polygraph\`) | สำเนาเก่า 6–7 ต.ค. ก่อนย้ายมา repo | **ห้ามแก้** |
| `C:\Users\user\Desktop\เครื่องจับเท็จไร้สาย\` | เอกสารออกแบบฮาร์ดแวร์ยุค ส.ค. (BOM, คู่มือ schematic/EasyEDA, เช็คลิสต์ต่อสาย 58 จุด, รายการซื้อ, งบ 1000 บาท), โค้ดทดลองยุคแรก (`sensors_test`, `test_board`, `wifi_stream`, `polygraph_watch`), สำเนารูปการต่อขาและคู่มือเตรียมสอบ | อ้างอิงฮาร์ดแวร์ |
| `D:\Embedded เนื้อหาทั้งหมดที่เคยเรียนมา\` | สไลด์ บทที่ 1–12, แล็บ 1–10, syllabus วิชา 03603323/03603324, โพย final | อ้างอิงเนื้อหาวิชา |

---

## 4. Hardware

### 4.1 อุปกรณ์ (BOM)

**[ยืนยัน]** จาก `config.h` และ `รายการอุปกรณ์ทั้งหมด_ฉบับตรวจสอบ.md` (ราคาตามเอกสาร ส.ค.)

| อุปกรณ์ | รายละเอียด | หน้าที่ |
|---|---|---|
| ESP32-C3 SuperMini (฿91) | RISC-V คอร์เดียว 160 MHz, SRAM 400 KB, Flash 4 MB, WiFi 2.4 GHz + BLE 5, USB-C (USB-CDC ในชิป) | สมอง + WiFi เสียบบน header J1/J5 (ถอดได้) |
| GY-MAX30102 (฿54) | PPG แสง IR + แดง, I2C `0x57` | ชีพจร, HRV, แรงชีพจร — อยู่ชั้น **BOTTOM** บัดกรีติดบอร์ด (ไม่ใช้ซ็อกเก็ต ไม่งั้นยื่นจนแผ่น GSR ไม่แตะผิว) |
| GY-521 (฿40) | ตัวจริงที่ซื้อมาเป็น **MPU6500 clone** (WHO_AM_I = `0x70`), I2C `0x68` (AD0 → GND) | ความเร่ง 3 แกน → มือสั่น/การขยับ · driver รองรับทั้ง 6050/6500 |
| NTC 10 kΩ β3950 (RT1) + R1 10 kΩ | วงจรแบ่งแรงดัน 3V3–NTC–node–R1–GND, อยู่ชั้น BOTTOM แตะผิว | อุณหภูมิผิว |
| แผ่น GSR TP1/TP2 | ทองแดงเปลือยบน PCB ชั้น BOTTOM + R2/R3 100 kΩ + C4 1 µF | ความนำไฟฟ้าผิว (เหงื่อ) |
| R4/R5 100 kΩ | หารแรงดันแบต ÷2 | วัดแบต (~21 µA) |
| R6/R7 4.7 kΩ | I2C pull-up ไป 3V3 | |
| HT7333-A (U1, TO-92) | LDO 3.3 V จ่ายสูงสุด 250 mA | ราง 3V3 · ลำดับขาแต่ละ lot ต่างกัน ต้องวัดก่อนบัดกรี |
| C1 470 µF 10 V / C2, C3 100 nF | bulk หลัง LDO / bypass ขาเข้า-ออก | C1 มีขั้ว |
| SW1 slide switch SS12D00VG5 | เปิด-ปิดไฟจากแบต | |
| TP4056 Type-C (รุ่นมี OUT+/OUT−, ฿24) | ชาร์จ + ป้องกันแบต · **แก้ R_PROG เป็น 6.2 kΩ → ~194 mA** (เดิม 1000 mA เกินที่แบต 450 mAh รับได้) | อยู่นอกบอร์ดบนสายรัด |
| Li-Po 3.7 V 602040 450 mAh + PCM (฿48) | ต่อ TP4056 → สาย MX2.0 → J4 | แบต |
| Header J1, J5 (1×8), J2 (1×4, BOTTOM), J3 (1×4), J4 (MX2.0 2P) | ซ็อกเก็ต ESP32 / MAX30102 / MPU / ขั้วแบต | |
| PCB JLCPCB | 2 ชั้น, 1.6 mm, HASL, 5 แผ่น ≈ ฿460 | ดูข้อขัดแย้งขนาดในข้อ 4.5 |

### 4.2 การต่อขา ESP32-C3 SuperMini

**[ยืนยัน]** จาก `Wireless Polygraph/src/config.h` (ระบุว่า PCB REV2 ตรวจกับบอร์ดจริงแล้ว) — รูปประกอบ: `presentation\การต่อขา_ESP32-C3_SuperMini.png`

| ขา | ต่อกับ | วงจร / หมายเหตุ |
|---|---|---|
| GPIO6 | I2C SDA | MAX30102 (`0x57`) + MPU (`0x68`), pull-up R6 4.7k, 400 kHz, timeout 20 ms |
| GPIO7 | I2C SCL | pull-up R7 4.7k |
| GPIO0 | ADC1_CH0 — NTC | 3V3–NTC 10k–node–R1 10k–GND |
| GPIO1 | ADC1_CH1 — GSR | 3V3–R2 100k–TP1 ~ผิว~ TP2–R3 100k–GND, จุดวัดที่ TP2 + C4 1 µF |
| GPIO4 | ADC1_CH4 — แบต ÷2 | R4/R5 100k (`VBAT_DIV = 2.0`) |
| GPIO8 | LED สีฟ้าบน SuperMini | PWM (LEDC 5 kHz 8 บิต), active-low · ไม่ได้ต่อกับ PCB |
| GPIO9 | ปุ่ม BOOT บน SuperMini | INPUT_PULLUP + debounce, ปลุกจาก light sleep |
| 3V3 / GND | ราง 3V3 จาก HT7333 / กราวด์ร่วม | |
| 5V, GPIO2, 3, 5, 10, 20, 21 | ไม่ได้ใช้ | ถ้าจะเพิ่มอุปกรณ์ ดูข้อควรระวังในข้อ 11.3 |

ทุกขา analog ใช้ **ADC1** เพราะ ADC2 ใช้ไม่ได้ตอนเปิด WiFi · ADC อ่าน 10 Hz เฉลี่ย 16 ครั้ง (oversampling)

### 4.3 ไฟเลี้ยง

```
[Li-Po 3.7V 450mAh + PCM] -- B+/B- --> [TP4056 (USB-C ชาร์จ)] -- OUT+/OUT- --> สาย MX2.0 --> J4
J4 --> SW1 --> VBAT_SW (C2 100nF) --> HT7333 --> ราง 3V3 (C1 470uF, C3 100nF) --> ESP32-C3 + เซนเซอร์ทั้งหมด
VBAT --> R4/R5 ÷2 --> GPIO4
```

- เสียบ USB-C ที่ตัว SuperMini = ใช้ไฟ USB และใช้ Serial/อัปโหลดเฟิร์มแวร์ได้
- ตามคอมเมนต์ใน `config.h`: แรงดันแบตที่อ่านได้ < 2.5 V = ไม่มีแบตหรือสวิตช์ปิด, < 3.45 V = เตือน, < 3.3 V ต่อเนื่อง 10 วินาที = deep sleep ปกป้องแบต (ตื่นมาเช็คทุก 5 นาที)
- **ความปลอดภัย:** ห้ามวัด GSR กับคนขณะเสียบ USB กับคอมที่ต่อปลั๊ก — เฟิร์มแวร์มีธง `EV_USB` / `FL_USB` เตือน

### 4.4 PCB และตัวเรือน

- ออกแบบใน EasyEDA, 2 ชั้น · ด้าน TOP: ESP32-C3 (บน header), MPU, LDO, สวิตช์ · ด้าน BOTTOM (แตะผิว): MAX30102, NTC, แผ่น GSR 2 แผ่น
- ฐานยึดสาย/ตัวเรือนพิมพ์ 3 มิติ (สไลด์หน้า 10–11)
- schematic อยู่ในสไลด์หน้า 9 · คู่มือ EasyEDA และเช็คลิสต์ต่อสายอยู่ในโฟลเดอร์ Desktop (ส่วนที่ 3)

### 4.5 ข้อมูลฮาร์ดแวร์ที่ขัดกัน — ต้องเช็คบอร์ดจริง

| เรื่อง | แหล่ง A | แหล่ง B | ความเห็น |
|---|---|---|---|
| ขนาด PCB | 46 × 46 mm (BOM 30 ส.ค., ตอนสั่ง JLCPCB) | 40 × 40 mm (สไลด์หน้า 10, คู่มือเตรียมสอบ) | **[ยังไม่ยืนยัน]** ต้องวัดบอร์ดจริง |
| header ไหนต่อขาไหน | BOM ส.ค.: J1 = 5V, GND, 3V3, GPIO4, 3, 2, 1, 0 · J5 = GPIO5, 6, 7, 8, 9, 10, 20, 21 | `config.h`: SDA/SCL อยู่ J1, NTC/GSR/VBAT อยู่ J5 (สลับกัน) | **[ตีความ]** BOM ส.ค. อาจเป็น REV1 ส่วน `config.h` ระบุ REV2 ที่ตรวจกับบอร์ดจริง → เชื่อ `config.h` + schematic สไลด์หน้า 9 ก่อน แต่ยืนยันกับบอร์ดจริงอีกครั้ง |
| ด้านซ้าย/ขวาของ SuperMini | รูปการต่อขา (มุมบน USB-C อยู่บน): ซ้าย 5→21, ขวา 5V→0 | ตาราง J1/J5 ใน BOM | ขึ้นกับมุมมอง ให้อ้างด้วยชื่อขา GPIO ไม่ใช่ซ้าย/ขวา |

---

## 5. Firmware (`Wireless Polygraph\`)

### 5.1 Build / Upload

- VS Code + PlatformIO, `platformio.ini`: `board = esp32-c3-devkitm-1`, `framework = arduino`, `flash_mode = dio`, `-DARDUINO_USB_MODE=1 -DARDUINO_USB_CDC_ON_BOOT=1`, `monitor_speed = 115200`
- เขียนให้คอมไพล์ได้กับ **Arduino-ESP32 2.0.17** และมี `#if` รองรับ 3.x (เช่น API `timerBegin`)
- **ไม่ใช้ไลบรารีภายนอก** — driver เซนเซอร์เขียนเองทั้งหมด ใช้แค่ Wire, WiFi, WebServer, Update, ArduinoOTA, ESPmDNS, Preferences, EEPROM, LittleFS
- env: `esp32c3` (USB) · `esp32c3_ota` (espota ไป 192.168.4.1:3232 รหัสต้องตรงกับ `OTA_PASSWORD`) · `native` (unit test บนคอม: `pio test -e native` ต้องมี gcc)
- **เวอร์ชัน:** `FW_VERSION "2.1.0"` ใน `config.h` (หน้าเว็บมือถือเขียนว่า v2.2 — ไม่ตรงกัน เป็นเรื่องป้ายชื่อ)
- partition `partitions_polygraph.csv` ต้องเป็น ASCII ล้วน (PlatformIO บน Windows ภาษาไทยอ่านด้วย cp874 ถ้ามีภาษาไทยจะ build พัง)
- **[ยังไม่ยืนยัน]** โค้ดเฟิร์มแวร์ชุดล่าสุด (9 ต.ค.: ตัวเลือก AI/สูตร, feedback, ลบข้อมูล) Claude ตรวจได้แค่ syntax ด้วย g++ + stub ไม่รู้ว่าผู้ใช้ build/upload ผ่านบนบอร์ดจริงหรือยัง

### 5.2 ลำดับการบูต (`main.cpp` → `setup()`)

Serial (USB-CDC, write timeout 50 ms — ห้ามตั้ง 0 เพราะบั๊กของ core 2.0.17 ทำให้ข้อความหาย) → `power::handleWakeEarly()` (ตื่นจาก deep sleep อาจหลับต่อทันที) → `wdt::captureBootInfo()` (reset reason, กล่องดำ RTC_NOINIT, core dump) → `storage::begin()` (NVS/EEPROM/LittleFS) → `app::createSyncObjects()` → LED กระพริบบอกสาเหตุบูต (2 = ปกติ, 4 = watchdog/panic, 6 = ไฟตก) → `sensors::begin()` → โหลดค่าตั้ง LieEngine + โมเดล AI จาก NVS → `net::beginAp()` (ถ้ารอบก่อนไฟตก: CPU 80 MHz + WiFi 2 dBm + รอ 0.8 s) → `web::begin()` → TWDT → `tasks::startAll()` (6 task + timer 100 Hz) → HW-timer watchdog

### 5.3 สถาปัตยกรรม FreeRTOS

**[ยืนยัน]** จาก `config.h`, `app.h`, `app.cpp`, `tasks.cpp` — ESP32-C3 มีคอร์เดียว priority จึงเป็นตัวตัดสินว่าใครได้ CPU (WiFi = 23, lwIP = 18 สูงกว่า task ของเราทั้งหมด)

| Task | Priority | Stack (ไบต์) | หน้าที่ |
|---|---|---|---|
| `sensorTask` | 5 | 4096 | ตื่นจาก **hardware timer ISR 100 Hz** (task notification) อ่าน MAX30102 100 sps, MPU, ADC 10 Hz → DSP → ส่ง frame 5 Hz |
| `engineTask` | 4 | 6144 | LieEngine (baseline/คำถาม/ตัดสิน) + โมเดล AI, สร้างแถวผล/ข้อมูลเทรนส่งเข้า `logQueue` |
| `telemetryTask` | 3 | 4096 | UDP: ค่าสด 5 Hz, คลื่น PPG 10 แพ็กเก็ต/วิ, ผลรายข้อ, ตอบ hello |
| `httpTask` | 2 | 8192 | WebServer: หน้าเว็บมือถือ + REST API + OTA `/update` |
| `uiTask` | 2 | 3072 | LED PWM (รูปแบบไฟบอกสถานะ/จังหวะหัวใจ) + ปุ่ม BOOT |
| `supervisorTask` | 1 | 6144 | คนเดียวที่เขียนแฟลช (รับจาก `logQueue`), ป้อน HW watchdog, เฝ้า heartbeat, เช็คแบต, sleep, ยืนยัน OTA |

วัตถุสื่อสารระหว่าง task (`app.cpp`):

- **Mutex 3 ตัว:** `liveMutex` (ค่าสดล่าสุด), `engineMutex` (สถานะ LieEngine/โมเดล), `fsMutex` (ระบบไฟล์)
- **Queue 4 ตัว:** `frameQueue` 10 ช่อง (sensor → engine, เผื่อ engine ช้า 2 วิ), `waveQueue` 8, `eventQueue` 6 (engine → telemetry), `logQueue` 16 (ทุก task → supervisor)
- **Event group 11 bit:** WIFI_UP, CLIENT, SENSORS_OK, PPG_CONTACT, GSR_CONTACT, LOW_BATT, OTA_ACTIVE, ENGINE_BUSY, ECO, USB, TIME_SYNCED
- **Task notification:** ISR → sensorTask (`vTaskNotifyGiveFromISR`), sensor → ui (จังหวะหัวใจ)
- **เครื่องมือวัดที่มีแล้ว:** CPU % ต่อ task (จับ `micros()` ที่ทำงานจริง), stack high-water mark (`uxTaskGetStackHighWaterMark`), ตัวนับ tick ที่หลุด (`s_missed` ใน `tasks.cpp`) — ดูได้จากคำสั่ง `tasks` และหน้าระบบใน Studio

แผนผังเต็มอยู่ในคอมเมนต์หัวไฟล์ `src/app.h` และ `FLOWCHARTS.md`

### 5.4 แผนที่ไฟล์ใน `src/` (รวม ~9,200 บรรทัดรวมเทสต์)

| ไฟล์ | หน้าที่ |
|---|---|
| `config.h` | ค่าคงที่ทั้งหมด: ขา, I2C, ค่าวงจร, จังหวะสุ่ม, WiFi/UDP/HTTP, OTA, watchdog, แบต, priority/stack |
| `main.cpp` | ลำดับบูต (ข้อ 5.2) |
| `app.h/.cpp` | ข้อมูลกลาง + วัตถุ FreeRTOS + heartbeat + `logEvent()` |
| `tasks.cpp` | สร้าง task, timer ISR 100 Hz, ลูปของ sensor/engine, วัด CPU % |
| `sensors.cpp` | อ่านเซนเซอร์ รวมเป็น Vitals/frame, กู้บัส I2C (ส่ง clock 9 ลูก) เมื่ออ่านไม่ได้เกิน 4 วิ |
| `drivers/` | `i2c_bus` (400 kHz, scan, recover), `max30102`, `mpu6050` (รองรับ 6500), `analog_in` (ADC + oversample), `sensor_math` (NTC β, GSR conductance) |
| `dsp/` | `filters.h` (EMA, Biquad Butterworth), `ppg` (ตรวจแตะผิว + LPF 6 Hz + SSF หา peak → HR/HRV/IBI/PI/แอมพลิจูด), `eda` (tonic = EMA 15 วิ, phasic, นับ SCR), `motion` (\|a\| → band-pass 3–15 Hz = มือสั่น แยกจากการขยับ) |
| `lie/lie_engine.*` | อัลกอริทึมตัดสิน (ข้อ 5.5) |
| `lie/ml_model.*` | โครงสร้างโมเดล AI, `seal()`/`valid()` ด้วย CRC32, `predict()` |
| `sys/ml_runtime.*` | โหมด train/detect, ตัวเลือกใช้ AI หรือสูตร (`setUseModel`), ติดตั้งโมเดล, สร้างแถวข้อมูลเทรน |
| `sys/storage.*` | NVS (ค่าตั้ง, โมเดล, คีย์ `use`), EEPROM emulation (สถิติสะสม + CRC32), LittleFS (`events.log`, ผลรายข้อ, `train.csv`), migration ค่าเก่าตอนอัปเป็น v2.1 |
| `sys/power.*` | ECO 80 MHz, light sleep (ปลุกด้วยปุ่ม), deep sleep (timer + RTC memory), ป้องกันแบต, หลับอัตโนมัติ (ค่าเริ่มต้นปิด) |
| `sys/watchdog.*` | TWDT 8 วิ, HW-timer watchdog 12 วิ (ISR), heartbeat supervisor 6.5 วิ, reset reason, กล่องดำ, core dump, คำสั่งสาธิต WDT |
| `sys/ota.*` | OTA 2 ทาง (`/update` บนเว็บ + ArduinoOTA) + rollback (ยืนยันหลังทำงานปกติ 20 วิ) |
| `sys/sysinfo.*` | ข้อมูล task / RAM / flash map เป็น JSON |
| `sys/ui.*` | LED PWM + ปุ่ม debounce |
| `net/wifi_ap.*` | SoftAP `Polygraph-Watch` ช่อง 1 สูงสุด 3 เครื่อง, mDNS `polygraph.local`, ปรับกำลังส่ง |
| `net/telemetry.*` | UDP 4210 (ข้อ 5.8) |
| `net/web_server.*` | HTTP 80 REST API 32 route (ข้อ 5.8) |
| `net/web_page.h` | หน้าเว็บมือถือทั้งหน้าเก็บใน flash (~740 บรรทัด) |
| `net/json_writer.h` | สร้าง JSON ลงบัฟเฟอร์บน stack (ไม่ใช้ heap) |
| `cli.cpp` | Serial console (ข้อ 5.11) |
| `test/test_native/test_main.cpp` | unit test 23 กรณี (DSP + LieEngine) |

ทุกจุดที่ใช้เทคนิคตามบทเรียนมีคอมเมนต์ `[เทคนิค: ...]` (เฟิร์มแวร์ 74 จุด + Python 10 จุด) และมีตารางรวม "เทคนิค → ไฟล์ → บรรทัด" ใน `TECHNIQUES.md`

### 5.5 อัลกอริทึมตัดสิน (LieEngine)

**[ยืนยัน]** จาก `src/lie/lie_engine.h/.cpp` — คำอธิบายพร้อมตัวอย่างตัวเลขอยู่ใน `คู่มือการใช้งาน_Wireless_Polygraph.md` ส่วน 5.0 และสไลด์หน้า 21–23

1. **สถานะ:** Idle → Baseline → Ready → Question → (ผล) → Ready · ชนิดคำถาม: Test (ไม่รู้เฉลย), ControlTruth, ControlLie, Warmup · คำตัดสิน: Truth, Lie, Inconclusive, Invalid
2. **Baseline 30 วิ** (ตั้งได้ 20–90): ต้องมีชีพจรหรือ GSR อย่างน้อย 70% ของเวลา ไม่งั้น error `BASELINE_NO_SIGNAL` · คำนวณ mean/SD แบบ Welford และ **null distribution** = เลื่อนหน้าต่างแบบเดียวกับตอนถามจริงไปบนข้อมูล baseline ทีละ 1 วิ เพื่อรู้ว่า "ไม่มีใครถาม ค่าแกว่งเองได้แค่ไหน"
3. **แต่ละคำถาม:** เทียบหน้าต่าง **12 วิหลังถาม** กับ **3 วิก่อนถาม** ได้ feature 5 ตัว แล้วแปลงเป็น `zᵢ = (featureᵢ − nullMeanᵢ) / max(nullSdᵢ, sdFloorᵢ)` · หลังจบต้องพักอย่างน้อย 8 วิก่อนข้อต่อไป · frame ที่ขยับแรงกว่า 1.5 m/s² ถือว่าปนเปื้อน
4. **แบบที่ 1 สูตรมาตรฐาน:**
   `S = Σ wᵢ·clamp(zᵢ, −2, 6) / Σ wᵢ` (รวมเฉพาะสัญญาณที่ใช้ได้) → `P(โกหก) = 1 / (1 + e^(−k(S − s0)))`
   ค่าเริ่มต้น `w = {GSR 0.20, HR 0.35, AMP 0.25, TRM 0.12, TMP 0.08}`, `s0 = 2.0`, `k = 1.5`
5. **ปรับตามคน (calibration):** เมื่อมีข้อควบคุมจริง ≥ 1 และโกหก ≥ 1 ข้อ: `dᵢ = max(0, mean zᵢ ข้อโกหก − mean zᵢ ข้อจริง)`, `w'ᵢ = 0.5·wᵢ + 0.5·dᵢ/Σd` (ถ้า Σd > 0.5) · ถ้า `sep = S̄L − S̄T ≥ 0.75` → `s0' = (S̄T + S̄L)/2`, `k' = clamp(5/sep, 1, 6)` ไม่งั้นใช้ค่าเริ่มต้น (`weak`)
6. **แบบที่ 2 โมเดล AI:** `P = sigmoid(b + Σ wⱼ·(xⱼ − meanⱼ)/scaleⱼ)` จาก 12 feature (ข้อ 5.6)
7. **คำตัดสิน (ใช้ร่วมกัน):** `P ≥ 0.65` → โกหก · `P ≤ 0.35` → จริง · ระหว่างนั้น → ไม่แน่ชัด (ปรับ `lieP`/`truthP` ได้จากหน้า "ระบบ & อุปกรณ์")
8. **`source` / `decided_by` ในผล:** 0 = สูตรค่าเริ่มต้น (`rules`), 1 = สูตรที่ปรับตามคนแล้ว (`rules_calibrated`), 2 = โมเดล AI (`ai_model`)

**น้ำหนัก `w` ทั้งชุดเป็นค่าที่ตั้งเอง ไม่ได้หามาจากข้อมูล [ยืนยัน]** — มีแค่คอมเมนต์ว่า v2.1 ลดน้ำหนัก GSR (`storage.cpp` บรรทัด 71) เหตุผลการเรียงลำดับเป็น **[ตีความ]**: HR/AMP มาจาก MAX30102 ที่แนบผิวตลอดจึงวัดได้บ่อยสุด, GSR ลดลงเพราะแผ่นแตะผิวไม่สม่ำเสมอและบางคนผิวแห้ง, TRM ปนการขยับ, TMP เปลี่ยนช้ากว่าหน้าต่าง 12 วิ (ผลตรวจกับข้อมูลจริงอยู่ส่วนที่ 9)

### 5.6 AI บนนาฬิกา

- **12 feature:** `z_gsr z_hr z_amp z_trm z_tmp, d_gsr d_hr d_amp d_trm d_tmp, gsr_ok, ppg_ok` (d = การเปลี่ยนแปลงจริง, สัญญาณที่ใช้ไม่ได้ = 0)
- โมเดล logistic regression มาจาก Studio (`model.json`) → ส่งทาง HTTP `POST /api/ml/model` → ตรวจ magic, จำนวน feature, CRC32, scale > 0, ไม่มี NaN → เก็บ NVS → สลับใช้ขณะถือ `engineMutex`
- คำนวณบนชิป: float 12 การคูณ + 1 `exp` · ถ้า z > 30 หรือ < −30 คืน 1/0 ทันที กัน `exp` ล้น
- **โหมด train/detect:** train = เก็บแถวข้อมูลเทรนลง LittleFS `train.csv` (ดึงออกทาง `GET /api/ml/data.csv`) · detect = ใช้งานจริง
- **ตัวเลือกตัดสินด้วย AI หรือสูตร:** NVS คีย์ `use`, ตั้งผ่าน `POST /api/ml/use`, telemetry คีย์ `mu` = ตอนนี้ใช้โมเดลจริงไหม · ถ้าไม่มีโมเดลหรือปิดอยู่ → ใช้สูตรมาตรฐาน
- เลือก logistic regression แทน RandomForest (โค้ดเดิมของเพื่อน) เพราะรันบน MCU ได้, ข้อมูลน้อยก็ไม่ overfit ง่ายเมื่อมี L2, อธิบายน้ำหนักได้ (`train.py --compare-rf` เทียบได้ถ้ามี scikit-learn)

### 5.7 หน่วยความจำ

Flash map 4 MB (`partitions_polygraph.csv`):

| Partition | Offset | ขนาด | ใช้ทำอะไร |
|---|---|---|---|
| nvs | 0x9000 | 20 KB | Preferences (ค่าตั้ง, โมเดล, `use`) + EEPROM emulation (สถิติสะสม) |
| otadata | 0xE000 | 8 KB | เลือกช่องบูต app0/app1 + สถานะ rollback |
| app0 / app1 | 0x10000 / 0x1D0000 | 1.75 MB ต่อช่อง | เฟิร์มแวร์ 2 ช่องสำหรับ OTA |
| spiffs (ใช้เป็น LittleFS) | 0x390000 | 384 KB | `events.log`, ผลรายข้อ, `train.csv` |
| coredump | 0x3F0000 | 64 KB | ภาพตอนระบบล่ม |

นอกจากนี้: RTC memory (`RTC_DATA_ATTR` เหตุผลที่หลับ, `RTC_NOINIT` กล่องดำว่ารีเซ็ตแบบตั้งใจหรือไม่)

### 5.8 เครือข่าย

- **WiFi SoftAP:** SSID `Polygraph-Watch` (WPA2, รหัสใน `config.h`), IP นาฬิกา `192.168.4.1`, ช่อง 1, สูงสุด 3 เครื่อง, mDNS `polygraph.local`, ปรับกำลังส่ง low/mid/high
- **UDP 4210 (`telemetry.cpp`):** คอมส่ง `hello` ทุก 2 วิ (ไม่ส่งเกิน 10 วิ = เลิกส่งให้เครื่องนั้น) · นาฬิกาส่ง JSON:
  - `{"t":"v", ...}` ค่าสด 5 Hz — คีย์หลัก: `hr hrv ibi con pi amp ir beats gsr gt gp gc gmv scr tmp trm mot vb bp bat si es ep eel eq ek rv rs set bl cal fl cpu eco md ml mu` (ค่าใช้ไม่ได้ส่งเป็น `null`; `fl` = bitmask ธงผิดปกติตาม `app.h`)
  - `{"t":"w", ...}` คลื่น PPG 100 Hz ทีละ 10 จุด + ตำแหน่งจังหวะหัวใจ
  - `{"t":"hi", ...}`, `{"t":"pong", ...}` และผล/เหตุการณ์จาก `eventQueue`
  - ส่ง `hello` เฉย ๆ (ไม่ใช่ JSON) จะได้ CSV รูปแบบเก่า (เข้ากับโค้ดเดิม)
- **HTTP 80 (`web_server.cpp`, 32 route + `/update`):**
  - `GET /` หน้าเว็บมือถือ · `GET /api/info`, `/api/live`, `/api/system`, `/api/logs`
  - LieEngine: `GET /api/lie` · `POST /api/lie/baseline | question | answer | abort | reset`
  - ค่าตั้ง: `GET/POST /api/config`, `POST /api/config/reset`
  - AI: `GET /api/ml` · `POST /api/ml/mode | subject | model | model/clear | data/clear | data/delete | feedback | use` · `GET /api/ml/data.csv`
  - ระบบ: `POST /api/logs/clear | stats/reset | power | restart | demo | sleep | wifi | time`
  - OTA: `GET/POST /update` (ต้องใส่ user/รหัส)
  - **ไม่มีการยืนยันตัวตนใน REST API** ใครต่อ WiFi นาฬิกาได้ก็สั่งได้ทุกอย่าง (ส่วนที่ 10)

### 5.9 พลังงาน

- ปกติ CPU 160 MHz · ECO 80 MHz (WiFi ต้องการอย่างน้อย 80 MHz)
- light sleep (RAM อยู่ ค่า baseline ไม่หาย, ปลุกด้วยปุ่ม BOOT) · deep sleep (ตื่นด้วย timer = บูตใหม่)
- หลับอัตโนมัติ: **ค่าเริ่มต้นปิด** ตั้งได้จากเว็บ / Serial / ปุ่ม
- ระยะใช้งานแบต **≈ 3.6 ชม. เป็นค่าประมาณจาก datasheet ไม่ได้วัดจริง [ยังไม่ยืนยัน]** (สไลด์หน้า 15 มีวิธีวัดจริงไว้แล้ว)

### 5.10 ความทนทาน

- **Watchdog 3 ชั้น:** (1) Task WDT 8 วิ ทุก task ต้อง `feed` (2) HW-timer watchdog 12 วิ — ISR รีเซ็ตถ้า supervisor ไม่ป้อน (3) supervisor เฝ้า heartbeat ทุก task: ถ้า task ไหนเงียบเกิน 6.5 วิ จะหยุดป้อน HW watchdog และจดชื่อ task ที่สงสัยลงกล่องดำ → HW watchdog รีเซ็ตเครื่อง (`tasks.cpp` บรรทัด 244–254)
- กล่องดำ + ประวัติรีเซ็ต 8 ครั้งล่าสุด + core dump summary (คำสั่ง `boots`, `stats`)
- กู้บัส I2C อัตโนมัติ, เซนเซอร์หายจะลองใหม่ทุก 10 วิ
- OTA rollback: เฟิร์มแวร์ใหม่ต้องทำงานปกติ (WiFi ขึ้น + task มีชีวิต) ครบ 20 วิจึงยืนยัน ไม่งั้น bootloader ย้อนเวอร์ชัน
- โมเดลใน NVS ตรวจ CRC32 (กันข้อมูลเสีย **ไม่ได้กันการแก้โดยตั้งใจ** — คอมเมนต์ใน `ml_model.cpp` บรรทัด 42 เขียนว่า "ไม่ถูกแก้" ซึ่งเกินจริง)

### 5.11 Serial console (`cli.cpp`, 115200 bps, พิมพ์ `help`)

- ทั่วไป: `status`, `live`, `raw on|off` (ใช้กับ Serial Plotter), `i2c` (ต้องเจอ 0x57 และ 0x68)
- ทดสอบ/AI: `mode [train|detect]`, `subject <ชื่อ>`, `baseline`, `ask truth|lie`, `ask`, `ans yes|no`, `abort`, `reset`, `data [show|clear]`, `model [clear]`
- พลังงาน: `sleep [off|auto N|light|deep N]`, `eco on|off`, `wifi low|mid|high` (low ช่วยถ้าใช้แบตแล้ว WiFi หลุด)
- ระบบ: `tasks`, `mem`, `flash`, `boots`, `stats`, `ls`, `log`, `cat <ไฟล์>`, `cfg`, `set <key> <ค่า>`, `wdt <twdt|hwwdt|panic|intwdt> confirm` (สาธิต รีเซ็ตจริง), `reboot`, `factory`

### 5.12 หน้าเว็บบนมือถือ (`net/web_page.h`, เปิด `http://192.168.4.1`)

ไม่ต้องลงแอป ต่อ WiFi นาฬิกาแล้วเปิดเบราว์เซอร์ · ส่วนต่าง ๆ: ควบคุมการทดสอบ (baseline/ถาม/ตอบ), ชุดคำถาม, ค่าที่วัดได้ขณะนี้, ผลย้อนหลัง 24 ข้อล่าสุด, ข้อมูลเทรนในนาฬิกา (ดาวน์โหลด/ลบ), วิธีตัดสิน & โมเดล AI (ปุ่มเลือก "ตัดสินด้วย" AI/สูตร, อัปโหลด `model.json`), พลังงานและการเชื่อมต่อ · layout แก้แล้วไม่ล้นจอแนวนอน (`grid-template-columns: minmax(0,1fr)`)

### 5.13 เทสต์ของเฟิร์มแวร์

- `test/test_native/test_main.cpp` — 23 กรณี (DSP + LieEngine) รัน `pio test -e native` · **[ยืนยัน]** ผ่านตอน ต.ค. ตามบันทึกในบทสนทนา (ไม่ได้รันซ้ำวันที่เขียน)
- parity C++ ↔ Python อยู่ฝั่ง Studio (ข้อ 6.7)

---

## 6. Polygraph Studio (`Polygraph-Studio\`)

### 6.1 ติดตั้งและรัน

- ครั้งแรก: ดับเบิลคลิก `install.bat` (ต้องต่ออินเทอร์เน็ต) → ติดตั้ง `fastapi`, `uvicorn`, `websockets`, `httpx`, `python-multipart` (`requirements.txt`) · โฟลเดอร์ `ml/` ใช้แค่ไลบรารีมาตรฐาน
- ใช้งาน: ต่อ WiFi `Polygraph-Watch` → `run_studio.bat` → เปิดเบราว์เซอร์ `http://127.0.0.1:8000` เอง (Swagger: `/docs`)
- ไม่มีบอร์ด: `run_demo_simulator.bat` → เปิดนาฬิกาจำลอง (`tools/virtual_watch.py`, UDP 4211 / HTTP 8081 บน 127.0.0.1) + Studio โหมด `--sim`
- ตัวเลือก: `python -m backend --sim | --lan (ให้เครื่องอื่นในวง WiFi เปิดดู) | --watch <IP> | --port <n> | --no-browser | --db <ไฟล์>`
- `backend/config.py` มี user/รหัส OTA ฝังอยู่ (ต้องตรงกับเฟิร์มแวร์) — เป็นหนึ่งในจุดอ่อนส่วนที่ 10

### 6.2 Backend (`backend/`, FastAPI)

| ไฟล์ | หน้าที่ |
|---|---|
| `main.py` | สร้าง app, WebSocket `/ws`, REST, เสิร์ฟ frontend แบบมีเวอร์ชัน `/v/<build>/assets` + middleware `no-cache` (แก้ปัญหาเบราว์เซอร์ใช้ไฟล์ JS เก่า) |
| `watch_link.py` | คุยกับนาฬิกา 2 ช่อง: UDP (hello ทุก 2 วิ → รับค่าสด/คลื่น/เหตุการณ์) + HTTP (สั่งงาน, อ่านผล, ตั้งค่า, OTA) |
| `hub.py` | กระจายข้อมูลสดไปทุกแท็บผ่าน WebSocket (คิวต่อ client, เต็มแล้วทิ้งเก่าสุด) |
| `collector.py` | ตัวควบคุมรอบการถาม: โหมด `fix` / `manual` (หน้าเก็บข้อมูล) และ `live` (หน้าใช้งานจริง) · `_source()` ติดป้าย `desktop` / `desktop_sim` |
| `data_api.py` | REST ของไฟล์ข้อมูลและ AI (ลบ, ถังขยะ, กู้คืน, นำเข้า, ดึงจากนาฬิกา, เทรน, ส่งโมเดล, เลือก AI/สูตร) |
| `model_sync.py` | ทุก 4 วิ เทียบ `data/model.json` กับนาฬิกาแล้วส่งให้อัตโนมัติ (ถ้าเปิด auto) · `set_use()` · ถ้าเฟิร์มแวร์เก่าไม่มี `/api/ml/use` (NOT_FOUND) จะลบโมเดลในนาฬิกาและปิด auto-upload แทน |
| `store.py` | SQLite `data/studio.db` (WAL) — ตารางภาษาอังกฤษ ความหมายใน `DATA_DICTIONARY.md` |
| `lie_engine.py` | พอร์ต Python ของ LieEngine แบบบรรทัดต่อบรรทัด (ใช้ในนาฬิกาจำลองและ parity test) |
| `sessions.py`, `report.py` | ระบบ "เซสชันสอบสวน" + รายงาน HTML — **UI ถูกถอดออกแล้วแต่ backend/route ยังอยู่** (dead code, ส่วนที่ 10) |

กลุ่ม API หลัก: `/api/status`, `/api/snapshot`, `/api/watch/*` (info, system, lie, config, logs, command, ml, ota), `/api/collect/*` (start, ask, feedback, label, abort, mode, stop), `/api/data/*` (files, rows, file, signals, merged.csv, exclude, delete_file, delete_rows, set_used, trash, trash/purge, restore, import, pull_watch), `/api/ai*` (train, auto, use, upload, clear_watch), `/api/sim/{action}`, `/api/credits`, และ `/api/sessions*` (ค้างจากระบบเดิม)

### 6.3 Frontend 5 หน้า (`frontend/`, vanilla JS ES modules)

| หน้า (ปุ่มเมนู) | ไฟล์ | ทำอะไร |
|---|---|---|
| **ใช้งานจริง** (หน้าแรก) | `views/home.js` → ฝัง `views/use.js` + การ์ดพลังงาน + การ์ดผู้จัดทำ | ค่าสด, baseline, ถามข้อจริง, นาฬิกาตัดสิน, ผู้ใช้กด ถูก/ผิด/ไม่ทราบ · ปุ่มเลือก **"ตัดสินด้วย: โมเดล AI / สูตรมาตรฐาน"** (`POST /api/ai/use`) · เตือนเมื่อโมเดลแม่นไม่เกิน majority · บันทึก `result_*.csv` mode = `live` |
| **เก็บข้อมูลเทรน AI** | `views/collect.js`, `history.js` | ถามแบบรู้เฉลย โหมด `fix` (กำหนดก่อนถามว่าให้ตอบจริง/โกหก) หรือ `manual` (ตอบตามใจ แล้วบอกเฉลยหลังหมดเวลา), นับถอยหลัง, qid · ประวัติทั้งหมด + คอลัมน์ "ที่มา" + ตัวกรอง + ติ๊ก "ใช้เทรน" + ลบแถว/ไฟล์ |
| **ข้อมูล & เทรน AI** | `views/data.js` | ตารางไฟล์ (เลือกไฟล์ใช้เทรน), รวมไฟล์ส่งออก, นำเข้า CSV จากมือถือ, ดึงข้อมูลที่นาฬิกาเก็บเอง, เทรน AI (ความแม่นยำ, CI95, sensitivity/specificity, เทียบสูตร), ส่งโมเดล/อัตโนมัติ, ลบโมเดลในนาฬิกา, **ถังขยะ** (กู้คืน / ลบถาวร / ล้างถัง) |
| **ระบบ & อุปกรณ์** | `views/system.js` | ข้อมูลเครื่อง, RTOS task/RAM/flash, OTA อัปโหลด `.bin`, ตั้งค่า LieEngine (lieP/truthP ฯลฯ), log (ดู/ดาวน์โหลด), ควบคุมนาฬิกาจำลอง |
| **คู่มือ & หลักการ** | `views/guide.js` | คำอธิบายในแอป |

ไฟล์อื่น: `main.js` (router, `#session`/`#use`/`#results` เด้งไปหน้าแรก), `ws.js`, `api.js`, `charts.js`, `widgets.js`, `store.js`, `ui.js`, `assets/css/app.css` · แบตแสดง "วัดแบตไม่ได้ (x V)" แทนคำว่า "ไฟ USB" เดิมที่ทำให้เข้าใจผิด

### 6.4 ข้อมูลและรูปแบบไฟล์ (`Polygraph-Studio/data/`)

- `result_<YYYYMMDD_HHMMSS>.csv` = ผลรายข้อ (**ไฟล์เดียวที่ใช้เทรน**) — คอลัมน์: `time_iso, run_id, source, subject, operator, question_no, watch_qid, mode, question_text, label, feedback, verdict, p_lie, decided_by, quality, reasons, ok_mask, gsr_ok, ppg_ok, used_for_training, d_gsr, d_hr, d_amp, d_trm, d_tmp, z_gsr, z_hr, z_amp, z_trm, z_tmp, note` (ความหมายใน `DATA_DICTIONARY.md`)
- `signals/signals_<วันเวลา>.csv` = ค่าสด 5 ครั้ง/วิ ตลอดรอบ
- `model.json` = โมเดลปัจจุบัน (`features, mean, scale, w, b, lambda, cv_accuracy, cv_method, cv_ci95, sensitivity, specificity, confusion, majority_accuracy, rule_accuracy, samples, subjects, ...`) · `models/` = ประวัติโมเดลทุกครั้งที่เทรน
- `trash/` = ไฟล์/แถวที่ลบ (soft delete, กู้คืนได้, ชื่อสำรองกันชนด้วย `_1`, `_2`) · `train_exclude.txt` = ไฟล์ที่ไม่ใช้เทรน · `old_format/` = ไฟล์รูปแบบเก่าก่อนรวมเป็น result_* · `migration_log.txt` · `studio.db` (+ `-wal`/`-shm` ไม่อยู่ใน git)
- ที่มาของข้อมูล (`source` + หมายเหตุ): `desktop`, `desktop_cli`, `desktop_sim` (นาฬิกาจำลอง — ตั้ง used = 0 อัตโนมัติ), `mobile`, `esp_backup`, `legacy`, `import`
- มีสำรองข้อมูลเต็มชุดที่ `Polygraph-Studio/data_backup_20261008_180401/`

### 6.5 AI pipeline (`ml/`)

- `polyml.py` — แกน AI (stdlib ล้วน): `fit_logreg()` Newton/IRLS 60 รอบ + L2, เลือก λ จาก `{0.1, 0.3, 1, 3, 10}` ด้วย nested CV, ประเมิน **leave-one-subject-out** เมื่อมี ≥ 3 คน, รายงาน CI95/sensitivity/specificity
- `train.py` — CLI: อ่านเฉพาะ `data/result_*.csv` ที่ไม่อยู่ใน `train_exclude.txt` และติ๊กใช้เทรน → `data/model.json` · ตัวเลือก `--download`, `--upload`, `--no-upload`, `--upload-only`, `--features`, `--compare-rf`, `--min-samples`
- `datafiles.py` — รูปแบบไฟล์, ที่มา, ถังขยะ, ลบแถว (สำรองก่อนแล้ว atomic replace), set_used · `recorder.py` — เขียนไฟล์ 1 รอบ (ใช้ร่วมกันทั้ง Studio และ CLI) · `collect.py` — เก็บข้อมูลแบบพิมพ์คำสั่ง (`collect_data.bat`)
- ไฟล์ `.bat`: `train_ai.bat` (เทรน), `train_ai_upload.bat` (เทรน + ส่งเข้านาฬิกา), `collect_data.bat`
- ในการใช้งานปกติไม่ต้องรัน `.bat` — หน้า "ข้อมูล & เทรน AI" ทำครบ และ `model_sync` ส่งโมเดลเข้านาฬิกาเอง

### 6.6 นาฬิกาจำลองและเทสต์

- `tools/virtual_watch.py` — ทำตัวเหมือนเฟิร์มแวร์ (UDP + REST เดียวกัน รวม `/api/ml/use`, `/api/ml/feedback`, `/api/ml/data/delete`, คีย์ `mu`) ใช้ซ้อมนำเสนอ/พัฒนา Studio โดยไม่มีบอร์ด
- `tests/test_parity.py` + `scenario.txt` + `golden_cpp.txt` — ป้อนสถานการณ์เดียวกันให้ LieEngine C++ (ผลเก็บไว้ใน golden) และ Python แล้วเทียบ · **[ยืนยัน]** รันซ้ำวันที่เขียน: 19 ผล ไม่ตรง 0

---

## 7. วิธีใช้งานทั้งระบบ (ลำดับจริง)

1. ชาร์จแบตผ่าน USB-C ของ TP4056 → เปิด SW1 → LED กระพริบ 2 ครั้ง = บูตปกติ
2. คอม/มือถือต่อ WiFi `Polygraph-Watch`
3. **ทางมือถือ:** เปิด `http://192.168.4.1` · **ทางคอม:** `run_studio.bat` แล้วเปิด `http://127.0.0.1:8000`
4. สวมนาฬิกาให้ MAX30102 และแผ่น GSR แนบผิว → ดูค่าสดว่ามีชีพจร/GSR
5. **วัด baseline** ~30 วิ (นั่งนิ่ง)
6. **ใช้งานจริง:** กดถามทีละข้อ → ผู้ถูกทดสอบตอบ → รอ 12 วิ → นาฬิกาตัดสิน → กด ถูก/ผิด/ไม่ทราบ (บันทึกเป็นข้อมูลเพิ่ม)
7. **เก็บข้อมูลเทรน:** หน้า "เก็บข้อมูลเทรน AI" เลือก `fix`/`manual` (ถ้าใช้มือถือเก็บในนาฬิกา ให้ดึงด้วย "ดึงข้อมูลที่นาฬิกาบันทึกเอง" หรือ "นำเข้าไฟล์ CSV (จากมือถือ)")
8. **เทรน:** หน้า "ข้อมูล & เทรน AI" → ติ๊กไฟล์ → "เทรน AI" → โมเดลถูกส่งเข้านาฬิกาอัตโนมัติ (หรือกดส่งเอง)
9. เลือก **"ตัดสินด้วย"** AI หรือสูตรมาตรฐาน ที่หน้าใช้งานจริงหรือมือถือ
10. อัปเดตเฟิร์มแวร์: PlatformIO Upload (USB) หรือ OTA (หน้า "ระบบ & อุปกรณ์" / `/update` / env `esp32c3_ota`)

แก้ปัญหา: คู่มือการใช้งานส่วนแก้ปัญหา + คำสั่ง Serial `status`, `i2c`, `boots`

---

## 8. สิ่งที่ทำไปแล้ว (ประวัติงานกับ Claude)

**ช่วงที่ 1 — 6–7 ต.ค. (ปรับเฟิร์มแวร์ + เครื่องมือ)**
- ทำชุดตรวจ compile/link ของ ESP32-C3 ใน sandbox (g++ + stub)
- แก้เฟิร์มแวร์: Serial CLI (แก้ Serial เงียบจาก timeout 0), ลดปัญหา WiFi ตอนใช้แบต (ลดกำลังส่ง, บูตหลังไฟตกแบบประหยัด), LED วินิจฉัย, ตั้งค่า sleep
- เพิ่ม AI บนนาฬิกา: โหมด train/detect, logistic model บนชิป, บันทึก CSV, ลดการพึ่ง GSR (น้ำหนัก 20%, baseline ผ่านได้ถ้ามีชีพจร)
- ออกแบบหน้าเว็บนาฬิกาใหม่ (ไม่มี emoji, ใช้ไอคอน SVG)
- เครื่องมือบนคอม (stdlib): เก็บข้อมูล + เทรน + อัปโหลด, ไฟล์ `.bat`
- เทสต์: unit, parity, compile + symbol check, E2E กับนาฬิกาจำลอง · เขียนคู่มือภาษาไทยใหม่

**ช่วงที่ 2 — 7–8 ต.ค. (Studio + เอกสาร + สไลด์รุ่นแรก)**
- อ่านข้อกำหนดวิชา, template สไลด์, rubric
- ออกแบบ `collect.py` ใหม่ (ขั้นตอนนำทาง, qid, fix/manual, ไม่สร้างไฟล์ว่าง)
- Studio: หน้าแรก dashboard, หน้าเก็บข้อมูล, % แบตบน topbar, รายงาน dark/light, การ์ดผู้จัดทำ, ฐานข้อมูลภาษาอังกฤษ
- คอมเมนต์ทั้งโค้ด + `FLOWCHARTS.md` + `DATA_DICTIONARY.md` · สไลด์ pptx รุ่นแรก (pptxgenjs จาก template)

**ช่วงที่ 3 — 8 ต.ค. (รวมรูปแบบข้อมูล + AI อัตโนมัติ)**
- สำรอง `data/` แล้วรวมทุกรูปแบบเป็น `result_*.csv` อย่างเดียว (ย้ายของเก่าไป `old_format/`)
- เทรนอ่านเฉพาะ `result_*.csv`, ปุ่มเทรนใน Studio, **ModelSync ส่งโมเดลเข้านาฬิกาอัตโนมัติ**
- ประวัติทั้งหมด + ดาวน์โหลด, แท็บรวมไฟล์, หน้าใช้งานจริงพร้อม feedback ถูก/ผิด/ไม่ทราบ
- `TRAINING_GUIDE.md`, `PROJECT_MAP.md`

**ช่วงที่ 4 — 9 ต.ค. (แก้ตามรายการของผู้ใช้ `todopls\1.txt` และก่อนหน้า)**
- ลบข้อมูลแบบ soft delete ไปถังขยะ (ทั้งไฟล์และรายแถว) + กู้คืน/ลบถาวร (แก้บั๊กชื่อสำรองชนกันในวินาทีเดียวที่ทำให้ข้อมูลหาย)
- บันทึกที่มาของข้อมูล (desktop/mobile/esp_backup) ลงคอลัมน์ `source` และหมายเหตุ
- อัปเกรดหน้าเว็บมือถือเป็น v2.2 ให้ฟีเจอร์ตามทัน Studio
- แก้ป้ายแบต (เดิมขึ้น "USB" ทั้งที่เสียบแบต) และแก้หน้า log (เดิมถูกวาดทับทุก 3 วิ + parse JSON ผิด)
- **ถอดหน้า "ทดสอบแบบเซสชัน", หน้า "Wireless Polygraph" และ "ผลลัพธ์ & รายงาน" ออก** ให้ "ใช้งานจริง" เป็นหน้าแรก
- **ตัวเลือกตัดสินด้วย AI หรือสูตร** ครบทุกชั้น (เฟิร์มแวร์ NVS `use` + `/api/ml/use` + telemetry `mu`, Studio, มือถือ, นาฬิกาจำลอง)
- คู่มือส่วน 5.0 สูตรตัดสิน 2 แบบพร้อมตัวอย่าง · คอมเมนต์ `[เทคนิค: ...]` 84 จุด + `TECHNIQUES.md`
- แก้เบราว์เซอร์ใช้ JS เก่า (versioned assets + no-cache)
- สไลด์อัปเดตเป็น 48 หน้า (อธิบายทุกหน้าของ Studio, ปุ่ม, import/export, flowchart บูต→WiFi และเส้นทางข้อมูล)
- ช่วยเรื่อง git: `.gitignore` สำหรับ `studio.db-wal/-shm` (ไฟล์ถูกล็อกบน Windows ทำให้ pull/discard พัง), แก้ merge conflict (ผู้ใช้รันคำสั่งเองสำเร็จ)

**ช่วงที่ 5 — 11 ต.ค. (เตรียมสอบ)**
- `คู่มือเตรียมสอบ_Wireless_Polygraph.pdf` 38 หน้า 107 คำถาม-คำตอบ อ้างอิงไฟล์+บรรทัดโค้ด
- รูปการต่อขา ESP32-C3 SuperMini (`presentation\การต่อขา_ESP32-C3_SuperMini.png/.svg`)
- เพิ่มสไลด์หน้า 22–23 (สูตรมาตรฐาน + โมเดล AI + แถบเกณฑ์) → **สไลด์รวม 50 หน้า** (เก่าเก็บที่ `presentation\old\`)
- วิเคราะห์ที่มาของน้ำหนัก (ส่วนที่ 9) และหัวข้อที่โปรเจกต์ตรง (Wearable/Portable ตรงเต็ม, EdgeML ตรง, Embedded Cyber Security ตรงบางส่วน, Industrial CAN/RS485 ไม่ตรง)

**ช่วงที่ 6 — 3 ธ.ค.**
- คัดลอกสคริปต์สร้างสไลด์/PDF/รูปจากโฟลเดอร์ชั่วคราวของ Claude มาไว้ที่ `presentation\generators\` (ไม่งั้นจะหาย)
- ทำไฟล์นี้ + ร่างข้อความลง Sheet `Project_RTOS69`
- **แก้ข้อมูลที่เคยตอบผิดในแชท:** task ตัวที่ 6 คือ `uiTask` (LED + ปุ่ม) ไม่ใช่ "main"

---

## 9. สถานะจริงและตัวเลข

| เรื่อง | ค่า | สถานะ |
|---|---|---|
| ข้อมูลเทรน | 19 ไฟล์ `result_*.csv`, 211 ข้อที่มีเฉลย (จริง 115 / โกหก 96), ชื่อผู้ถูกทดสอบ 10 ค่า **รวมค่าทดสอบอย่าง `-` และ `เทส`** | [ยืนยัน] |
| ใครตัดสินใน 211 ข้อนั้น | `ai_model` 150, `rules` 60, `rules_calibrated` 1 | [ยืนยัน] |
| โมเดลปัจจุบัน (`model.json`) | logistic regression λ = 10, ประเมินแบบ leave-one-subject-out: **52.1%** (CI95 45.4–58.8%) · เดาคำตอบที่พบบ่อยสุด **54.5%** · สูตรมาตรฐาน **45.0%** | [ยืนยัน] |
| `p_lie` ที่บันทึกไว้ | AUC 0.458 (ต่ำกว่าเดาสุ่ม) | [ยืนยัน] คำนวณ 11 ต.ค. |
| แต่ละสัญญาณแยกโกหก/จริงได้แค่ไหน | AUC: HR 0.562 (แต่ค่าเฉลี่ย z ข้อโกหก **ต่ำกว่า** ข้อจริง −0.47 = กลับทิศที่คาด), GSR 0.545, TMP 0.537, AMP 0.507, TRM 0.506 · ที่ n = 211 ช่วงความไม่แน่นอนประมาณ ±0.08 → **ไม่มีสัญญาณไหนแยกได้ชัด** | [ยืนยัน] ตัวเลข / [ตีความ] การแปล |
| น้ำหนักสูตรมาตรฐาน | ตั้งเอง ไม่ได้ fit จากข้อมูล และข้อมูลชุดนี้ก็ใช้ยืนยันหรือหาน้ำหนักใหม่ไม่ได้ | [ยืนยัน] |
| Parity C++ ↔ Python | 19/19 ตรง | [ยืนยัน] รันซ้ำ 3 ธ.ค. |
| Unit test เฟิร์มแวร์ | 23 กรณี | ผ่านตอน ต.ค. |
| Build เฟิร์มแวร์ชุดล่าสุดบนบอร์ดจริง | ไม่ทราบ | [ยังไม่ยืนยัน] |
| ระยะใช้งานแบต | ≈ 3.6 ชม. (450 mAh × 80% ÷ ~100 mA จาก datasheet) | [ยังไม่ยืนยัน] |
| ความแม่นยำ HR | ยังไม่ได้เทียบกับเครื่องมาตรฐาน | [ยังไม่ยืนยัน] |

ข้อจำกัดเชิงหลักการที่ใส่ไว้ในสไลด์หน้า 41: เครื่องวัด "ความตื่นตัว" ไม่ใช่การโกหกโดยตรง, โกหกตามคำสั่ง ≠ โกหกจริง, ใช้เพื่อการศึกษาเท่านั้น

---

## 10. ปัญหาที่รู้แล้ว / งานค้าง

**ความแม่นยำและข้อมูล**
1. ความแม่นยำเท่าการเดา — **[ตีความ]** สาเหตุหลักน่าจะเป็นข้อมูล (คนน้อย, label ปน, protocol ไม่คุม) มากกว่าตัวโมเดล ตราบใดที่ข้อมูลยังไม่ดี เปลี่ยนโมเดลไม่ช่วย
2. มีชื่อผู้ถูกทดสอบแบบทดสอบระบบ (`-`, `เทส`) ปนในข้อมูลเทรน
3. ข้อมูลผู้ถูกทดสอบ (ชื่อเล่น + สัญญาณร่างกาย) อยู่ใน git และถูก push ขึ้น GitHub — **[ตีความ]** ควรเช็คว่า repo เป็น public หรือ private และถ้าจะเก็บข้อมูลคนจริงเพิ่ม ควรมีใบยินยอมและใช้รหัสแทนชื่อ
4. สไลด์หน้า 21–22 ยังไม่ได้ระบุว่าน้ำหนักเป็น "ค่าตั้งเอง"

**ฮาร์ดแวร์/พลังงาน**
5. ใช้แบตแล้ว WiFi ไม่ขึ้น/หลุด — **[ยังไม่ยืนยัน]** สมมติฐานในสไลด์หน้า 40: HT7333 จ่ายได้ 250 mA แต่ WiFi กินกระแสพีคสูงกว่านั้น + จุดต่อ 3V3 ที่ซ็อกเก็ต · มาตรการที่ทำแล้ว: C1 470 µF, ลดกำลังส่ง WiFi, บูตหลังไฟตกแบบประหยัด, LED + คำสั่ง `boots` บอกไฟตก · ทางแก้ถาวรที่เสนอ: LDO ≥ 500 mA เช่น AP2112K-3.3
6. ค่าแบตที่อ่านได้ ~0.01 V (Studio เลยแสดง "วัดแบตไม่ได้") — **[ยังไม่ยืนยัน]** อาจเป็นจุดต่อวงจรแบ่งแรงดัน/สวิตช์ ต้องวัดด้วยมัลติมิเตอร์
7. ข้อมูลขนาด PCB และ J1/J5 ขัดกัน (ข้อ 4.5)

**ความปลอดภัย** (ผู้ใช้ถามเรื่องหัวข้อ Embedded Cyber Security — ตอบไปว่าตรงแค่บางส่วน)
8. REST API 32 route ไม่มีการยืนยันตัวตน
9. รหัส WiFi/OTA ฝังในซอร์สโค้ด (`config.h`, `platformio.ini`, `backend/config.py`) และพิมพ์ออก Serial ตอนบูต
10. UDP/HTTP เป็น plaintext ไม่มี TLS · OTA ไม่มีการเซ็นเฟิร์มแวร์ · ไม่ได้เปิด secure boot / flash encryption
11. คอมเมนต์ CRC32 ใน `ml_model.cpp` บรรทัด 42 อ้างเกินจริง (CRC กันข้อมูลเสีย ไม่กันการแก้)

**โค้ด/repo**
12. Backend ระบบเซสชันเดิม (`sessions.py`, `report.py`, `/api/sessions*`, `/report/*`) ยังอยู่ทั้งที่ UI ถูกถอดแล้ว
13. `__pycache__` 43 ไฟล์ (backend, ml, tools) ถูก track ใน git ทั้งที่ `.gitignore` ระบุแล้ว (track มาก่อนจะเพิ่ม ignore)
14. งานหลัง commit ล่าสุดยังไม่ได้ commit (ส่วนที่ 14)
15. เลขเวอร์ชันไม่ตรงกัน: `FW_VERSION 2.1.0` vs ป้าย v2.2 บนหน้าเว็บมือถือ

---

## 11. แผนต่อ (ข้อเสนอ — ผู้ใช้ยังไม่ได้เลือก)

ผู้ใช้บอกว่าจะ "ทำ project ต่อให้ดีกว่าเดิม" และกำลังลงหัวข้อในวิชาใหม่ (Sheet `Project_RTOS69`) ทุกข้อในส่วนนี้เป็น **[ตีความ]** ต้องคุยกับผู้ใช้ก่อนลงมือ เรียงตามผลกระทบ:

### 11.1 ด่านแรก (ทำก่อน)
- ขอข้อกำหนดของวิชาใหม่ (syllabus/rubric: ต้องมีอะไร, กำหนดส่ง, จำนวนสมาชิก) — **ยังไม่มีเอกสารนี้ในเครื่อง**
- ยืนยันว่าเฟิร์มแวร์ล่าสุด build + upload ผ่าน และทุก task ทำงาน (`status`, `tasks`, `i2c`)
- ตัดสินเรื่องฮาร์ดแวร์ที่ขัดกัน (ข้อ 4.5) ด้วยการวัดบอร์ดจริง

### 11.2 ด้าน RTOS (เข้ากับวิชาใหม่)
- วัด **jitter** ของ timer ISR 100 Hz และรอบของ `sensorTask` (เก็บ `esp_timer_get_time()` ทุก tick → min/avg/max/p99 และ/หรือ toggle GPIO ว่างแล้วดูด้วย logic analyzer)
- วัด **end-to-end latency** sample → frame → ตัดสิน → UDP ถึงคอม (มี timestamp `ms` ในแพ็กเก็ต และ `POST /api/time` อยู่แล้ว)
- วัด **WCET** ของ `engineTask` ช่วงคำนวณ baseline/null distribution และจบคำถาม
- เพิ่ม **queue high-water mark / ตัวนับ overflow** (ตอนนี้มี CPU % ต่อ task, stack high-water, `s_missed` แล้ว)
- ใช้ค่าที่วัดทำ **schedulability analysis** (เช่น Rate Monotonic) และ stress test (หลาย client, OTA ระหว่างวัด, I2C error)
- สาธิต priority inversion / priority inheritance ของ mutex ในเชิงการศึกษา

### 11.3 ด้านความแม่นยำ (จุดอ่อนใหญ่สุดของงานเดิม)
- ออกแบบ protocol การทดลองมาตรฐาน (เช่น CIT หรือ CQT), คนจริง ≥ 15–20 คน, คำถามชุดเดียวกัน, คุมการขยับ, เว้นช่วงพัก, ลบข้อมูลทดสอบ
- ตรวจคุณภาพสัญญาณ: เทียบ HR กับ pulse oximeter/สมาร์ทวอทช์, เช็คว่าแผ่น GSR แตะผิวจริง
- หาน้ำหนักจากข้อมูล (เช่นตามค่า AUC − 0.5 ของแต่ละสัญญาณ) และรายงานแบบ leave-one-subject-out พร้อม CI ทุกครั้ง

### 11.4 ด้านฮาร์ดแวร์/พลังงาน
- วัดระยะใช้งานแบตจริง (วิธีอยู่ในสไลด์หน้า 15) · แก้ไฟตกด้วย LDO ≥ 500 mA
- ถ้าวิชาต้องการ actuator มากกว่า LED: เพิ่มมอเตอร์สั่น/บัซเซอร์ผ่าน MOSFET (เช่นแจ้ง "เริ่มตอบ" / "หมดเวลา") — ขาที่ว่างคือ GPIO2, 3, 5, 10, 20, 21 · **[ตีความ — ต้องเช็ค datasheet]** GPIO2/8/9 เป็น strapping pin ของ ESP32-C3 และ GPIO20/21 เป็น UART0 RX/TX ที่ bootloader ใช้ จึงควรเลือก GPIO3, 5 หรือ 10 ก่อน
- ทางเลือกจากสไลด์หน้า 41: BLE สำหรับมือถือ, สายรัด/กล่องที่กดเซนเซอร์แนบผิวสม่ำเสมอ

### 11.5 ด้านความปลอดภัยและความสะอาดของโค้ด
- token สำหรับ REST API, ย้ายรหัสออกจากซอร์สโค้ด (ตั้งผ่าน Serial แล้วเก็บ NVS), signed OTA · secure boot/flash encryption ต้องศึกษาก่อนเพราะเขียน eFuse แล้วย้อนไม่ได้
- ลบ dead code ระบบเซสชัน, เลิก track `__pycache__`, แก้คอมเมนต์ CRC32, เลขเวอร์ชันให้ตรงกัน

---

## 12. คำถามที่ต้องให้ผู้ใช้ตัดสิน (ถามทีละข้อ)

1. ข้อกำหนดของวิชาใหม่คืออะไร (มีไฟล์ syllabus/rubric ไหม)
2. สมาชิกยังเป็น 2 คนเดิมตาม `README.md` ไหม
3. เป้าหมายหลักรอบนี้: ความลึกด้าน RTOS, ความแม่นยำ, หรือทั้งคู่
4. จะแก้/เพิ่มฮาร์ดแวร์ไหม (งบ, เวลา, ทำ PCB ใหม่หรือต่อสายเพิ่ม)

---

## 13. ร่างข้อความกรอก Google Sheet `Project_RTOS69`

Sheet มีคอลัมน์: ชื่อหัวข้อ · จำนวนสมาชิก · สมาชิก · รายละเอียด (อธิบายการทำงานคร่าว ๆ / Sensor / Actuator / Front-Backend / Communication) — แถวตัวอย่างกำหนดสมาชิก 1–2 คน

- **ชื่อหัวข้อ:** นาฬิกาข้อมือจับเท็จไร้สาย (Wireless Polygraph) บน FreeRTOS พร้อม AI ประมวลผลบนบอร์ด
- **จำนวนสมาชิก:** 2
- **สมาชิก:** ชื่อและรหัสตาม `README.md` / สไลด์หน้า 2 (ไม่ใส่ในไฟล์นี้)
- **รายละเอียด** (ฉบับสั้นที่ผู้ใช้ใช้จริง — ฉบับยาวใส่ในเซลล์ไม่พอ):
  ```
  - อธิบายการทำงานคร่าวๆ: นาฬิกาข้อมือ ESP32-C3 วัดสัญญาณร่างกายขณะตอบคำถาม แล้วตัดสินจริง/โกหกบนบอร์ด (สูตรมาตรฐาน หรือ AI) ด้วย FreeRTOS 6 task
  - Sensor ที่ใช้: MAX30102 (ชีพจร), MPU6050 (มือสั่น), NTC (อุณหภูมิผิว), แผ่น GSR (เหงื่อ), วงจรวัดแบต
  - Actuator ที่ใช้: LED แสดงสถานะ (PWM)
  - Front/Backend ที่ใช้: เว็บ Polygraph Studio + หน้าเว็บมือถือ (HTML/JS) / Python FastAPI + SQLite
  - Communication: WiFi SoftAP, UDP, HTTP REST, WebSocket, I2C
  ```
  ถ้าจะเพิ่มมอเตอร์สั่น/บัซเซอร์เป็น actuator ต้องให้ผู้ใช้ตัดสินและทำจริงก่อนจึงเขียนลง Sheet

---

## 14. สถานะ git (ตรวจ 3 ธ.ค. แบบอ่านอย่างเดียว)

- branch `main`, commit ล่าสุด `3763129` (9 ต.ค. 17:02) "Merge origin/main + stop tracking sqlite wal/shm"
- **ยังไม่ commit:** `presentation/Wireless_Polygraph_2026.pptx` + `.pdf` (50 หน้า), `presentation/old/Wireless_Polygraph_2026_48slides_before_formula.pptx`, `presentation/การต่อขา_ESP32-C3_SuperMini.png/.svg`, `presentation/generators/`, `คู่มือเตรียมสอบ_Wireless_Polygraph.pdf`, `HANDOFF.md`, `.vscode/settings.json`, `.pyc` บางไฟล์
- ถ้าดูจาก Linux sandbox จะเห็นไฟล์ "modified" ~114 ไฟล์ เพราะ file mode ต่างกัน — ใช้ `git -c core.fileMode=false status` จะเห็นเฉพาะที่เปลี่ยนจริง
- คำสั่งที่เสนอให้ **ผู้ใช้รันเอง** (ปิด Studio ก่อน):

```
cd "D:\New folder\Wireless-Polygraph-2026"
git rm -r --cached Polygraph-Studio/backend/__pycache__ Polygraph-Studio/ml/__pycache__ Polygraph-Studio/tools/__pycache__
git add .gitignore HANDOFF.md presentation "คู่มือเตรียมสอบ_Wireless_Polygraph.pdf"
git commit -m "Add handoff, 50-slide deck, exam guide, wiring diagram, generators; untrack pycache"
git push
```

---

## 15. สคริปต์สร้างเอกสาร (`presentation\generators\`)

Claude เขียนและรันใน Linux sandbox ของตัวเอง — ถ้าจะใช้ซ้ำต้องปรับ path และติดตั้งเครื่องมือ (Python 3, LibreOffice สำหรับเรนเดอร์ตรวจ, Node + puppeteer/Chromium สำหรับ HTML → PDF/PNG, ฟอนต์ Sarabun + Prompt)

| ไฟล์ | ทำอะไร |
|---|---|
| `sx.py` | ตัวช่วยสร้าง XML ของสไลด์ให้หน้าตาเหมือนเด็คเดิม (ขนาดสไลด์ 20 × 11.25 นิ้ว, ฟอนต์ Prompt/Sarabun, สี navy `13386E`) |
| `build_slides.py` | สร้าง/เขียนสไลด์ส่วน Software & UI, flowchart, import/export ใหม่ (รันกับโฟลเดอร์ที่แตก pptx แล้ว) |
| `add_formula_slides.py` | เพิ่มสไลด์หน้า 22–23 (สูตร 2 แบบ) ต่อจาก `slide21.xml` |
| `deck_pptxgenjs/*.js` | ตัวสร้างเด็ครุ่นแรกด้วย pptxgenjs |
| `guide_lib.py`, `guide_p1.py`–`guide_p5.py`, `guide_build.py` | สร้าง HTML ของคู่มือเตรียมสอบ (มีฟังก์ชันหาเลขบรรทัดโค้ดจริงอัตโนมัติ) แล้วพิมพ์เป็น PDF ด้วย Chromium · ตั้ง path repo ด้วยตัวแปร `PROJ` |
| `wiring.py` | สร้างรูปการต่อขาเป็น SVG (แล้วเรนเดอร์เป็น PNG 3600 × 2160) |
| `tag_tech.py` | เติมคอมเมนต์ `[เทคนิค: ...]` ลงเฟิร์มแวร์ (รันซ้ำได้ ข้ามจุดที่มีแล้ว) |

วิธีแก้ pptx ที่ใช้: แตก zip → แก้ `ppt/slides/slideN.xml` → zip กลับ → ตรวจด้วย `validate.py` ของ skill pptx → เรนเดอร์ด้วย LibreOffice แล้วดูภาพก่อนส่ง

---

## 16. กับดักที่เคยเจอ (กันพลาดซ้ำ)

- `partitions_polygraph.csv` ห้ามมีภาษาไทย (cp874) · SuperMini ต้องใช้ `flash_mode = dio` · ต้องมี flag USB-CDC ไม่งั้น Serial ไม่ออก
- USB-CDC write timeout ห้ามเป็น 0 (core 2.0.17 ทิ้งข้อความ)
- API `timerBegin` ต่างกันระหว่าง Arduino-ESP32 2.x กับ 3.x (มี `#if` แล้ว)
- MPU บนบอร์ดจริงเป็น MPU6500 clone (WHO_AM_I `0x70`) ห้ามบังคับค่า `0x68`
- `studio.db-wal/-shm` ถูกล็อกบน Windows ตอน Studio รัน → git pull/discard พัง (แก้ด้วย `.gitignore` แล้ว)
- เบราว์เซอร์ cache โมดูล JS เก่า → ต้องมี versioned assets (ทำแล้ว)
- ฮาร์ดแวร์: C4 ต้อง 1 µF ไม่ใช่ 1 nF · TP4056 ต้องแก้ R_PROG · ลำดับขา HT7333 ต่างกันแต่ละ lot · C1 มีขั้ว
- ไฟล์ pptx เคยถูกเขียนทับกลับเป็นเวอร์ชันเก่า (น่าจะเพราะ PowerPoint เปิดค้างแล้วเซฟทับ หรือ git discard — ไม่ได้ยืนยันสาเหตุ) → ปิด PowerPoint ก่อนแก้ไฟล์และเก็บสำรองใน `presentation\old\`

---

## 17. Suggested skills สำหรับ agent ถัดไป

ชื่อ skill อาจต่างกันในแต่ละ account — เรียกเฉพาะที่มีอยู่จริง

| เมื่อจะทำ | skill |
|---|---|
| เขียน/แก้/refactor โค้ดเฟิร์มแวร์หรือ Studio | `karpathy-guidelines`, `engineering:code-review` |
| ไล่บั๊ก (บอร์ดไม่บูต, WiFi หลุด, Studio error) | `engineering:debug` |
| วางแผนวัด jitter/latency/WCET หรือเทสต์ | `engineering:testing-strategy` |
| ออกแบบสถาปัตยกรรมรุ่นใหม่ / บันทึกการตัดสินใจ | `engineering:system-design`, `engineering:architecture` |
| ทดสอบแผนกับผู้ใช้ให้รัดกุมก่อนลงมือ | `grilling:grilling` |
| อัปเดตเอกสาร (README, คู่มือ, TECHNIQUES) | `engineering:documentation` |
| แก้สไลด์ `.pptx` เดิม | `anthropic-skills:pptx` |
| อ่าน syllabus / สไลด์วิชาเป็น PDF | `pdf-reader:pdf-reader`, `anthropic-skills:pdf` |
| รายงานเป็น Word / เอกสารใหม่ | `anthropic-skills:docx` หรือ `anthropic-skills:docs` |
| เตรียมสอบจากไฟล์วิชา | `exam-prep:exam-prep` |
| ส่งต่องานรอบหน้า | `handoff:handoff` |

---

## 18. ข้อความเริ่มต้นสำหรับแชทใหม่

> เชื่อมโฟลเดอร์ `D:\New folder\Wireless-Polygraph-2026` แล้วอ่าน `HANDOFF.md` ให้ครบก่อน (ตามด้วย `README.md` และ `PROJECT_MAP.md`) จากนั้นสรุปสั้น ๆ ว่าโปรเจกต์คืออะไร สถานะจริงตอนนี้เป็นอย่างไร และงานถัดไปที่ควรทำคืออะไร แล้วถามคำถามข้อแรกในส่วนที่ 12 ของ HANDOFF — ตอบภาษาไทย คงศัพท์เทคนิคเป็นอังกฤษ ห้ามเดา ข้อมูลไหนไม่ชัดให้ถาม

