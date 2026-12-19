---
title: "งานคริสตัล (Crystal Job & Panning)"
description: "คู่มืออาชีพ Crystal Job: การใช้ Panning Tray ตั้งเสาแร่ 2 เสาในพื้นที่น้ำตื้น, ระบบแก้ไขเครื่องขัดข้องด้วยมินิเกมเขย่า (A/D), สูตรโพล Raw Crystal x5 + Copper Ingot x3 > Crystal Ingot x1 สำหรับอัปเกรดอาวุธขั้นถัดไป"
category: "white_jobs"
categoryName: "งานขาว"
order: 7
icon: "💎"
iconImage: "/items/icons/transparent/crystal_ingot.png"
badge: "NEXT-TIER UPGRADE"
status: "ready"
tool: "Panning Tray (ตั้งเสาแร่ได้ 2 เสา)"
risk: "สุจริต 100%"
vehicleTier: "120 - 150 กก."
itemWeight: "Raw 0.50 กก. / Ingot 0.10 กก."
updatedAt: "2026-12-19"
---

## 1. 📋 ข้อมูลเบื้องต้น & กลไกสำคัญของ Crystal Job

> [!IMPORTANT]
> **อัปเดตล่าสุดงานคริสตัล (Patch 1.2.10 – 1.4.15):**
> - **ซื้อ `Panning Tray` ได้ที่ร้านค้าทั่วไป (Patch 1.2.10):** หาซื้อถาดร่อนแร่ได้สะดวกจากร้านค้าทั่วไป
> - **น้ำหนัก `Crystal Ingot` ลดเหลือ `0.10 กก.` (Patch 1.3.1):** เบามาก พกพาหรือขนส่งได้จำนวนมหาศาล (เดิม 0.20 กก.)
> - **เพิ่มจุดเก็บรถที่ Crystal Process (Patch 1.3.9):** สามารถเก็บรถที่จุดโพลคริสตัลได้สะดวกขึ้น
> - **Foreman Whistle (Patch 1.4.5 / 1.4.15):** โพรเสสเร็วขึ้น **50%** และลดความเครียดที่ได้รับ

* **ประเภทอาชีพ**: งานเทคโนโลยีขุดสกัดแร่อัญมณีสุจริต 100% (งานขาว ถูกกฎหมาย)
* **อุปกรณ์หลักที่ใช้**: **Panning Tray (ถาดร่อนแร่)** ซื้อได้ที่ร้านค้าทั่วไป สำหรับใช้กดวางตั้งเสาแร่
* **พื้นที่ปฏิบัติงาน**: บริเวณ **พื้นที่น้ำตื้น** ริมแม่น้ำ Zancudo River (สามารถสังเกตและดูขอบเขตโซนได้จาก **Blip บนแผนที่**)
* **ขีดจำกัดการตั้งเสา**: **ผู้เล่นสามารถตั้งเสาแร่ได้พร้อมกันสูงสุด 2 เสา** ในเวลาเดียวกัน
* **การรับผลผลิต**: ผู้เล่นจะได้รับไอเทม **Raw Crystal (คริสตัลดิบ)** เมื่อเสาแร่ทำงานครบจบรอบ
* **บทบาทสำคัญสูงสุด**: ⚔️ **Crystal Ingot คือวัตถุดิบหลักที่จำเป็นต้องใช้ในการ "อัปเกรดอาวุธขั้นถัดไป"** เป็นไอเทมระดับสูงที่มีความต้องการในตลาดเมืองตลอดเวลา

---

## 2. ⚠️ ระบบเครื่องขัดข้อง & มินิเกมการซ่อม (Jam & Repair Mechanics)
ระหว่างที่เสาแร่กำลังทำงาน จะมีระบบสุ่มเหตุการณ์ความขัดข้องที่ผู้เล่นต้องคอยเฝ้าระวัง:

