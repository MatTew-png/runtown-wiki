---
title: "Radio: วิทยุสื่อสาร (ระบบวอแก๊ง & สูตรคราฟต์)"
description: "คู่มือการใช้วิทยุสื่อสาร Radio ใน RUN TOWN: ปุ่มลัดกด O เปิดวอ, สูตรคราฟต์โต๊ะแก๊ง Success 100% (Steel Ingot x20, Crystal Ingot x10, Money $20,000), สิทธิ์การใช้งานเฉพาะหน่วยงานรัฐและสมาชิกแก๊งที่มีชื่อใน Headquarter"
category: "gang"
categoryName: "แก๊ง & ครอบครัว"
order: 3
icon: "📻"
iconImage: "/items/icons/transparent/radio.png"
badge: "GANG CRAFTING"
status: "ready"
updatedAt: "2026-12-19"
tool: "Radio (วิทยุสื่อสาร)"
risk: "ระบบสื่อสารเฉพาะกลุ่ม"
---

<div class="relative overflow-hidden rounded-2xl border border-cyan-500/40 bg-gradient-to-br from-[#091a1c]/90 via-[#0a1415]/95 to-[#0b1012] p-6 sm:p-8 shadow-[0_0_40px_rgba(6,182,212,0.15)] my-6">
  <div class="flex flex-col md:flex-row items-center gap-6">
    <div class="relative shrink-0">
      <div class="size-28 sm:size-32 rounded-2xl bg-cyan-500/10 border-2 border-cyan-400/50 p-2 flex items-center justify-center shadow-[0_0_25px_rgba(6,182,212,0.3)]">
        <img src="/items/icons/transparent/radio.png" alt="Radio" class="w-full h-full object-contain filter drop-shadow-[0_0_12px_rgba(6,182,212,0.6)]" decoding="async" />
      </div>
      <span class="absolute -bottom-2 -right-2 px-2.5 py-0.5 rounded-full text-[10px] font-mono font-bold bg-cyan-400 text-slate-950 border border-white/20">
        HOTKEY [O]
      </span>
    </div>
    <div class="space-y-2 text-center md:text-left">
      <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-cyan-500/15 border border-cyan-400/30 text-cyan-300 font-mono text-xs font-bold">
        <span>📻</span>
        <span>ระบบวิทยุสื่อสารความถี่สูง (TACTICAL RADIO SYSTEM)</span>
      </div>
      <h2 class="text-2xl sm:text-3xl font-display font-extrabold text-white tracking-wide">
        วิทยุสื่อสาร <span class="text-cyan-400">Radio</span> ช่องทางการติดต่อหน่วยงาน & แก๊ง
      </h2>
      <p class="text-sm text-slate-300 leading-relaxed max-w-2xl">
        อุปกรณ์สื่อสารระยะไกลเพื่อการประสานงานทางยุทธวิธี สงครามแก๊ง การปล้นร้านค้า และภารกิจหน่วยงานรัฐ จำกัดสิทธิ์การใช้งานเฉพาะกลุ่มบุคคลที่ได้รับอนุญาตเท่านั้น
      </p>
    </div>
  </div>
</div>

---

## 🔑 คุณสมบัติ & เงื่อนไขการใช้งาน (Access & Controls)

