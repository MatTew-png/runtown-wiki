---
title: "Store Robbery: งัดร้านค้า (5vs5 GvG Tournament)"
description: "คู่มือสงครามงัดร้านค้า 5vs5 รูปแบบทัวร์นาเมนต์: เปิดสูงสุด 6 ร้าน (12:00-03:00), วง Playzone (-30 HP/วิ), รองรับระบบ Party สูงสุด 7 คน/แก๊ง/ร้าน, สูตร Breaching Kit และของรางวัล Painkiller / AED / Cement / Diamond Ingot"
category: "gang"
categoryName: "แก๊ง & ครอบครัว"
order: 2
icon: "🏪"
iconImage: "/items/icons/transparent/breaching_kit.png"
badge: "GVG TOURNAMENT"
status: "ready"
updatedAt: "2026-12-19"
tool: "Breaching Kit (ชุดอุปกรณ์งัดแงะ)"
risk: "สงครามแยก World (5vs5)"
---

<div class="relative overflow-hidden rounded-2xl border border-rose-500/40 bg-gradient-to-br from-[#1c0b0f]/90 via-[#120a0e]/95 to-[#0b0c12] p-6 sm:p-8 shadow-[0_0_40px_rgba(244,63,94,0.15)] my-6">
  <div class="flex flex-col md:flex-row items-center gap-6">
    <div class="relative shrink-0">
      <div class="size-28 sm:size-32 rounded-2xl bg-rose-500/10 border-2 border-rose-400/50 p-2 flex items-center justify-center shadow-[0_0_25px_rgba(244,63,94,0.3)]">
        <img src="/items/icons/transparent/breaching_kit.png" alt="Breaching Kit" class="w-full h-full object-contain filter drop-shadow-[0_0_12px_rgba(244,63,94,0.6)]" decoding="async" />
      </div>
      <span class="absolute -bottom-2 -right-2 px-2.5 py-0.5 rounded-full text-[10px] font-mono font-bold bg-rose-500 text-white border border-white/20">
        5vs5 GvG
      </span>
    </div>
    <div class="space-y-2 text-center md:text-left">
      <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-rose-500/15 border border-rose-400/30 text-rose-300 font-mono text-xs font-bold">
        <span>🏪</span>
        <span>สมรภูมิงัดร้านค้า (STORE ROBBERY TOURNAMENT)</span>
      </div>
      <h2 class="text-2xl sm:text-3xl font-display font-extrabold text-white tracking-wide">
        สงครามแย่งชิงร้านค้า <span class="text-rose-400">5vs5</span> มิติแยก (Isolated World)
      </h2>
      <p class="text-sm text-slate-300 leading-relaxed max-w-2xl">
        กิจกรรมปะทะระหว่างแก๊งแบบ Bracket Tournament ในมิติแยกส่วนตัว ชิงสิทธิ์งัดตู้เซฟร้านค้าด้วย <strong>Breaching Kit</strong> ทีมที่เหลือรอดเป็นทีมสุดท้ายรับของรางวัลระดับสูง Diamond Ingot, Dirty Money และ Lucky Box
      </p>
    </div>
  </div>
</div>

---

## ⏱️ ข้อมูล & ตารางเวลาการเปิดร้านค้า (Schedule & Rules)

การปล้นร้านค้าในเมือง RUN TOWN เป็นระบบทัวร์นาเมนต์ที่ปลอดภัยจากการรบกวนภายนอก โดยมีกฎและเงื่อนไขเวลาดังนี้:

