# Laporan Praktikum: MVC, MVVM, dan Pengujian Flutter

## Identitas Mahasiswa
* **Nama:** Freza M. Akbar Azizi
* **NIM:** 362558302076
* **Program Studi:** Teknologi Rekayasa Perangkat Lunak (TRPL) — Semester 3
* **Institusi:** Politeknik Negeri Banyuwangi

---

## Cara Menjalankan Aplikasi dan Pengujian

1. **Mengunduh dependensi:**
   
   flutter pub get
2. **Menjalankan aplikasi pada browser Chrome**

    flutter run -d chrome

3. **Menjalankan analisis statis dan seluruh pengujian**

   flutter analyze
   flutter test


### 3. Siapkan 4 Tangkapan Layar di Folder `bukti/`
Buat folder `bukti/` di dalam `D:\prak_arsitektur_tugas\bukti\`, jalankan aplikasi dengan `flutter run -d chrome`, lalu ambil 4 tangkapan layar dengan kondisi persis berikut:
1. **`bukti/mvc_layar_mati.png`**: Layar **Daftar Tugas · MVC**, berisi 2 tugas (`Rancang UI Flutter` tercentang, `Catat hasil pengujian` belum dicentang), ringkasan `1 dari 2 selesai`, dan chip `Belum selesai` tidak aktif (kedua tugas terlihat).
2. **`bukti/mvc_layar_aktif.png`**: Layar **Daftar Tugas · MVC** dengan data yang sama, chip `Belum selesai` aktif (tercentang), ringkasan tetap `1 dari 2 selesai`, dan hanya `Catat hasil pengujian` yang terlihat.
3. **`bukti/mvvm_layar_mati.png`**: Layar **Daftar Tugas · MVVM**, berisi 2 tugas yang sama (`1 dari 2 selesai`), dan chip `Belum selesai` tidak aktif.
4. **`bukti/mvvm_layar_aktif.png`**: Layar **Daftar Tugas · MVVM**, berisi 2 tugas yang sama (`1 dari 2 selesai`), dan chip `Belum selesai` aktif.

---

### 4. Verifikasi Akhir & Commit ke Git
Jalankan perintah berikut di terminal (`D:\prak_arsitektur_tugas`) untuk memastikan seluruh berkas lengkap sebelum push ke repository:

```powershell
flutter analyze
flutter test
git status
git add .
git commit -m "praktikum MVC, MVVM, filter belum selesai, pengujian, dan laporan"
