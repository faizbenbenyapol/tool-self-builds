# BatteryHub (Wireless Device Battery Monitor)

[← กลับหน้ารวม](../../README.md) · [ประวัติเวอร์ชัน](CHANGELOG.md) · [สัญญาอนุญาต](LICENSE)

โปรแกรมเล็กบน Windows ที่แสดงแบตของเมาส์ คีย์บอร์ด หูฟัง และอุปกรณ์ไร้สายไว้บนแถบงาน (taskbar) ข้างนาฬิกา ชี้เมาส์ที่อุปกรณ์จะเห็นระดับแบต เวลาที่เหลือโดยประมาณ และกราฟย้อนหลัง

**โปรแกรมนี้ฟรี ห้ามจ่ายเงินซื้อ** ถ้ามีคนขายให้ ให้ขอเงินคืน

| | |
|---|---|
| ผู้พัฒนา | [ferloom](https://github.com/ferloom/Wireless-Device-Battery-Monitor) |
| เวอร์ชันในคลังนี้ | **1.8** (ต้นทางออกเมื่อ 26 พ.ย. 2026) |
| ระบบ | Windows 11 หรือ Windows 10 (รองรับ ExplorerPatcher) |
| สิทธิ์ผู้ดูแล (admin) | ไม่ต้องใช้ |
| สัญญาอนุญาต | GPL-3.0-or-later |

## ดาวน์โหลด

| ไฟล์ | ใครต้องโหลด | ขนาด |
|---|---|---|
| [**BatteryHub-Taskbar-Setup-v1.8.exe**](https://github.com/faizbenbenyapol/tool-self-builds/releases/download/battery-monitor-v1.8/BatteryHub-Taskbar-Setup-v1.8.exe) | คนที่จะติดตั้งใช้งาน | ราว 2.4 MB |
| [BatteryHub-v1.8-source.zip](https://github.com/faizbenbenyapol/tool-self-builds/releases/download/battery-monitor-v1.8/BatteryHub-v1.8-source.zip) | คนที่อยากดูหรือ build ซอร์สโค้ดเอง | ราว 1 MB |

ดูทุกไฟล์ได้ที่[หน้า release v1.8](https://github.com/faizbenbenyapol/tool-self-builds/releases/tag/battery-monitor-v1.8) · อยากได้รุ่นใหม่สุดให้ดู[ต้นทาง](https://github.com/ferloom/Wireless-Device-Battery-Monitor/releases/latest)

## ติดตั้ง

1. กดลิงก์ **BatteryHub-Taskbar-Setup-v1.8.exe** ข้างบน
2. เปิดโฟลเดอร์ Downloads แล้วดับเบิลคลิกไฟล์
3. ถ้าขึ้นหน้าต่างสีน้ำเงิน **Windows protected your PC** (SmartScreen) เพราะไฟล์ไม่ได้เซ็นลายเซ็นดิจิทัล ให้[ตรวจไฟล์](#ตรวจว่าไฟล์ตรงกับต้นฉบับ)ก่อน ถ้าตรงและคุณยอมรับความเสี่ยง กด **More info** → **Run anyway**
4. ในหน้าต่างติดตั้ง เลือกได้ว่าจะเอา **Desktop shortcut**, **Start automatically when I sign in to Windows** และ **Start BatteryHub when setup is done** หรือไม่
5. กด **Install**
6. ดูที่แถบงานข้างนาฬิกา จะเห็นไอคอนอุปกรณ์พร้อมเปอร์เซ็นต์ เช่น `🎧 27%  🖱 96%`

## ตรวจว่าไฟล์ตรงกับต้นฉบับ

เปิด PowerShell แล้วรัน

```powershell
Get-FileHash "$env:USERPROFILE\Downloads\BatteryHub-Taskbar-Setup-v1.8.exe" -Algorithm SHA256
```

ค่า `Hash` ต้องตรงกับค่านี้ (ตัวพิมพ์ใหญ่เล็กไม่ต่างกัน)

```
2b881754aaaf4642db55f50fa96163d1996b5f782a1643481e8d84dbf1c16e64
```

ค่าของทุกไฟล์อยู่ใน [SHA256SUMS.txt](SHA256SUMS.txt) ถ้าไม่ตรง ห้ามเปิดไฟล์

## การใช้งาน

| ที่เห็นบนแถบงาน | ความหมาย |
|---|---|
| เปอร์เซ็นต์สีแดง | แบตถึงระดับเตือนแล้ว (ค่าเริ่มต้น 15%) |
| ⚡ สีเขียว | กำลังชาร์จ |
| ⚡ สีน้ำเงิน | ชาร์จเต็ม 100% |
| สีจาง | อุปกรณ์หลับอยู่ แสดงค่าล่าสุด |

**คลิกขวา** ที่แถบเพื่อเปิดเมนู (คลิกซ้ายไม่ทำอะไร)

| อยากทำ | กดตรงนี้ |
|---|---|
| ดูกราฟและสถิติ | ชื่ออุปกรณ์ → **Dashboard...** |
| เปลี่ยนชื่ออุปกรณ์ | ชื่ออุปกรณ์ → **Rename device...** |
| ตั้งระดับเตือน | ชื่ออุปกรณ์ → **Red warning at or below** |
| ค้นหาอุปกรณ์ใหม่ | **Refresh devices** |
| เปลี่ยนภาษา (มีภาษาไทย) | **Settings** → **Language** |
| เปิดพร้อม Windows | **Settings** → **Automatically start with Windows** |
| ย้ายตำแหน่งบนแถบงาน | **Widget** → **Widget position** |
| อุปกรณ์ไม่ขึ้น | **Help** → **Request support for a device...** (สร้าง issue สาธารณะบน GitHub ของต้นทาง) |

## อัปเดต ย้อนเวอร์ชัน และถอนการติดตั้ง

**อัปเดต:** คลิกขวา → **Help** → **Check for updates...** หรือรันตัวติดตั้งรุ่นใหม่แล้วกด **Update**

> การอัปเดตในโปรแกรมและเมนู **Install another version...** ดาวน์โหลดจาก **ต้นทาง (ferloom)** ไม่ใช่จากคลังนี้

**ย้อนเวอร์ชัน:** คลิกขวา → **Help** → **Install another version...** เลือกรุ่น แล้วกด **Go back to ...**

**ถอนการติดตั้ง:** Windows **Settings** → **Apps** → **Installed apps** → BatteryHub → **Uninstall** ค่าที่ตั้งและประวัติแบตยังอยู่ ถ้าอยากลบด้วยให้ติ๊ก **Also remove my settings and battery history**

## โปรแกรมเก็บอะไรไว้ที่ไหน

| สิ่งที่เก็บ | ที่อยู่ |
|---|---|
| ตัวโปรแกรม | `%LOCALAPPDATA%\Programs\BatteryHub\Taskbar\` |
| ประวัติแบต 7 วัน | `%LOCALAPPDATA%\BatteryHub\Taskbar\History.bin` |
| ค่าที่ตั้ง | Registry `HKCU\Software\BatteryHub\Taskbar` |
| ทางลัด | Desktop และ Start Menu → BatteryHub |
| เปิดพร้อม Windows | Registry `HKCU\...\Run` ชื่อ `BatteryHub Taskbar` (ถ้าเลือกไว้) |

## ข้อควรรู้ด้านความปลอดภัย

- ตัวติดตั้ง **ไม่ได้เซ็นลายเซ็นดิจิทัล**
- ผู้ดูแลคลังนี้ตรวจแล้วว่าไฟล์ **ตรงกับที่ต้นทางปล่อย** (SHA-256) แต่ **ยังไม่ได้รันทดสอบหรือตรวจความปลอดภัยของโค้ด**
- ค่าตรวจสอบบอกได้แค่ว่าไฟล์ไม่ถูกเปลี่ยน ไม่ได้บอกว่าโปรแกรมปลอดภัย

## แก้ปัญหาและอุปกรณ์ที่รองรับ

ดูรายการอุปกรณ์ที่รองรับใน [README ต้นทาง](https://github.com/ferloom/Wireless-Device-Battery-Monitor#supported-devices) หรือแจ้งปัญหาที่ [Issues ของต้นทาง](https://github.com/ferloom/Wireless-Device-Battery-Monitor/issues)

## เครดิตและสัญญาอนุญาต

- พัฒนาโดย [ferloom](https://github.com/ferloom) (ต้นทางระบุว่ามี Claude AI ช่วย)
- เป็นการเขียนใหม่ด้วย Rust จาก **krisgfx9/Wireless-Device-Battery-Monitor** (C++) ไม่ใช่ fork และไม่ใช่ตัวต้นฉบับ แนวคิด หน้าตาแถบ และโปรโตคอลอุปกรณ์มาจากโปรเจกต์ต้นฉบับ ต้นทางแจ้งว่าตัวต้นฉบับเปิดบน GitHub ไม่ได้ตั้งแต่ 22 พ.ย. 2026
- สัญญาอนุญาต **GPL-3.0-or-later** ([ข้อความเต็ม](LICENSE))
- ซอร์สโค้ดของไฟล์ที่แจกคือ `BatteryHub-v1.8-source.zip` ใน release เดียวกัน (tag `v1.8`, commit `2139533809e7f71f6f0bd1563ffb76a86faaad24`)
