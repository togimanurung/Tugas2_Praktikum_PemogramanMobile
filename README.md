# Jadwal Kuliah App

Proyek Expo (React Native) untuk tugas praktikum "Handling Lists & Data Rendering".
Semua data bersumber dari array statis di `data/scheduleData.js`. Navigasi antar
3 halaman menggunakan tab sederhana bawaan (tanpa library navigasi eksternal)
di `App.js`, supaya proyek langsung bisa dijalankan tanpa instalasi tambahan.

## Struktur Proyek

```
JadwalKuliahApp/
├── App.js                        # Entry point + tab navigasi 3 halaman
├── data/
│   └── scheduleData.js           # Semua data statis (hardcode)
├── screens/
│   ├── RingkasanScreen.js        # Halaman A - map()
│   ├── PertemuanScreen.js        # Halaman B - FlatList
│   └── JadwalMingguanScreen.js   # Halaman C - SectionList
├── app.json
├── babel.config.js
└── package.json
```

## Cara Menjalankan

```bash
npm install
npx expo start
```

Lalu scan QR code dengan aplikasi **Expo Go** (Android/iOS), atau tekan `w`
untuk membuka versi web, `a` untuk emulator Android, `i` untuk simulator iOS.

## Pemetaan ke Ketentuan Tugas

### A. Halaman Ringkasan Mata Kuliah — `RingkasanScreen.js`
- Menggunakan `.map()` atas array `mataKuliahList`.
- Setiap item menampilkan nama matkul, kode matkul, SKS, dan dosen pengampu.
- `key={item.id}` unik untuk setiap item.

### B. Halaman Daftar Pertemuan — `PertemuanScreen.js`
- Menggunakan `FlatList` atas array `pertemuanList` (12 item, memenuhi syarat minimal 10).
- Setiap item menampilkan nama matkul, pertemuan ke-, topik, dan tanggal.
- Keempat props wajib sudah diimplementasikan:
  - `keyExtractor` → `item.id`
  - `ItemSeparatorComponent` → komponen `Separator`
  - `ListHeaderComponent` → komponen `ListHeader` (judul + total pertemuan)
  - `ListEmptyComponent` → komponen `ListEmpty` (tampil jika `DATA` kosong;
    coba ubah `DATA = pertemuanList` menjadi `DATA = []` di file ini untuk mengetesnya)

### C. Halaman Jadwal per Hari — `JadwalMingguanScreen.js`
- Menggunakan `SectionList`, data dikelompokkan per hari (`Senin`, `Selasa`, `Rabu`)
  dari `jadwalMingguan`.
- Setiap item menampilkan nama matkul, ruangan, dan jam mulai–selesai.
- Header seksi (`renderSectionHeader`) memiliki gaya kontras (latar gelap,
  teks putih huruf kapital) yang jelas berbeda dari kartu item biasa.

### D. Sumber Data
- Seluruh halaman mengimpor data dari satu file terpusat: `data/scheduleData.js`.
  Tidak ada fetch API atau database — murni array statis sesuai ketentuan tugas.
