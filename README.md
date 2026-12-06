# Evaluasi Generalisasi Model Klasifikasi dalam Memprediksi Dampak Kecelakaan Lalu Lintas pada Variasi Kondisi Cuaca

## Deskripsi Proyek

Proyek ini merupakan implementasi penelitian untuk mengevaluasi kemampuan generalisasi model klasifikasi Random Forest dalam memprediksi tingkat keparahan kecelakaan lalu lintas berdasarkan variasi kondisi cuaca.

Penelitian ini menggunakan dataset US Accidents dengan atribut meteorologi sebagai fitur masukan dan atribut `Severity` sebagai target klasifikasi. Evaluasi dilakukan melalui beberapa skenario eksperimen untuk mengetahui kemampuan model ketika diuji pada kondisi cuaca yang berbeda dari data pelatihan.

## Dataset

Dataset yang digunakan adalah **US Accidents (March 2023)** yang diperoleh dari Kaggle.

- **Sumber:** https://www.kaggle.com/datasets/sobhanmoosavi/us-accidents
- **Nama file:** `US_Accidents_March23(1).csv`
- **Format:** CSV

Atribut yang digunakan dalam penelitian meliputi `Severity`, `Weather_Condition`, `Temperature(F)`, `Humidity(%)`, `Pressure(in)`, `Visibility(mi)`, dan `Wind_Speed(mph)`. Atribut `ID` digunakan sebagai identitas data dan tidak digunakan sebagai fitur model.

## Skenario Eksperimen

Penelitian ini terdiri atas empat skenario eksperimen:

1. **Baseline**  
   Mengevaluasi model Random Forest menggunakan pembagian data secara acak dengan rasio 80:20 dan mempertahankan distribusi kelas asli.

2. **Eksperimen 1 – Pengujian pada Kondisi Hujan**  
   Model dilatih menggunakan data dengan kondisi cuaca Cerah dan Berawan, kemudian diuji menggunakan data dengan kondisi Hujan.

3. **Eksperimen 2 – Evaluasi Berdasarkan Kelompok Cuaca**  
   Model yang dilatih menggunakan data Cerah dan Berawan diuji secara terpisah pada kelompok cuaca Hujan, Kabut, Salju/Es, Badai Petir, dan Lainnya.

4. **Eksperimen 3 – Penerapan Random Over-Sampling (ROS)**  
   Mengevaluasi pengaruh penerapan Random Over-Sampling pada data latih terhadap kemampuan generalisasi model pada kelompok cuaca yang berbeda.

## Algoritma dan Evaluasi

- **Algoritma klasifikasi:** Random Forest
- **Penanganan ketidakseimbangan kelas:** Random Over-Sampling (khusus Eksperimen 3)
- **Metrik evaluasi:**
  - Accuracy
  - Macro Precision
  - Macro Recall
  - Macro F1-Score
  - Balanced Accuracy
  - Confusion Matrix
  - Classification Report

## Struktur File

Seluruh file proyek disimpan dalam satu direktori tanpa pemisahan ke dalam subfolder.

```text
Penelitian-Random-Forest/
├── eksperimendaming.ipynb
├── US_Accidents_March23(1).csv
├── README.md
└── requirements.txt
```

Keterangan:
- `eksperimendaming.ipynb`: Notebook yang berisi tahapan pengolahan data, pelatihan model, pelaksanaan eksperimen, dan evaluasi. Ganti dengan nama file notebook yang sebenarnya.
- `US_Accidents_March23(1).csv`: Dataset utama penelitian.
- `README.md`: Dokumentasi proyek.
- `requirements.txt`: Daftar pustaka Python yang diperlukan, jika digunakan.

## Instalasi dan Persiapan

Pastikan Python telah terpasang pada perangkat. Buka folder proyek melalui Visual Studio Code, kemudian jalankan perintah berikut pada terminal.

Membuat virtual environment:

```bash
python -m venv .venv
```

Mengaktifkan virtual environment pada Windows:

```bash
.venv\Scripts\activate
```

Menginstal pustaka dari `requirements.txt` (jika file tersebut tersedia):

```bash
pip install -r requirements.txt
```

## Menjalankan Program

1. Buka folder proyek melalui Visual Studio Code.
2. Aktifkan virtual environment.
3. Buka file notebook (`.ipynb`).
4. Pilih kernel Python dari virtual environment yang digunakan.
5. Pastikan file dataset berada dalam direktori yang sama dengan notebook.
6. Jalankan seluruh sel notebook secara berurutan menggunakan **Run All**.

## Hasil Program

Program menghasilkan keluaran berupa hasil preprocessing data, distribusi kelas, model klasifikasi Random Forest, hasil evaluasi setiap skenario eksperimen, serta visualisasi confusion matrix untuk menganalisis kemampuan generalisasi model pada variasi kondisi cuaca.
