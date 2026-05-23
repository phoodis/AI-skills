---
name: business-finance-dashboard
description: >
  สกิลสำหรับวิเคราะห์การเงินธุรกิจ E-commerce และร้านค้าออนไลน์แบบครบวงจร รับข้อมูลจาก Excel/CSV หรือ Google Sheets ผ่าน MCP แล้วสร้าง: (1) Interactive HTML Dashboard สรุปการเงินรายสัปดาห์ พร้อมกราฟทำนาย 1 เดือน (2) ไฟล์ Excel สรุปที่ดาวน์โหลดได้ (3) วิเคราะห์ตลาดและคู่แข่ง (4) กลยุทธ์เพิ่มยอดขาย E-commerce

  ให้ใช้สกิลนี้ทุกครั้งที่ผู้ใช้พูดถึง: รายรับ/รายจ่าย, ยอดขาย, กำไร-ขาดทุน, dashboard การเงิน, สรุปการเงิน, ทำนายยอดขาย, วิเคราะห์คู่แข่ง, วิเคราะห์ตลาด, กลยุทธ์ธุรกิจ, อัปโหลดไฟล์ Excel/CSV, Google Sheets, ROAS, CAC, AOV, conversion rate, หรือ E-commerce metrics ใดๆ แม้ผู้ใช้จะไม่ได้พูดคำว่า "dashboard" หรือ "วิเคราะห์" โดยตรงก็ตาม
---

# Business Finance Dashboard Skill

สกิลนี้ช่วย Claude สร้างระบบวิเคราะห์การเงินธุรกิจแบบครบวงจรสำหรับเจ้าของธุรกิจ SME และธุรกิจทุกประเภท

---

## ความสามารถหลัก (Core Capabilities)

### 1. รับข้อมูลรายรับ-รายจ่าย
รับข้อมูลได้ 2 ช่องทางหลัก:
- **ไฟล์ Excel/CSV**: อ่านและ parse ข้อมูลอัตโนมัติด้วย xlsx skill — อ่าน `/mnt/skills/public/xlsx/SKILL.md` ก่อนเสมอ
- **Google Sheets**: ถ้าผู้ใช้ให้ link หรือถามถึง Sheets ให้ search_mcp_registry("google sheets") และ suggest connector ก่อน ไม่ต้องถามเพิ่ม

### 2. ผลลัพธ์ที่ต้องสร้างเสมอ (ทั้ง 2 อย่าง)

**A) Interactive HTML Dashboard** (แสดงใน chat):
- **KPI Cards**: รายรับรวม, รายจ่ายรวม, กำไรสุทธิ, อัตรากำไร (%) + E-commerce KPIs (ROAS, AOV, CAC ถ้ามีข้อมูล)
- **กราฟรายรับ-รายจ่ายรายวัน**: Bar chart
- **สัดส่วนรายจ่ายแต่ละหมวด**: Donut chart
- **เปรียบเทียบสัปดาห์ปัจจุบัน vs สัปดาห์ก่อน**: % เปลี่ยนแปลง
- **Forecast 30 วัน**: Line chart พร้อม confidence band
- **สถานะสุขภาพการเงิน**: สัญญาณไฟ (🟢🟡🔴) พร้อมคำอธิบาย

**B) ไฟล์ Excel สรุป** (ดาวน์โหลดได้):
- อ่าน `/mnt/skills/public/xlsx/SKILL.md` ก่อนสร้างเสมอ
- Sheet 1: ข้อมูลรายวัน (วันที่, รายรับ, รายจ่าย, กำไร)
- Sheet 2: สรุป KPI และ E-commerce metrics
- Sheet 3: ตาราง Forecast 30 วัน
- ใช้ formatting ที่อ่านง่าย: header สี, conditional formatting สำหรับกำไร/ขาดทุน

### 3. กราฟทำนายล่วงหน้า 1 เดือน (Forecasting)
ใช้วิธี:
- **Linear Trend**: คำนวณจากค่าเฉลี่ยและแนวโน้มย้อนหลัง
- **Seasonal Adjustment**: ปรับตามวันในสัปดาห์ (เช่น วันหยุดขายดีกว่า)
- **Confidence Band**: แสดงช่วง min-max ของการคาดการณ์
- แสดงผลเป็น Line chart พร้อม shaded area สำหรับ forecast zone

### 4. วิเคราะห์คู่แข่งและตลาด
- ค้นหาข้อมูลคู่แข่งด้วย web search (ถ้ามี)
- วิเคราะห์ตำแหน่งตลาด (Market Positioning)
- เปรียบเทียบจุดแข็ง-จุดอ่อน (SWOT ย่อ)
- ระบุโอกาสและภัยคุกคาม

### 5. เสนอกลยุทธ์ธุรกิจ
ปรับแต่งคำแนะนำตามประเภทธุรกิจ:
- กลยุทธ์เพิ่มรายได้
- การลดต้นทุนที่ยังรักษาคุณภาพ
- ช่องทางใหม่หรือกลุ่มลูกค้าใหม่
- KPI ที่ควรติดตามต่อไป

---

## ขั้นตอนการทำงาน (Workflow)

### Step 1: รับข้อมูล
- **Excel/CSV**: อ่านด้วย bash_tool หรือ xlsx skill
- **Google Sheets**: search_mcp_registry("google sheets") → suggest_connectors → อ่านข้อมูลผ่าน MCP
- จัดหมวดหมู่รายจ่าย E-commerce อัตโนมัติ:
  - ต้นทุนสินค้า (COGS) — ราคาทุน, ค่าขนส่งจากผู้ผลิต
  - ค่าโฆษณา — Meta Ads, Google Ads, TikTok Ads, Influencer
  - ค่าแพลตฟอร์ม — ค่า commission Shopee/Lazada, ค่า website
  - ค่าขนส่ง — ส่งถึงลูกค้า, คืนสินค้า
  - ค่าดำเนินงาน — เงินเดือน, ค่าเช่าโกดัง, อื่นๆ