| หัวข้อกำหนด | รายละเอียดระบบ | คำแนะนำ & ข้อควรระวัง |
| :--- | :--- | :--- |
| **จำนวนผู้เล่น** | **5 vs 5 คน** (แก๊ง / Party) | ต้องมีรายชื่อใน [Headquarter (HQ)](/guides/gang/headquarter) หรือเข้าร่วมผ่าน [ระบบ Party](/guides/gang/party-and-emp) |
| **จำนวนร้านค้าที่เปิด** | **สูงสุด 6 ร้าน** *(อัปเดต Patch 1.4.51)* | เพิ่มจาก 3 → 6 ร้าน ติดตามสถานะและไอคอนร้านได้โดยตรงจาก **หน้าแผนที่ (Map)** |
| **ช่วงเวลาเปิดทำการ** | **12:00 น. ถึง 03:00 น.** (เวลาประเทศไทย) | ร้านจะไม่เปิดในช่วงเช้าตรู่ (03:01 - 11:59) |
| **รอบแรกหลังเปิดเซิร์ฟ** | **สุ่มเกิด 30 - 50 นาที** หลังเซิร์ฟเวอร์เปิด | ให้สมาชิกแก๊งสแตนด์บายเตรียมอาวุธและ Breaching Kit ให้พร้อม |
| **คูลดาวน์หลังจบการแข่งขัน** | **40 นาที** (นับจากร้านก่อนหน้าจบลง) | เมื่อหมดคูลดาวน์ระบบจะสุ่มเปิดร้านค้ารอบถัดไป |
| **มิติพื้นที่ & วง Playzone** | **แยก World อิสระ + วงขอบเขต** | วง Playzone แสดงเมื่อเข้าใกล้ระยะ **20 หน่วย** หากออกนอกวงเสียเลือด **-30 HP/วินาที** *(Patch 1.5.0)* |
| **ระบบหลังพ่ายแพ้** | **ชุบชีวิตอัตโนมัติ (ไม่รีอาหาร/ความเครียด)** | ทีมที่สลบจะได้รับการชุบชีวิตและวาร์ปกลับโลกปกติ โดย**ไม่รีเซ็ตค่าอาหารและความเครียด** *(Patch 1.4.50)* |

---

## 🎮 ขั้นตอนการเข้าร่วม & กฎการแข่งขัน (Step-by-Step Flow)