### 🛠️ วิธีการแก้เครื่องขัดข้อง (Shake Minigame):
เมื่อเครื่องเกิดอาการขัดข้อง เสาจะหยุดทำงานชั่วคราว ผู้เล่นต้องทำการ **"เขย่าเครื่อง (Shake)"** เพื่อให้เครื่องเดินรอบต่อ:
1. เดินเข้าไปใกล้เสาแร่ที่ขัดข้องแล้วกด **Focus Menu > Shake**
2. หน้าจอจะขึ้นมินิเกม ให้กดปุ่ม **`A` / `D` สลับไปมาตามจังหวะ** จนกว่าหลอดความคืบหน้าจะเต็ม
3. ⚠️ **ข้อควรระวังสำคัญมาก:** **ไม่ควรกดเร็วหรือรัวเกินไป!** ให้กดสลับ A และ D อย่างสม่ำเสมอตามจังหวะเพื่อให้เกจขึ้นอย่างราบรื่น

### 💥 กฎความเสี่ยงการพัง & กฎพื้นที่ (Breakage & Out-of-Bounds Rules):
* **โอกาสเครื่องพัง:** เครื่องมีโอกาสพังตามค่าความทนทาน หากเครื่องพังลง เสาที่วางไว้จะหายไปทันที แต่ผู้เล่นจะยังได้รับไอเทม **Raw Crystal ตามจำนวนที่เครื่องผลิตสะสมได้ในขณะนั้น**
* 🚨 **กฎพื้นที่เฉียบขาด (Out of Zone):** **เครื่องจะถูกทำลายทิ้งทันที** หากผู้เล่นเดิน วิ่ง หรือขับรถออกจากกรอบโซนพื้นที่ **Crystal Panning** (ห้ามหลุดออกจาก Blip เด็ดขาดระหว่างที่เสากำลังทำงาน!)

---

## 3. 🧪 การแปรรูปคริสตัล (Crystal Process Recipe)
เมื่อสะสม Raw Crystal ได้ตามเป้าหมาย ให้นำไปผ่านกระบวนการหลอมขึ้นรูปเป็นแท่งคริสตัล:

> [!IMPORTANT]
> ### 🔮 สูตรการแปรรูป (Official Recipe):
> ```
> Raw Crystal x5 + Copper Ingot x3 ➔ Crystal Ingot x1
> ```
> 
> * **Raw Crystal (คริสตัลดิบ):** 5 ชิ้น (ได้จากการตั้งเสาแร่ Panning Tray)
> * **Copper Ingot (แท่งทองแดง):** 3 แท่ง (ได้จากการหลอมงานเหมือง Mining หรือรับซื้อจากผู้เล่นอื่น)
> * **ผลลัพธ์ที่ได้:** **Crystal Ingot (แท่งคริสตัล) 1 ชิ้น**
> * **การนำไปใช้งาน:** เป็นหัวใจหลักในการ **อัปเกรดอาวุธขั้นถัดไป** และป้อนสูตรคราฟต์ระดับสูง

---

## 4. 🔄 ขั้นตอนการทำงานแบบ Step-by-Step

### 💎 สเต็ปที่ 1: ตั้งเสาแร่ริมน้ำตื้น (Deploy Panning Tray)
- ขับรถไปที่ริมแม่น้ำ **Zancudo River** ในโซนที่มี Blip ปรากฏบนแผนที่
- ยืนในบริเวณน้ำตื้น กดใช้งาน **Panning Tray** เพื่อตั้งเสาแร่ลงบนพื้นน้ำ
- สามารถตั้งเสาแร่เสาที่ 2 ข้างๆ กันได้ทันทีเพื่อฟาร์มแบบ Double Efficiency

### 🔧 สเต็ปที่ 2: เฝ้าเครื่อง & ซ่อมเครื่องเมื่อขัดข้อง
- ยืนเฝ้าสังเกตการณ์ในโซน Blip (อย่าออกจากโซนเพื่อป้องกันเครื่องถูกทำลาย)
- หากมีสัญญาณเครื่องขัดข้อง ให้กด **Focus Menu > Shake** แล้วกด **A / D ตามจังหวะ** จนหลอดเต็ม
- เมื่อเครื่องทำงานจบรอบ ให้กดรับ **Raw Crystal** เก็บใส่ท้ายรถ

