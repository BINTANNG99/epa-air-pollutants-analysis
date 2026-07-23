# Analisis Spasiotemporal Hazardous Air Pollutants EPA di Amerika Serikat (1990-2017)

Exploratory Data Analysis (EDA) terhadap data *Hazardous Air Pollutants* (HAP) EPA di Amerika Serikat. Analisis mencakup pembersihan data, tren tahunan, distribusi konsentrasi, korelasi, visualisasi interaktif, dan pemetaan geografis.

## Status

**FINISHED: Core Functionality Complete**

Alur pengambilan data, pembersihan, analisis, dan visualisasi telah tersedia. Notebook masih memerlukan pembersihan akhir sebelum publikasi formal.

## Versi Proyek

Repositori ini merupakan **versi 2 dari [EPA-HAP-Analysis](https://github.com/BINTANNG99/EPA-HAP-Analysis)**.

Pada akun yang sama juga terdapat [air-pollutants-analysis](https://github.com/BINTANNG99/air-pollutants-analysis) dengan topik yang beririsan. Saat diperiksa, kedua repositori tersebut belum memiliki file yang dapat dibandingkan, sehingga kesamaan kode belum dapat dipastikan.

## Fitur

- Mengunduh dataset EPA HAP melalui KaggleHub.
- Membersihkan duplikasi dan kolom yang tidak digunakan.
- Menganalisis tren konsentrasi polutan per tahun.
- Membuat boxplot dan heatmap korelasi.
- Membuat treemap dan word cloud.
- Memvisualisasikan distribusi waktu secara polar.
- Membuat peta titik dan heatmap interaktif dengan Folium.

## Struktur Repositori

```text
epa-hap-analysis-v2/
├── .gitignore
├── README.md
├── requirements.txt
└── notebook_analisis_polutan.ipynb
```

Dataset CSV tidak disertakan dalam repositori.

## Instalasi

```bash
python -m venv .venv
pip install -r requirements.txt
```

## Menjalankan Notebook

```bash
jupyter notebook notebook_analisis_polutan.ipynb
```

Notebook dibuat dengan alur Google Colab dan menggunakan path `/content/`. Jika dijalankan secara lokal, sesuaikan proses penyalinan dan lokasi `epa_hap_daily_summary.csv`.

## Sumber Data

Dataset diunduh melalui KaggleHub:

```text
epa/hazardous-air-pollutants
```

Hak dan ketentuan penggunaan dataset mengikuti pemilik dan halaman dataset aslinya.
