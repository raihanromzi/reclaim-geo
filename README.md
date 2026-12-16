# reclaim-geo

Aplikasi mobile **Geotagging & Barcode Tanaman Reklamasi Tambang** dengan pendekatan Offline-First. Petugas lapangan mendata pohon di area blank spot, dan data tersinkron otomatis ke backend pusat serta web dashboard saat jaringan tersedia.

Proyek ini dikerjakan end-to-end oleh tim reclaim-geo: mobile, web dashboard, backend, DevOps, dan sistem GIS. Target akhirnya siap dipakai pengguna di produksi, dengan lingkungan staging dan production yang terpisah.

## Status

Tahap perancangan. Kebutuhan sudah disepakati lewat sesi grilling, arsitektur teknis dan diagram sudah dibuat, dan estimasi biaya perkiraan sudah tersedia. Keputusan arsitektur masih berstatus **Diusulkan** dan menunggu persetujuan. Technical Design Document (TDD) belum dibuat.

## Ringkasan Stack

| Area | Pilihan | Status |
|---|---|---|
| Mobile | Flutter, Android 10+ dan iOS 16+ | Diterima |
| Penyimpanan lokal | SQLite terenkripsi, outbox untuk sinkronisasi | Diusulkan |
| Peta offline | MBTiles, maksimum 500 MB per site | Diterima |
| Hosting | Tencent Cloud, region Jakarta (VPS) | Diterima |
| Database | PostgreSQL dengan PostGIS, primary dan standby | Diusulkan |
| Object storage | Tencent COS (foto, MBTiles, arsip) | Diusulkan |
| Backend | Bahasa belum dipilih (TypeScript atau Go diusulkan) | Belum diputuskan |
| Web dashboard | React dengan MapLibre GL (diusulkan) | Belum diputuskan |
| Integrasi | API ke GIS korporasi (dimiliki tim reclaim-geo) | Kontrak masih TBD |

Kafka tidak dipakai. Antrean job memakai tabel PostgreSQL (ADR-007).

## Lingkungan

| Lingkungan | Tujuan | Infrastruktur |
|---|---|---|
| Dev | Pengembangan lokal | Docker Compose, data sintetis |
| Staging | Uji integrasi, UAT, uji beban | VPS Tencent Jakarta terpisah, topologi sama dengan produksi |
| Production | Operasional | VPS Tencent Jakarta dengan HA penuh |

## Estimasi Biaya

Hosting tetap Tencent Cloud Jakarta. Angka anggaran memakai harga Azure Indonesia Central sebagai proxy, karena harga Tencent Jakarta belum berhasil diambil: sekitar USD 496 per bulan dengan HA. Angka ini bukan penawaran dan belum mencakup staging.

## Struktur Repositori

```
reclaim-geo/
├── README.md
├── .gitignore
└── docs/
    ├── hasil-grilling.md         # 31 keputusan kebutuhan dari sesi grilling
    ├── brief-final.md            # Brief kebutuhan final (satu dokumen)
    ├── kontrak-api-gis.md        # Kontrak API GIS (kolom TBD masih terbuka)
    ├── arsitektur-teknis.md      # ADR, komponen, kapasitas, risiko, lingkungan, dan celah
    ├── estimasi-biaya-azure.md   # Perkiraan anggaran (proxy Azure)
    └── diagrams/
        ├── architecture.html     # Diagram arsitektur ringkas
        └── system-design.html    # Diagram system design dengan delapan node
```

## Item Terbuka

Daftar lengkap ada di [docs/arsitektur-teknis.md](docs/arsitektur-teknis.md) bagian 8 (G1–G15). Yang paling mendesak:

- Kontrak API GIS masih TBD (G1).
- Bahasa backend dan dashboard belum dipilih (G13).
- RPO dan RTO belum disetujui (G4).
- Ketersediaan multi-zona di Tencent Jakarta belum diverifikasi (G5).
- Harga resmi Tencent Jakarta belum diperoleh (G14).
