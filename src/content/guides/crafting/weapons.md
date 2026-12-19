---
title: "โต๊ะคราฟต์ & ดาเมจอาวุธ (Lv.1 & Lv.2 — Patch 1.5.0)"
description: "สถิติ ดาเมจ อาวุธประชิด Lv.1 และ Lv.2 ทั้ง 5 ชนิด: Machete, Knife, Dagger, Knuckle, Poolcue พร้อมสูตรคราฟต์ กติกา Blueprint ไม่ถูกหัก และระบบ Block Attack"
category: "crafting"
categoryName: "คราฟต์อาวุธ"
order: 1
icon: "🗡️"
badge: "PATCH 1.5.0"
status: "ready"
updatedAt: "2026-12-19"
---

## 🗡️ ระบบอาวุธประชิด Lv.1 & Lv.2 (Patch 1.3.0 – 1.5.0)

เซิร์ฟเวอร์ RUN TOWN ใช้ระบบอาวุธประชิด 5 สายหลักตั้งแต่ **อาวุธเบส → Lv.1 → Lv.2** โดยใช้พิมพ์เขียว (Blueprint) และแกนคอร์ (`Impact Core` / `Edge Core`) ในการขึ้นรูป

> [!IMPORTANT]
> **กฎสำคัญของระบบคราฟต์และคอมแบตอาวุธ:**
> * **คราฟต์อาวุธไม่หัก Blueprint (Patch 1.0.9):** พิมพ์เขียวจะยังคงอยู่ในกระเป๋าเมื่อคราฟต์อาวุธสำเร็จ ไม่สูญหาย
> * **แสดงค่า Damage ในกระเป๋า (Patch 1.4.4):** สามารถตรวจดูตัวเลขดาเมจของอาวุธแต่ละชิ้นได้โดยตรงในหน้าต่าง Inventory
> * **ระบบ Block Attack (Patch 1.3.5):** รองรับการตั้งการ์ดป้องกันการโจมตีประชิดในไฟต์
> * **ตั้งค่าเอฟเฟกต์การตี (Patch 1.4.30):** ปรับ **Hit Particles** ได้ 3 ระดับ (`ทุกคนที่อยู่ใกล้` / `ตัวเองและคนที่ตีเรา` / `เฉพาะของตัวเอง`) และเปิด/ปิด **Weapon Trails** (เอฟเฟกต์แสงเหวี่ยงอาวุธ) ได้ตามต้องการ

---

## 🔥 ตารางอาวุธระดับสูงสุด Lv.2 & Blueprint Lv.2 (Patch 1.5.0)

อัปเดต Patch 1.5.0 เพิ่มอาวุธประชิด **Lv.2 ทั้ง 5 ชนิด** พร้อม **Blueprint Lv.2 ทั้ง 4 ชนิด** ลงโต๊ะคราฟต์แล้ว:

| อาวุธ (Weapon Lv.2) | ดาเมจ Lv.2 | เทียบกับ Lv.1 | พิมพ์เขียวที่เพิ่มลงโต๊ะคราฟต์ | สถานะสูตรวัตถุดิบ |
| :--- | :---: | :---: | :--- | :--- |
| **🗡️ Machete Lv.2** | **26** | +8 (จาก 18) | `Blueprint Machete Lv.2` | *รอตรวจจำนวนวัตถุดิบจริงในเกม* |
| **🔪 Knife Lv.2** | **24** | +8 (จาก 16) | `Blueprint Knife Lv.2` | *รอตรวจจำนวนวัตถุดิบจริงในเกม* |
| **🗡️ Dagger Lv.2** | **24** | +8 (จาก 16) | ใช้สาย `Blueprint Knife Lv.2` | *รอตรวจจำนวนวัตถุดิบจริงในเกม* |
| **🎱 Poolcue Lv.2** | **16** | +4 (จาก 12) | `Blueprint Poolcue Lv.2` | *รอตรวจจำนวนวัตถุดิบจริงในเกม* |
| **🥊 Knuckle Lv.2** | **16** | +2 (จาก 14) | `Blueprint Knuckle Lv.2` | *รอตรวจจำนวนวัตถุดิบจริงในเกม* |

---

## 📊 ตารางเปรียบเทียบสเตตัส & ดาเมจอาวุธ Lv.1

