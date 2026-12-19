---
title: "Headquarter: ระบบแก๊งและครอบครัว"
description: "คู่มือระบบ Headquarter แก๊ง ครอบครัว และ MC: สูตรคราฟต์ HQ Coin, โครงสร้าง LV.1–LV.4 และแก๊ง MC, คลัง Supplies + Log Filter, ตู้แดง Warden, ปลอกแขน PROTECT และกฎ Dogtag War"
category: "gang"
categoryName: "แก๊ง & ครอบครัว"
order: 1
icon: "👑"
iconImage: "/items/icons/transparent/hq_coin.png"
badge: "UPDATED 1.5"
status: "ready"
updatedAt: "2026-12-19"
tool: "เหรียญ HQ Coin (+500 EXP.)"
risk: "ระบบแก๊งทางการ"
---

<div class="relative overflow-hidden rounded-2xl border border-amber-500/40 bg-gradient-to-br from-[#1c1809]/90 via-[#0f120e]/95 to-[#0b120c] p-6 sm:p-8 shadow-[0_0_40px_rgba(245,158,11,0.15)] my-6">
  <div class="flex flex-col md:flex-row items-center gap-6">
    <div class="relative shrink-0">
      <div class="size-28 sm:size-32 rounded-2xl bg-amber-500/10 border-2 border-amber-400/50 p-2 flex items-center justify-center shadow-[0_0_25px_rgba(245,158,11,0.3)]">
        <img src="/items/icons/transparent/hq_coin.png" alt="Headquarter Coin" class="w-full h-full object-contain filter drop-shadow-[0_0_12px_rgba(245,158,11,0.6)]" decoding="async" />
      </div>
      <span class="absolute -bottom-2 -right-2 px-2.5 py-0.5 rounded-full text-[10px] font-mono font-bold bg-amber-400 text-slate-950 border border-white/20">
        +500 EXP
      </span>
    </div>
    <div class="space-y-2 text-center md:text-left">
      <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-amber-500/15 border border-amber-400/30 text-amber-300 font-mono text-xs font-bold">
        <span>👑</span>
        <span>ระบบแก๊งและครอบครัว (RUN TOWN HEADQUARTER)</span>
      </div>
      <h2 class="text-2xl sm:text-3xl font-display font-extrabold text-white tracking-wide">
        เหรียญ <span class="text-amber-400">HQ Coin</span> & การขยายอำนาจองค์กร
      </h2>
      <p class="text-sm text-slate-300 leading-relaxed max-w-2xl">
        ระบบบริหารแก๊งและครอบครัวเต็มรูปแบบ รองรับสมาชิกสูงสุด 30 คน (จริง 25 + สำรอง 5) พร้อมคลังไอเทมกลาง Supplies ปลอดภัยในตู้เซฟเรเบล และบัตรประจำตัว Dogtag ประจำแก๊ง
      </p>
    </div>
  </div>
</div>

---

## <img src="/items/icons/transparent/hq_coin.png" width="28" height="28" class="inline-block object-contain mr-1.5 align-middle" alt="HQ Coin" decoding="async" /> สูตรคราฟต์เหรียญ HQ Coin ในโรงงาน (100% Success)

การคราฟต์เหรียญ **HQ Coin** สามารถดำเนินการได้ที่โต๊ะคราฟต์แก๊ง โดยมีอัตราความสำเร็จ **100%**:

<div class="my-6 rounded-2xl overflow-hidden border border-line bg-card">
  <img src="/items/hq_coin_crafting.png" alt="HQ Coin Crafting Recipe In-game" class="w-full object-cover" decoding="async" />
</div>

### 📋 วัตถุดิบต่อการคราฟต์ 1 เหรียญ:
| ไอคอน | วัตถุดิบ (Material) | จำนวนที่ใช้ต่อ 1 เหรียญ | คุณสมบัติ & แหล่งที่มา |
| :---: | :--- | :---: | :--- |
| <img src="/items/icons/transparent/cut_diamond.png" width="40" height="40" class="object-contain inline-block" alt="Cut Diamond" decoding="async" /> | **Cut Diamond (เพชรเจียรไน)** | **3 ชิ้น** | เพชรเจียรไนผ่านการแปรรูปจากแร่ดิบ |
| <img src="/items/icons/transparent/gold_ingot.png" width="40" height="40" class="object-contain inline-block" alt="Gold Ingot" decoding="async" /> | **Gold Ingot (ทองคำแท่ง)** | **10 ชิ้น** | ทองคำแท่งหลอมบริสุทธิ์จากโรงหลอม |
| <img src="/items/icons/transparent/steel_ingot.png" width="40" height="40" class="object-contain inline-block" alt="Steel Ingot" decoding="async" /> | **Steel Ingot (เหล็กกล้าแท่ง)** | **20 ชิ้น** | เหล็กกล้าหลอมสำหรับงานช่าง |
| <img src="/items/icons/transparent/crystal_ingot.png" width="40" height="40" class="object-contain inline-block" alt="Crystal Ingot" decoding="async" /> | **Crystal Ingot (คริสตัลแท่ง)** | **5 ชิ้น** | คริสตัลแท่งเกรดบริสุทธิ์สูง |
| <img src="/items/icons/transparent/black_money.png" width="40" height="40" class="object-contain inline-block" alt="Black Money" decoding="async" /> | **Black Money (เงินแดง)** | **10,000 บาท** | เงินนอกกฎหมายที่ได้จากกิจกรรมใต้ดิน/งานดำ |

