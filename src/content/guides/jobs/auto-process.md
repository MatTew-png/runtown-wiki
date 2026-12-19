---
title: "🚛 เครื่องแปรรูปอัตโนมัติ (AUTO PROCESS & PACK)"
description: "คู่มือระบบ AUTO PROCESS & PACK สำหรับรถ Overland 300 KG: การติดตั้ง Hauler Kit (500,000 IC), ค่าซ่อม 2,500 IC/แต้ม, คิวงาน & จุด Pickup, ระบบ DROPBOX และ Steel Process Line"
category: "white_jobs"
categoryName: "งานขาว"
order: 11
icon: "🚛"
badge: "300 KG ENDGAME"
status: "ready"
tool: "รถ Overland (fm_overland 300 KG) + Hauler Kit"
risk: "สุจริต 100%"
vehicleTier: "300 กก. (Overland)"
itemWeight: "รองรับทั้ง Economy, Mining และ Steel"
updatedAt: "2026-12-19"
---

## 1. 📋 เงื่อนไข & ค่าใช้จ่ายเริ่มต้น (Requirements)

**AUTO PROCESS & PACK** (Thread #23 / Patch 1.4.31) คือระบบเครื่องจักรแปรรูปและแพ็คสินค้าแบบอัตโนมัติสำหรับสายฟาร์มระดับสูง ช่วยให้ไม่ต้องยืนกดโพรเสสทีละชิ้นเอง!

| หัวข้อ | รายละเอียดทางการ |
| :--- | :--- |
| **รถที่ใช้งานได้** | **Overland (`fm_overland`)** ความจุ **300 KG** เท่านั้น |
| **ชุดอัปเกรดที่ต้องติด** | **`Hauler Kit`** ติดตั้งได้ที่อู่ช่าง (หมวดหมู่ `Vehicle Upgrade`) ราคา **500,000 IC** |
| **ความคงทนของ Hauler Kit** | **100 แต้ม** — ส่งงานเข้าเครื่อง **1 ครั้ง ใช้ 1 แต้ม** |
| **ค่าซ่อม Hauler Kit** | **2,500 IC / 1 แต้ม** สามารถซ่อมที่ร้านแต่งรถได้ทุกเมื่อ |
| **ความปลอดภัยเมื่อรีเซิร์ฟ** | หากเซิร์ฟเวอร์รีสตาร์ท **ไอเทมที่อยู่ในเครื่องจะยังคงอยู่เหมือนเดิม** |
| **บัฟที่ทำงานร่วมกัน** | **`Foreman Whistle`** มีผลช่วย **ลดระยะเวลาการทำงานของเครื่อง** ได้! |

> [!TIP]
> **Steel Process Line (Patch 1.4.52):** ระบบได้เพิ่มจุดส่ง **Process Line สำหรับงาน Steel** โดยเฉพาะสำหรับรถที่มีความจุ **300 KG ขึ้นไป** (Overland) ช่วยให้สายหลอมเหล็กขนส่งและแปรรูปปริมาณมหาศาลได้สะดวกกว่าเดิม

---

## 2. ⚙️ วิธีใช้งานเครื่อง Auto Process & Pack (7 ขั้นตอน)

1. **นำวัตถุดิบใส่ท้ายรถ Overland** ให้เรียบร้อย
2. **ขับรถไปบริเวณเครื่องแปรรูปอัตโนมัติ:** สังเกต **Blip รูปเครื่องจักรสีเหลือง** บนแผนที่
   * เครื่องจะแบ่งประเภทงานชัดเจนระหว่าง **Economy** และ **Mining**
3. **กด `[E]`** เพื่อเปิดเมนูเครื่องจักร
4. **เลือกไอเทมต้นทางและจำนวน** ที่ต้องการส่งเข้าเครื่อง — ระบบจะแสดงไอเทมที่จะได้รับและระยะเวลาที่ต้องใช้
   * เครื่องประมวลผลได้ทีละ **1 งาน** และ **ต่อคิวรอได้อีก 1 งาน**
   * งานที่เสร็จแล้วแต่ยังไม่ได้ไปรับ สามารถ **ค้างไว้ได้สูงสุด 2 งาน**
5. **กด `Start machine`:** ของจะถูกดึงออกจากท้ายรถเข้าเครื่องทันที
   * ⚠️ เมื่อกดเริ่มแล้ว **ไม่สามารถยกเลิกหรือดึงของออกได้** จนกว่าจะเสร็จสิ้น
   * **ไม่จำเป็นต้องยืนเฝ้าในพื้นที่** ระหว่างที่เครื่องกำลังทำงาน สามารถขับรถไปฟาร์มรอบใหม่ได้เลย
6. **รอเครื่องดำเนินการจนเสร็จสิ้น:**
   * ⏰ เครื่องจะนับเวลาทำงาน **เฉพาะช่วงเวลาที่ผู้เล่นออนไลน์อยู่ในเซิร์ฟเวอร์เท่านั้น**
7. **รับสินค้าที่จุด Pickup:** ขับรถ Overland ไปยังจุดรับของ (**Blip รูปารถบรรทุกสีเหลือง**) เพื่อรับไอเทมที่แปรรูปเสร็จแล้วเข้าท้ายรถ

---

## 3. 📦 ระบบ DROPBOX (ให้เพื่อนช่วยขนของใส่ท้ายรถ Overland)

ฟีเจอร์เสริมสำหรับทีมฟาร์มที่ช่วยกันเก็บของลงรถคันใหญ่คันเดียวอย่างปลอดภัย โดยที่คนอื่น **ไม่สามารถขโมยของออกจากท้ายรถได้**:

1. จอดรถ Overland (ที่ติด `Hauler Kit` แล้ว) ให้สนิท และนั่งอยู่ตำแหน่งคนขับ
2. กดเปิดเมนู **`Car Control [=]`** ➔ เลือก **`DROPBOX`**
3. ระบบจะวางลังลงที่ด้านหลังรถ *(รถจะไม่สามารถขับเคลื่อนได้จนกว่าจะเก็บลัง)*
4. ผู้เล่นคนอื่นสามารถเดินมากด **`[E]` ที่ลัง** เพื่อลากของดิบใส่ท้ายรถได้ทันที
   * ผู้เล่นอื่นจะ **มองเห็นของในท้ายรถ แต่หยิบออกไม่ได้**
5. เจ้าของรถสามารถเปิดเมนู **`DROP LIST`** เพื่อตรวจสอบบันทึกได้ว่าใครใส่ไอเทมอะไรเข้ามาจำนวนเท่าไร
6. **วิธีเก็บลัง:** กด `DROPBOX` ซ้ำอีกครั้ง หรือเดินห่างจากรถเกิน **30 เมตร** ระบบจะเก็บลังให้โดยอัตโนมัติ

---
<!-- DISCORD_MEDIA_GALLERY -->
## ภาพประกอบ & คลิปตัวอย่าง (Official Reference)

### คลิปตัวอย่าง (Google Drive — กดเปิดดูได้ทันที ไม่หน่วงเว็บ)
- 🎬 **[23_2026-11-11_18-45-00.mp4](https://drive.google.com/file/d/165a59OMj0iVgcWTOVx_AWhWUr7BjbcIL/view)** (`19.42 MB`)

### ภาพประกอบระบบ
<div class="grid grid-cols-1 sm:grid-cols-2 gap-4 my-4">
  <img src="/images/guides/auto-process/auto-process-01.webp" alt="auto-process" loading="lazy" decoding="async" class="rounded-xl border border-line w-full h-auto object-cover" />
  <img src="/images/guides/auto-process/auto-process-02.webp" alt="auto-process" loading="lazy" decoding="async" class="rounded-xl border border-line w-full h-auto object-cover" />
  <img src="/images/guides/auto-process/auto-process-03.webp" alt="auto-process" loading="lazy" decoding="async" class="rounded-xl border border-line w-full h-auto object-cover" />
  <img src="/images/guides/auto-process/auto-process-04.webp" alt="auto-process" loading="lazy" decoding="async" class="rounded-xl border border-line w-full h-auto object-cover" />
</div>
