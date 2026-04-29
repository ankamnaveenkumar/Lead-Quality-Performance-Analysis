# 📊 Lead Quality & Performance Analysis

## 👤 Author

**Naveen Kumar**
Data Analyst

---

## 📌 Problem Statement

The objective of this analysis is to evaluate lead quality trends, identify key factors influencing performance, and uncover opportunities to improve lead quality by **20%**, enabling increased revenue (CPL from $30 → $33).

---

## 📂 Dataset Overview

* ~3,000 leads (each row represents one lead)
* Key features:

  * LeadCreated (date)
  * CallStatus (lead outcome)
  * WidgetName (ad creative)
  * PublisherZoneName (placement)
  * PublisherCampaignName (source)
  * PhoneScore & AddressScore (data quality)
  * Debt Level, State (user attributes)

### 🎯 Target Variable

**LeadQuality (Derived)**

* Good → Closed, EP Sent, EP Received, EP Confirmed
* Bad → Unable to Contact, Invalid Profile, Doesn’t Qualify
* Neutral → Unknown (excluded from analysis)

---

## ⚙️ Approach

* Data Cleaning (missing values, duplicates, formatting)
* Feature Engineering (binary LeadQuality)
* Exploratory Data Analysis (EDA)
* Segmentation Analysis
* Business Recommendations

---

## 📉 Key Insights

### 1. Declining Lead Quality Trend

* Lead quality dropped from **57.28% → 38.57%**
* Partial recovery in later period (~47.77%), but still below initial level
* Daily performance also declined (~35%)

👉 Indicates degradation in traffic quality over time

---

### 2. Debt Level Impact

* High Debt: **54.01%** (best)
* Medium Debt: **46.34%**
* Low Debt: **40.69%**
* Very High Debt: **25.49%** (worst)

👉 Mid-range debt users show highest conversion potential

---

### 3. Data Quality Signals

* Perfect PhoneScore: **51.02%**
* Poor PhoneScore: ~32–35%
* Perfect AddressScore: ~46.88%
* “Close” AddressScore: **24.44%**

👉 Verified contact data strongly improves lead quality

---

### 4. Campaign Performance

* Online campaign outperforms call center:

  * ~7x higher volume
  * +5% better quality

👉 Online funnel is more scalable and efficient

---

### 5. Widget (Ad Creative) Performance

* Best: ~45.71% quality
* Lowest: ~38–39%

👉 Creative design impacts user intent and conversion

---

### 6. Placement (Publisher Zone)

* TopLeft:

  * Higher volume (~7x)
  * Better quality (+5%)

👉 Placement position significantly affects performance

---

## 🚀 Business Recommendations

* 🎯 Target **Medium–High debt users**
* 📞 Prioritize leads with **high PhoneScore & AddressScore**
* 🌐 Scale **online campaigns**
* 🧩 Focus on high-performing creatives; remove low performers
* 📍 Allocate more traffic to **TopLeft placements**
* 🔄 Refresh campaigns to address declining trends

---

## 📈 Impact

* Current lead quality: **~46.6%**
* Target: **55%+ (20% improvement)**

✅ Achievable based on historical performance (Q1: 57.28%)

---

## 🧰 Tools Used

* Python / SQL / Excel / Power BI *(update based on your usage)*

---

## 📄 Full Report

Detailed analysis available in the `/report` folder.

---

## ✅ Conclusion

Lead quality decline is driven by multiple controllable factors including user segmentation, data quality, campaign source, and creative performance.

By optimizing these drivers, the business can significantly improve conversion rates and achieve higher revenue efficiency.