---

## <img src="/items/icons/transparent/hq_coin.png" width="28" height="28" class="inline-block object-contain mr-1.5 align-middle" alt="HQ Coin" decoding="async" /> ตารางโครงสร้างเลเวลและจำนวนเหรียญที่ต้องใช้

การเปิด Slot สมาชิกและอัพเกรดระดับเลเวลของแก๊งแบ่งออกเป็น 4 ระดับ โดยมีเงื่อนไขดังนี้:

| ระดับเลเวล (Level) | จำนวนสมาชิกสูงสุด (Slots) | EXP ที่ต้องใช้ | ค่าเปิด Slot | รวมเหรียญระดับนี้ | สะสมจนถึงระดับนี้ |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **Level 1** | **10 คน** (Slot 1–10) | เริ่มต้นแก๊ง | 10 เหรียญ | **10 เหรียญ** | 10 เหรียญ |
| **Level 2** | **15 คน** (Slot 11–15) | 2,500 Exp (5 เหรียญ) | 5 เหรียญ | **10 เหรียญ** | 20 เหรียญ |
| **Level 3** | **20 คน** (Slot 16–20) | 2,500 Exp (5 เหรียญ) | 5 เหรียญ | **10 เหรียญ** | 30 เหรียญ |
| **Level 4 (MAX)** | **25 คน + 5 สำรอง** (Slot 21–25) | 5,000 Exp (10 เหรียญ) | 5 เหรียญ | **15 เหรียญ** | **45 เหรียญ** |

> 📌 **หมายเหตุสำคัญ:** 
> * 1 เหรียญ HQ Coin ให้ค่าประสบการณ์ **+500 EXP**
> * การเปิด Slot ในแต่ละระดับต้องติดต่อกับ **สภาเมือง** เพื่อให้ทางสภาเป็นผู้ดำเนินการเปิด Slot ให้ในระบบ

### 🏍️ แก๊งประเภทใหม่: MC (Motorcycle Club — Patch 1.4.57 / 1.5.2)

นอกเหนือจากแก๊ง/ครอบครัวมาตรฐาน เซิร์ฟเวอร์ได้เพิ่มแก๊งประเภท **MC** สำหรับกลุ่มขนาดกะทัดรัด โดยมีโครงสร้างดังนี้:

| ระดับเลเวล (MC) | จำนวนสมาชิกสูงสุด | สิทธิพิเศษ & กิจกรรม |
| :--- | :--- | :--- |
| **MC LV.1** | **10 คน** | สิทธิ์ระบบ Headquarter, Supplies และ Radio เต็มรูปแบบ |
| **MC LV.2** | **10 คน + สำรอง 3 คน** | เข้าร่วมกิจกรรม **Airdrop ประเภท Family** ได้ *(Patch 1.5.2)* |

---

## <img src="/items/icons/transparent/hq_coin.png" width="28" height="28" class="inline-block object-contain mr-1.5 align-middle" alt="HQ Coin" decoding="async" /> ตารางสรุปวัตถุดิบทั้งหมดเพื่ออัพจนเต็ม Max Level (45 เหรียญ)

| ไอคอน | รายการวัตถุดิบ | ต่อ 1 เหรียญ | LV.1 (10 เหรียญ) | LV.2 (10 เหรียญ) | LV.3 (10 เหรียญ) | LV.4 (15 เหรียญ) | **ยอดรวมทั้งหมด (ตัน Max)** |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| <img src="/items/icons/transparent/cut_diamond.png" width="36" height="36" class="object-contain inline-block" alt="Cut Diamond" decoding="async" /> | **Cut Diamond (เพชรเจียรไน)** | 3 | 30 | 30 | 30 | 45 | **135 ชิ้น** |
| <img src="/items/icons/transparent/gold_ingot.png" width="36" height="36" class="object-contain inline-block" alt="Gold Ingot" decoding="async" /> | **Gold Ingot (ทองคำแท่ง)** | 10 | 100 | 100 | 100 | 150 | **450 ชิ้น** |
| <img src="/items/icons/transparent/steel_ingot.png" width="36" height="36" class="object-contain inline-block" alt="Steel Ingot" decoding="async" /> | **Steel Ingot (เหล็กกล้าแท่ง)** | 20 | 200 | 200 | 200 | 300 | **900 ชิ้น** |
| <img src="/items/icons/transparent/crystal_ingot.png" width="36" height="36" class="object-contain inline-block" alt="Crystal Ingot" decoding="async" /> | **Crystal Ingot (คริสตัลแท่ง)** | 5 | 50 | 50 | 50 | 75 | **225 ชิ้น** |
| <img src="/items/icons/transparent/black_money.png" width="36" height="36" class="object-contain inline-block" alt="Black Money" decoding="async" /> | **Black Money (เงินแดง)** | 10,000 | 100,000 | 100,000 | 100,000 | 150,000 | **450,000 บาท** |

