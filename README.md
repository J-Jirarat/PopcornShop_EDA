# Final Project DS512/DS513 (Data Analytics): Popcorn Shop Permanent Branch Selection — Central Ladprao (2023–2025)

> **รายวิชา:** DS512 / DS513 — Data Analytics (Business Framing, Excel EDA, Statistical Hypothesis Testing & Tableau Executive Dashboard)  
> **Repository:** https://github.com/J-Jirarat/PopcornShop_EDA  
> **งานต่อเนื่อง (DS514/DS515 Python & Machine Learning):** [J-Jirarat/popcorn-sales-analytics](https://github.com/J-Jirarat/popcorn-sales-analytics)

### สมาชิกกลุ่ม (Team Members)

| ลำดับ | ชื่อ–นามสกุล | รหัสนักศึกษา | GitHub |
| :-: | :--- | :---: | :---: |
| 1 | น.ส.จิรารัตน์ จิตรอุดม | `69199160402` | [@J-Jirarat](https://github.com/J-Jirarat) |
| 2 | น.ส.เพ็ญภพ อบเชยเทศ | `69199160592` | [@ophenphop](https://github.com/ophenphop) |

---

## Executive Summary (What? → So what? → Now what?)

- **What? (ข้อค้นพบหลักจากชุดข้อมูลการขายจำลอง 3 ปี: `2023–2025`, `10,000` บิล, `2,538` ลูกค้า, `1,096` วัน)**
  - **Central Ladprao (Q4)** ทำยอดขายสุทธิสะสมสูงสุดอันดับ 1 ที่ **3,054,961.55 บาท** (เฉลี่ย **11,068.70 บาท/วัน**, ยอดเฉลี่ยต่อบิล **1,224.92 บาท**, โตสะสมปี `2023 → 2025` **+9.15%**) สูงกว่าอีก 3 สาขาเฉลี่ยรวม **+59,499 บาท/เดือน (+21.3%)** อย่างมีนัยสำคัญทางสถิติ (`p < 0.0001`, H3)
  - **Dusit Central Park — Silom (Q2)** เป็นจุดอ่อนของรอบปีอย่างมีนัยสำคัญ มียอดขายเฉลี่ย **254,072 บาท/เดือน** ต่ำกว่าอีก 3 ไตรมาสที่เหลือ **-54,325 บาท/เดือน (-17.6%)** (`p = 0.0003`, H2) และหลุดต่ำกว่าแถบ `-1 SD` บน Control Chart
  - จากการวิเคราะห์เชิงลึกใน **Tableau (`pop.twbx`)**: กลุ่มลูกค้าที่ซื้อต่อเนื่องครบทั้ง 3 ปี (`957` ราย = `37.7%`) สร้างรายได้ถึง **50.6%** (`5.37 ล้านบาท`), ลูกค้า **VIP Top 20%** (`508` ราย) ซื้อข้ามสาขาถึง **97.8%** และ **Central Ladprao ดึงสัดส่วนรายได้จาก VIP ได้สูงสุดใน 4 สาขาที่ 49.22%**
- **So what? (ความหมายเชิงธุรกิจตามกรอบ SMART)**
  - ความภักดีของลูกค้าเป็นแบบ **ติดแบรนด์ (Brand-driven)** มากกว่าติดทำเลเดียว (`85.0%` ของลูกค้าทั้งหมดและ `97.8%` ของลูกค้า VIP ตามซื้อข้ามหลายสาขา) ทำให้การเปลี่ยนจาก Pop-up หมุนเวียนเป็นร้านถาวรที่ **Central Ladprao** มีฐานลูกค้าประจำรองรับชัดเจน
  - ตัวขับเคลื่อนมูลค่าต่อบิลที่แท้จริงคือ **ปริมาณถุง (`r = 0.86`)** และ **ราคา/ขนาดถุง (`r = 0.42`)** ไม่ใช่ส่วนลดราคา โดยโปรโมชัน **Double Day ลด 5%** ไม่ช่วยเพิ่มยอดขายเฉลี่ยต่อบิล (`1,019` vs `1,064` บาท/บิล, `p = 0.5877`, H4)
  - ข้อควรระวังสำคัญ: Ladprao เปิดขายเฉพาะ **Q4** (ช่วงเทศกาล) ตลอด 3 ปี และชุดข้อมูลมีเฉพาะฝั่งรายได้ (ยังไม่มีค่าเช่า/ต้นทุน/ค่าแรง)
- **Now what? (ข้อเสนอแนะเพื่อตัดสินใจเปิดสาขาถาวร)**
  1. **อนุมัติ Central Ladprao เป็นสาขาถาวรแบบมีเงื่อนไข:** ตรวจสอบงบ Break-even (ค่าเช่า พนักงาน วัตถุดิบ) โดยทดสอบทั้งกรณีฐาน Q4 (`~339k บาท/เดือน`) และกรณีช่วงโลว์ซีซันนอก Q4 (`~254k–285k บาท/เดือน`) ก่อนเซ็นสัญญา
  2. **วางแผนสินค้าและโปรโมชันตั้งแต่วันแรก:** เน้นสต็อกรสขายดีของกลุ่มขาประจำ 3 ปีในลาดพร้าว (**Sweet Caramel**, **Choco**, **Salty**), **เลิกหว่านส่วนลด 5% Double Day** แล้วเปลี่ยนมาทำ **Upsell / Bundle จากถุง `300g` (`514 บาท/บิล`, `35%` ของบิล) ขยับเป็น `500g–800g` (`900–1,622 บาท/บิล`)**
  3. **ดึงฐานลูกค้าเก่าเข้าสาขาถาวรด้วย RFM & ตั้ง Gate Review:** ใช้กลุ่ม **Active Super-Fan (`212` ราย, `1.63 ล้านบาท`)** และกลุ่ม **Cooling/At Risk ที่เคยซื้อซ้ำ ≥ 4 ครั้ง (`555` ราย)** ทำแคมเปญเปิดตัวร้าน พร้อมตั้ง **Gate Review ครบ 3 เดือนแรก** (นอกช่วง Q4) และประเมินเป้าหมายตาม SMART ครบ **6 เดือน**

---

## 1. โจทย์ทางธุรกิจ (SMART Objectives — Popcorn Shop สาขาลาดพร้าว)

งานฝั่ง **DS512/DS513** ยึดตามกรอบ **SMART** ที่ทีมกำหนดร่วมกันทุกข้อ และใช้หลักฐานจากการวิเคราะห์ใน **Excel (`PopcornShop_EDA_Final.xlsx`)** และ **Tableau (`pop.twbx`)** ตรวจสอบทีละองค์ประกอบดังนี้:

| SMART | เป้าหมายทางธุรกิจของทีม (Popcorn Shop สาขาลาดพร้าว) | หลักฐานและผลการวิเคราะห์ในวิชา DS512/DS513 (Excel + Tableau) |
| :--- | :--- | :--- |
| **S — Specific** *(ชัดเจน)* | เปิดร้าน Popcorn แบบถาวร 1 สาขาที่ **Central Ladprao** โดยนำข้อมูลจาก Pop-up ทั้ง 4 สาขามากำหนดสินค้า ราคา และแผนสต็อก เพื่อสร้างยอดขายต่อเนื่องและฐานลูกค้าประจำ | **Central Ladprao** ชนะยอดขายรวมอันดับ 1 (**3.055 ล้านบาท**, สูงกว่าอีก 3 สาขาอย่างมีนัยสำคัญ `p < 0.0001`), ดึงรายได้จากลูกค้า VIP Top 20% สูงสุด (**49.22%**), พร้อมได้แผนสินค้าชัดเจน: รสหลัก (**Sweet Caramel, Choco, Salty**) และกลยุทธ์ Upsell จาก `300g → 500g–800g` แทนส่วนลด 5% |
| **M — Measurable** *(วัดผลได้)* | ตั้งเป้าให้ยอดขายสุทธิเฉลี่ยต่อวันเปิดขายใน 6 เดือนแรกสูงกว่าฐาน Pop-up ลาดพร้าวที่ปรับฤดูกาลแล้วอย่างน้อย **10%** และให้กำไรจากการดำเนินงานระดับสาขาเป็นบวกต่อเนื่องในเดือนที่ 4–6 พร้อมติดตามจำนวนลูกค้าและอัตราซื้อซ้ำทุกเดือน | กำหนดฐานอ้างอิงจริงจากข้อมูล: ฐาน Ladprao (Q4) = **11,069 บาท/วัน** (`339,440 บาท/เดือน`), ค่าเฉลี่ยทั้งปี 4 สาขา = **9,684 บาท/วัน** (`294,816 บาท/เดือน`), ฐานลูกค้าทั้งหมด `2,538` ราย และฐานขาประจำซื้อครบ 3 ปี `957` ราย (`50.6%` ของรายได้) — *หมายเหตุ: ชุดข้อมูลจำลองไม่มีต้นทุน/ค่าเช่า ทีมต้องนำฐานรายได้นี้ไปเทียบงบต้นทุนจริงเพื่อประเมินกำไรเดือนที่ 4–6* |
| **A — Achievable** *(มีความเป็นไปได้)* | ยอดขายสะสมและแนวโน้มการเติบโตเป็นหลักฐานเบื้องต้นที่สนับสนุนการเลือกทำเล แต่ต้องตรวจสอบว่ายอดขายคาดการณ์รองรับค่าเช่า พนักงาน วัตถุดิบ และค่าใช้จ่ายร้านถาวรได้ รวมถึงกำลังผลิตเพียงพอ โดยทดสอบกรณียอดขายต่ำกว่าแผนก่อนยืนยันเป้าหมาย | ยอดขายสะสม Ladprao โตต่อเนื่อง **+9.15%** (`2023 → 2025`, H1 `p = 0.0917` แนวโน้มบวกแต่ `n = 3 เดือน/ปี`), แต่ผล **H2 (`p = 0.0003`)** และ **Control Chart `±1 SD`** เตือนชัดว่าช่วงโลว์ซีซัน Q2 ยอดขายลดลงเหลือ `~254,072 บาท/เดือน` (`-17.6%`) → ใช้เป็นกรอบ **Downside Stress-Test** ก่อนยืนยันสัญญาเช่า |
| **R — Relevant** *(สอดคล้องกับธุรกิจ)* | สอดคล้องกับเป้าหมายเปลี่ยนจากการหมุนเวียน Pop-up มาเป็นร้านหลักที่ลูกค้ากลับมาซื้อได้สม่ำเสมอ ใช้จุดขายถาวรสร้างความสัมพันธ์กับลูกค้า และพัฒนารายได้พร้อมความสามารถในการทำกำไร | พิสูจน์จากข้อมูลว่าลูกค้า **85.0%** (และ **97.8%** ของลูกค้า VIP Top 20%) ซื้อข้ามสาขา 2–4 แห่ง และตาราง **RFM Heatmap** พบกลุ่มลูกค้าเก่าที่เคยซื้อประจำ (`Regular 4–5` & `Super-Fan 6+`) แต่ห่างหายไปเพราะร้านย้ายพื้นที่ (`Cooling/At Risk`) → ร้านถาวรตอบโจทย์การเปลี่ยนลูกค้ากลุ่มนี้กลับมาซื้อสม่ำเสมอ |
| **T — Time-bound** *(มีกรอบเวลา)* | เปิดร้านภายใน **90 วัน** นับจากอนุมัติแผนและงบลงทุน ติดตามผลรายเดือน ประเมินเบื้องต้นเมื่อครบ **3 เดือน** และประเมินผลตามเป้าหมายเมื่อครบ **6 เดือน** หลังเปิดร้าน | สอดคล้องกับข้อค้นพบเรื่อง **Q4 Seasonality Confounding** และความผันผวนรายเดือนบน Control Chart → การตั้ง **Gate Review ครบ 3 เดือนแรก** (นอกเทศกาล Q4) และประเมินเป้าครบ **6 เดือน** ช่วยวัดศักยภาพแท้จริงของทำเลลาดพร้าวได้อย่างเป็นระบบ |

---

## 2. เครื่องมือ โครงสร้างไฟล์งาน และการแสดงผลกราฟ (Tools, Deliverables & Visual Charts)

- **Microsoft Excel (`PopcornShop_EDA_Final.xlsx`):** 14 ชีต (เก็บชีตงานเดิมของเพื่อนครบ **11 ชีต** + เพิ่ม **3 ชีตใหม่** ที่ใช้สูตร Excel จริง `398` สูตร ตรวจสอบแล้ว `0 Error`) พร้อม **6 กราฟเนทีฟ Excel** (`Box & Whisker`, `Histogram`, `Scatter Plot` 2 กราฟ และ `Bar Chart` ขนาดถุง)
- **Tableau Desktop (`pop.twbx`):** Packaged Workbook ที่ฝังข้อมูลสะอาด (`sales_data.csv`, `10,000` แถว) ไว้ในไฟล์เดียว ประกอบด้วย **7 Worksheets + 1 Interactive Executive Dashboard (`Dashboard 1`)** (`FIXED LOD`, `RANK`, `Tableau Set`, `Dual Axis Control Chart ±1 SD`, `RFM Matrix`)
- **ภาพประกอบกราฟ (`figures/`):** รวมภาพกราฟสรุปครบทั้งฝั่ง Excel EDA และ Tableau BI เพื่อแสดงผลได้ทันทีบนหน้า GitHub README

```text
PopcornShop_EDA/
├── README.md                           # รายงานสรุปฝั่ง DS512/DS513 (ยึดกรอบ SMART ของทีม)
├── PopcornShop_EDA_Final.xlsx          # ไฟล์ Excel ครบชุด (14 ชีต + 6 กราฟเนทีฟ: EDA, Correlation, Scatter/Box Plot, Hypothesis Testing)
├── pop.twbx                            # Tableau Packaged Workbook (7 Worksheets + Dashboard 1: Executive Dashboard)
├── data/
│   └── sales_data.csv                  # ชุดข้อมูลการขายที่ทำความสะอาดแล้ว (10,000 แถว × 21 คอลัมน์)
└── figures/                            # ภาพกราฟสรุปผลสำหรับแสดงบน GitHub
    ├── 01_correlation_heatmap.jpg      # แผนภาพสหสัมพันธ์ Pearson vs. Spearman (สีฟ้า=บวก / สีแดง=ลบ)
    ├── 02_scatter_and_boxplot.png      # Scatter Plot (Volume r=0.86, Price r=0.42) & Boxplot ขนาดถุง 300g–1000g
    ├── 03_tableau_top3_tastes.png      # Tableau: Top 3 รสชาติขายดีของกลุ่มลูกค้าซื้อครบ 3 ปี
    ├── 04_tableau_vip_top20.png        # Tableau: สัดส่วนรายได้จากกลุ่ม VIP Top 20% แยกตามสาขา
    ├── 05_tableau_monthly_control.png  # Tableau: Monthly Sales Control Chart (±1 SD) 36 เดือน
    └── 06_tableau_rfm_heatmap.png      # Tableau: RFM Customer Matrix Heatmap 4×4 (2,538 ลูกค้า)
```

### รายการกราฟทั้งหมดในโฟลเดอร์งาน (`PopcornShop_EDA_Final.xlsx` & `pop.twbx`)

| แหล่งไฟล์ | ชื่อชีต / แดชบอร์ด | ชนิดกราฟ | รายละเอียดและสิ่งที่กราฟแสดง |
| :--- | :--- | :--- | :--- |
| `PopcornShop_EDA_Final.xlsx` | `Boxplot` | Box & Whisker Chart | `Net Sales Revenue (THB) by Area` — เปรียบเทียบการกระจายตัวและบิลเหมาของทั้ง 4 สาขา |
| `PopcornShop_EDA_Final.xlsx` | `Histogram` | Histogram (2 กราฟ) | แสดงการแจกแจงความถี่ของข้อมูลเชิงปริมาณ (เบ้ขวาสูง `Skewness = 4.13`) |
| `PopcornShop_EDA_Final.xlsx` | `Scatter_Box_Plots` | Scatter Plot (2 กราฟ) | `Volume vs. Net Sales (r = +0.86)` และ `Price/Bag vs. Net Sales (r = +0.42)` |
| `PopcornShop_EDA_Final.xlsx` | `Scatter_Box_Plots` | Bar Chart | `Average Net Sales per Order (THB) by Bag Size` — เทียบ AOV ขนาดถุง `300g → 1000g` |
| `pop.twbx` | `Total Sales`, `Total sales_Branch`, `Avg Daily` | KPI Cards (3 ชีต) | แถบตัวชี้วัดหลักบนแดชบอร์ด (`10.61M`, รายสาขา 4 แห่ง, เฉลี่ย `9,684 บ./วัน`) |
| `pop.twbx` | `top 3 tastes` | Ranked Bar Chart | Top 3 รสชาติขายดีของลูกค้าซื้อครบ 3 ปีแยกตามสาขา (`FIXED LOD + RANK`) |
| `pop.twbx` | `VIP Top 20% Customers` | 100% Stacked Bar | สัดส่วนรายได้จากลูกค้า VIP 508 รายแรกแยกตามสาขา (**Ladprao #1 = 49.22%**) |
| `pop.twbx` | `Monthly Sales Control` | Dual-Axis Control Chart | ยอดขายรายเดือน 36 เดือนพร้อม `Average Line` และแถบ `±1 SD` (เห็นพีค Q4 & ต่ำ Q2) |
| `pop.twbx` | `RFM` | 4×4 Matrix Heatmap | แบ่งลูกค้า `2,538` รายตาม `Recency × Frequency` ระบายสีตาม `Monetary` |
| `pop.twbx` | `Dashboard 1` | Executive Dashboard | แดชบอร์ดรวมผู้บริหารแบบโต้ตอบได้ เชื่อมแถบ KPI และกราฟวิเคราะห์ครบทั้ง 4 ชีต |

### ตัวอย่างการแสดงผลกราฟสำคัญ (Visual Previews)

#### 1) การวิเคราะห์สหสัมพันธ์ (Correlation) และ Scatter Plot + Boxplot ขนาดถุง
![Correlation Heatmap Pearson vs Spearman](figures/01_correlation_heatmap.jpg)
![Scatter Plots and Bag Size Boxplot](figures/02_scatter_and_boxplot.png)

#### 2) แผนภูมิเชิงลึกจาก Tableau Executive Dashboard (`pop.twbx`)

| Top 3 รสชาติขาประจำ 3 ปี (`top 3 tastes`) | สัดส่วนรายได้ VIP Top 20% (`VIP Top 20% Customers`) |
| :---: | :---: |
| ![Top 3 Tastes by Branch](figures/03_tableau_top3_tastes.png) | ![VIP Top 20% Revenue Share](figures/04_tableau_vip_top20.png) |

| Monthly Sales Control Chart `±1 SD` (`Monthly Sales Control`) | RFM Customer Matrix Heatmap 4×4 (`RFM`) |
| :---: | :---: |
| ![Monthly Sales Control Chart](figures/05_tableau_monthly_control.png) | ![RFM Matrix Heatmap](figures/06_tableau_rfm_heatmap.png) |

---

## 3. Data Dictionary (`SalesData` — 10,000 แถว × 21 คอลัมน์)

| # | ชื่อคอลัมน์ | ชนิดข้อมูล | ช่วงค่า / รายละเอียด | บทบาทในการวิเคราะห์ |
| :-: | :--- | :--- | :--- | :--- |
| 1 | `Source.Name` | Text | ชื่อไฟล์รายปี `Y2023`–`Y2025` (3 ค่า) | อ้างอิงแหล่งรวมข้อมูล |
| 2 | `Order ID` | String | `ORD0000001`–`ORD0010000` (`10,000` ค่าไม่ซ้ำ) | Primary Key นับจำนวนบิลและตรวจข้อมูลซ้ำ |
| 3 | `Order Date` | Date | `2023-01-01` ถึง `2025-12-31` (`1,096` วัน) | สร้างอนุกรมเวลา 36 เดือน, `Avg Daily Sales` และ `Recency` |
| 4 | `Year` | Integer | `2023`, `2024`, `2025` | วัดการเติบโตรายปีและคัดลูกค้าซื้อครบ 3 ปี |
| 5 | `Month` | Categorical | `Jan`–`Dec` (12 เดือน) | รวมยอดรายเดือนสำหรับ Control Chart และ T-Test |
| 6 | `Date` | Integer | `1`–`31` | วันที่ในเดือน |
| 7 | `Customer ID` | String | `CUS00001`–`CUS02538` (`2,538` ราย) | Entity Key หลักสำหรับ Repeat Rate, VIP Top 20% และ RFM |
| 8 | `Customer Name` | Categorical | 30 ชื่อ (ซ้ำข้ามลูกค้าได้) | ข้อมูลประกอบ (ไม่ใช้ระบุตัวตนลูกค้า) |
| 9 | `Customer Surname` | Categorical | 25 นามสกุล (ซ้ำข้ามลูกค้าได้) | ข้อมูลประกอบ (ไม่ใช้ระบุตัวตนลูกค้า) |
| 10 | `Popcorn Bag Size` | Ordinal | `300g`, `500g`, `800g`, `1000g` | วิเคราะห์ขนาดถุงและโอกาสทำ Upsell |
| 11 | `Popcorn Taste` | Nominal | 9 รสชาติ (`Sweet Caramel`, `Choco`, `Salty`, `SweetCorn`, `Mala`, `Truffle`, `Paprika`, `Plain`, `Strawberry`) | หารสชาติขายดี Top 3 ของแต่ละสาขา |
| 12 | `Volume (Bag)` | Integer | `1`–`35` ถุง/บิล | ปัจจัยสัมพันธ์สูงสุดกับยอดขายต่อบิล (`r = 0.86`) |
| 13 | `Province` | Constant | `Bangkok` (1 ค่า) | ค่าคงที่ทุกแถว |
| 14 | `Store` | Nominal | `Central Ladprao`, `Siam Paragon`, `Central Rama9`, `Dusit Central Park` | ชื่อศูนย์การค้าของแต่ละ Pop-up |
| 15 | `Area` | Nominal | `Ladprao` (Q4), `Siam` (Q1), `Ratchada` (Q3), `Silom` (Q2) | พื้นที่หมุนเวียน 4 สาขาสำหรับเปรียบเทียบและคัดเลือก |
| 16 | `Double Day Flag` | Binary | `No` (`9,689` บิล) / `Yes` (`311` บิล) | ทดสอบประสิทธิผลโปรโมชัน Double Day (H4) |
| 17 | `Price (THB)/Bag` | Numeric | `120`–`599` บาท/ถุง | สัมพันธ์ระดับปานกลางกับยอดขายต่อบิล (`r = 0.42`) |
| 18 | `Sales Revenue (THB)` | Numeric | `120`–`19,767` บาท | ยอดขายก่อนหักส่วนลด (`Volume × Price`) |
| 19 | `Discount` | Numeric | `0.00` (0%) หรือ `0.05` (5%) | สัมพันธ์ 1:1 กับ `Double Day Flag` (`r = -0.01` กับยอดบิล) |
| 20 | `Net Price (THB)/Bag` | Numeric | `114`–`599` บาท/ถุง | ราคาสุทธิต่อถุงหลังส่วนลด (`Price × (1 - Discount)`) |
| 21 | `Net Sales Revenue (THB)` | Numeric | `114`–`19,767` บาท | **ตัวแปรเป้าหมายหลัก** สำหรับ EDA, Hypothesis Testing และ Tableau |

---

## 4. Excel EDA, Correlation & Visual Diagnostics (`PopcornShop_EDA_Final.xlsx`)

### 4.1 ตรวจสอบคุณภาพข้อมูล (`EDA_Quality_Corr`)
- **ความครบถ้วน:** `10,000` แถว × `21` คอลัมน์, `0` ค่าว่าง (`COUNTBLANK = 0`), `0` บิลซ้ำ, ครบ `1,096` วันทำการ (`2023-01-01` ถึง `2025-12-31`) โดยซ่อมค่า `Order Date` ที่สลับวัน/เดือนในชีต `SalesData` เรียบร้อยแล้ว
- **ความถูกต้องของสูตร:** `SUM(Net Sales Revenue) = 10,613,367.55 บาท` ตรงกับ `Volume × Net Price` ทุกแถว และคงชีตเดิมของเพื่อนครบทั้ง **11 ชีต** (`Descriptive Stat.`, `Boxplot`, `Histogram`, `Pearson's&Correlation`)

### 4.2 สรุปผลประกอบการ 4 สาขา (2023–2025)

| สาขา (`Area`) | ศูนย์การค้า (`Store`) | ไตรมาสที่เปิด | จำนวนบิล | ยอดขายรวม 3 ปี (บาท) | เฉลี่ยต่อบิล (บาท) | ปี 2023 (บาท) | ปี 2025 (บาท) | เติบโต 23→25 |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Ladprao** | **Central Ladprao** | **Q4** | 2,494 | **3,054,961.55** | **1,224.92** | 987,870.65 | **1,078,281.05** | **+9.15%** |
| **Siam** | Siam Paragon | Q1 | 2,502 | 2,702,689.75 | 1,080.21 | 904,967.30 | 911,596.25 | +0.73% |
| **Ratchada** | Central Rama9 | Q3 | 2,502 | 2,569,068.35 | 1,026.81 | 812,894.25 | 852,119.10 | +4.83% |
| **Silom** | Dusit Central Park | Q2 | 2,502 | 2,286,647.90 | 913.93 | 743,094.65 | 776,636.55 | +4.51% |

### 4.3 การคัดเลือกตัวแปรด้วย Correlation (`=CORREL`) → Scatter Plot & Box Plot (`Scatter_Box_Plots`)
- **`Volume (Bag)` vs. `Net Sales Revenue`:** **`r = +0.86`** *(สัมพันธ์ทางบวกสูงมาก → สร้าง Scatter Plot 1)*
- **`Price (THB)/Bag` vs. `Net Sales Revenue`:** **`r = +0.42`** *(สัมพันธ์ทางบวกปานกลาง → สร้าง Scatter Plot 2)*
- **`Discount` vs. `Net Sales Revenue`:** **`r = -0.01`** *(ไม่มีความสัมพันธ์ → คัดออกไม่นำไปพล็อต)*
- **การกระจายตัวและขนาดถุง (ดูคู่ชีต `Boxplot` และ `Histogram`):** ข้อมูลระดับบิลเบ้ขวาสูง (`Net Sales Skewness = 4.13`, `Volume Skewness = 3.02`) โดยถุง **`300g`** มีจำนวนบิลมากที่สุด (`35%`) แต่เฉลี่ยเพียง **514 บาท/บิล** ขณะที่ **`500g`** = **900 บาท/บิล**, **`800g`** = **1,622 บาท/บิล** และ **`1000g`** = **1,981 บาท/บิล** → ชี้โอกาส **Upsell** ชัดเจน

---

## 5. Statistical Hypothesis Testing (`Hypothesis_Testing`, $\alpha = 0.05$)

ทดสอบสมมติฐาน **4 ข้อ** (2 คำถามหลักจากทีม + 2 คำถามเสริม) ด้วยสูตร **`=T.TEST(..., 2, 3)` (Welch Two-Sample t-Test)** บนตารางสรุปรายเดือน 36 เดือน (`2023–2025`):

| รหัส | คำถามสมมติฐาน | กลุ่มที่เปรียบเทียบ | ค่าเฉลี่ยกลุ่ม 1 vs. กลุ่ม 2 | `p-value` (`=T.TEST`) | ผลการตัดสินใจ ($\alpha = 0.05$) | ข้อสรุปเชิงธุรกิจ |
| :---: | :--- | :--- | :---: | :---: | :---: | :--- |
| **H1** | **สาขาลาดพร้าวมีอัตราเติบโตจริงหรือไม่?** | Ladprao ปี 2025 (3 เดือน) vs. ปี 2023 (3 เดือน) | `359,427` vs. `329,290` บ./เดือน (`+9.15%`) | `0.0917` | **Fail to reject $H_0$** | ยอดขายโตสะสมจริง `+30,137` บ./เดือน แต่มีเพียง 3 เดือนต่อปีจึงยังไม่ถึง `p < 0.05` → ต้องติดตามผลต่อหลังเปิดร้านถาวร |
| **H2** | **ไตรมาส 2 (สาขาสีลม) เป็นปัญหาจริงหรือไม่?** | Q2 Silom (9 เดือน) vs. Q1, Q3, Q4 (27 เดือน) | `254,072` vs. `308,397` บ./เดือน (`-17.6%`) | **`0.0003`** | **Reject $H_0$** | **เป็นปัญหาจริงอย่างมีนัยสำคัญ!** ยอดขายต่ำกว่าช่วงอื่น `-54,325` บ./เดือน ต้องเตรียมแผนรับมือโลว์ซีซัน Q2 |
| **H3** | **สาขา Central Ladprao (Q4) สูงกว่าอีก 3 สาขาจริงหรือไม่?** | Ladprao Q4 (9 เดือน) vs. อีก 3 สาขา (27 เดือน) | `339,440` vs. `279,941` บ./เดือน (`+21.3%`) | **`< 0.0001`** | **Reject $H_0$** | สูงกว่าอย่างมีนัยสำคัญ (`+59,499` บ./เดือน) หนุนการเลือก Ladprao เป็นสาขาหลัก (หมายเหตุฤดูกาล Q4 ควบคู่) |
| **H4** | **โปรฯ Double Day ลด 5% ช่วยเพิ่มยอดต่อบิล (AOV) จริงหรือไม่?** | Double Day AOV (36 เดือน) vs. วันปกติ AOV (36 เดือน) | `1,019.48` vs. `1,063.60` บ./บิล | `0.5877` | **Fail to reject $H_0$** | ไม่ช่วยเพิ่มมูลค่าต่อบิล → ควรหยุดส่วนลด 5% แล้วเปลี่ยนงบไปทำโปรฯ อัปไซส์ถุงใหญ่ (500g–800g) แทน |

---

## 6. Tableau Executive Dashboard (`pop.twbx`) — 4 โจทย์วิเคราะห์เชิงลึก

สร้างแดชบอร์ดสรุปสำหรับผู้บริหาร (`Executive Dashboard`) โดยใช้ฟีเจอร์ระดับ Advance ของ Tableau (`FIXED LOD`, `RANK`, `Tableau Set`, `Dual Axis Control Chart`, `RFM Matrix`) พร้อมแถบ KPI ด้านบน (**Total Sales `10.61M`**, **Branch KPI Bar `3.05M | 2.70M | 2.57M | 2.29M`**, **Avg Daily `9,684 บ./วัน`**):

1. **Top 3 Best-Selling Tastes by Branch — 3-Year Loyal Customers (`top 3 tastes`)**
   - **เทคนิค:** `{ FIXED [Customer ID] : COUNTD(YEAR([Order Date])) } = 3` คู่กับ `RANK(SUM([Net Sales Revenue (THB)]))` (`Compute Using > Pane across`, Filter `1–3`)
   - **ข้อค้นพบ:** ลูกค้าที่ซื้อครบทั้ง 3 ปี (`957` ราย = `37.7%`) ทำรายได้ถึง **50.6%** (`5.37 ล้านบาท`) โดย **Sweet Caramel** (#1) และ **Choco** (#2) ชนะทุกสาขา ส่วนอันดับ #3 ต่างกันตามพื้นที่ (**Ladprao & Silom = Salty** | **Siam & Ratchada = SweetCorn**)
2. **VIP (Top 20%) Revenue Share by Branch (`VIP Top 20% Customers`)**
   - **เทคนิค:** Tableau Set (`Top 508 Customers by SUM(Net Sales)`) + Quick Table Calc `Percent of Total`
   - **ข้อค้นพบ:** ลูกค้า VIP Top 20% สร้างรายได้ **45.6%** ของทั้งร้าน, ซื้อข้ามสาขาถึง **97.8%**, และ **Central Ladprao มีสัดส่วนรายได้จากลูกค้า VIP สูงที่สุดใน 4 สาขา (`49.22%`)** รองลงมาคือ Siam (`46.65%`), Ratchada (`42.93%`) และ Silom (`42.71%`)
3. **Monthly Sales Control Chart ±1 SD (`Monthly Sales Control`)**
   - **เทคนิค:** Continuous 36-Month Dual Axis (Line + Highlight Circles) + `Average Line` (`294,816 บาท/เดือน`) + `Distribution Band ±1 SD` (`256,898 – 332,734 บาท/เดือน`)
   - **ข้อค้นพบ:** แสดงจังหวะยอดขาย **Ladprao Q4** พุ่งทะลุแถบบน `+1 SD` (สูงสุด `Oct 2025 = 374,523 บาท`) และ **Silom Q2** ร่วงต่ำกว่าแถบล่าง `-1 SD` (ต่ำสุด `Jun 2023 = 213,778 บาท`) สอดคล้องกับผลทดสอบ H2 และ H3
4. **RFM Customer Matrix Heatmap (`RFM`)**
   - **เทคนิค:** 4×4 Heatmap ด้วย `FIXED LOD` แยก `Recency Tier` (`0-90d`, `91-180d`, `181-365d`, `>365d`) × `Frequency Tier` (`6+`, `4-5`, `2-3`, `1`) ระบายสีตาม `Monetary` ครบทั้ง `2,538` ราย
   - **ข้อค้นพบ:** กลุ่มหัวหอก **Active Super-Fan (`212` ราย)** ทำเงินสูงสุด **`1,627,736 บาท`** และพบกลุ่ม **ขาประจำเก่า (`Cooling / At Risk` ที่ซื้อ ≥ 4 บิล)** กว่า `555` ราย มูลค่ารวมกว่า `2.84 ล้านบาท` ซึ่งเป็นเป้าหมาย CRM หลักตอนเปิดตัวสาขาถาวรที่ลาดพร้าว

---

## 7. ข้อจำกัดของข้อมูล & การต่อยอดสู่วิชา DS514/DS515

- **ข้อจำกัดสำคัญ 2 ประการ (แจ้งผู้บริหารอย่างโปร่งใส):**
  1. **Seasonality Confounding:** ทั้ง 4 สาขาเปิดหมุนเวียนคนละไตรมาส ทำให้ยังแยกผลของ "ทำเล Central Ladprao" ออกจาก "เทศกาล Q4" ได้ไม่ขาด 100% จึงต้องใช้ **Gate Review เดือนที่ 3** (ช่วงนอก Q4) ตามแผน SMART
  2. **ไม่มีข้อมูลฝั่งต้นทุน/กำไร:** ชุดข้อมูลจำลองนี้มีเฉพาะยอดขายสุทธิ ยังไม่มีค่าเช่าพื้นที่ ค่าแรง และต้นทุนวัตถุดิบ จึงต้องนำฐานรายได้ไปประกอบแผนการเงินก่อนยืนยันเป้ากำไรเดือนที่ 4–6
- **การต่อยอดในวิชา DS514/DS515 (Data Science & ML):** นำชุดข้อมูลเดียวกันไปสร้างโมเดลพยากรณ์ยอดขายรายสัปดาห์ (**Pooled Weekly Ridge Regression**, `Test R² = 0.620`, ลด MAE ลง **37.3%** เฉพาะสาขาลาดพร้าว) เพื่อใช้วางแผนสต็อกและกรอบความเสี่ยงขาลง (`±1 RMSE ≈ ±13,000 บาท/สัปดาห์`) บน [J-Jirarat/popcorn-sales-analytics](https://github.com/J-Jirarat/popcorn-sales-analytics)