<div class="my-6 space-y-4 not-prose">
  <div class="rounded-2xl border border-mint/30 bg-[#08120e]/80 p-5 shadow-[0_0_25px_rgba(69,242,180,0.06)]">
    <div class="flex items-center gap-3 pb-3 mb-4 border-b border-lineSubtle">
      <span class="px-2.5 py-0.5 rounded-lg bg-mint/15 text-mint border border-mint/30 font-mono text-xs font-bold">PHASE 1</span>
      <h3 class="text-xs sm:text-sm font-display font-bold text-white tracking-wide uppercase">การเตรียมตัว & สมัครแข่งขันหน้าร้าน (5 นาที)</h3>
    </div>
    <div class="grid grid-cols-1 md:grid-cols-3 gap-3">
      <div class="p-3.5 rounded-xl bg-paper/90 border border-line hover:border-mint/50 transition-all">
        <div class="flex items-center justify-between mb-1.5">
          <span class="font-mono text-xs font-extrabold text-mint">STEP 01</span>
          <span class="text-[10px] font-mono px-2 py-0.5 rounded bg-mint/10 text-mint border border-mint/20">RADAR</span>
        </div>
        <div class="font-bold text-white text-sm">เช็คแผนที่เมือง (Map)</div>
        <p class="text-xs text-slate-300 mt-1 leading-relaxed">ตรวจดูร้านค้าที่เปิดระบบพร้อมกันสูงสุด 6 ร้าน (12:00 - 03:00) และสังเกตสถานะคูลดาวน์ 40 นาที</p>
      </div>
      <div class="p-3.5 rounded-xl bg-paper/90 border border-line hover:border-mint/50 transition-all">
        <div class="flex items-center justify-between mb-1.5">
          <span class="font-mono text-xs font-extrabold text-mint">STEP 02</span>
          <span class="text-[10px] font-mono px-2 py-0.5 rounded bg-mint/10 text-mint border border-mint/20">NPC 5 MIN</span>
        </div>
        <div class="font-bold text-white text-sm">ลงทะเบียนกับ NPC หน้าร้าน</div>
        <p class="text-xs text-slate-300 mt-1 leading-relaxed">สมาชิกทีม 5 คนไปหน้าร้าน สมัครแข่งขัน (ต้องมีรายชื่อใน Run Headquarter)</p>
      </div>
      <div class="p-3.5 rounded-xl bg-paper/90 border border-line hover:border-mint/50 transition-all">
        <div class="flex items-center justify-between mb-1.5">
          <span class="font-mono text-xs font-extrabold text-mint">STEP 03</span>
          <span class="text-[10px] font-mono px-2 py-0.5 rounded bg-mint/10 text-mint border border-mint/20">KEY [G]</span>
        </div>
        <div class="font-bold text-white text-sm">กด G ดูกระดาน Bracket</div>
        <p class="text-xs text-slate-300 mt-1 leading-relaxed">กดปุ่ม G เพื่อตรวจสอบรายชื่อผู้เข้าแข่งขัน และสายการแข่งขันทั้งหมดแบบเรียลไทม์</p>
      </div>
    </div>
  </div>

  <div class="rounded-2xl border border-rose-500/30 bg-[#160a0f]/80 p-5 shadow-[0_0_25px_rgba(244,63,94,0.06)]">
    <div class="flex items-center gap-3 pb-3 mb-4 border-b border-lineSubtle">
      <span class="px-2.5 py-0.5 rounded-lg bg-rose-500/15 text-rose-300 border border-rose-400/30 font-mono text-xs font-bold">PHASE 2</span>
      <h3 class="text-xs sm:text-sm font-display font-bold text-white tracking-wide uppercase">สมรภูมิปะทะ 5vs5 ในมิติแยก (Isolated World)</h3>
    </div>
    <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-3">
      <div class="p-3.5 rounded-xl bg-paper/90 border border-line hover:border-rose-400/50 transition-all">
        <div class="flex items-center justify-between mb-1.5">
          <span class="font-mono text-xs font-extrabold text-rose-400">STEP 04</span>
          <span class="text-[10px] font-mono px-2 py-0.5 rounded bg-rose-500/10 text-rose-300 border border-rose-500/20">AUTO</span>
        </div>
        <div class="font-bold text-white text-sm">สุ่มประกบคู่ Matchmaking</div>
        <p class="text-xs text-slate-300 mt-1 leading-relaxed">เมื่อครบเวลาสมัคร 5 นาที ระบบจะสุ่มจับคู่ทีมแข่งขันให้อัตโนมัติ</p>
      </div>
      <div class="p-3.5 rounded-xl bg-paper/90 border border-line hover:border-rose-400/50 transition-all">
        <div class="flex items-center justify-between mb-1.5">
          <span class="font-mono text-xs font-extrabold text-rose-400">STEP 05</span>
          <span class="text-[10px] font-mono px-2 py-0.5 rounded bg-rose-500/10 text-rose-300 border border-rose-500/20">RED MARK</span>
        </div>
        <div class="font-bold text-white text-sm">ดึงเข้าสู่มิติแยก World</div>
        <p class="text-xs text-slate-300 mt-1 leading-relaxed">วาร์ปเข้าสู่ Isolated World โดยฝ่ายตรงข้ามจะมี Marker สีแดงบนศีรษะชัดเจน</p>
      </div>
      <div class="p-3.5 rounded-xl bg-paper/90 border border-line hover:border-rose-400/50 transition-all">
        <div class="flex items-center justify-between mb-1.5">
          <span class="font-mono text-xs font-extrabold text-rose-400">STEP 06</span>
          <span class="text-[10px] font-mono px-2 py-0.5 rounded bg-rose-500/10 text-rose-300 border border-rose-500/20">TIMER 30S</span>
        </div>
        <div class="font-bold text-white text-sm">นับถอยหลังเตรียมตัว 30 วิ</div>
        <p class="text-xs text-slate-300 mt-1 leading-relaxed">มีเวลาเตรียมตัว 30 วินาที เมื่อหมดเวลาระบบจะบังคับเปิดฉากต่อสู้ทันที</p>
      </div>
      <div class="p-3.5 rounded-xl bg-paper/90 border border-line hover:border-rose-400/50 transition-all">
        <div class="flex items-center justify-between mb-1.5">
          <span class="font-mono text-xs font-extrabold text-rose-400">STEP 07</span>
          <span class="text-[10px] font-mono px-2 py-0.5 rounded bg-rose-500/10 text-rose-300 border border-rose-500/20">AUTO REVIVE</span>
        </div>
        <div class="font-bold text-white text-sm">ปะทะ 5vs5 ตัดเชือก</div>
        <p class="text-xs text-slate-300 mt-1 leading-relaxed">ทีมที่สมาชิกสลบหมดจะได้รับการชุบชีวิตอัตโนมัติแล้ววาร์ปส่งกลับโลกปกติ</p>
      </div>
    </div>
  </div>

  <div class="rounded-2xl border border-amber-400/30 bg-[#141209]/80 p-5 shadow-[0_0_25px_rgba(245,158,11,0.06)]">
    <div class="flex items-center gap-3 pb-3 mb-4 border-b border-lineSubtle">
      <span class="px-2.5 py-0.5 rounded-lg bg-amber-400/15 text-amber-300 border border-amber-400/30 font-mono text-xs font-bold">PHASE 3</span>
      <h3 class="text-xs sm:text-sm font-display font-bold text-white tracking-wide uppercase">ชัยชนะ & สิทธิ์การงัดตู้เซฟร้านค้า (5 นาที)</h3>
    </div>
    <div class="grid grid-cols-1 md:grid-cols-2 gap-3">
      <div class="p-3.5 rounded-xl bg-paper/90 border border-line hover:border-amber-400/50 transition-all">
        <div class="flex items-center justify-between mb-1.5">
          <span class="font-mono text-xs font-extrabold text-amber-400">STEP 08</span>
          <span class="text-[10px] font-mono px-2 py-0.5 rounded bg-amber-400/10 text-amber-300 border border-amber-400/20">CHAMPION</span>
        </div>
        <div class="font-bold text-white text-sm">ทีมชนะเลิศทีมสุดท้าย</div>
        <p class="text-xs text-slate-300 mt-1 leading-relaxed">ทีมที่ยืนหยัดเป็นทีมสุดท้ายของสายแข่ง จะได้รับสิทธิ์ในการงัดร้านค้านั้นแต่เพียงผู้เดียว</p>
      </div>
      <div class="p-3.5 rounded-xl bg-paper/90 border border-line hover:border-amber-400/50 transition-all">
        <div class="flex items-center justify-between mb-1.5">
          <span class="font-mono text-xs font-extrabold text-amber-400">STEP 09</span>
          <span class="text-[10px] font-mono px-2 py-0.5 rounded bg-amber-400/10 text-amber-300 border border-amber-400/20">5 MIN LIMIT</span>
        </div>
        <div class="font-bold text-white text-sm">งัดร้านด้วย Breaching Kit</div>
        <p class="text-xs text-slate-300 mt-1 leading-relaxed">ต้องใช้ไอเทม Breaching Kit เจาะตู้เซฟภายใน 5 นาที เพื่อรับ Diamond Ingot และเงินแดง</p>
      </div>
    </div>
  </div>