| ไอคอน | อาวุธ (Weapon) | ดาเมจ | โอกาสสำเร็จ | วัตถุดิบหลักที่ต้องใช้ | ฐานอาวุธที่ต้องมี | ค่าธรรมเนียม |
| :---: | :--- | :---: | :---: | :--- | :--- | :---: |
| <img src="/items/icons/transparent/machete_lv1.png" width="44" height="44" style="border-radius: 8px; background: rgba(0,0,0,0.4);" decoding="async" /> | **🗡️ Machete Lv.1** | **18** | **100%** | Blueprint Machete Lv1 + Edge Core x100 + Crystal x100 | Bottle x1 | $250,000 |
| <img src="/items/icons/transparent/knife_lv1.png" width="44" height="44" style="border-radius: 8px; background: rgba(0,0,0,0.4);" decoding="async" /> | **🔪 Knife Lv.1** | **16** | **100%** | Blueprint Knife Lv1 + Bottle x1 + Edge Core x100 + Crystal x100 | Bottle x1 | $350,000 |
| <img src="/items/icons/transparent/dagger_lv1.png" width="44" height="44" style="border-radius: 8px; background: rgba(0,0,0,0.4);" decoding="async" /> | **🗡️ Dagger Lv.1** | **16** | **100%** | Blueprint Knife Lv1 + Bottle x1 + **Edge Core x100** *(แก้ใน 1.5.0)* + Crystal x100 | Bottle x1 | $350,000 |
| <img src="/items/icons/transparent/knuckle_lv1.png" width="44" height="44" style="border-radius: 8px; background: rgba(0,0,0,0.4);" decoding="async" /> | **🥊 Knuckle Lv.1** | **14** | **100%** | Blueprint Knuckle Lv1 + Impact Core x75 + Crystal x100 | *ไม่ต้องใช้* | $250,000 |
| <img src="/items/icons/transparent/poolcue_lv1.png" width="44" height="44" style="border-radius: 8px; background: rgba(0,0,0,0.4);" decoding="async" /> | **🎱 Poolcue Lv.1** | **12** | **100%** | Blueprint Pool Cue Lv1 + Impact Core x150 + Crystal x150 | Bat หรือ Golfclub x1 | $350,000 |

---

## 🔍 รายละเอียดสูตรคราฟต์จากหน้าจอในเกมจริง

### 1. 🗡️ Machete Lv.1 (ดาเมจสูงสุด 18)
* **ความแรง:** 18 ดาเมจ (โจมตี 6-7 ครั้ง น็อกผู้เล่นเลือด 100)
* **โอกาสสำเร็จ:** 100%
* **สูตรคราฟต์:**
  * 📜 Blueprint: Machete LV1 x 1
  * 🍾 Bottle (ขวดแตก) x 1
  * 🩸 Edge Core x 100
  * 💎 Crystal Ingot x 100
  * 💵 ค่าเงิน: 250,000 RD

<div style="display: flex; gap: 16px; align-items: center; justify-content: center; margin: 16px 0;">
  <img src="/items/icons/transparent/machete_lv1.png" alt="Machete Lv.1 Transparent Cutout" style="max-width: 140px; border-radius: 12px; background: rgba(0,0,0,0.5); padding: 8px; border: 1px solid rgba(255, 59, 92, 0.4);" decoding="async" />
</div>

![Machete Lv.1 In-game](/items/19.png)

---

### 2. 🔪 Knife Lv.1 (ดาเมจ 16)
* **ความแรง:** 16 ดาเมจ
* **โอกาสสำเร็จ:** 100%
* **สูตรคราฟต์:**
  * 📜 Blueprint: Knife LV1 x 1
  * 🍾 Bottle (ขวดแตก) x 1
  * 🩸 Edge Core x 100
  * 💎 Crystal Ingot x 100
  * 💵 ค่าเงิน: 350,000 RD

<div style="display: flex; gap: 16px; align-items: center; justify-content: center; margin: 16px 0;">
  <img src="/items/icons/transparent/knife_lv1.png" alt="Knife Lv.1 Transparent Cutout" style="max-width: 140px; border-radius: 12px; background: rgba(0,0,0,0.5); padding: 8px; border: 1px solid rgba(0, 240, 168, 0.4);" decoding="async" />
