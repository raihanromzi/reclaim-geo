# Kontrak API Integrasi GIS Korporasi (Kerangka)

- **Status:** Draf kerangka. Belum final. Kolom bertanda `TBD` harus diisi tim proyek sebelum TDD selesai (Q31).
- **Pemilik:** Tim reclaim-geo. Sistem GIS korporasi dibangun dan dikelola oleh tim yang sama (dikonfirmasi).
- **Tujuan:** Mendefinisikan cara backend reclaim-geo mengirim data pohon, monitoring, dan tindakan ke sistem GIS korporasi.

## 1. Sistem Target

| Atribut | Nilai |
|---------|-------|
| Nama sistem GIS | TBD |
| Protokol | TBD (REST, ArcGIS REST, GeoServer WFS-T, atau lainnya) |
| Format data | TBD (GeoJSON, JSON, atau format lain) |
| Sistem koordinat (EPSG) | TBD (disarankan WGS84, EPSG:4326, kecuali GIS korporasi memakai UTM) |
| Lingkungan uji | Staging reclaim-geo (lihat [arsitektur-teknis.md](arsitektur-teknis.md) bagian 8a) |
| Lingkungan produksi | Production reclaim-geo (lihat [arsitektur-teknis.md](arsitektur-teknis.md) bagian 8a) |

## 2. Autentikasi

| Atribut | Nilai |
|---------|-------|
| Metode | TBD (API key, OAuth2 client credentials, atau token) |
| Pemilik kredensial | Tim reclaim-geo |
| Rotasi kredensial | TBD |

Kredensial tidak boleh disimpan di repositori ini.

## 3. Entitas yang Dikirim

| Entitas | Sumber di reclaim-geo | Arah | Frekuensi |
|---------|----------------------|------|-----------|
| Titik pohon | Tabel Pohon | Push | Setiap pohon tersinkron |
| Status terkini | Turunan dari monitoring atau tindakan | Push | Setiap perubahan status |
| Batas petak (blok reklamasi) | Master Lokasi | Pull atau impor | TBD |

## 4. Pemetaan Atribut

| Atribut reclaim-geo | Atribut GIS | Tipe | Wajib | Catatan |
|---------------------|-------------|------|-------|---------|
| id_barcode | TBD | string | ya | Kunci unik dari server |
| latitude, longitude | geometri | point | ya | Pakai sistem koordinat di bagian 1 |
| akurasi_gps | TBD | number (meter) | tidak | Dari Q6 |
| flag_akurasi_rendah | TBD | boolean | tidak | Dari Q6 |
| id_tanaman | TBD | string | ya | |
| tahun_tanam | TBD | integer | ya | |
| status_terkini | TBD | enum | ya | Dari Q8 |
| created_by, created_at | TBD | string, timestamp | ya | Dari audit trail |

## 5. Penanganan Kesalahan dan Idempotensi

- **Pengiriman ulang:** TBD. Disarankan setiap pengiriman membawa `id_barcode` dan `updated_at` agar bisa diproses idempoten.
- **Respons gagal:** TBD (kode HTTP, batas percobaan ulang, dan tindakan jika GIS tidak tersedia).
- **Data ditolak GIS:** TBD (apakah masuk antrean karantina di sisi backend).

## 6. Batas Layanan

| Atribut | Nilai |
|---------|-------|
| Batas permintaan per menit | TBD |
| Ukuran payload maksimum | TBD |
| Jam pemeliharaan | TBD |

## 7. Kriteria Selesai

- [ ] Semua kolom TBD terisi.
- [ ] Akses uji tersedia dan terverifikasi.
- [ ] Contoh permintaan dan respons tersedia.
- [ ] Disetujui tim GIS korporasi (jika tim berbeda).

## Risiko

Lihat bagian "Item Terbuka" di [hasil-grilling.md](hasil-grilling.md). Integrasi GIS masuk MVP dengan risiko jadwal (Q17), sehingga kolom TBD perlu selesai sebelum TDD.
