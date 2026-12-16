# Hasil Grilling: Brief Aplikasi Geotagging & Barcode Tanaman Reklamasi Tambang

- **Tanggal:** 16 Desember 2026
- **Status:** Keputusan disepakati. Belum ada Technical Design Document (TDD).
- **Sumber:** Draft Brief Kebutuhan (Requirement Brief) "Aplikasi Mobile Geotagging & Barcode Tanaman Reklamasi Tambang (Offline-First)"

Dokumen ini mencatat keputusan dari sesi grilling (31 pertanyaan). Setiap keputusan merujuk ke nomor pertanyaannya agar mudah ditelusuri.

## 1. Platform dan Teknologi

| No | Topik | Keputusan |
|----|-------|-----------|
| Q1 | Platform mobile | Android dan iOS sejak awal |
| Q10 | Pendekatan | Satu codebase lintas platform |
| Q11 | Versi iOS minimum | iOS 16 ke atas |
| Q30 | Framework | Flutter |

Android minimum tetap Android 10.0 sesuai brief.

## 2. Label dan Identitas Pohon

| No | Topik | Keputusan |
|----|-------|-----------|
| Q2 | Simbologi label | QR Code dan Code 128 keduanya didukung |
| Q3 | Penetapan nomor urut saat offline | Server mengalokasikan blok nomor ke setiap perangkat sebelum turun ke lapangan. Label bisa dicetak lebih dulu dari dashboard. |
| Q26 | Ukuran blok nomor | 500 nomor per blok. Blok baru diminta otomatis saat sisa tinggal sedikit. |
| Q14 | Pendaftaran ganda | Pendaftaran kedua untuk ID yang sama ditolak dan masuk karantina. Supervisor memutuskan apakah itu pohon berbeda. |

## 3. Autentikasi dan Sesi Offline

| No | Topik | Keputusan |
|----|-------|-----------|
| Q4 | Batas login offline | 30 hari sejak autentikasi online terakhir. Setelah itu petugas harus online untuk login ulang. Data lokal tidak dihapus. |

Akun yang dinonaktifkan admin ikut terkunci saat sinkronisasi berikutnya.

## 4. Geotagging dan Peta

| No | Topik | Keputusan |
|----|-------|-----------|
| Q6 | Akurasi GNSS di atas 10 m | Peringatan visual. Petugas tetap bisa menyimpan. Nilai akurasi dan tanda "akurasi rendah" ikut tersimpan di record. |
| Q5, Q9 | Peta offline (MBTiles) | Masuk MVP (Fase 1), dibatasi per area konsesi. Ini merevisi bagian 9.1 brief yang sebelumnya menempatkannya di Fase 2. |

## 5. Foto dan Watermark

| No | Topik | Keputusan |
|----|-------|-----------|
| Q22 | Isi watermark | ID barcode, koordinat GPS, waktu, identitas petugas atau site, dan akurasi GPS |

## 6. Sinkronisasi dan Konflik

| No | Topik | Keputusan |
|----|-------|-----------|
| Q19 | Pemicu sinkron | Otomatis di latar belakang saat jaringan stabil terdeteksi, dengan tombol "Sinkronkan Sekarang" |
| Q20 | Jaringan untuk sinkron | Teks dan foto boleh lewat data seluler |
| Q21 | Batas kuota | Tidak ada batas |
| Q13 | Konflik data master pohon | Terakhir disinkron menang, dengan jejak audit. Versi sebelumnya tetap tercatat. |
| Q8 | Status terkini pohon | Diturunkan otomatis dari record monitoring atau tindakan terbaru. Tidak diisi manual. |
| Q18 | Verifikasi supervisor | Data langsung sah begitu tersinkron. Verifikasi bersifat opsional. |

## 7. Skala

| No | Topik | Keputusan |
|----|-------|-----------|
| Q12 | Skala | 50.000 pohon per tahun, 30 perangkat sinkron bersamaan |

Angka ini dipakai sebagai dasar desain. Jika data resmi perusahaan berbeda, desain perlu ditinjau ulang.

## 8. Integrasi GIS

| No | Topik | Keputusan |
|----|-------|-----------|
| Q15 | Integrasi sistem eksisting | API ke GIS korporasi masuk MVP |
| Q16, Q27 | Spesifikasi API | Belum ada. Tim proyek yang membuat spesifikasinya. |
| Q31 | Tenggat spesifikasi | Kontrak API selesai sebelum TDD selesai |

Risiko: integrasi GIS bergantung pada kontrak API yang belum ada. Jika tenggat meleset, jadwal MVP ikut terdampak.

## 9. Hosting dan Keamanan Data

| No | Topik | Keputusan |
|----|-------|-----------|
| Q28 | Lokasi hosting | VPS sewaan |
| Q29 | Penyedia dan region VPS | **Belum ditentukan** (AWS, Google Cloud, atau Tencent Cloud) |
| Q24 | Enkripsi backup mandiri | Kata sandi yang dibuat petugas saat ekspor |
| Q25 | Retensi jejak audit | Permanen, tidak boleh dihapus |

## 10. Bahasa

| No | Topik | Keputusan |
|----|-------|-----------|
| Q23 | Bahasa antarmuka | Indonesia dan Inggris |

## Item Terbuka

1. **Penyedia dan region VPS** (Q29). Perlu keputusan sebelum TDD. Pilihan ini memengaruhi kebijakan data residency.
2. **Kontrak API GIS** (Q16, Q27, Q31). Perlu dibuat tim proyek sebelum TDD selesai.
3. **Revisi brief** untuk bagian 9.1 (MBTiles pindah ke Fase 1) dan 5.3 agar konsisten dengan keputusan ini.
4. **Kebijakan data residency** setelah penyedia VPS dipilih.
5. **Ukuran paket tile MBTiles per site** (dari Q9) belum ditetapkan.
