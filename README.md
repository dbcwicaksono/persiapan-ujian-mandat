# Persiapan Ujian Mandat

Latihan praktikum R untuk ujian mandat — Manajemen dan Analisis Data Dasar,
Fakultas Kesehatan Masyarakat, Universitas Jember.

Materi latihan mencakup: impor data, `glimpse()`/`summary()`, konversi `factor`,
penanganan `NA`, `group_by()` + `summarise()`, diagram pencar, korelasi Pearson,
regresi linier, serta uji asumsi (Shapiro-Wilk, Breusch-Pagan, Durbin-Watson, VIF).

## Struktur folder

```
persiapan-ujian-mandat/
├── gasal-2526/                          # Semester Gasal 2025/2026
│   ├── data-diabetes.csv
│   ├── data-media-sosial.csv
│   └── data-taiwan.csv
├── gasal-2627/                          # Semester Gasal 2026/2027
│   ├── lkm-ujian-praktikum-r.docx
│   ├── Gym Members Exercise Dataset/
│   ├── Heart Failure Dataset/
│   ├── Indian Liver Patient Records/
│   ├── Maternal Health Risk Data Set/
│   └── Sleep Health and Lifestyle Dataset/
└── README.md
```

Setiap folder dataset di `gasal-2627/` berisi satu CSV dan `about-dataset.txt`
(deskripsi kolom dari sumber dataset).

## Dataset

### Gasal 2025/2026 (`gasal-2526/`)

| File | Baris | Kolom | Isi singkat |
| --- | ---: | ---: | --- |
| `data-diabetes.csv` | 3.000 | 32 | Faktor risiko & stadium diabetes |
| `data-media-sosial.csv` | 705 | 13 | Penggunaan media sosial vs kesehatan mental mahasiswa |
| `data-taiwan.csv` | 7.770 | 5 | Tinggi, berat, BMI, jenis kelamin |

### Gasal 2026/2027 (`gasal-2627/`)

| CSV | Baris | Kolom | Isi singkat |
| --- | ---: | ---: | --- |
| `Gym Members Exercise Dataset/gym_members_exercise_tracking.csv` | 973 | 15 | Rutinitas latihan & metrik kebugaran anggota gym |
| `Heart Failure Dataset/Heart Failure Dataset.csv` | 918 | 12 | Penanda klinis & status gagal jantung |
| `Indian Liver Patient Records/Indian Liver Patient Records.csv` | 583 | 11 | Hasil tes fungsi hati pasien |
| `Maternal Health Risk Data Set/Maternal Health Risk Data Set.csv` | 1.014 | 7 | Tekanan darah, gula darah, suhu, detak jantung, level risiko |
| `Sleep Health and Lifestyle Dataset/Sleep_health_and_lifestyle_dataset.csv` | 374 | 13 | Durasi & kualitas tidur, aktivitas, stres, gangguan tidur |

## Persiapan paket

```r
paket <- c("tidyverse", "car", "haven", "lmtest")
install.packages(paket)

library(tidyverse)
library(car)
library(lmtest)
library(haven)
```

## Mengimpor data

Nama folder dataset mengandung spasi, jadi path harus diapit tanda kutip.
Gunakan `/` (bukan `\`) agar skrip tetap jalan di R/RStudio.

```r
# Gasal 2026/2027
data <- read.csv("gasal-2627/Heart Failure Dataset/Heart Failure Dataset.csv")

# atau dengan readr
data <- read_csv("gasal-2627/Heart Failure Dataset/Heart Failure Dataset.csv")
```

Jalankan R/RStudio dengan working directory di root repo (misalnya buka file
`.Rproj`), supaya path relatif di atas langsung bekerja.

## Catatan pengerjaan ujian

- Pilih satu variabel numerik sebagai `y`, satu variabel numerik sebagai `x`,
  dan satu variabel kategorik (tepat 2 kategori — pakai `filter()` bila lebih).
- Tulis satu baris komentar kesimpulan (`#`) setelah tiap langkah analisis:
  sebutkan **hasil** dan **artinya**.
- Selalu cek `NA` per kolom dan buktikan penanganannya.
- Skrip harus berjalan utuh dari sesi R bersih tanpa error.
- Jangan memakai `install.packages()` saat ujian; paket sudah terpasang.
