# reclaim-geo

Aplikasi mobile **Geotagging & Barcode Tanaman Reklamasi Tambang** dengan pendekatan Offline-First. Petugas lapangan mendata pohon di area blank spot, dan data tersinkron otomatis ke backend pusat serta web dashboard saat jaringan tersedia.

## Status

Tahap perancangan. Keputusan kebutuhan sudah disepakati lewat sesi grilling; lihat [docs/hasil-grilling.md](docs/hasil-grilling.md). Technical Design Document (TDD) belum dibuat.

## Ringkasan Stack (Keputusan Awal)

- **Mobile:** Flutter, Android 10+ dan iOS 16+
- **Penyimpanan lokal:** SQLite
- **Peta offline:** MBTiles, per area konsesi
- **Backend:** VPS sewaan (penyedia belum ditentukan)
- **Integrasi:** API ke GIS korporasi (spesifikasi sedang disusun)

## Struktur Repositori

```
reclaim-geo/
├── README.md
└── docs/
    └── hasil-grilling.md   # Keputusan kebutuhan dari sesi grilling
```

## Item Terbuka

Lihat bagian "Item Terbuka" di [docs/hasil-grilling.md](docs/hasil-grilling.md).