</div>

![Knife Lv.1 In-game](/items/15.png)

---

### 3. 🗡️ Dagger Lv.1 (ดาเมจ 16)
* **ความแรง:** 16 ดาเมจ
* **โอกาสสำเร็จ:** 100%
* **สูตรคราฟต์:**
  * 📜 Blueprint: Knife LV1 x 1
  * 🍾 Bottle (ขวดแตก) x 1
  * 🩸 **Edge Core x 100** *(แก้ไขจาก Impact Core → Edge Core ใน Patch 1.5.0)*
  * 💎 Crystal Ingot x 100
  * 💵 ค่าเงิน: 350,000 RD

<div style="display: flex; gap: 16px; align-items: center; justify-content: center; margin: 16px 0;">
  <img src="/items/icons/transparent/dagger_lv1.png" alt="Dagger Lv.1 Transparent Cutout" style="max-width: 140px; border-radius: 12px; background: rgba(0,0,0,0.5); padding: 8px; border: 1px solid rgba(0, 240, 168, 0.4);" decoding="async" />
</div>

![Dagger Lv.1 In-game](/items/16.png)

---

### 4. 🥊 Knuckle Lv.1 (ดาเมจ 14)
* **ความแรง:** 14 ดาเมจ
* **โอกาสสำเร็จ:** 100% (จุดเด่น: ไม่ต้องใช้เบสอาวุธตั้งต้น คราฟต์ขึ้นตรงได้เลย)
* **สูตรคราฟต์:**
  * 📜 Blueprint: Knuckle LV1 x 1
  * 💥 Impact Core x 75
  * 💎 Crystal Ingot x 100
  * 💵 ค่าเงิน: 250,000 RD

<div style="display: flex; gap: 16px; align-items: center; justify-content: center; margin: 16px 0;">
  <img src="/items/icons/transparent/knuckle_lv1.png" alt="Knuckle Lv.1 Transparent Cutout" style="max-width: 140px; border-radius: 12px; background: rgba(0,0,0,0.5); padding: 8px; border: 1px solid rgba(223, 255, 0, 0.4);" decoding="async" />
</div>

![Knuckle Lv.1 In-game](/items/20.png)

---

### 5. 🎱 Pool Cue Lv.1 (ดาเมจ 12)
* **ความแรง:** 12 ดาเมจ
* **โอกาสสำเร็จ:** 100%
* **สูตรคราฟต์:**
  * 📜 Blueprint: Pool Cue LV1 x 1
  * 🏏 Bat หรือ Golfclub x 1 (อาวุธเบส)
  * 💥 Impact Core x 150
  * 💎 Crystal Ingot x 150
  * 💵 ค่าเงิน: 350,000 RD

<div style="display: flex; gap: 16px; align-items: center; justify-content: center; margin: 16px 0;">
  <img src="/items/icons/transparent/poolcue_lv1.png" alt="Pool Cue Lv.1 Transparent Cutout" style="max-width: 140px; border-radius: 12px; background: rgba(0,0,0,0.5); padding: 8px; border: 1px solid rgba(255, 179, 0, 0.4);" decoding="async" />
</div>

![Pool Cue Lv.1 In-game](/items/17.png)

---

## 🏏 อาวุธเบสตั้งต้น (Base Weapons - โอกาสสำเร็จ 5%)

สำหรับการคราฟต์อาวุธขั้นสูงอย่าง Pool Cue, Knife หรือ Machete ผู้เล่นจำเป็นต้องมี **อาวุธเบสตั้งต้น** ก่อน โดยมีอัตราการคราฟต์สำเร็จอยู่ที่ **5%** เท่านั้น (แต่หากไม่ติด จะได้รับ Core คืนเป็นรางวัลชดเชย):

