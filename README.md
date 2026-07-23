# Spatiotemporal Analysis and Multidimensional Visualization of EPA Hazardous Air Pollutants

Proyek ini berisi analisis data ringkasan harian Hazardous Air Pollutants (HAP) dari EPA pada periode 1990-2017. Analisis yang saya lakukan mencakup pembersihan data, EDA, tren temporal, korelasi, visualisasi 3D, dan pemetaan interaktif menggunakan Folium serta Plotly.

## Status

**NEEDS_REVISION**

Bagian utama proyek sudah selesai, tetapi notebook masih menghasilkan `KeyError: 'parameter_name'`.

## Versi proyek

Ini adalah versi ke-5 dari proyek [EPA-HAP-Analysis](https://github.com/BINTANNG99/EPA-HAP-Analysis). Saya membuat versi ini untuk melanjutkan dan merapikan analisis dari beberapa repositori EPA HAP sebelumnya.

## Struktur

```text
epa-air-pollution-analysis/
├── notebooks/
│   └── epa_analysis_final.ipynb
├── .gitignore
├── README.md
└── requirements.txt
```

## Cara menjalankan

```bash
pip install -r requirements.txt
jupyter notebook notebooks/epa_analysis_final.ipynb
```

Sesuaikan sumber data pada cell awal sebelum notebook dijalankan. Dataset tidak disertakan dalam repositori karena bukan milik saya dan tetap mengikuti ketentuan dari penyedia data.
