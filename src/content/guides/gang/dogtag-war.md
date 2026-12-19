---
title: "Dogtag War 25vs25 & Team Marker"
description: "คู่มือสงครามแก๊ง Dogtag War 25vs25 ใน World 0: กติกาชิงป้ายชื่อ, Spot Enemy (3วิ/30วิ/CD 10น.), ระบบส่งตัว รพ. 3 แห่ง, Team Marker [M], Story Pause, Queue Pass 100 Slots และข้อจำกัด Active Slot"
category: "gang"
categoryName: "แก๊ง & ครอบครัว"
order: 4
icon: "⚔️"
iconImage: "/items/icons/transparent/hq_coin.png"
badge: "25VS25 WAR"
status: "ready"
updatedAt: "2026-12-19"
tool: "Dogtag & Team Marker [M]"
risk: "สงครามแก๊งเต็มรูปแบบ (World 0)"
---

<div class="relative overflow-hidden rounded-2xl border border-rose-500/40 bg-gradient-to-br from-[#1c0b0f]/90 via-[#120a0e]/95 to-[#0b0c12] p-6 sm:p-8 shadow-[0_0_40px_rgba(244,63,94,0.15)] my-6">
  <div class="space-y-3">
    <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-rose-500/15 border border-rose-400/30 text-rose-300 font-mono text-xs font-bold">
      <span>⚔️</span>
      <span>DOGTAG WAR · 25vs25 GANG WARFARE</span>
    </div>
    <h2 class="text-2xl sm:text-3xl font-display font-extrabold text-white tracking-wide">
      สงครามชิงป้ายชื่อ <span class="text-rose-400">Dogtag War 25vs25</span> (World 0)
    </h2>
    <p class="text-sm text-slate-300 leading-relaxed max-w-2xl">
      สมรภูมิปะทะระดับแก๊งใหญ่ในโลกหลัก (World 0) แย่งชิง Dogtag จากคู่ต่อสู้ พร้อมระบบสแกนตำแหน่ง Spot Enemy, ส่งตัวโรงพยาบาล 3 แห่ง, มาร์คจุดยุทธวิธี Team Marker และคิวพิเศษ Queue Pass 100 Slots
    </p>
  </div>
</div>

---

## 🎯 กติกาหลัก & ระบบชิงป้ายชื่อ (Core Mechanics)

| ระบบย่อย | รายละเอียดกติกา | ข้อควรระวัง |
| :--- | :--- | :--- |
| **รูปแบบการปะทะ** | **25 vs 25 คน** ใน **World 0** (โลกหลัก) | บันทึกสถิติ **Player Stats** รายบุคคลในหน้า [Headquarter](/guides/gang/headquarter) *(Patch 1.4.15)* |
| **การชิง Dogtag** | เมื่อคู่ต่อสู้สลบ กดปล้น **`[G]`** เพื่อเก็บ Dogtag | ถูกขโมยได้ **1 ครั้งต่อ 1 ชีวิต** · เมื่อถูกชุบชีวิตใหม่จะได้รับ Dogtag ชิ้นใหม่ทันที |
| **Spot Enemy** | **Blip สัญญาณสีเขียว** แสดงตำแหน่งทีมตรงข้าม | อัปเดตตำแหน่งทุก **3 วินาที** ต่อเนื่องนาน **30 วินาที** · คูลดาวน์ระดับทีม **10 นาที** |
| **Hospital Transport** | **Blip ฮอสีเขียว** ที่โรงพยาบาล **3 แห่ง** *(ในเมือง / ทะเลทราย / เมืองบน)* | รับสถานะใช้งาน **5 นาที** หลังหมอชุบในพื้นที่ รพ. *(ตัดทันทีเมื่อออกนอกอาคาร รพ., ส่งตัวสำเร็จ, สลบ หรือหมดเวลา)* |
| **Queue Pass** | **Queue Pass `[100 Slots]`** *(Patch 1.5.13)* | ช่องคิวพิเศษสำหรับผู้เล่นที่กำลังอยู่ในสตอรี่ Dogtag War ช่วยให้กลับเข้าเซิร์ฟได้เร็วขึ้นหากหลุด |

---

## 📍 ระบบ Team Marker (กด `[M]` มาร์คตำแหน่งยุทธวิธี)

ฟีเจอร์ช่วยสื่อสารตำแหน่งศัตรูหรือจุดรวมพลสำหรับทีมที่กำลังเล่นโหมด **Dogtag War** โดยเฉพาะ:

* **เงื่อนไขการใช้งาน:** ใช้งานได้ **เฉพาะโหมด Dogtag War** เท่านั้น
* **ปุ่มใช้งาน:** กด **`[M]`** เพื่อปักมาร์ค โดยระบบจะอ้างอิงจาก **ตำแหน่งกลางจอของผู้เล่น**
* **ระยะเวลาแสดงผล:** มาร์คแต่ละจุดอยู่ได้นาน **3 นาที** ก่อนที่ระบบจะลบออกอัตโนมัติ
* **จำนวนมาร์คสูงสุด:** ปักพร้อมกันได้สูงสุด **4 จุด** *(หากมาร์คจุดที่ 5 ระบบจะลบจุดที่ 1 ออกโดยอัตโนมัติ)*

---

## 🔒 ข้อจำกัดช่วงมีสตอรี่ & Story Pause

เพื่อความยุติธรรมและป้องกันการย้ายของหรือสลับตัวระหว่างสงคราม ระบบ Headquarter จะบังคับใช้ข้อจำกัดต่อไปนี้ตลอดช่วงที่มีสตอรี่ Dogtag War:

1. **ล็อก Active Slot ห้ามลงกิจกรรมอื่น (Patch 1.5.0):**
   * สมาชิกที่อยู่ในช่อง **Slot Active** ของแก๊งที่กำลังเล่น Dogtag War **ไม่สามารถเข้าเล่น `Moneybag`, `Box Breaker` และ `Store Robbery` ได้**
2. **ล็อกการสลับช่องสมาชิก (Patch 1.4.57):**
   * ไม่สามารถย้ายหรือสลับตำแหน่งช่องสมาชิก (Active / สำรอง) ระหว่างที่สตอรี่ยังดำเนินอยู่
3. **ห้ามเทรดรถหรือเช่ารถ (Patch 1.4.23):**
   * สมาชิกไม่สามารถทำการเทรดรถ (Car Trading) หรือเช่ารถ (Car Rental) ระหว่างมีสตอรี่ Dogtag War ได้ **ยกเว้นในช่วง `Story Pause` (พักสตอรี่)**

---

## 🔗 ลิงก์คู่มือที่เกี่ยวข้อง
* 👑 **[ระบบแก๊ง Headquarter & เหรียญ HQ Coin](/guides/gang/headquarter)** - จัดการ Slot Active, คลัง Supplies และปลอกแขน PROTECT
* 🏪 **[Store Robbery: งัดร้านค้า 5vs5](/guides/gang/store-robbery)** - ทัวร์นาเมนต์งัดร้าน 6 ร้าน (Active Slot ช่วง Dogtag War ห้ามเข้า)
* 📻 **[Radio: วิทยุสื่อสาร (กด O)](/guides/gang/radio)** - ระบบวอ Auto-Rejoin เมื่อฟื้น และไม่ติดท่ากดวอขณะต่อสู้
* 👥 **[ระบบ Party, Copy Outfit & EMP](/guides/gang/party-and-emp)** - อุปกรณ์ EMP และ Gang GPS

---
<!-- DISCORD_MEDIA_GALLERY -->
## ภาพประกอบ & คลิปตัวอย่าง (Official Reference)

### ภาพประกอบระบบ
<div class="grid grid-cols-1 sm:grid-cols-2 gap-4 my-4">
  <img src="/images/guides/dogtag-war/dogtag-war-01.webp" alt="dogtag-war" loading="lazy" decoding="async" class="rounded-xl border border-line w-full h-auto object-cover" />
  <img src="/images/guides/dogtag-war/dogtag-war-02.webp" alt="dogtag-war" loading="lazy" decoding="async" class="rounded-xl border border-line w-full h-auto object-cover" />
  <img src="/images/guides/dogtag-war/dogtag-war-03.webp" alt="dogtag-war" loading="lazy" decoding="async" class="rounded-xl border border-line w-full h-auto object-cover" />
  <img src="/images/guides/dogtag-war/dogtag-war-04.webp" alt="dogtag-war" loading="lazy" decoding="async" class="rounded-xl border border-line w-full h-auto object-cover" />
  <img src="/images/guides/team-marker/team-marker-01.webp" alt="team-marker" loading="lazy" decoding="async" class="rounded-xl border border-line w-full h-auto object-cover" />
</div>