### Step 2: คำนวณ metrics
```
กำไรขั้นต้น = รายรับ - COGS
กำไรสุทธิ = กำไรขั้นต้น - ค่าใช้จ่ายทั้งหมด
Gross Margin % = (กำไรขั้นต้น / รายรับ) × 100
ROAS = รายรับจากโฆษณา / ค่าโฆษณา
CAC = ค่าโฆษณา / จำนวนลูกค้าใหม่
AOV = รายรับรวม / จำนวนออเดอร์
```

### Step 3: สร้าง Interactive HTML Dashboard
ดูรายละเอียด design ใน "การออกแบบ Dashboard" ด้านล่าง

### Step 4: สร้างไฟล์ Excel สรุป
**อ่าน `/mnt/skills/public/xlsx/SKILL.md` ก่อนเสมอ** แล้วสร้างไฟล์ที่มี 3 sheets

### Step 5: Forecast 30 วัน
```javascript
function forecast(historicalData) {
  const avgDaily = mean(historicalData);
  const trend = linearRegression(historicalData); // slope per day
  const seasonal = calcWeekdayFactor(historicalData); // [จ,อ,พ,พฤ,ศ,ส,อา]
  return next30Days.map((day, i) => ({
    predicted: avgDaily * (1 + trend * i) * seasonal[day.getDay()],
    lower: predicted * 0.82,
    upper: predicted * 1.18
  }));
}
```

### Step 6: สรุปและกลยุทธ์
1. จุดเด่น 3 ข้อ ของสัปดาห์นี้
2. ประเด็นเสี่ยง 2-3 ข้อ (เช่น ROAS ต่ำ, CAC สูงเกิน)
3. คำแนะนำ E-commerce เฉพาะ (Upsell, Retargeting, ช่องทางใหม่)
4. Next Steps ที่ทำได้ภายใน 7 วัน

---

## KPI เฉพาะสำหรับ E-commerce (ต้องรวมไว้ใน Dashboard เสมอถ้ามีข้อมูล)

| Metric | สูตรคำนวณ | เกณฑ์ดี |
|---|---|---|
| ROAS | รายรับโฆษณา / ค่าโฆษณา | > 4x |
| CAC | ค่าโฆษณา / จำนวนลูกค้าใหม่ | ต่ำกว่า AOV × 0.3 |
| AOV | รายรับรวม / จำนวนออเดอร์ | ขึ้นอยู่กับประเภทสินค้า |
| Gross Margin | (รายรับ - ต้นทุนสินค้า) / รายรับ | > 40% สำหรับ online |
| Return Rate | ออเดอร์ที่คืน / ออเดอร์ทั้งหมด | < 5% |
| Repeat Purchase Rate | ลูกค้าซื้อซ้ำ / ลูกค้าทั้งหมด | > 30% คือดี |

ถ้าข้อมูลไม่มีบาง metric ให้แสดง "N/A — ต้องการข้อมูลเพิ่มเติม" แทนการซ่อนไว้

---

## การออกแบบ Dashboard (Design Guidelines)

```
สีหลัก:
- รายรับ: #10B981 (green)
- รายจ่าย: #EF4444 (red)  
- กำไร: #3B82F6 (blue)
- Forecast zone: rgba(59, 130, 246, 0.1)

Layout:
- Row 1: KPI Cards (4 cards)
- Row 2: กราฟรายรับ-รายจ่ายรายวัน (ซ้าย) + Pie chart หมวดรายจ่าย (ขวา)
- Row 3: Forecast chart เต็มความกว้าง
- Row 4: ตารางสรุปรายการ (optional)
```

---

## ตัวอย่างการตอบสนองต่อคำขอ

| ผู้ใช้พูดว่า | สิ่งที่ควรทำ |
|---|---|
| "อัปโหลด Excel ยอดขายมาให้" | อ่านไฟล์ → Dashboard + Excel output |
| "ดึงข้อมูลจาก Google Sheets" | search_mcp_registry → suggest Google Sheets connector |
| "ROAS ของฉันเป็นยังไง" | คำนวณ + แสดงใน dashboard + คำแนะนำโฆษณา |
| "จะขาดทุนไหมเดือนหน้า" | Forecast chart + วิเคราะห์ความเสี่ยง |
| "คู่แข่ง Shopee ของฉันเป็นยังไง" | web_search + วิเคราะห์ตลาด + กลยุทธ์ตอบโต้ |
| "ส่งออก Excel สรุปการเงิน" | สร้างไฟล์ .xlsx ด้วย xlsx skill → present_files |

---

## หมายเหตุสำคัญ

- **ภาษา**: ตอบเป็นภาษาไทยเสมอ (ยกเว้นผู้ใช้พูดภาษาอื่น)
- **ตัวเลข**: แสดงในรูปแบบไทย เช่น "฿15,000" หรือ "15,000 บาท"
- **คำแนะนำ**: ควรเป็นจริง ทำได้จริง ไม่ใช่แค่ทฤษฎี
- **Privacy**: ไม่เก็บหรือส่งข้อมูลทางการเงินออกไปภายนอก
- **Forecast accuracy**: แจ้งผู้ใช้เสมอว่าการทำนายเป็นเพียงประมาณการ ไม่ใช่การรับประกัน