</div>

### 1. การสมัครเข้าร่วม (Registration Phase)
* สมาชิกทีม 5 คน เดินทางไปยังหน้าร้านค้าที่ขึ้นแจ้งเตือนบนแผนที่
* กดคุยเพื่อสมัครเข้าร่วมกับ **NPC ประจำหน้าร้าน**
* มีเวลาเปิดรับสมัครเพียง **5 นาที** เท่านั้น หากหมดเวลาจะไม่สามารถลงทะเบียนเพิ่มได้
* สามารถกดคีย์ลัด **`G`** เพื่อเปิดดูรายชื่อทีมทั้งหมด และตรวจสอบสายการแข่งขัน (Tournament Bracket)

### 2. การจับคู่และการต่อสู้ (Matchmaking & Battle Phase)
* เมื่อสิ้นสุดเวลา 5 นาที ระบบจะสุ่มประกบคู่ต่อสู้โดยอัตโนมัติ
* ตัวละครจะถูกดึงเข้าสู่ **มิติแยก (Isolated World)**
* **จุดสังเกตศัตรู:** ฝ่ายตรงข้ามจะมี **Marker สัญลักษณ์สีแดง** ปรากฏอยู่บนศีรษะอย่างชัดเจน
* มีเวลาเตรียมตัว **30 วินาที** ก่อนเปิดฉากยิง หากหมดเวลาระบบจะบังคับเริ่มทันทีโดยไม่มีการรอ
* ทีมที่สมาชิกสลบจนหมดทั้งทีม ระบบจะทำการ **ชุบชีวิตอัตโนมัติ** แล้วเทเลพอร์ตปรับส่งกลับสู่โลกปกติ (Normal World) อย่างปลอดภัย

