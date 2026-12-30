# YouTube Automation Studio — Blood v0.0.25 (ทดลอง / โครงร่าง)

ชุดทดลองพอร์ต YouTube Automation Studio เป็นภาษา **Blood** — **ยังคอมไพล์และรันไม่ได้ในตอนนี้** เป็นโครงร่าง/สเปกสำหรับพอร์ตต่อเท่านั้น

> **เครดิตต้นฉบับ:** โปรเจกต์นี้เป็นเวอร์ชันทดลองต่อยอดจากต้นฉบับ Python [UncleLabsBlacksmith/YouTube-Automation](https://github.com/UncleLabsBlacksmith/YouTube-Automation) โดย UncleLabsBlacksmith (ลุงวิศวกร) ขอบคุณต้นฉบับสำหรับไอเดียและโครงสร้างฟีเจอร์

> ⚠️ **สถานะตรง ๆ:** ซอร์สชุดนี้ใช้ `blood.toml` + ไฟล์ `.bl` และเขียนด้วย syntax แบบ Rust (`mod`, `use`, `impl`, `String`, `&str`) แต่ Blood compiler จริงต้องการ `package.blood` + ไฟล์ `.blood` และ syntax ของ Blood เอง ทดสอบกับ Blood 0.0.26 เมื่อ 30 ธันวาคม 2026 แล้ว `blood check` ปฏิเสธตั้งแต่บรรทัด `use ...` **ห้ามคาดหวังว่า clone ไปแล้วจะรันได้** ถ้าต้องการใช้งานจริงวันนี้ ใช้เวอร์ชัน Go หรือ Rust แทน

**สิ่งที่มีอยู่ในโค้ด (ระดับโครงร่าง)**

- โครงสร้างข้อมูล `Project`, `Scene`, `ProjectStatus` (`src/models.bl`)
- จัดเก็บโปรเจกต์ด้วย SQLite (`src/db.bl`) และ budget guard แบบ atomic ด้วย `BEGIN IMMEDIATE` (`src/budget.bl`)
- คิวงานโซเชียล youtube/facebook/tiktok พร้อม `dedup_key` กันงานซ้ำ (`src/queue.bl`)
- เรียก FFmpeg รวมซีนเป็น MP4 (`src/media.bl`)
- โครง REST API + หน้าเว็บ UI อย่างง่าย (`src/http_api.bl`, `assets/index.html`)
- โครงความปลอดภัย `TRUSTED_HOSTS`, `STUDIO_API_TOKEN`, `X-Studio: 1` guard (`src/security.bl`)
- สคริปต์สร้างไฟล์ทดสอบและ benchmark (`prep_fixtures.sh`, `run_bench.sh`)

**สิ่งที่ยังไม่มี / ต้องทำต่อ**

- แปลงแพ็กเกจเป็น `package.blood` + ไฟล์ `.blood` และเขียนซอร์สใหม่ด้วย syntax ของ Blood จริงทุกไฟล์
- ยังไม่ผูก OAuth2 / YouTube API จริง ไม่มี OpenRouter/ElevenLabs จริง
- Blood เองยังเป็น pre-alpha และ HTTP/TLS/Crypto ยังไม่ผ่าน audit — เมื่อพอร์ตเสร็จควรรันเฉพาะ loopback (`127.0.0.1`) เพื่อทดสอบในเครื่องเท่านั้น

## สารบัญ

1. [โครงสร้างโปรเจกต์](#1-โครงสร้างโปรเจกต์)
2. [ผลทดสอบจริง](#2-ผลทดสอบจริง)
3. [แนวทางพอร์ตต่อ](#3-แนวทางพอร์ตต่อ)
4. [ความปลอดภัย](#4-ความปลอดภัย)

## 1. โครงสร้างโปรเจกต์

| ไฟล์ | หน้าที่ (ตามโครงร่าง) |
|---|---|
| `blood.toml` | ตั้งค่าแพ็กเกจแบบเดิม (ไม่ใช่รูปแบบที่ Blood จริงใช้) |
| `src/main.bl` | จุดเริ่มโปรแกรม เปิด HTTP server ที่ `127.0.0.1:5077` |
| `src/models.bl` | โครงสร้างข้อมูล Project/Scene |
| `src/db.bl` | SQLite เก็บโปรเจกต์ |
| `src/budget.bl` | Budget guard กันใช้เครดิตเกิน |
| `src/queue.bl` | คิวงานโซเชียลพร้อม dedup |
| `src/media.bl` | เรียก FFmpeg รวมซีน |
| `src/http_api.bl` | REST API routes |
| `src/security.bl` | Trusted hosts / API token / CSRF guard |
| `assets/index.html` | หน้าเว็บ UI อย่างง่าย |

## 2. ผลทดสอบจริง

ทดสอบ 30 ธันวาคม 2026 กับ Blood compiler 0.0.26 จริง: **คอมไพล์ไม่ผ่าน** — compiler ต้องการ `package.blood` + ไฟล์ `.blood` และปฏิเสธ syntax แบบ Rust ตั้งแต่บรรทัด `use ...` ไม่มี binary ไม่มีเซิร์ฟเวอร์ที่รันได้จากชุดนี้

## 3. แนวทางพอร์ตต่อ

1. สร้าง `package.blood` ตามรูปแบบ Blood ปัจจุบัน เปลี่ยนนามสกุลไฟล์เป็น `.blood`
2. เขียนแต่ละโมดูลใหม่ด้วย syntax และ standard library ของ Blood จริง เริ่มจาก `models` → `db` → `http_api`
3. ทดสอบทีละโมดูลด้วย `blood check` / `blood test` ก่อนผูก FFmpeg และ API ภายนอก
4. ผูก OAuth2/YouTube เป็นขั้นตอนสุดท้าย และเฉพาะบน loopback จนกว่า TLS/Crypto จะผ่าน audit

## 4. ความปลอดภัย

- **ห้าม commit ไฟล์ลับ** ได้แก่ `.env`, `client_secret*.json`, token ใด ๆ (อยู่ใน `.gitignore` แล้ว)
- ชุดนี้ยังไม่ผูกบัญชี YouTube จริง ไม่ควรใส่ API key จริงลงในโค้ดหรือไฟล์ตั้งค่า
