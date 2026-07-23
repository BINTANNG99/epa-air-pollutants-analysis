# Spatiotemporal Analysis and Multidimensional Visualization of EPA Hazardous Air Pollutants (1990–2017)

Analisis eksploratif data *Hazardous Air Pollutants* (HAP) EPA di Amerika Serikat. Proyek mencakup pembersihan data, tren waktu, korelasi, visualisasi multidimensi, dan pemetaan geografis interaktif.

## Status

**NEEDS_REVISION**

Logika analisis dan visualisasi utama sudah lengkap. Namun, satu sel berisi teks Markdown tetapi bertipe `Code`, sehingga **Run All** akan menghasilkan `SyntaxError`. Ubah sel **GitHub Repository Structure & Description** menjadi Markdown sebelum publikasi.

## Versi Proyek

Proyek ini merupakan **versi 3 dari [EPA-HAP-Analysis](https://github.com/BINTANNG99/EPA-HAP-Analysis)** dan pengembangan lanjutan dari [epa-hap-analysis-v2](https://github.com/BINTANNG99/epa-hap-analysis-v2).

Topiknya juga beririsan dengan [air-pollutants-analysis](https://github.com/BINTANNG99/air-pollutants-analysis).

## Fitur

- Pembersihan data dan pemeriksaan duplikasi.
- Analisis tren konsentrasi polutan.
- Visualisasi permukaan tiga dimensi.
- Heatmap korelasi Pearson.
- Boxplot, histogram, treemap, dan word cloud.
- Visualisasi distribusi waktu secara polar.
- Peta titik, heatmap, dan marker cluster dengan Folium.

## Struktur Repositori

```text
epa-air-pollutants-analysis/
├── .gitignore
├── README.md
├── requirements.txt
└── pollutant_analysis.ipynb
```

File `epa_hap_daily_summary.csv` tidak disertakan dalam repositori.

## Instalasi

```bash
python -m venv .venv
pip install -r requirements.txt
```

## Menjalankan Notebook

Letakkan `epa_hap_daily_summary.csv` pada folder yang sama dengan notebook, lalu jalankan:

```bash
jupyter notebook pollutant_analysis.ipynb
```

## Dataset dan Lisensi

Dataset bukan milik pembuat kode. Hak dan ketentuan penggunaannya mengikuti sumber asli.

Repositori ini tidak menyertakan file LICENSE. Tanpa lisensi, kode tetap dilindungi hak cipta dan tidak otomatis memberikan izin penggunaan ulang kepada pihak lain.