| หัวข้อ | รายละเอียด | คำอธิบายเพิ่มเติม |
| :--- | :--- | :--- |
| **ปุ่มลัดเปิดใช้งาน** | **กดปุ่ม `"O"` บนคีย์บอร์ด** | กดเพื่อเปิดหน้าต่างอินเทอร์เฟซวิทยุสื่อสาร ปรับระดับเสียง และเปลี่ยนคลื่นความถี่ |
| **ผู้มีสิทธิ์ใช้งาน** | **1. เจ้าหน้าที่หน่วยงานรัฐ**<br>**2. สมาชิกแก๊งใน [Run Headquarter](/guides/gang/headquarter)** | ผู้เล่นทั่วไปที่ไม่ได้สังกัดหน่วยงานหรือไม่มีชื่อในระบบแก๊ง จะไม่สามารถเปิดใช้งานวิทยุสื่อสารได้ |
| **สถานที่คราฟต์** | **หมวดหมู่แก๊ง (GANG Crafting Menu / โต๊ะแก๊ง)** | คราฟต์ได้ผ่านเมนูคราฟต์หมวดหมู่ GANG อัตราสำเร็จ **100%** |
| **ความถี่ทางยุทธวิธี** | **ระบบแบ่งช่องคลื่น + นับจำนวนคน** | แสดง **จำนวนสมาชิกที่อยู่ในคลื่นปัจจุบัน** แบบเรียลไทม์ *(Patch 1.4.1)* |
| **ออกวอ/เข้าวออัตโนมัติ** | **Auto-Leave on Death / Auto-Rejoin on Revive** | เมื่อตัวละครสลบระบบจะตัดออกจากวออัตโนมัติ และ**ดึงกลับเข้าคลื่นเดิมให้อัตโนมัติเมื่อถูกชุบชีวิต** *(Patch 1.4.1)* |
| **การตั้งค่าเสียง & เอฟเฟกต์** | **Radio Click Sound & Radio Effect UI** | เปิด/ปิดเสียงคลิกวอได้ที่ `Portal [F4] > Setting > Radio Click Sound` *(1.4.1)* และปรับ **Radio Effect** ได้โดยตรงบนหน้าจอวิทยุ *(1.4.32)* |
| **กติกาขณะโดนจับ/ต่อสู้** | **ห้ามพูดตอนโดนล็อคมือ / ไม่ขัดจังหวะคอมแบต** | ไม่สามารถกดพูดวอได้ขณะถูกล็อคกุญแจมือ *(1.4.4)* · แอนิเมชัน **สลับอาวุธมีความสำคัญเหนือท่ากดวอ** *(1.4.37)* และ **ไม่แสดงท่ากดวอขณะต่อสู้** *(1.4.58)* |

---

## 🛠️ แหล่งที่มาและสูตรการคราฟต์ (Crafting & Ingredients)

วิทยุสื่อสาร **Radio** จัดอยู่ในหมวดหมู่ไอเทม **GANG** ไม่สามารถหาซื้อได้ตามร้านสะดวกซื้อทั่วไป โดยมีสูตรและเงื่อนไขการผลิตจริงจากเซิร์ฟเวอร์ดังนี้:

### 📋 ตารางสูตรคราฟต์ Radio (โอกาสสำเร็จ 100%)

| ไอคอน | วัตถุดิบที่ต้องใช้ (Materials) | จำนวนที่ต้องการ | แหล่งวัตถุดิบ & การหามา |
| :---: | :--- | :---: | :--- |
| <img src="/items/icons/transparent/steel_ingot.png" width="42" height="42" class="object-contain inline-block rounded-lg bg-black/40 p-1 border border-line" alt="Steel Ingot" decoding="async" /> | **Steel Ingot (เหล็กกล้าแท่ง)** | **20 แท่ง** | ได้จาก [งานจี่เหล็ก (Smelting)](/guides/jobs/smelting) หรือรับซื้อจากตลาดผู้เล่น (~233–240 RD/แท่ง) |
| <img src="/items/icons/transparent/crystal_ingot.png" width="42" height="42" class="object-contain inline-block rounded-lg bg-black/40 p-1 border border-line" alt="Crystal Ingot" decoding="async" /> | **Crystal Ingot (คริสตัลแท่ง)** | **10 แท่ง** | ได้จาก [งานร่อนคริสตัล (Crystal)](/guides/jobs/crystal) นำ Raw Crystal มาหลอมแท่ง |
| <img src="/items/icons/transparent/money.png" width="42" height="42" class="object-contain inline-block rounded-lg bg-black/40 p-1 border border-line" alt="Money" decoding="async" /> | **Money (เงินสด)** | **$20,000 RD** | ค่าธรรมเนียมการประกอบที่โต๊ะคราฟต์แก๊ง |

* **หมวดหมู่การผลิต:** `GANG`
* **โอกาสสำเร็จ (Success Rate):** `100%` (การันตีติดแน่นอน ไม่มีความเสี่ยงแตกหัก)
* **Required Equipment:** ไม่มี (ไม่ต้องมีอุปกรณ์เสริม)
* **Optional Enhancer:** ไม่บังคับ (Optional)

---

### 📸 ภาพเมนูคราฟต์จริงจากในเกม (In-game Screenshot)

<div class="my-6 overflow-hidden rounded-2xl border border-cyan-500/40 bg-card/80 p-2 shadow-2xl backdrop-blur-md">
  <img 
    src="/images/crafting-radio.png" 
    alt="เมนูคราฟต์ Radio โต๊ะแก๊ง RUN TOWN FiveM" 
    class="w-full rounded-xl object-contain shadow-lg"
    loading="lazy" decoding="async" />
  <p class="mt-2 text-center font-mono text-xs text-textMuted">
    // ภาพถ่ายจริงจากเมนูคราฟต์ GANG: Radio · Success: 100% · Steel Ingot x20, Crystal Ingot x10, Money $20,000
  </p>