### 🗄️ สเต็ปที่ 3: ใช้ตู้เรเบลเชื่อมต่อวัตถุดิบ (Smart Cloud Logistics)
- ขับรถนำ Raw Crystal ไปฝากที่ **ตู้เรเบลทะเลทราย (Grand Senora Desert)** ที่อยู่ใกล้แม่น้ำ
- เตรียม **Copper Ingot (แท่งทองแดง)** ในอัตราส่วน 3 แท่งต่อ Raw Crystal 5 ชิ้น เก็บไว้ในตู้เรเบลเดียวกัน
- ขับรถตัวเปล่าลงไปที่ท่าเรือใต้ เปิด **ตู้เรเบลล่าง (Elysian Island)** เพื่อเบิกวัตถุดิบออกมาโพล ไม่ต้องขับรถแบกของหนักข้ามเกาะ

### 🔮 สเต็ปที่ 4: โพลแท่งคริสตัล (Crystal Assembly)
- นำวัตถุดิบไปที่แท่นโพลคริสตัล **Elysian Docks (ท่าเรือใต้)**
- กดแปรรูป Raw Crystal 5 + Copper Ingot 3 ➔ ได้รับ **Crystal Ingot**
- นำไปใช้ตีบวกอัปเกรดอาวุธของตัวเอง หรือประกาศขายส่งต่อให้ผู้เล่นสายไฟต์ติ้งในราคาสูง!

---

## 5. 📍 พิกัด & จุดทำงานบนแผนที่
| จุดสำคัญ | รายละเอียดจุด | โซน & จุดสังเกตบนแผนที่ (Landmark / Zone) | แผนที่เรดาร์สด |
| :--- | :--- | :--- | :---: |
| 💎 **จุดตั้งเสาแร่คริสตัล** | โซนน้ำตื้นแม่น้ำ Zancudo | แอ่งน้ำตื้นริมทางหลวง Route 68 (สังเกต Blip บนเรดาร์) | [เปิดแผนที่ ➔](/map?spot=crystal-sift) |
| 🔮 **จุดโพลแท่งคริสตัล** | แท่นประกอบคริสตัลท่าเรือใต้ | โกดังอุตสาหกรรม Elysian Docks / South LS | [เปิดแผนที่ ➔](/map?spot=crystal-pro) |
| 🥉 **เตาหลอมทองแดงร่วม** | เตาหลอมแท่งทองแดง (Mining) | Cypress Flats (หลอม Raw Copper เป็นแท่งทองแดง) | [เปิดแผนที่ ➔](/map?spot=copper-smelt) |

<h3 class="text-base font-bold text-cyan-400 mt-6 mb-3 flex items-center gap-2">
  <span>📍</span>
  <span>ภาพถ่ายดาวเทียม & เรดาร์จุดทำงาน (Live GPS Radar Snapshots)</span>
</h3>
<p class="text-xs text-slate-300 mb-4 leading-relaxed">
  ภาพพิกัดจริงจากระบบเรดาร์ RUN TOWN พร้อมเส้นทาง GPS ทางหลวงเชื่อมต่อตามลำดับการทำงาน:
</p>

