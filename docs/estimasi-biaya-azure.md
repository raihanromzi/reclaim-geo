# Estimasi Biaya Azure reclaim-geo (Perkiraan Kasar)

- **Tanggal:** 16 Desember 2026
- **Status:** Perkiraan kasar untuk proposal. Bukan penawaran.
- **Region acuan:** Azure Indonesia Central (Jakarta), agar dekat dengan lokasi tambang dan kebijakan residency tetap di Indonesia.
- **Sumber harga:** Azure Retail Prices API (`prices.azure.com/api/retail/prices`), harga pay-as-you-go publik, USD. Diambil pada 16 Desember 2026.
- **Dokumen terkait:** [arsitektur-teknis.md](arsitektur-teknis.md), [diagrams/system-design.html](diagrams/system-design.html)

> **Catatan penting:** Hosting tetap **Tencent Cloud Jakarta** (Q29). Dokumen ini hanya memakai harga Azure sebagai **perkiraan anggaran (proxy)**, karena harga Tencent Cloud Jakarta belum berhasil diambil. Angka ini bukan harga Tencent dan tidak boleh dikutip sebagai harga hosting di proposal. Setelah penawaran Tencent diterima, angka perlu diganti.

---

## 1. Asumsi Spesifikasi

Dasar: [arsitektur-teknis.md](arsitektur-teknis.md) bagian 5, dengan penyesuaian ke SKU Azure.

| Komponen | SKU Azure | Alasan |
|---|---|---|
| Backend (API dan worker) | 2 × `Standard_D2s_v5` (2 vCPU, 8 GB), Linux | Dokumen menulis 4 vCPU/8 GB, tetapi SKU Azure dengan 8 GB adalah 2 vCPU. Beban sinkron rendah, jadi 2 vCPU cukup. |
| Database | Azure Database for PostgreSQL Flexible Server, `Standard_D2ds_v5` (2 vCore) | Dokumen menulis 2 vCPU/4 GB. Tier General Purpose diperlukan untuk HA. Tier Burstable tidak mendukung HA. |
| Database HA | Zone-redundant (primary dan standby) | ADR-011 |
| Storage database | 32 GB | Dokumen menghitung sekitar 1 GB data dalam lima tahun, ditambah ruang untuk WAL dan OS |
| Object storage | Blob Hot LRS, 300 GB | Foto ~265 GB dalam lima tahun, dibulatkan |
| Egress | ~100 GB per tahun | Rilis MBTiles dan unduhan foto |
| IP publik | 1 IP Standard statis | Untuk load balancer |
| Load balancer | Azure Load Balancer Standard | Harga tidak berhasil diambil dari API (lihat bagian 4) |

Jam per bulan: 730 jam.

---

## 2. Harga Satuan yang Dipakai

| Meter | Harga satuan (USD) | Sumber |
|---|---|---|
| Virtual Machines D2s v5, Linux | 0,108 per jam | Retail API, indonesiacentral |
| PostgreSQL Flexible Server D2ds v5, compute | 0,2196 per vCore-jam | Retail API, indonesiacentral |
| PostgreSQL Flexible Server, storage | 0,1242 per GB per bulan | Retail API, indonesiacentral |
| PostgreSQL backup storage (di luar cakupan gratis) | 0,095 per GB per bulan | Retail API, indonesiacentral |
| Blob Storage Hot LRS, data tersimpan | 0,018 per GB per bulan | Retail API, indonesiacentral (harga tier yang dipakai; beberapa tier tercatat lebih rendah, sekitar 0,0166) |
| Bandwidth, data keluar internet | 0,11 per GB | Retail API, indonesiacentral (nilai tertinggi dari tier yang tercatat; tarif sebenarnya bisa lebih rendah) |
| Public IP Standard statis | 0,005 per jam | Retail API, indonesiacentral |

---

## 3. Perhitungan Bulanan

| Item | Perhitungan | Bulanan (USD) |
|---|---|---|
| VM backend × 2 | 2 × 0,108 × 730 | 157,68 |
| PostgreSQL compute, primary + standby (HA) | 2 × 0,2196 × 730 | 320,62 |
| PostgreSQL storage, primary + standby (HA) | 2 × 32 × 0,1242 | 7,95 |
| Blob Hot, 300 GB | 300 × 0,018 | 5,40 |
| Egress, rata-rata | (100 ÷ 12) × 0,11 | 0,92 |
| IP publik | 0,005 × 730 | 3,65 |
| **Subtotal (HA)** | | **≈ 496** |

**Skenario tanpa HA** (satu database, tanpa standby):

| Item | Bulanan (USD) |
|---|---|
| Subtotal tanpa standby (VM, storage, Blob, egress, IP) | ≈ 332 |

**Ringkasan tahunan:**

| Skenario | Per bulan | Per tahun |
|---|---|---|
| Dengan HA (direkomendasikan) | ≈ 496 | ≈ 5.950 |
| Tanpa HA | ≈ 332 | ≈ 3.980 |

Harga ini sudah termasuk biaya jaringan dan IP dasar. Belum termasuk item di bagian 4.

---

## 4. Yang Belum Termasuk

| Item | Status | Catatan |
|---|---|---|
| Load balancer Standard | Belum diambil | Tidak ditemukan di API dengan filter region. Perlu cek di kalkulator Azure. |
| Azure Monitor dan Log Analytics | Belum diestimasi | Tergantung volume log. Batas gratis dan tarif per GB perlu diverifikasi. |
| Azure Front Door atau CDN untuk dashboard | Tidak termasuk | Dashboard bisa dihosting sebagai static website di Blob tanpa biaya tambahan. |
| Pajak, dukungan, dan diskon | Tidak termasuk | Harga pay-as-you-go publik. Reservasi 1 atau 3 tahun bisa menurunkan biaya compute secara signifikan. |
| Kurs IDR | Tidak termasuk | Harga dalam USD. Kurs perlu ditentukan untuk proposal. |
| Biaya pengembangan dan operasi | Tidak termasuk | Lihat bagian 6 di [arsitektur-teknis.md](arsitektur-teknis.md) |
| Ruang backup database di atas batas gratis | Diabaikan | Asumsi backup masih dalam kapasitas gratis (sebanding dengan ukuran database). |

---

## 5. Sensitivitas

| Variabel | Perubahan | Dampak bulanan (perkiraan) |
|---|---|---|
| Penyimpanan foto naik ke 500 GB | +200 GB × 0,018 | +3,60 |
| Egress naik 5 kali lipat (500 GB per tahun) | Selisih 33 GB per bulan × 0,11 | +3,60 |
| Reservasi compute 1 tahun | Harga reservasi belum diambil | Turun, belum dikuantifikasi |
| Tambah instance backend ketiga | +157,68 | +157,68 |

Komponen terbesar adalah compute database HA (sekitar 65% dari subtotal). Itu keputusan terbesar untuk dibahas dengan penanggung jawab.

---

## 6. Langkah Berikutnya

1. Verifikasi harga load balancer dan Azure Monitor di kalkulator Azure.
2. Tentukan apakah proposal memakai Azure atau Tencent Cloud. Angkanya berbeda.
3. Jika Azure dipilih, ambil harga reservasi untuk compute.
4. Tentukan kurs untuk konversi ke IDR.