### 3. การงัดร้านค้าของผู้ชนะ (Breaching Phase)
* ทีมที่ยืนหยัดเป็นทีมสุดท้ายและคว้าชัยชนะในรอบชิงชนะเลิศ จะได้รับสิทธิ์ในการงัดร้านค้า
* **เงื่อนไขสำคัญ:** ต้องพกพาไอเทม **Breaching Kit (ชุดอุปกรณ์งัดแงะ)** มาด้วย
* **จำกัดเวลา:** ต้องทำการงัดร้านให้เสร็จสิ้นภายใน **5 นาที** หลังจากจบการต่อสู้รอบสุดท้าย

---

## ⚖️ กติกาการปะทะ & ข้อจำกัดสำคัญ (Combat Rules & Patch Updates)

* **วงขอบเขตพื้นที่เล่น (Playzone Ring — Patch 1.5.0):** ขอบวงจะเริ่มปรากฏให้เห็นเมื่อผู้เล่นเข้าใกล้ในระยะ **20 หน่วย** หากก้าวออกนอกเขตวงจะได้รับดาเมจ **`-30 HP/วินาที`** ทันที
* **Friendly Fire เปิดใช้งาน (Patch 1.4.14):** การโจมตีในโหมดงัดร้านสามารถโดนเพื่อนร่วมทีมได้ ต้องระวังจังหวะการเหวี่ยงอาวุธและยืนตำแหน่งให้ดี
* **ห้ามอุ้มผู้เล่นต่างแก๊ง (Patch 1.4.11):** ไม่สามารถกดอุ้มสมาชิกฝ่ายตรงข้ามหรือผู้เล่นต่างแก๊งในระหว่างการแข่งขันได้
* **ล็อกสิทธิ์ Active Slot ระหว่าง Dogtag War (Patch 1.5.0):** สมาชิกแก๊งที่อยู่ในช่อง **Slot Active** ของแก๊งที่กำลังมีสตอรี่ [Dogtag War](/guides/gang/dogtag-war) อยู่ **ไม่สามารถเข้าเล่น Store Robbery ได้**
* **ไม่รีเซ็ตสถานะร่างกาย (Patch 1.4.50):** เมื่อสลบและถูกชุบชีวิตส่งกลับโลกปกติ ค่าอาหารและค่าความเครียดจะไม่ถูกรีเซ็ต
* **รองรับระบบ Party (Patch 1.5.0):**
  * สมาชิกที่มีชื่อใน Headquarter และอยู่ใน Party จะมีหน้าต่างเด้งให้เลือกตอนลงทะเบียนว่าจะลงแข่งในนาม **แก๊ง** หรือ **Party**
  * **จำกัดแก๊งเดียวกันใน 1 Party:** ไม่เกิน **2 คน**
  * **จำกัดแก๊งเดียวกันในทีม Party ต่อ 1 ร้าน:** รวมทุกทีม Party ในร้านนั้นไม่เกิน **2 คน**
  * **เพดานรวมต่อ 1 ร้าน:** เมื่อรวมทีมหลักของแก๊ง (5 คน) + ทีม Party (สูงสุด 2 คน) จะมีสมาชิกจากแก๊งเดียวกันในร้านนั้นได้สูงสุด **ไม่เกิน 7 คน** *(อ่านรายละเอียดเพิ่มเติมที่ [ระบบ Party & EMP](/guides/gang/party-and-emp))*