<div class="grid grid-cols-1 md:grid-cols-2 gap-4 my-6">
  <!-- Crystal Sift -->
  <div class="rounded-xl border border-cyan-500/30 bg-slate-900/90 overflow-hidden shadow-xl group hover:border-cyan-400/70 transition-all">
    <div class="p-3 bg-slate-950/90 border-b border-slate-800 flex items-center justify-between">
      <div class="flex items-center gap-2">
        <span class="text-base">💎</span>
        <span class="font-bold text-white text-sm">จุดที่ 1: ตั้งเสาแร่ริมน้ำ (Zancudo River Blip)</span>
      </div>
      <span class="text-[11px] px-2 py-0.5 rounded-full bg-cyan-500/15 text-cyan-300 border border-cyan-500/30 font-medium">Shallow Water Blip</span>
    </div>
    <div class="relative overflow-hidden aspect-[16/10] bg-slate-950">
      <img src="/maps/spots/crystal_sift.png" alt="จุดร่อนคริสตัล แผนที่ FiveM" class="w-full h-full object-cover group-hover:scale-[1.03] transition-transform duration-300" loading="lazy" decoding="async" />
    </div>
    <div class="p-3 text-xs text-slate-300 bg-slate-950/70 flex items-center justify-between border-t border-slate-800/80">
      <span>แอ่งน้ำตื้นแม่น้ำ Zancudo กด Panning Tray ตั้งได้ 2 เสาพร้อมกัน</span>
      <a href="/map?spot=crystal-sift" class="text-cyan-400 hover:text-cyan-300 font-semibold flex items-center gap-1">เปิดแผนที่สด ➔</a>
    </div>
  </div>

  <!-- Crystal Pro -->
  <div class="rounded-xl border border-cyan-500/30 bg-slate-900/90 overflow-hidden shadow-xl group hover:border-cyan-400/70 transition-all">
    <div class="p-3 bg-slate-950/90 border-b border-slate-800 flex items-center justify-between">
      <div class="flex items-center gap-2">
        <span class="text-base">🔮</span>
        <span class="font-bold text-white text-sm">จุดที่ 2: แท่นโพลคริสตัล (Elysian Docks ท่าเรือใต้)</span>
      </div>
      <span class="text-[11px] px-2 py-0.5 rounded-full bg-cyan-500/15 text-cyan-300 border border-cyan-500/30 font-medium">Crystal Assembly</span>
    </div>
    <div class="relative overflow-hidden aspect-[16/10] bg-slate-950">
      <img src="/maps/spots/crystal_pro.png" alt="จุดโพลคริสตัล แผนที่ FiveM" class="w-full h-full object-cover group-hover:scale-[1.03] transition-transform duration-300" loading="lazy" decoding="async" />
    </div>
    <div class="p-3 text-xs text-slate-300 bg-slate-950/70 flex items-center justify-between border-t border-slate-800/80">
      <span>โกดังท่าเรือใต้ ประกอบผลึกแท่ง (Raw Crystal 5 + Copper Ingot 3) · มีจุดเก็บรถ (Patch 1.3.9)</span>
      <a href="/map?spot=crystal-pro" class="text-cyan-400 hover:text-cyan-300 font-semibold flex items-center gap-1">เปิดแผนที่สด ➔</a>
    </div>
  </div>
</div>

<h3 class="text-base font-bold text-amber-400 mt-8 mb-3 flex items-center gap-2">
  <span>🚨</span>
  <span>4 จุดสำคัญหลักประจำการฟาร์ม (Core Pit-Stops & Cloud Stashes)</span>
</h3>
<p class="text-xs text-slate-300 mb-4 leading-relaxed">
  จุดแวะฉุกเฉินสำหรับรีหัว 0% และคลัง Cloud Stash ทั่วเกาะ San Andreas สำหรับถ่ายเทน้ำหนักและสลับงานฟาร์ม:
</p>