| ไอคอน | อาวุธเบส (Base Weapon) | อัตราสำเร็จ | วัตถุดิบที่ต้องใช้ | ของรางวัลชดเชยเมื่อไม่สำเร็จ |
| :---: | :--- | :---: | :--- | :--- |
| <img src="/items/icons/transparent/bat.png" width="44" height="44" style="border-radius: 8px; background: rgba(0,0,0,0.4);" decoding="async" /> | **🏏 Bat (ไม้เบสบอล)** | **5%** | 📜 Blueprint: Bat x1 + 📦 Weapon Box Set x1 | 💥 ได้รับ **Impact Core x1** ชดเชย |
| <img src="/items/icons/transparent/golfclub.png" width="44" height="44" style="border-radius: 8px; background: rgba(0,0,0,0.4);" decoding="async" /> | **🏌️ Golfclub (ไม้กอล์ฟ)** | **5%** | 📜 Blueprint: Bat x1 + 📦 Weapon Box Set x1 | 💥 ได้รับ **Impact Core x1** ชดเชย |
| <img src="/items/icons/transparent/bottle.png" width="44" height="44" style="border-radius: 8px; background: rgba(0,0,0,0.4);" decoding="async" /> | **🍾 Bottle (ขวดปากฉลาม)** | **5%** | 📜 Blueprint: Bottle x1 + 📦 Weapon Box Set x1 | 🩸 ได้รับ **Edge Core x1** ชดเชย |

---

### 1. 🏏 Bat (ไม้เบสบอล — สายทุบ/Impact)
* **โอกาสสำเร็จ:** **5%** (หากไม่ติด ได้รับ **Impact Core x1** ชดเชย)
* **การใช้งาน:** ใช้เป็นอาวุธเบสสำหรับคราฟต์ **Pool Cue Lv.1**
* **สูตรคราฟต์:**
  * 📜 Blueprint: Bat x 1
  * 📦 Weapon Box Set x 1

<div style="display: flex; gap: 16px; align-items: center; justify-content: center; margin: 16px 0;">
  <img src="/items/icons/transparent/bat.png" alt="Bat Transparent Cutout" style="max-width: 140px; border-radius: 12px; background: rgba(0,0,0,0.5); padding: 8px; border: 1px solid rgba(255, 179, 0, 0.4);" decoding="async" />
</div>

![Bat In-game](/items/12.png)

---

### 2. 🏌️ Golfclub (ไม้กอล์ฟ — สายทุบ/Impact)
* **โอกาสสำเร็จ:** **5%** (หากไม่ติด ได้รับ **Impact Core x1** ชดเชย)
* **การใช้งาน:** ใช้เป็นอาวุธเบสทางเลือกสำหรับคราฟต์ **Pool Cue Lv.1**
* **สูตรคราฟต์:**
  * 📜 Blueprint: Bat x 1
  * 📦 Weapon Box Set x 1

<div style="display: flex; gap: 16px; align-items: center; justify-content: center; margin: 16px 0;">
  <img src="/items/icons/transparent/golfclub.png" alt="Golfclub Transparent Cutout" style="max-width: 140px; border-radius: 12px; background: rgba(0,0,0,0.5); padding: 8px; border: 1px solid rgba(255, 179, 0, 0.4);" decoding="async" />
</div>

![Golfclub In-game](/items/13.png)

---

### 3. 🍾 Bottle (ขวดปากฉลาม — สายคม/Edge)
* **โอกาสสำเร็จ:** **5%** (หากไม่ติด ได้รับ **Edge Core x1** ชดเชย)
* **การใช้งาน:** ใช้เป็นอาวุธเบสจำเป็นสำหรับคราฟต์ **Knife Lv.1, Dagger Lv.1, Machete Lv.1**
* **สูตรคราฟต์:**
  * 📜 Blueprint: Bottle x 1
  * 📦 Weapon Box Set x 1

<div style="display: flex; gap: 16px; align-items: center; justify-content: center; margin: 16px 0;">
  <img src="/items/icons/transparent/bottle.png" alt="Bottle Transparent Cutout" style="max-width: 140px; border-radius: 12px; background: rgba(0,0,0,0.5); padding: 8px; border: 1px solid rgba(255, 59, 92, 0.4);" decoding="async" />
</div>

![Bottle In-game](/items/14.png)

---

> 💡 **ข้อสังเกต:** แม้ว่าอัตราติดของอาวุธเบสจะอยู่ที่ 5% แต่เมื่อคราฟต์ไม่สำเร็จ ระบบจะคืนแกนคอร์ (Impact Core / Edge Core) ให้ 1 อัน ทำให้วัตถุดิบกล่องตีอาวุธไม่สูญเปล่า สามารถนำไปสะสมเพื่อคราฟต์อาวุธขั้นต่อไปได้!