---

## ⚙️ คู่มือการใช้งานระบบ Headquarter (In-Game Handbook)

### 1. 🔑 การเปิดเมนู & การบริหารสมาชิก
* **ปุ่มคีย์ลัด:** กดปุ่ม **`F10`** เพื่อเปิดหน้าต่าง Headquarter หรือเปิดผ่าน **`Portal (F4) > Headquarter`**
* **การเชิญสมาชิกใหม่:** หัวหน้าแก๊งสามารถเพิ่มสมาชิกเข้าแก๊งได้โดยไปที่แท็บ **Member** ➔ กดเลือก **Add Member** แล้วระบุชื่อ/ID ผู้เล่นที่ต้องการรับเข้า
* **การสลับช่องสมาชิก & ล็อกช่วงสตอรี่ (Patch 1.4.57):** สามารถสลับตำแหน่งช่องสมาชิก (Active / สำรอง) ได้ในระบบ แต่ **ระบบจะล็อกการย้ายช่องระหว่างที่แก๊งกำลังเล่นสตอรี่อยู่**
* **สิทธิ์การออกจากแก๊ง (Patch 1.4.10):** การกดนำสมาชิกออก/ออกจากแก๊งสามารถดำเนินการได้โดยตำแหน่ง **Leader และ Deputy** เท่านั้น
* **ความเป็นส่วนตัว & Gang Background (Patch 1.4.1 / 1.4.3):**
  * ระบบ **ซ่อนสถานะ Online / Offline** สำหรับผู้เล่นภายนอกที่เปิดดูรายชื่อแก๊งที่ตนเองไม่ได้เป็นสมาชิก
  * รองรับฟังก์ชัน **Gang Background** แสดงสีประจำแก๊งบนหน้าข้อมูล **All Gang**
* **ป้ายชื่อ Dogtag & Player Stats (Patch 1.4.15):** เมื่อผู้เล่นได้รับการเพิ่มชื่อเข้าสู่แก๊งอย่างเป็นทางการ ระบบจะมอบไอเทม **Dogtag** เข้าสู่กระเป๋าอัตโนมัติ พร้อมบันทึก **Player Stats** สำหรับติดตามสถิติในโหมด [Dogtag War](/guides/gang/dogtag-war)

### 2. 🏛️ จุดขึ้นแก๊ง, การเปิด Slot & สถานะ Gang Protect
* **จุดลงทะเบียนแก๊ง:** สมาชิกแก๊งต้องเดินทางไปขึ้นแก๊งอย่างเป็นทางการกับ **Warden**
* **การเปิด Slot สมาชิก:** หลังจากส่งเหรียญหรือเตรียมวัตถุดิบพร้อมแล้ว ให้ติดต่อกับทาง **สภาเมือง** เพื่อให้เจ้าหน้าที่สภาดำเนินการอนุมัติและเปิด Slot สมาชิกในระบบเซิร์ฟเวอร์
* **Gang Protect & ปลอกแขน PROTECT (Patch 1.4.22 / 1.5.4):**
  * Warden สามารถตั้งระยะเวลา **Gang Protect** บนแท็บเล็ตได้ **96 ชั่วโมง** หรือ **120 ชั่วโมง**
  * สมาชิกแก๊งที่อยู่ในสถานะ Protect จะได้รับ **ปลอกแขน `PROTECT`** สวมใส่ให้อัตโนมัติ (สามารถกดถอดออกเองได้ และจะหายไปเองเมื่อหมดระยะเวลา Protect)

### 3. 🎖️ การอัพเกรดเลเวล & การรับสวัสดิการ (Reward)
* **การส่งเหรียญ:** นำเหรียญ **HQ Coin** ส่งเข้าระบบเพื่อสะสม EXP (เหรียญละ +500 EXP)
* **กล่องสวัสดิการ (Reward):** เมื่อระดับเลเวลของแก๊งอัพเกรดสำเร็จ จะสามารถกดรับไอเทมสวัสดิการประจำเลเวลได้ที่หน้าต่าง **Reward**
* **การจัดส่งของรางวัล:** ไอเทมสวัสดิการที่กดรับทั้งหมดจะถูกส่งตรงเข้าสู่ **Supplies (คลังไอเทมแก๊ง)** โดยอัตโนมัติ