<div class="grid grid-cols-1 md:grid-cols-2 gap-4 my-6">
  <!-- Rebel Desert -->
  <div class="rounded-xl border border-amber-500/30 bg-slate-900/90 overflow-hidden shadow-xl group hover:border-amber-400/70 transition-all">
    <div class="p-3 bg-slate-950/90 border-b border-slate-800 flex items-center justify-between">
      <div class="flex items-center gap-2">
        <span class="text-base">🗄️</span>
        <span class="font-bold text-white text-sm">ตู้เรเบลทะเลทราย (Grand Senora)</span>
      </div>
      <span class="text-[11px] px-2 py-0.5 rounded-full bg-amber-500/15 text-amber-300 border border-amber-500/30 font-medium">Desert Cloud Stash</span>
    </div>
    <div class="relative overflow-hidden aspect-[16/10] bg-slate-950">
      <img src="/maps/spots/rebel_desert.png" alt="ตู้เรเบลทะเลทราย แผนที่ FiveM" class="w-full h-full object-cover group-hover:scale-[1.03] transition-transform duration-300" loading="lazy" decoding="async" />
    </div>
    <div class="p-3 text-xs text-slate-300 bg-slate-950/70 flex items-center justify-between border-t border-slate-800/80">
      <span>จุดเก็บสต็อก Raw Crystal หลังฟาร์มเสร็จ (ใกล้แม่น้ำ Zancudo)</span>
      <a href="/map?spot=rebel-desert" class="text-amber-400 hover:text-amber-300 font-semibold flex items-center gap-1">เปิดแผนที่สด ➔</a>
    </div>
  </div>

  <!-- Rebel South -->
  <div class="rounded-xl border border-red-500/30 bg-slate-900/90 overflow-hidden shadow-xl group hover:border-red-400/70 transition-all">
    <div class="p-3 bg-slate-950/90 border-b border-slate-800 flex items-center justify-between">
      <div class="flex items-center gap-2">
        <span class="text-base">🗄️</span>
        <span class="font-bold text-white text-sm">ตู้เรเบลล่าง (Elysian Island)</span>
      </div>
      <span class="text-[11px] px-2 py-0.5 rounded-full bg-red-500/15 text-red-300 border border-red-500/30 font-medium">South LS Cloud Stash</span>
    </div>
    <div class="relative overflow-hidden aspect-[16/10] bg-slate-950">
      <img src="/maps/spots/rebel_south.png" alt="ตู้เรเบลล่าง แผนที่ FiveM" class="w-full h-full object-cover group-hover:scale-[1.03] transition-transform duration-300" loading="lazy" decoding="async" />
    </div>
    <div class="p-3 text-xs text-slate-300 bg-slate-950/70 flex items-center justify-between border-t border-slate-800/80">
      <span>จุดเบิก Raw Crystal + Copper Ingot (ห้ามเปิดท้ายรถในอาคาร Rebel Port — Patch 1.2.4) · มี Rebel Cayo + จุดโหลดตู้เซฟบนเกาะ Cayo</span>
      <a href="/map?spot=rebel-south" class="text-red-400 hover:text-red-300 font-semibold flex items-center gap-1">เปิดแผนที่สด ➔</a>
    </div>
  </div>

  <!-- Bar Green Head Reset -->
  <div class="rounded-xl border border-emerald-500/30 bg-slate-900/90 overflow-hidden shadow-xl group hover:border-emerald-400/70 transition-all">
    <div class="p-3 bg-slate-950/90 border-b border-slate-800 flex items-center justify-between">
      <div class="flex items-center gap-2">
        <span class="text-base">🍸</span>
        <span class="font-bold text-white text-sm">บาร์รีหัว / บาร์เขียว (Del Perro)</span>
      </div>
      <span class="text-[11px] px-2 py-0.5 rounded-full bg-emerald-500/15 text-emerald-300 border border-emerald-500/30 font-medium">Del Perro / West LS</span>
    </div>
    <div class="relative overflow-hidden aspect-[16/10] bg-slate-950">
      <img src="/maps/spots/bar_green.png" alt="บาร์รีหัว บาร์เขียว แผนที่ FiveM" class="w-full h-full object-cover group-hover:scale-[1.03] transition-transform duration-300" loading="lazy" decoding="async" />
    </div>
    <div class="p-3 text-xs text-slate-300 bg-slate-950/70 flex items-center justify-between border-t border-slate-800/80">
      <span>จุดรีเซ็ตค่าสมอง 0% ตามกฎหมายเมือง RUN TOWN</span>
      <a href="/map?spot=bar-green" class="text-emerald-400 hover:text-emerald-300 font-semibold flex items-center gap-1">เปิดแผนที่สด ➔</a>
    </div>
  </div>

  <!-- Garage Head Reset -->
  <div class="rounded-xl border border-rose-500/30 bg-slate-900/90 overflow-hidden shadow-xl group hover:border-rose-400/70 transition-all">
    <div class="p-3 bg-slate-950/90 border-b border-slate-800 flex items-center justify-between">
      <div class="flex items-center gap-2">
        <span class="text-base">🔧</span>
        <span class="font-bold text-white text-sm">อู่ช่าง (Chumash / Pacific Blvd)</span>
      </div>
      <span class="text-[11px] px-2 py-0.5 rounded-full bg-rose-500/15 text-rose-300 border border-rose-500/30 font-medium">Chumash / Pacific Hwy</span>
    </div>
    <div class="relative overflow-hidden aspect-[16/10] bg-slate-950">
      <img src="/maps/spots/garage_reset.png" alt="อู่ช่าง รีหัว แผนที่ FiveM" class="w-full h-full object-cover group-hover:scale-[1.03] transition-transform duration-300" loading="lazy" decoding="async" />
    </div>
    <div class="p-3 text-xs text-slate-300 bg-slate-950/70 flex items-center justify-between border-t border-slate-800/80">
      <span>อู่ช่างย้ายจุดหลักไปที่ <strong>Mechanic Plaza</strong> (Patch 1.5.11) — ซ่อมรถและรีเซ็ตค่าสมอง 0%</span>
      <a href="/map?spot=garage-reset" class="text-rose-400 hover:text-rose-300 font-semibold flex items-center gap-1">เปิดแผนที่สด ➔</a>
    </div>
  </div>
