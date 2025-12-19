# 🏦 Bank Kreditlari Bo‘yicha Risk Analitikasi (EDA)

## Loyiha haqida
Ushbu **case study** real biznes holatida **Exploratory Data Analysis (EDA)** qanday qo‘llanilishini ko‘rsatish maqsadida ishlab chiqilgan. Loyiha bank va moliyaviy xizmatlar sohasida **risk analitikasi** asoslarini tushunishga yordam beradi.

Asosiy e’tibor — **kredit berishda pul yo‘qotish xavfini kamaytirish**, ya’ni qarz oluvchining kreditni qaytara olmaslik ehtimolini oldindan aniqlashga qaratilgan.

---

## 🎯 Loyiha maqsadi
- Kreditni **to‘lashda qiynalishi mumkin bo‘lgan mijozlarni aniqlash**
- Quyidagi qarorlarni qabul qilishga yordam beruvchi pattern’larni topish:
  - Kreditni rad etish
  - Kredit summasini kamaytirish
  - Riskli mijozlar uchun foiz stavkasini oshirish
- Kreditni **qaytara oladigan mijozlarning noto‘g‘ri rad etilishini oldini olish**

---

## 📂 Ma’lumotlar to‘plami
**Current Loan Application Data** — bankka kredit uchun murojaat qilgan mijozlar haqidagi ma’lumotlar.

---

## 🔍 Ma’lumotlarni ko‘zdan kechirish va tozalash (Inspection & Cleaning)

### 🧹 Missing Data Analysis
Ma’lumotlar tahlilidan so‘ng quyidagi yondashuvlar qo‘llanildi:

- **50% dan ortiq missing qiymatga ega ustunlar** olib tashlandi
- **13% yoki undan kam missing qiymatlar**:
  - sonli ustunlar → `mean` / `median`
  - kategoriyali ustunlar → `mode`
- **20% – 50% oralig‘idagi kategoriyali ustunlar**:
  - yangi kategoriya: `Unknown`

---

### 🔄 Data Type Correction
- Credit Bureau’ga yuborilgan so‘rovlar soni (`float`) → `int`
- `DAYS_*` ustunlari va `CNT_FAM_MEMBERS` → `int`

---

### 📏 Data Standardization
- `DAYS_*` ustunlaridagi **manfiy qiymatlar** → `absolute value`
- `DAYS_BIRTH` asosida **yosh (Age)** ustuni yaratildi
- Barcha `DAYS_*` ustunlari **yil** ko‘rinishiga o‘tkazildi
- `CODE_GENDER` ustunidagi `XNA` → `NaN`

---

## 🚨 Outlier Analysis

### 💰 AMT_INCOME_TOTAL
`AMT_INCOME_TOTAL` ustunida juda yuqori daromad qiymatlari mavjud. Daromad insondan insonga farq qilishi mumkin bo‘lsa-da, haddan tashqari katta qiymatlar tahlil natijalariga salbiy ta’sir qiladi.  
![Income Outliers](images/clients_income.png)


---

### 🏢 DAYS_EMPLOYED
Ba’zi yozuvlarda ish staji **1000 yilga yaqin** ko‘rsatilgan, bu esa mantiqan noto‘g‘ri.  
![Income Outliers](images/employement_duration.png)


---

## 📊 Binning (Yosh guruhlarga ajratish)
Mijozlar yoshi quyidagi guruhlarga bo‘lindi:
- 25 yoshgacha
- 25–40
- 40–60
- 60 yoshdan yuqori

Bu yondashuv defolt holatlari qaysi yosh guruhida ko‘proq ekanini aniqlashga yordam berdi.
![Income Outliers](images/age_group.png)
![Income Outliers](images/income_group.png)
Muvozanatsizlik foizi
![Income Outliers](images/percentage.png)



---

## ⚖️ Imbalance Analysis
`TARGET` ustuni:
- `1` → defolter
- `0` → kreditni qaytargan mijoz

Natijalar:
- **8% — defolter**
- **92% — kreditni qaytargan**

Ma’lumotlar **imbalanced dataset** hisoblanadi.  
Shuning uchun:
- Defolterlar uchun alohida dataframe
- Kreditni qaytarganlar uchun alohida dataframe yaratildi

---

## 📈 Univariate Analysis

### 🔹 Categorical
![Income Outliers](images/contract.png)

- **Cash loan** turidagi kreditlarda defolt holatlari ko‘proq uchraydi

### 🔹 Numerical
![Income Outliers](images/age.png)

- Defolterlar asosan **25–40 yosh oralig‘ida**
- 40 yoshdan keyin defolt holatlari kamayadi
![Income Outliers](images/total_income.png)
  
- Past daromadli mijozlarda defolt ehtimoli yuqori

---

## 🔗 Correlation Analysis
![Income Outliers](images/correlation.png)

- `AMT_CREDIT` ustuni:
  - `AMT_ANNUITY`
  - `AMT_GOODS_PRICE`

bilan kuchli korrelyatsiyaga ega.

---

## 🔀 Bivariate Analysis

### 🧩 Categorical – Categorical
![Income Outliers](images/categorical.png)

- **Single** va **Civil marriage** holatidagi mijozlarda defolt ehtimoli yuqori
- Ijarada yoki ota-onasi bilan yashovchi mijozlar ko‘proq riskga ega
![Income Outliers](images/income_type.png)
- Cash loan eng ko‘p tanlangan kredit turi va defolt ehtimoli yuqori

---

### 🧩 Categorical – Continuous
![Income Outliers](images/credit_amount.png)

- Biznesmenlar yuqori kredit summasini olishga moyil
- Maternity leave daromad turidagi mijozlar katta kredit olib, ko‘proq defolt qiladi
![Income Outliers](images/education_type.png)
- Academic degree yoki Higher education darajasiga ega mijozlarda deyarli defolt yo‘q

---

### 📐 Continuous – Continuous
![Income Outliers](images/credit_amount2.png)
![Income Outliers](images/credit_amount3.png)

- Kredit summasi, annuitet va tovar narxi oshgani sari:
  - defolt ehtimoli kamayadi
- Eng yuqori risk:
  - past kredit summasi
  - past annuitet
  - past goods price

---

## ✅ Xulosa
Ushbu EDA orqali:
- Riskli mijozlar profili aniqlandi
- Kredit berish qarorlarini yaxshilash imkoniyati yaratildi
- Bank uchun moliyaviy yo‘qotishlarni kamaytirish yo‘llari ko‘rsatildi

---

## 👤 Muallif
**Mirodil Mavlonov**  
Data Analytics | EDA | Banking Risk Analysis
