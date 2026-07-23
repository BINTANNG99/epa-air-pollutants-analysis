# Comprehensive Spatiotemporal Analysis and Visualization of EPA Hazardous Air Pollutants (1990–2017)

Proyek ini menganalisis data Hazardous Air Pollutants (HAP) EPA tahun 1990–2017, mulai dari pengunduhan dan pembersihan data hingga analisis tren, korelasi, Treemap, WordCloud, Calplot, dan UMAP.

## Status

**FINISHED**: seluruh pipeline utama telah tersedia dan tidak memiliki error tersimpan pada notebook.

## Struktur

```text
EPA-HAP-Analysis/
├── .gitignore
├── README.md
├── requirements.txt
└── notebooks/
    └── EPA_HAP_Analysis.ipynb
```

## Instalasi

```bash
pip install -r requirements.txt
```

Jalankan notebook dari awal sampai akhir. Dataset diunduh melalui KaggleHub dan tidak disertakan dalam repositori. Jika dijalankan di luar Google Colab, sesuaikan path `/content/epa_hap_daily_summary.csv` dengan lokasi dataset pada komputer Anda.