</div>

---

### 💰 การประเมินต้นทุนต่อ 1 เครื่อง (Cost & Material Breakdown)

| รายการวัตถุดิบ | ปริมาณ | ต้นทุนเฉลี่ย / แหล่งที่มา | รวมมูลค่าโดยประมาณ |
| :--- | :---: | :--- | :---: |
| **Steel Ingot** | 20 แท่ง | งานจี่เหล็ก (ใช้แร่ Iron Ore 40 ก้อน) หรือซื้อแท่งละ ~235 RD | $\approx 4,700 \text{ RD}$ |
| **Crystal Ingot** | 10 แท่ง | งานร่อนคริสตัล (ใช้ Raw Crystal 100 ชิ้น) หรือซื้อแท่งละ ~650–800 RD | $\approx 7,000\text{ – }8,000 \text{ RD}$ |
| **ค่าธรรมเนียมโต๊ะ (Money)** | - | เงินสดหักออกจากกระเป๋าตัวละคร | $20,000 \text{ RD}$ |
| **💵 รวมต้นทุนทั้งหมดต่อ 1 วอ** | - | **ต้นทุนรวมสุทธิ (Net Investment)** | **$\approx 31,700\text{ – }32,700 \text{ RD}$** |

> **ทิป:** **คำแนะนำสำหรับหัวหน้าแก๊ง:**
> หากต้องการคราฟต์วอแจกสมาชิกแก๊งครบทีม 5 คน สำหรับลงแข่ง **Store Robbery (5v5)**:
> * เตรียม **Steel Ingot:** 100 แท่ง
> * เตรียม **Crystal Ingot:** 50 แท่ง
> * เตรียม **เงินสด:** $100,000 RD
> เนื่องจากโอกาสติด **100%** จึงไม่ต้องเตรียมวัตถุดิบเผื่อของแตก สามารถคราฟต์ได้ตามจำนวนคนที่ต้องการใช้งานทันที!

> **หมายเหตุ:** **ระบบความปลอดภัยทางวิทยุ:**
> หากผู้เล่นถูกปลดออกจากรายชื่อแก๊งใน Headquarter หรือพ้นสภาพจากหน่วยงาน จะไม่สามารถกดปุ่ม **`O`** เพื่อส่งสัญญาณเสียงหรือเข้าฟังในคลื่นความถี่ได้อีกต่อไป

---

## 🎯 กลยุทธ์การใช้วิทยุในการแข่งขัน 5vs5 Store Robbery

ในการแข่งขัน [งัดร้านค้า Store Robbery 5vs5](/guides/gang/store-robbery) ซึ่งผู้เล่นจะถูกส่งเข้าสู่ **Isolated World**:

1. **ตั้งช่องวอล่วงหน้า:** ให้กัปตันทีมกำหนดคลื่นความถี่ที่แน่นอนตั้งแต่ช่วงรอ 5 นาทีหน้าร้าน
2. **การคอลสัญญาณสั้นและกระชับ:** บอกตำแหน่งมาร์กเกอร์สีแดงของศัตรู, ทิศทางเข้าประชิด, และสถานะเลือดของเพื่อนร่วมทีม
3. **การนับถอยหลังงัดร้าน:** เมื่อชนะการแข่งขัน ใช้เสียงวอนับเวลาถอยหลัง 5 นาทีในการใช้ **Breaching Kit** เจาะตู้เซฟทันที

---

## 🔗 ลิงก์คู่มือที่เกี่ยวข้อง
* 🏪 **[Store Robbery: งัดร้านค้า 5vs5](/guides/gang/store-robbery)** - สมรภูมิทัวร์นาเมนต์แย่งชิงร้านค้ามิติแยก
* 👑 **[ระบบแก๊ง Headquarter & เหรียญ HQ Coin](/guides/gang/headquarter)** - คู่มือการขึ้นทะเบียนแก๊งและระบบคลัง Supplies
* 🗺️ **[แผนที่จุดสำคัญ & จุดตรวจเมือง](/map)** - ค้นหาพิกัดพื้นที่เรเบลและร้านค้าบนแผนที่
* ⚙️ **[คู่มือแร่ & การจี่เหล็ก (Smelting)](/guides/jobs/smelting)** - แหล่งฟาร์ม Steel Ingot
* 💎 **[คู่มืองานร่อนคริสตัล (Crystal Panning)](/guides/jobs/crystal)** - แหล่งฟาร์ม Crystal Ingot
