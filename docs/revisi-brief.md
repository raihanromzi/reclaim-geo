# Revisi Brief Kebutuhan: Bagian yang Perlu Disesuaikan

Brief asli (Draft Brief Kebutuhan, 16 Desember 2026) memuat dua bagian yang tidak sejalan dengan keputusan grilling. Dokumen ini mencatat perubahan yang harus diterapkan pada brief tersebut.

## 1. Bagian 5.3: Peta Citra Offline

Teks asli menyatakan kemampuan memuat peta dasar offline (MBTiles) sebagai kebutuhan fungsional. Ini sudah benar dan tetap berlaku.

**Tambahan yang perlu ditulis:**

- Paket tile dibatasi per area konsesi, bukan seluruh wilayah IUP.
- Ukuran paket tile per site ditetapkan pada bagian Lampiran (lihat item terbuka di [hasil-grilling.md](hasil-grilling.md)).
- Akurasi GNSS di atas 10 m memunculkan peringatan, tetapi tidak memblokir penyimpanan (Q6).

## 2. Bagian 9.1: Tahapan Pengembangan

Teks asli menempatkan "Integrasi peta dasar offline berbasis format MBTiles" di **Fase 2**. Ini perlu dipindah.

| Item | Brief asli | Setelah revisi |
|------|-----------|----------------|
| Peta dasar offline (MBTiles) | Fase 2 | **Fase 1** (Q5, Q9) |
| Integrasi API GIS korporasi | Tidak disebut | **Fase 1**, dengan risiko jadwal (Q15, Q17) |
| Modul ekspor spasial (SHP, GeoJSON, KML) | Fase 2 | Tetap Fase 2 (ekspor tabular di Fase 1) |

Catatan: brief asli tidak menyebut integrasi API GIS sama sekali. Penambahan ini berasal dari keputusan grilling Q15.

## 3. Bagian 9.2: Pertanyaan Konfirmasi yang Sudah Terjawab

Pertanyaan berikut sudah diputuskan dan bisa ditandai selesai:

| No | Pertanyaan | Jawaban |
|----|-----------|---------|
| 1 | Simbologi label | QR Code dan Code 128 (Q2) |
| 2 | Platform OS | Android dan iOS sejak awal (Q1) |
| 3 | Peta offline di HP | Tile MBTiles di MVP (Q5) |
| 4 | Beban data dan konkurensi | 50.000 pohon per tahun, 30 perangkat (Q12) |
| 5 | Integrasi sistem eksisting | API ke GIS korporasi di MVP, spesifikasi oleh tim proyek (Q15, Q27) |

## 4. Bagian 7 dan 8: Perubahan Kecil

- **Bagian 7 (Keandalan Offline):** tambahkan kebijakan konflik "terakhir disinkron menang, dengan jejak audit" untuk data master (Q13).
- **Bagian 7 (Keamanan):** tambahkan retensi jejak audit permanen (Q25) dan enkripsi backup dengan kata sandi saat ekspor (Q24).
- **Bagian 8 (Struktur Data):** kolom `status_terkini` diturunkan otomatis dari record terbaru, bukan diisi manual (Q8). Tambahkan kolom `akurasi_gps` dan `flag_akurasi_rendah` pada tabel Pohon (Q6, Q22).
- **Bagian 6.5 (Hak Akses):** verifikasi supervisor bersifat opsional, tidak memblokir data (Q18).
- **Bagian 5.5 (Sinkronisasi):** sinkron otomatis dengan tombol manual, teks dan foto boleh lewat seluler tanpa batas kuota (Q19, Q20, Q21).
- **Bagian 5.2 (Pendaftaran):** ID pohon memakai blok nomor 500 yang dialokasikan server per perangkat (Q3, Q26). Pendaftaran ganda ditolak dan masuk karantina (Q14).
- **Bagian 5.1 (Autentikasi):** sesi offline berlaku 30 hari sejak login online terakhir (Q4).
- **Bagian 2.2 atau 7 (Bahasa):** antarmuka dalam Bahasa Indonesia dan Inggris (Q23).
- **Bagian 9.1 (Fase 1, Mobile):** framework Flutter, iOS 16+, Android 10+ (Q10, Q11, Q30).

## Status

Perubahan di atas belum diterapkan ke dokumen brief asli. Brief asli berbentuk teks yang tidak tersimpan di repositori ini. Setelah disepakati, perubahan dapat diterapkan ke file brief sumber.
