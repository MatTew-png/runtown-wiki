---
title: "ระบบแหกคุก & Lockpick (Jailbreak, C4 Bomb & GPS Cutoff)"
description: "คู่มือระบบแหกคุกใน RUN TOWN: หลบหนีประตูเสา 1/3/5/7/9 (มินิเกม 4 Stage เปิด 8 วิ), ผู้ช่วยภายนอกใช้ C4 Bomb (CD 10 วิ), ระบบติดตาม GPS ทุก 5 วิ + GPS Cutoff และมินิเกม Lockpick สะเดาะกุญแจมือ"
category: "gang"
categoryName: "แก๊ง & ครอบครัว"
order: 5
icon: "🔓"
badge: "PRISON BREAK"
status: "ready"
updatedAt: "2026-12-19"
tool: "C4 Bomb / GPS Cutoff / Lockpick"
risk: "แจ้งเตือนตำรวจ + ติดตาม GPS ทุก 5 วิ"
---

<div class="relative overflow-hidden rounded-2xl border border-amber-500/40 bg-gradient-to-br from-[#1c1409]/90 via-[#120e0a]/95 to-[#0b0c12] p-6 sm:p-8 shadow-[0_0_40px_rgba(245,158,11,0.15)] my-6">
  <div class="space-y-3">
    <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-amber-500/15 border border-amber-400/30 text-amber-300 font-mono text-xs font-bold">
      <span>🔓</span>
      <span>JAILBREAK & LOCKPICK OPERATIONS</span>
    </div>
    <h2 class="text-2xl sm:text-3xl font-display font-extrabold text-white tracking-wide">
      ปฏิบัติการ <span class="text-amber-400">แหกคุก</span> & สะเดาะกุญแจมือ <span class="text-rose-400">Lockpick</span>
    </h2>
    <p class="text-sm text-slate-300 leading-relaxed max-w-2xl">
      คู่มือการหลบหนีจากเรือนจำทั้งแบบลุยเดี่ยวผ่านมินิเกม 4 Stage ที่ประตูเสา 1/3/5/7/9 และการประสานงานกับเพื่อนภายนอกด้วย C4 Bomb, GPS Cutoff รวมถึงขั้นตอนใช้ Lockpick ปลดกุญแจมือ
    </p>
  </div>
</div>

---

## 🚨 เงื่อนไขการแจ้งเตือน & ระบบ GPS หลบหนี

* **แจ้งเตือนตำรวจทันที:** เมื่อผู้ต้องขังหลบหนีออกจากพื้นที่คุกใหญ่ ระบบจะส่งสัญญาณแจ้งเตือนไปยังหน่วยงานตำรวจทันที
* **อัปเดตพิกัดทุก 5 วินาที:** จุดแสดงตำแหน่ง GPS ของผู้หลบหนีจะถูกอัปเดตให้ตำรวจเห็นทุกๆ **5 วินาที**
* **การตัดสัญญาณด้วย `GPS Cutoff`:** สามารถกดใช้ไอเทม **GPS Cutoff** เพื่อตัดสัญญาณติดตาม GPS ได้ *(หมายเหตุ: แม้จะตัด GPS แล้ว **เวลาคุกยังคงนับต่อตามปกติ**)*

---

## 🏃 วิธีที่ 1: ผู้ต้องขังหลบหนีด้วยตัวเอง (ประตูเสา 1, 3, 5, 7, 9)

ผู้ต้องขังสามารถเปิดประตูหนีออกจากด้านในได้เองที่ **ประตูเสาหมายเลข 1, 3, 5, 7, และ 9**:

1. เดินเข้าไปด้านในบริเวณประตูเสาที่กำหนด จะพบ **หน้าจอควบคุม** ติดอยู่กับบานประตู
2. กด **`[E]`** เพื่อเริ่มเล่นมินิเกมให้ผ่านครบ **4 Stage** ภายในเวลาที่กำหนด:

| Stage | ชื่อมินิเกม | วิธีควบคุม |
| :---: | :--- | :--- |
| **1** | **Hit the target** | กด **`[Spacebar]`** ให้ตรงช่วงพื้นที่สีที่กำหนดบนหลอด |
| **2** | **Enter the sequence** | กดปุ่มคีย์บอร์ดให้ถูกต้องตามลำดับที่แสดงบนหน้าจอ |
| **3** | **Pipe connector** | กด **`[W][A][S][D]`** เพื่อเลื่อนช่อง และกด **`[Spacebar]`** เพื่อหมุนท่อให้เชื่อมต่อกัน |
| **4** | **Find the lock point** | กด **`[A]` / `[D]`** หมุนหาจุดที่ขึ้นแสงสว่าง แล้วกด **`[Spacebar]`** เพื่อยืนยัน |

