REES46 gerçek platform verisi üzerinde ETL, SQL analizi ve RFM segmentasyonu uygulanarak müşteri churn riski analiz edildi.

🌐 **[Proje Sayfası](https://erce17.github.io/ecommerce-churn-analysis)** · 📄 **[Rapor (PDF)](https://erce17.github.io/ecommerce-churn-analysis/reports/churn_analiz_raporu.pdf)**

---

## Proje Özeti

112.610 müşteri kaydı ve 276 değişken içeren gerçek bir e-ticaret platformu verisi üzerinde uçtan uca bir analitik süreç tasarlandı. Ham veri ETL pipeline'ı ile SQLite veritabanına aktarıldı; SQL sorguları ile RFM bazlı churn risk segmentasyonu yapıldı.

| Metrik | Değer |
|---|---|
| Veri seti | 112.610 müşteri × 276 değişken |
| Genel churn oranı | %32,08 |
| Yüksek risk segmenti churn oranı | %61,64 |
| Analiz edilen segment sayısı | 4 |

---

## Temel Bulgular

- **Churn bir harcama problemi değil, bağlılık problemidir.** Churn eden müşterilerin ortalama harcaması (273 CU) aktif müşterileri geçmesine karşın müşteri değeri (49 CU) aktif müşterilerin (142 CU) çok gerisinde kalmaktadır.
- **En sık alışveriş yapan segment en yüksek churn riskini taşımaktadır.** 15–30 satın alma ortalamasına sahip segmentte churn oranı %51,37'ye ulaşmaktadır.
- **Harcama arttıkça churn riski de artmaktadır.** Premium segment (500+ CU) %37,08 ile en yüksek churn oranına sahip harcama grubudur.
- **Yüksek Risk segmenti (34.141 müşteri, %61,64 churn)** platformun en acil retention hedefidir.

---

## Analitik Pipeline

Ham CSV (276 değişken)

│

▼

[ ETL — Python ]

Değişken seçimi (24 kolon)

│

▼

[ SQLite — churn.db ]

SQL sorguları & RFM skorlama

│

▼

[ Görselleştirme — Python ]

5 karar destek grafiği

│

▼

[ Rapor & Showcase Sayfası ]


---

## Kullanılan Teknolojiler

![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=flat&logo=python&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat&logo=sqlite&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557c?style=flat)
![Seaborn](https://img.shields.io/badge/Seaborn-4c72b0?style=flat)

- **ETL:** Python, Pandas, SQLAlchemy
- **Veritabanı:** SQLite
- **Analiz:** SQL (CTE, Window Functions)
- **Görselleştirme:** Matplotlib, Seaborn
- **Ortam:** Jupyter Notebook, uv

---

## Proje Yapısı

ecommerce-churn-analysis/

├── data/

│   ├── raw/                   # Ham veri (git ignore)

│   └── processed/             # churn.db — SQLite veritabanı

├── notebooks/

│   ├── 01_etl.ipynb           # ETL pipeline

│   ├── 02_sql_analysis.ipynb  # SQL sorguları & RFM segmentasyonu

│   └── 03_visualization.ipynb # Görselleştirmeler

├── reports/

│   ├── churn_analiz_raporu.pdf

│   ├── 01_churn_dagilimi.png

│   ├── 02_davranis_karsilastirmasi.png

│   ├── 03_satin_alma_segmenti.png

│   ├── 04_harcama_segmenti.png

│   └── 05_rfm_risk_segmentasyonu.png

├── index.html                 # Showcase sayfası

└── pyproject.toml

---

## Kurulum

```bash
# Projeyi klonla
git clone https://github.com/erce17/ecommerce-churn-analysis.git
cd ecommerce-churn-analysis

# Bağımlılıkları yükle (uv gerekli)
uv sync

# Jupyter'ı başlat
uv run jupyter notebook
```

Veri seti: [REES46 E-Commerce Dataset — Kaggle](https://www.kaggle.com/datasets/fridrichmrtn/e-commerce-churn-dataset-rees46)

---