### 4. 🛡️ การใช้งาน Supplies (คลังไอเทมแก๊ง) & ระบบ Log Filter
* **การเปิดดูคลัง:** เข้าผ่านคีย์ลัด **`F10 > Supplies`**
* **จุดฝาก-ถอนไอเทม:**
  > ⚠️ **สามารถฝาก-ถอนไอเทมได้เฉพาะที่ "ตู้เซฟเรเบล (ล็อกเกอร์แก๊ง)" หรือ "ตู้แดงของหน่วยงาน Warden" เท่านั้น** *(Patch 1.5.4 เพิ่มการฝาก-ถอน Supplies ที่ตู้แดง Warden ได้แล้ว)*
* **รองรับเงินสด & เงินแดง (Patch 1.4.1):** คลัง Supplies สามารถฝาก-เก็บ **Money (เงินเขียว)** และ **Dirty Money (เงินแดง)** ได้
* **รายการไอเทมที่อนุญาต (Whitelist):** ชนิดของไอเทมที่นำเข้าคลังได้ถูกกำหนดจากระบบกลางของเซิร์ฟเวอร์ และหัวหน้าแก๊งสามารถกำหนดสิทธิ์เบิก/ฝากตามยศในแท็บ **Rules**
* **ระบบกรองประวัติ Log Filter (Patch 1.5.11):** แท็บ **Log** รองรับการค้นหาและกรองย้อนหลังตาม **วันที่, ชื่อไอเทม, และชื่อสมาชิก** พร้อม **สรุปยอดเข้า-ออกสุทธิ** ของแต่ละไอเทมอย่างชัดเจน

### 5. ⚔️ สิทธิพิเศษ & ข้อจำกัดช่วง Dogtag War
เมื่อผู้เล่นได้รับการขึ้นทะเบียนอยู่ในระบบ Headquarter อย่างเป็นทางการ จะได้รับสิทธิ์เข้าร่วมกิจกรรมหลักของแก๊ง:
* 🏪 **[Store Robbery (งัดร้านค้า 5vs5)](/guides/gang/store-robbery):** ทัวร์นาเมนต์ชิงสิทธิ์งัดร้านค้าสูงสุด 6 ร้านในมิติแยก
* ⚔️ **[Dogtag War 25vs25](/guides/gang/dogtag-war):** สงครามชิงป้ายชื่อระดับแก๊งใน World 0
  * **ข้อจำกัดระหว่างมีสตอรี่ Dogtag War:** ช่อง **Slot Active** ของแก๊งที่กำลังเล่น Dogtag War **ห้ามเข้าเล่น Moneybag / Box Breaker / Store Robbery** *(Patch 1.5.0)* และ **ห้ามเทรดรถหรือเช่ารถ** ตลอดช่วงสตอรี่ *(ยกเว้นระหว่าง Story Pause — Patch 1.4.23)*
* 📻 **[Radio (วิทยุสื่อสาร - กด O)](/guides/gang/radio):** ปลดล็อคระบบวอสื่อสารทางยุทธวิธี คราฟต์ได้ที่โต๊ะแก๊ง

---

## 🔗 ลิงก์คู่มือแก๊งที่เกี่ยวข้อง
* 🏪 **[Store Robbery: งัดร้านค้า 5vs5](/guides/gang/store-robbery)** - กฎการแข่งขัน Tournament, วง Playzone, สูตรคราฟต์ Breaching Kit และของรางวัล
* ⚔️ **[Dogtag War 25vs25 & Team Marker](/guides/gang/dogtag-war)** - กติกาชิงป้ายชื่อ, Spot Enemy, ส่งตัว รพ. 3 แห่ง และ Queue Pass
* 🔓 **[ระบบแหกคุก & Lockpick](/guides/gang/jailbreak-and-lockpick)** - เสา 1/3/5/7/9, ระเบิด C4 Bomb, GPS Cutoff และสะเดาะกุญแจมือ
* 👥 **[ระบบ Party, Copy Outfit & EMP](/guides/gang/party-and-emp)** - การตั้งปาร์ตี้, กติกาลงงัดร้าน, วาง EMP และ Gang GPS
* 📻 **[Radio: วิทยุสื่อสารแก๊ง & หน่วยงาน](/guides/gang/radio)** - สิทธิ์การใช้วอ กด O และสูตรคราฟต์
* ⚔️ **[คลังพิมพ์เขียว & อาวุธคราฟต์](/guides/crafting/weapons)** - อาวุธ Lv.1 & Lv.2 สำหรับไฟต์แก๊ง

