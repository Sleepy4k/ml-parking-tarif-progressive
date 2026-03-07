# Dashboard Analisis Potensi Tarif Parkir

Dashboard berbasis **Streamlit** untuk klasifikasi potensi tarif parkir menggunakan algoritma **Random Forest**, dilengkapi sistem tarif progresif dan visualisasi peta interaktif.

---

## Deskripsi

Aplikasi ini menganalisis data parkir dari berbagai titik lokasi untuk mengklasifikasikan potensi tarif (Rendah / Sedang / Tinggi) bagi kendaraan roda dua (Motorcycle) dan roda empat (Car). Sistem tarif progresif secara otomatis menyesuaikan tarif berdasarkan jam operasional dan kelas potensi yang diprediksi model.

---

## Fitur Utama

| Halaman | Fitur |
|---------|-------|
| **Data Table** | Tampilan data mentah dan data yang telah diproses/dibersihkan |
| **Visualization** | Grafik beban kendaraan vs waktu, distribusi pendapatan, peta panas korelasi, grafik garis 24 jam |
| **Modeling** | Pelatihan model Random Forest, laporan akurasi, confusion matrix, feature importance, prediksi manual |
| **Map & Simulation** | Peta interaktif lokasi parkir (Folium), simulasi tarif progresif per titik lokasi |

---

## Teknologi yang Digunakan

- **Python 3.10+**
- **Streamlit** – antarmuka web interaktif
- **scikit-learn** – model Random Forest
- **Pandas / NumPy** – pengolahan data
- **Folium / streamlit-folium** – peta interaktif
- **Matplotlib / Seaborn** – visualisasi grafik
- **openpyxl** – pembacaan file Excel

---

## Instalasi

### 1. Kloning / Unduh repositori

```bash
git clone <url-repositori>
cd ParkingTariffProgressive
```

### 2. Buat virtual environment dan instal dependensi

Menggunakan `uv` (direkomendasikan):

```bash
uv venv
uv add -r requirements.txt
```

Atau menggunakan `pip`:

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

### 3. Siapkan file data

Letakkan file **`DataParkir_Fix.xlsx`** di direktori utama proyek. File Excel harus memiliki kolom berikut:

- `Location Point`, `Latitude`, `Longitude`
- `Number of Motorcycle (Weekday)`, `Number of Motorcycle (Weekend)`
- `Number of Car (Weekday)`, `Number of Car (Weekend)`
- `Peak/Moderate/Off-Peak Hours for Motorcycle/Car (Weekday/Weekend)` (8 kolom jam)
- `Annual Parking Fee Revenue (Weekday – Motorcycles)`, dst. (4 kolom pendapatan)

---

## Menjalankan Aplikasi

```bash
streamlit run app.py
```

Setelah berjalan, buka browser dan akses: `http://localhost:8501`

---

## Struktur Proyek

```
ParkingTariffProgressive/
├── app.py                  # Aplikasi utama Streamlit
├── DataParkir_Fix.xlsx     # File data (tidak disertakan di repositori)
├── requirements.txt        # Daftar dependensi Python
├── pyproject.toml          # Konfigurasi proyek
├── test_data.py            # Skrip pengujian data
├── README.md               # Dokumentasi (Bahasa Indonesia)
└── README_EN.md            # Dokumentasi (English)
```

---

## Logika Tarif Progresif

Tarif dasar diklasifikasikan berdasarkan kelas potensi yang diprediksi model:

| Kelas | Tarif Motor | Tarif Mobil |
|-------|-------------|-------------|
| Rendah (Low) | Rp 1.000 | Rp 3.000 |
| Sedang (Medium) | Rp 2.000 | Rp 4.000 |
| Tinggi (High) | Rp 3.000 | Rp 5.000 |

Penyesuaian progresif diterapkan setelah pukul **09:00**:
- Kelas **Tinggi** → +Rp 1.000
- Kelas **Sedang** → +Rp 500
- Kelas **Rendah** → tidak ada penambahan

---

## Klasifikasi Jam Operasional

| Kategori | Rentang Jam |
|----------|-------------|
| Off-Peak | 00:00 – 06:00 dan 22:00 – 24:00 |
| Peak | 09:00 – 17:00 |
| Moderate | 06:00 – 09:00 dan 17:00 – 22:00 |

---

## Catatan

- Model dilatih ulang setiap kali aplikasi dimuat (dengan caching Streamlit).
- Data dibagi 80% training / 20% testing secara otomatis.
- Kolom jam dikonversi dari format string (mis. `"07.00-09.00"`) ke nilai desimal rata-rata.