</div>

---

## 6. 📦 ตารางสูตรไอเทม & วัตถุดิบ
| วัตถุดิบที่ใช้ | ไอคอน | จำนวนต่อรอบ | น้ำหนัก | ผลผลิตที่ได้รับ | ไอคอนผลผลิต | สัดส่วนผลผลิต | ประโยชน์หลัก / การนำไปใช้งาน |
| :--- | :---: | :---: | :---: | :--- | :---: | :---: | :--- |
| **Raw Crystal (คริสตัลดิบ)** | <img src="/items/icons/transparent/raw_crystal.png" alt="คริสตัลดิบ" class="w-8 h-8 object-contain inline-block drop-shadow" style="image-rendering: -webkit-optimize-contrast;" decoding="async" /> | **5 ชิ้น** | 0.50 กก. | **Crystal Ingot (แท่งคริสตัล)** *(0.10 กก.)* | <img src="/items/icons/transparent/crystal_ingot.png" alt="แท่งคริสตัล" class="w-8 h-8 object-contain inline-block drop-shadow" style="image-rendering: -webkit-optimize-contrast;" decoding="async" /> | **1 แท่ง** | ⚔️ **วัตถุดิบหลักสำหรับอัปเกรดอาวุธขั้นถัดไป** |
| **Copper Ingot (ทองแดงแท่ง)** | <img src="/items/icons/transparent/copper_ingot.png" alt="ทองแดงแท่ง" class="w-8 h-8 object-contain inline-block drop-shadow" style="image-rendering: -webkit-optimize-contrast;" decoding="async" /> | **3 แท่ง** | 0.50 กก. | *(ใช้ร่วมในปฏิกิริยาหลอม)* | - | - | ได้จากการหลอมในงานเหมือง (Mining) |

> [!TIP]
> **การคำนวณสัดส่วนการขนส่งที่คุ้มค่า (Optimal Batch Ratio):**
> - สัดส่วนที่พอดีเป๊ะ: **Raw Crystal 5 ชิ้น ต่อ Copper Ingot 3 แท่ง**
> - ตัวอย่างการโพล 10 แท่ง: เตรียม Raw Crystal **50 ชิ้น** (25 กก.) + Copper Ingot **30 แท่ง** (15 กก.) รวมเพียง **40 กก.** ขนใส่รถขนาด 60–120 กก. ไปโพลได้สบายๆ

---

## 7. 🚚 การคำนวณความจุท้ายรถ
> คำนวณแบบ **เต็มความจุรถ 100% + กระเป๋าตัวละคร 30 กก.** สำหรับขนส่งเต็มพิกัดใน 1 เที่ยว

| ขนาดยานพาหนะ | ความจุรถ | จุในตัว | รวมความจุสุทธิ | บรรจุ Raw Crystal (0.5 kg) | โควตา Crystal Ingot ที่ผลิตได้ |
| :--- | :---: | :---: | :---: | :---: | :---: |
| 🛵 **รถ 60 กก.** | 60 กก. | 30 กก. | **90 กก.** | **180 ชิ้น** | โพลได้ **36 แท่ง** (ใช้ Copper 108 แท่ง) |
| 🚗 **รถ 120 กก.** | 120 กก. | 30 กก. | **150 กก.** | **300 ชิ้น** | โพลได้ **60 แท่ง** (ใช้ Copper 180 แท่ง) |
| 🛻 **รถ 150 กก.** | 150 กก. | 30 กก. | **180 กก.** | **360 ชิ้น** | โพลได้ **72 แท่ง** (ใช้ Copper 216 แท่ง) |