---

## 🛠️ สูตรคราฟต์ไอเทม Breaching Kit (100% Success)

ไอเทมจำเป็นสำหรับการปลดล็อครางวัลของทีมชนะเลิศ สามารถคราฟต์ได้ที่โต๊ะช่าง:

<div class="my-6 rounded-2xl overflow-hidden border border-line bg-card max-w-2xl mx-auto shadow-lg">
  <img src="/items/breaching_kit_crafting.png" alt="Breaching Kit Crafting Recipe In-game" class="w-full object-cover" decoding="async" />
</div>

### 📋 วัตถุดิบที่ใช้ในการผลิต Breaching Kit:

| ไอคอน | ชื่อไอเทม / วัตถุดิบ | จำนวนที่ใช้ | ระดับ & คุณสมบัติ |
| :---: | :--- | :---: | :--- |
| <img src="/items/icons/transparent/breaching_kit.png" width="40" height="40" class="object-contain inline-block" alt="Breaching Kit" decoding="async" /> | **Breaching Kit** *(ผลลัพธ์)* | **1 ชิ้น** | **ระดับทั่วไป (General)** · อัตราสำเร็จ **100%** · เวลาคราฟต์ 10 วินาที |
| <img src="/items/icons/transparent/black_money.png" width="40" height="40" class="object-contain inline-block" alt="Black Money" decoding="async" /> | **Black Money (เงินแดง)** | **1,500 บาท** | เงินนอกกฎหมายที่ได้จากการฟาร์มงานดำหรือกิจกรรมใต้ดิน |
| <img src="/items/icons/transparent/copper_ingot.png" width="40" height="40" class="object-contain inline-block" alt="Copper Ingot" decoding="async" /> | **Copper Ingot (ทองแดงแท่ง)** | **10 ชิ้น** | แท่งทองแดงหลอมเกรดอุตสาหกรรมสำหรับทำหัวเจาะ |

> **ทิป:** **ข้อแนะนำก่อนลงแข่ง:** ควรให้สมาชิกในทีมอย่างน้อย 2 คนพก **Breaching Kit** สำรองไว้ในกระเป๋า เพื่อป้องกันเหตุฉุกเฉินกรณีผู้ถือไอเทมหลุดหรือเกิดความผิดพลาดในการงัด

---

## 🎁 รายการของรางวัลสำหรับทีมชนะเลิศ (Winner Loot Pool)

เมื่อทีมชนะเลิศใช้งาน Breaching Kit งัดร้านค้าสำเร็จ จะได้รับไอเทมของรางวัลเข้ากระเป๋าดังนี้:

| ไอคอนของรางวัล | ชื่อไอเทม | จำนวนที่ได้รับ | มูลค่า & การนำไปใช้งาน |
| :---: | :--- | :---: | :--- |
| <img src="/items/icons/transparent/diamond_ingot.png" width="40" height="40" class="object-contain inline-block" alt="Diamond Ingot" decoding="async" /> | **Diamond Ingot** | **2 - 3 ชิ้น** | แร่ระดับแรร์พิเศษ สำหรับคราฟต์อาวุธขั้นสูงและอุปกรณ์ระดับท็อป |
| <img src="/items/icons/transparent/black_money.png" width="40" height="40" class="object-contain inline-block" alt="Dirty Money" decoding="async" /> | **Dirty Money (เงินแดง)** | **12,000 - 18,000 บาท** | เงินหมุนเวียนแก๊งสำหรับซื้อเสบียง อาวุธ และใช้คราฟต์ HQ Coin |
| <img src="/items/icons/transparent/aed.png" width="40" height="40" class="object-contain inline-block" alt="AED" decoding="async" /> | **AED (เครื่องกระตุกหัวใจพกพา)** | **10 - 20 เครื่อง** | อุปกรณ์ชุบชีวิตเพื่อนร่วมทีมในสนามรบ *(ปรับเพิ่มจาก 8–10 ใน Patch 1.4.35)* |
| 💊 | **Painkiller (+40 HP)** | **30 - 50 ชิ้น** | ยาฟื้นฟูเลือดระดับหลัก *(เปลี่ยนจาก Bandage → Painkiller ใน Patch 1.5.1)* |
| <img src="/items/icons/transparent/cement.png" width="40" height="40" class="object-contain inline-block" alt="Cement" decoding="async" /> | **Cement (ปูน)** | **5 ถุง** | วัตถุดิบงานดำสำคัญสำหรับคราฟต์ Weapon Box Set และ Kryptonite *(เพิ่มใน Patch 1.4.35)* |
| <img src="/items/icons/transparent/lucky_box.png" width="40" height="40" class="object-contain inline-block" alt="Lucky Box" decoding="async" /> | **Lucky Box** | **1 กล่อง** | กล่องสุ่มรางวัลล้ำค่า ลุ้นรับพิมพ์เขียวอาวุธและไอเทมสุดพิเศษ |

---

## 📡 การสื่อสาร & กลยุทธ์ในการแข่ง 5vs5

1. **การใช้วิทยุสื่อสาร [Radio (กด O)](/guides/gang/radio):**
   * ทีมงานและแก๊งที่มีชื่อในระบบ **Run Headquarter** สามารถใช้วิทยุสื่อสารช่องเฉพาะเพื่อบอกตำแหน่งและคอลเป้าหมาย
2. **การสังเกตศัตรูด้วย Marker สีแดง:**
   * ในช่วง 30 วินาทีแรก เช็คตำแหน่งการกระจายตัวของฝั่งตรงข้ามผ่านมาร์กเกอร์สีแดงเหนือหัว เพื่อวางแผนประกบยิง
3. **การบริหารสิทธิ์สมาชิกแก๊ง:**
   * ระบบ Store Robbery อ้างอิงจากรายชื่อสมาชิกใน **Run Headquarter** เท่านั้น หัวหน้าแก๊งควรตรวจสอบว่าผู้เล่นทั้ง 5 คนได้รับการลงทะเบียนเรียบร้อยแล้วผ่านเมนู `F10 > Member`

---

## 🔗 ลิงก์คู่มือที่เกี่ยวข้อง
* 👑 **[ระบบแก๊ง Headquarter & เหรียญ HQ Coin](/guides/gang/headquarter)** - คู่มือการขึ้นทะเบียนแก๊งและระบบคลัง Supplies
* 👥 **[ระบบ Party, Copy Outfit & EMP](/guides/gang/party-and-emp)** - กติกาการลง Store Robbery แบบ Party และอุปกรณ์ยุทธวิธี
* ⚔️ **[Dogtag War 25vs25 & Team Marker](/guides/gang/dogtag-war)** - สงครามชิงป้ายชื่อและเงื่อนไขล็อก Active Slot
* 📻 **[วิทยุสื่อสาร Radio (กด O)](/guides/gang/radio)** - สิทธิ์การใช้วอและการตั้งคลื่นความถี่แก๊ง
* 🗺️ **[แผนที่จุดสำคัญ & จุดตรวจเมือง](/map)** - แผนที่แบบ Interactive สำหรับติดตามจุดเกิดร้านค้า