> [!WARNING]
> * ระหว่างเล่นมินิเกมจะมีโอกาสเกิด **เหตุการณ์ก่อกวน** ขึ้นมา ต้องรีบกดปุ่มตามที่ขึ้นบนหน้าจอให้ทัน
> * เมื่อผ่านครบทั้ง 4 Stage ประตูจะถูกปลดล็อกชั่วคราวเพียง **8 วินาที** เท่านั้น ต้องรีบวิ่งออกทันที

---

## 💣 วิธีที่ 2: ผู้ช่วยเหลือจากภายนอก (C4 Bomb)

สมาชิกแก๊งหรือเพื่อนร่วมทีมภายนอกสามารถบุกมาระเบิดประตูช่วยผู้ต้องขังได้ด้วยไอเทม **C4 Bomb**:

1. นำไอเทม **`C4 Bomb`** ไปยืนที่บานประตูเป้าหมาย
2. **คลิกซ้าย** เพื่อติดตั้งระเบิดเข้ากับประตู
3. **เลือกสีของสายไฟ** ให้ตรงตามลำดับ/สีที่แสดงบนหน้าจอ
4. กด **สวิตช์สีแดง** เพื่อให้ระเบิดทำงาน
5. หลังระเบิดทำงาน **ประตูจะปลดล็อกและเปิดค้างไว้ 8 วินาที** จากนั้นจะล็อกกลับอัตโนมัติ *(สามารถวางระเบิดประตูเดิมซ้ำได้อีกครั้งหลังผ่านไป **10 วินาที**)*

---

## 🔐 ระบบ Lockpick (สะเดาะกุญแจมือ)

ใช้สำหรับช่วยเพื่อนร่วมทีมที่ถูกตำรวจล็อคกุญแจมืออยู่กลางเหตุการณ์:

1. กดใช้งานไอเทม **`Lockpick`** กับผู้เล่นที่ถูกล็อคมืออยู่
2. **ผู้ที่ถูกล็อคมือต้องกดตอบรับ** เพื่อเริ่มกระบวนการปลดล็อค
3. เข้าสู่มินิเกมสะเดาะกุญแจมือ:
   * **คลิกซ้าย 1 ครั้ง** แล้วค่อยๆ **ขยับเมาส์ไปทางซ้ายหรือขวา** จนกว่าสัญลักษณ์วงกลมจะเปลี่ยนเป็น **สีเขียว**
   * เมื่อวงกลมเป็นสีเขียว ให้ **คลิกซ้ายค้าง** จนหลอดเต็มเพื่อปลดล็อคกุญแจมือสำเร็จ

---

## 🔗 ลิงก์คู่มือที่เกี่ยวข้อง
* ⚙️ **[วัตถุดิบ & สูตรคราฟต์ไอเทมยุทธวิธี](/guides/crafting/materials)** - รายการคราฟต์ C4 Bomb, GPS Cutoff และ Lockpick
* 👥 **[ระบบ Party, Copy Outfit & EMP](/guides/gang/party-and-emp)** - การใช้ EMP สกัดรถและ Gang GPS
* 👑 **[ระบบแก๊ง Headquarter & เหรียญ HQ Coin](/guides/gang/headquarter)** - สิทธิ์และระบบแก๊งทางการ

---
<!-- DISCORD_MEDIA_GALLERY -->
## ภาพประกอบ & คลิปตัวอย่าง (Official Reference)

### คลิปตัวอย่าง (Google Drive — กดเปิดดูได้ทันที ไม่หน่วงเว็บ)
- 🎬 **[10_bomb.mp4](https://drive.google.com/file/d/1_g35Hx_IH77dYX2KEfmEH0cIheQ20zsu/view)** (`2.9 MB`)
- 🎬 **[09_lockpick.mp4](https://drive.google.com/file/d/15kaVMFy342cZn9nR32aafnQ_Tg56xtO8/view)** (`1.74 MB`)

### ภาพประกอบระบบ
<div class="grid grid-cols-1 sm:grid-cols-2 gap-4 my-4">
  <img src="/images/guides/jailbreak/jailbreak-01.webp" alt="jailbreak" loading="lazy" decoding="async" class="rounded-xl border border-line w-full h-auto object-cover" />
  <img src="/images/guides/jailbreak/jailbreak-02.webp" alt="jailbreak" loading="lazy" decoding="async" class="rounded-xl border border-line w-full h-auto object-cover" />
  <img src="/images/guides/jailbreak/jailbreak-03.webp" alt="jailbreak" loading="lazy" decoding="async" class="rounded-xl border border-line w-full h-auto object-cover" />
  <img src="/images/guides/jailbreak/jailbreak-04.webp" alt="jailbreak" loading="lazy" decoding="async" class="rounded-xl border border-line w-full h-auto object-cover" />
  <img src="/images/guides/jailbreak/jailbreak-05.webp" alt="jailbreak" loading="lazy" decoding="async" class="rounded-xl border border-line w-full h-auto object-cover" />
  <img src="/images/guides/lockpick/lockpick-01.webp" alt="lockpick" loading="lazy" decoding="async" class="rounded-xl border border-line w-full h-auto object-cover" />
</div>