---

## 8. 🧠 หลอดสมอง & หลอดอาหาร
* 💡 **กลไกหลอดสมอง (ความเหนื่อย):**
  * หลอดความเหนื่อยจะค่อยๆ เพิ่มขึ้นเรื่อยๆ ตามเวลาปกติ (Passive) ตอนยืนเฝ้าเสาแร่หรือตอนขับรถ หลอดจะขึ้นตามเวลาปกติ ไม่ได้เร่งความเร็วแต่อย่างใด
  * **สิ่งเดียวที่เร่งให้หลอดเหนื่อยขึ้นเร็วคือ: การแก้ไขเสาแร่ขัดข้อง และการแปรรูปที่แท่นโพลคริสตัลเท่านั้น!**
  * **เมื่อถึง 100%:** ตัวละครจะ **สลบหรือเสียชีวิตทันที!** ต้องรอให้คนมาชุบ, เรียกหมอมาชุบ หรือเกิดที่โรงพยาบาล
  * **วิธีการแก้ปัญหาความเครียด:** แวะ **บาร์เขียว (Del Perro)**, **อู่ช่าง (Mechanic Plaza — Patch 1.5.11)**, โซน **Alcohol Shop**, นั่ง AFK ที่ **Meditiate Zone**, หรือใช้ไอเทม (`Cannabix Roll`, `Chocolate Bar`, `Kebab/Pita`, `Foreman Whistle`) *(ดูครบใน [คู่มือการเอาชีวิตรอด](/guides/survival/vitals))*
* 🥪 **หลอดอาหาร (Hunger):**
  * มีเฉพาะหลอดอาหารเท่านั้น (ไม่มีค่าน้ำ)
  * ซื้อแซนวิชติดกระเป๋าไว้ล่วงหน้าก่อนขับรถออกมาริมแม่น้ำ Zancudo
  * อย่าปล่อยให้หลอดอาหารลดลงจนเหลือ 0% เพราะจะสลบหรือเสียชีวิตเช่นกัน

---

## 9. 💡 ทริคลับระดับโปรสำหรับ Crystal Job
- [ ] **ตั้งให้เต็มโควตา 2 เสาเสมอ**: การตั้ง 2 เสาพร้อมกันช่วยให้ได้รับ Raw Crystal คูณสองในเวลาเท่ากัน คุ้มค่าและคืนทุนไวกว่าเสาเดียว
- [ ] **เฝ้าในโซน Blip ตลอดเวลา**: ห้ามเดินหลุดออกจากโซน Crystal Panning เด็ดขาด เพราะเครื่องจะถูกทำลายทิ้งทันที
- [ ] **เทคนิคการเขย่าเครื่อง (Shake Minigame)**: เมื่อเครื่องขัดข้อง ให้กด Focus Menu > Shake แล้วกดปุ่ม A และ D สลับไปมาตามจังหวะช้าๆ สม่ำเสมอ อย่ากดรัวเร็วเกินไป หลอดจะเต็มไวและปลอดภัยที่สุด
- [ ] **เตรียม Copper Ingot ล่วงหน้า**: ต้องมี Copper Ingot 3 แท่งต่อ Raw Crystal 5 ชิ้นเสมอ ควรหลอมเก็บไว้ในตู้เรเบลล่วงหน้าก่อนลงไปโพล
- [ ] **Crystal Ingot มีมูลค่าสูงมาก**: นำไปใช้ **อัปเกรดอาวุธขั้นถัดไป** เป็นที่ต้องการของทุกกิลด์และสายต่อสู้ในเมือง สามารถตั้งราคาขายต่อให้ผู้เล่นอื่นได้กำไรมหาศาล
