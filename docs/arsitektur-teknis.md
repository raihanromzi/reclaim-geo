# Arsitektur Teknis reclaim-geo (Draf untuk Proposal)

- **Tanggal:** 16 Desember 2026
- **Status:** Draf. Belum final. Harga belum terverifikasi.
- **Sumber keputusan:** [hasil-grilling.md](hasil-grilling.md), [brief-final.md](brief-final.md), [kontrak-api-gis.md](kontrak-api-gis.md)
- **Diagram:** [diagrams/system-design.html](diagrams/system-design.html)

Dokumen ini menerjemahkan keputusan grilling menjadi arsitektur teknis, kapasitas, estimasi biaya, dan daftar celah yang harus ditutup sebelum TDD.

---

## 1. Ringkasan Kebutuhan

### Fungsional

- Aplikasi mobile Flutter untuk Android 10+ dan iOS 16+, dengan operasi penuh offline.
- Pendaftaran pohon dengan ID dari blok nomor 500 yang dialokasikan server, pemindaian QR dan Code 128, serta input manual.
- Monitoring berkala dan catatan tindakan silvikultur, terikat ke pohon yang sama.
- Geotagging GNSS dengan peringatan akurasi di atas 10 m. Penyimpanan tidak diblokir.
- Foto dari kamera in-app, dikompresi ke 200–500 KB, dengan watermark (ID, koordinat, waktu, petugas/site, akurasi).
- Peta dasar MBTiles offline per area konsesi, maksimum 500 MB per site.
- Sinkronisasi otomatis di latar belakang, plus tombol manual. Teks dan foto boleh lewat seluler tanpa batas kuota.
- Web dashboard dengan Web-GIS, master data, generator barcode, analitik, dan ekspor (xlsx, csv, SHP, GeoJSON, KML).
- Integrasi API ke GIS korporasi (lihat kontrak, masih TBD).
- Bahasa Indonesia dan Inggris.

### Non-fungsional

| Atribut | Target | Sumber |
|---|---|---|
| Ketersediaan data offline | Zero data loss di perangkat | Brief 7 |
| Login offline | 30 hari sejak login online terakhir | Q4 |
| Konflik data master | Terakhir disinkron menang, dengan jejak | Q13 |
| Jejak audit | Permanen, tidak boleh dihapus | Q25 |
| Enkripsi transit | HTTPS/TLS 1.3 | Brief 7 |
| Enkripsi backup mandiri | Kata sandi yang dibuat petugas | Q24 |
| Residency data | Indonesia (Tencent Cloud Jakarta) | Q29a |
| Skala | 50.000 pohon/tahun, 30 perangkat sinkron bersamaan | Q12 |
| Peta offline | Maksimum 500 MB per site | Q9a |

**Belum ditetapkan di sumber:** RPO, RTO, SLA ketersediaan, dan target latensi. Lihat bagian 8.

---

## 2. Keputusan Arsitektur (ADR Ringkas)

Setiap ADR memakai format status, konteks, keputusan, alternatif, dan konsekuensi. Status "Diusulkan" berarti belum disetujui penanggung jawab.

### ADR-001: Flutter sebagai satu codebase lintas platform
- **Status:** Diterima (Q10, Q30)
- **Konteks:** Android dan iOS sejak awal. Tim kecil. Perlu akses GNSS, kamera, SQLite, dan peta offline.
- **Keputusan:** Flutter.
- **Alternatif:** React Native (modul GNSS dan kamera butuh native tambahan); dua codebase native (biaya dua kali lipat).
- **Konsekuensi:** Plugin GNSS mentah dan peta MBTiles harus diuji di kedua platform. Perlu ada tim yang kuat di Dart.

### ADR-002: SQLite terenkripsi sebagai penyimpanan lokal
- **Status:** Diusulkan (celah, lihat G3)
- **Konteks:** Data pohon, koordinat, dan foto harus aman saat perangkat hilang atau dicuri. Brief hanya menyebut SQLite.
- **Keputusan:** SQLite dengan enkripsi at-rest (misalnya SQLCipher), kunci disimpan di secure storage OS.
- **Alternatif:** SQLite tanpa enkripsi (risiko data bocor); enkripsi hanya pada backup (tidak melindungi data aktif).
- **Konsekuensi:** Sedikit beban CPU. Remote wipe tidak mungkin saat offline, jadi perlindungan utama ada di enkripsi dan kedaluwarsa sesi.

### ADR-003: Outbox pattern dengan idempotensi per record
- **Status:** Diusulkan
- **Konteks:** Sinkronisasi harus tahan putus koneksi, tidak boleh duplikat, dan tidak boleh kehilangan data.
- **Keputusan:** Setiap perubahan lokal masuk tabel outbox dengan UUID dan `client_seq`. Server menerima secara idempoten berdasarkan UUID. Batch teks dikirim dulu, foto menyusul dengan unggah yang bisa dilanjutkan (resumable).
- **Alternatif:** Sinkronisasi snapshot penuh (boros bandwidth); CRDT (terlalu kompleks untuk kebutuhan ini).
- **Konsekuensi:** Server harus menyimpan kunci idempotensi. Perlu uji putus koneksi di tengah batch.

### ADR-004: ID pohon dari blok nomor yang dialokasikan server
- **Status:** Diterima (Q3, Q26)
- **Konteks:** Label harus bisa dicetak sebelum lapangan, tetapi perangkat bekerja offline.
- **Keputusan:** Server memberi setiap perangkat blok 500 nomor. Perangkat mengambil nomor berikutnya dari blok. Blok baru diminta saat sisa tipis.
- **Alternatif:** ID dengan awalan perangkat (label tidak bisa dicetak sebelum perangkat terdaftar); ID final dari server (label tidak bisa dicetak lebih dulu).
- **Konsekuensi:** Nomor yang tidak terpakai (perangkat rusak) hangus. Perlu kebijakan pengembalian blok. Pendaftaran ganda tetap bisa terjadi dari label yang dipasang dua kali; ditolak dan masuk karantina (Q14).

### ADR-005: Penyimpanan foto dan MBTiles di object storage
- **Status:** Diusulkan
- **Konteks:** Foto 200–500 KB, sekitar 150.000 foto per tahun. MBTiles hingga 500 MB per site.
- **Keputusan:** Object storage Tencent COS untuk foto, file MBTiles, dan arsip backup. Database hanya menyimpan path dan hash.
- **Alternatif:** Foto sebagai BLOB di PostgreSQL (membengkakkan database dan backup); disk VPS lokal (tidak aman untuk skala dan backup).
- **Konsekuensi:** Perlu URL bertanda tangan untuk unduh. Perlu hash SHA-256 saat pengambilan foto untuk verifikasi integritas.

### ADR-006: PostgreSQL dengan PostGIS sebagai database pusat
- **Status:** Diusulkan (keputusan kunci yang belum diambil di grilling)
- **Konteks:** Data relasional (master, pohon, riwayat) dan kueri spasial (filter petak, peta sebaran, ekspor GIS). Brief menyebut "relasional" dan "ACID", tetapi tidak memilih produk.
- **Keputusan:** PostgreSQL dengan ekstensi PostGIS. Primary dan standby di Jakarta.
- **Alternatif:** MySQL (dukungan spasial lebih lemah); DynamoDB atau NoSQL (tidak cocok dengan relasi dan ACID).
- **Konsekuensi:** Operasi database perlu kompetensi. Managed PostgreSQL mengurangi beban itu, tetapi biayanya lebih tinggi daripada self-managed di VPS.

### ADR-007: Antrean job di PostgreSQL, bukan Redis atau Kafka
- **Status:** Diusulkan
- **Konteks:** Beban sinkronisasi kecil (puncak sekitar 6 permintaan per detik). Jobnya: proses batch, unggah foto, dan kirim ke GIS.
- **Keputusan:** Tabel job di PostgreSQL dengan `SKIP LOCKED`, worker di instance yang sama dengan API.
- **Alternatif:** Redis (komponen tambahan, tanpa kebutuhan jelas); Kafka (terlalu berat untuk skala ini).
- **Konsekuensi:** Lebih sedikit komponen dan biaya. Jika beban naik jauh di atas skala 50.000 pohon per tahun, pertimbangkan ulang.

### ADR-008: Resolusi konflik per jenis data
- **Status:** Diterima sebagian (Q13); aturan ordering diusulkan (G2)
- **Konteks:** Dua perangkat bisa mengubah data master yang sama. Monitoring dan tindakan tidak pernah saling menimpa.
- **Keputusan:**
  - Data master (pohon, lokasi, tanaman): terakhir disinkron menang, versi sebelumnya disimpan di jejak.
  - Monitoring dan tindakan: append-only, tidak ada konflik.
  - `status_terkini`: dihitung di server dari record terbaru berdasarkan urutan penerimaan server, bukan jam perangkat.
- **Alternatif:** Urutan berdasarkan jam perangkat (rentan jam salah).
- **Konsekuensi:** Perlu kolom `server_received_at` dan `device_recorded_at` di setiap record.

### ADR-009: Autentikasi dengan sesi offline 30 hari
- **Status:** Diusulkan
- **Konteks:** Petugas bekerja berminggu-minggu tanpa jaringan. Akun bisa dinonaktifkan admin.
- **Keputusan:** Saat login online, server memberi token akses pendek (misalnya 15 menit) dan refresh token. Di perangkat, sesi offline ditandai waktu login online terakhir, dan kedaluwarsa setelah 30 hari. Saat sinkron, server memeriksa status akun dan refresh token.
- **Alternatif:** Token tanpa kedaluwarsa (risiko akun yang dicabut tetap aktif).
- **Konsekuensi:** Akun yang dicabut tetap bisa bekerja sampai sinkron berikutnya, dan itu harus diterima secara eksplisit.

### ADR-010: Integrasi GIS melalui adapter dengan outbox dan percobaan ulang
- **Status:** Diusulkan. Sistem GIS korporasi dibangun dan dimiliki tim reclaim-geo (dikonfirmasi), jadi kontrak dirancang bersama, bukan mengikuti pihak luar.
- **Konteks:** Protokol, autentikasi, dan skema GIS belum ada.
- **Keputusan:** Adapter terpisah di backend. Data keluar lewat outbox, dengan percobaan ulang eksponensial dan dead-letter queue. Pemetaan atribut mengikuti tabel di kontrak.
- **Alternatif:** Integrasi langsung dari dashboard (tidak aman dan sulit diuji).
- **Konsekuensi:** Integrasi tidak memblokir sinkronisasi petugas. Jika GIS tidak tersedia, data tetap masuk ke sistem pusat.

### ADR-011: Hosting dua instance backend di belakang load balancer
- **Status:** Diusulkan
- **Konteks:** Satu VPS adalah titik gagal tunggal. Brief menyebut "VPS sewaan".
- **Keputusan:** Dua instance backend di Tencent Cloud Jakarta, load balancer (CLB), dan database primary-standby.
- **Alternatif:** Satu VPS (lebih murah, tidak tahan gangguan); Kubernetes (terlalu berat untuk skala ini).
- **Konsekuensi:** Biaya lebih tinggi. Perlu cek ketersediaan multi-zona di Jakarta (lihat G5).

---

## 3. Komponen

| No | Komponen | Teknologi yang diusulkan | Peran | Node di diagram |
|---|---|---|---|---|
| 1 | Aplikasi mobile | Flutter, SQLite terenkripsi, plugin GNSS, plugin MBTiles | Offline penuh, outbox, kamera, watermark | Aplikasi Flutter |
| 2 | Load balancer | Tencent CLB | TLS 1.3, distribusi ke instance | Load balancer |
| 3 | Backend API dan worker | TypeScript (NestJS atau Fastify) diusulkan, dua instance | API, sinkronisasi, job, adapter GIS | API dan worker |
| 4 | Database | PostgreSQL + PostGIS, primary dan standby | Data master, pohon, riwayat, audit | Database |
| 5 | Object storage | Tencent COS | Foto, MBTiles, arsip backup | Object storage |
| 6 | Web dashboard | React dengan MapLibre GL, statis di COS + CDN | Web-GIS, master, barcode, analitik, ekspor | Web dashboard |
| 7 | Layanan ekspor | Di dalam backend, job asinkron | Generate xlsx, csv, SHP, GeoJSON, KML | (dalam API) |
| 8 | Adapter GIS | Di dalam backend | Kirim ke GIS korporasi | (dalam API) |
| 9 | Observabilitas | Tencent Cloud Monitor dan CLS, opsional Prometheus dan Grafana | Metrik, log, alert | Monitoring dan backup |
| 10 | Backup | Snapshot harian database, PITR, salinan ke COS | Pemulihan | Monitoring dan backup |

> **Catatan pilihan teknologi backend dan web:** brief tidak menetapkan bahasa backend. TypeScript dan React diusulkan agar satu bahasa bisa dipakai di backend dan dashboard. Ini belum diputuskan dan perlu dikonfirmasi tim.

---

## 4. Alur Data Utama

1. **Pra-lapangan:** Login online. Aplikasi mengunduh master, blok nomor, dan MBTiles (dari COS).
2. **Lapangan:** Petugas memindai, mengisi form, dan mengambil foto. Semua tersimpan di SQLite dengan status `Belum Tersinkron`. Foto ditulis ke penyimpanan lokal terenkripsi.
3. **Sinkron:** Saat jaringan stabil, outbox mengirim batch teks ke API. API menyimpan secara idempoten dan mengembalikan ACK. Foto diunggah bertahap ke COS, lalu path dan hash dicatat di database.
4. **Pasca-sinkron:** Dashboard membaca data. Job menjalankan kirim ke GIS. Status record berubah menjadi `Tersinkron`.

---

## 5. Kapasitas dan Estimasi Beban

Semua angka berasal dari asumsi di bawah. Angka ini dasar desain, bukan jaminan.

### Asumsi

| Parameter | Nilai | Sumber |
|---|---|---|
| Pohon baru per tahun | 50.000 | Q12 |
| Hari kerja efektif per tahun | 250 | Asumsi |
| Perangkat sinkron bersamaan | 30 | Q12 |
| Monitoring per pohon per tahun | 2 | Asumsi |
| Tindakan per pohon per tahun | 1 | Asumsi |
| Foto per pohon baru | 1 | Asumsi |
| Foto per monitoring | 1 | Asumsi |
| Ukuran foto rata-rata | 350 KB (rentang 200–500 KB) | Brief 5.4 |
| Ukuran satu baris database (rata-rata) | 1 KB | Asumsi |
| Site MBTiles | 5 site, masing-masing maksimum 500 MB | Asumsi, Q9a |
| Perangkat per site | 6 (30 perangkat dibagi 5 site) | Asumsi |
| Tahun proyeksi | 5 | Asumsi |

### Hasil

| Metrik | Perhitungan | Hasil |
|---|---|---|
| Pohon baru per hari kerja | 50.000 / 250 | 200 |
| Foto per tahun | 50.000 × 1 + 100.000 × 1 | 150.000 |
| Penyimpanan foto per tahun | 150.000 × 350 KB | 52,5 GB |
| Penyimpanan foto kumulatif 5 tahun | 52,5 GB × 5, dengan pertambahan | ~265 GB |
| Baris database per tahun | 50.000 pohon + 100.000 monitoring + 50.000 tindakan | 200.000 baris, ~200 MB |
| Baris database kumulatif 5 tahun | 200.000 × 5 | ~1 juta baris, ~1 GB |
| Foto per perangkat per hari | 200 pohon/hari ÷ 30 × ~3 foto | ~20 foto (~7 MB) |
| Data sinkron per perangkat per hari | ~20 pohon + ~60 foto | ~21 MB |
| Beban sinkron agregat (2 jam) | 30 × 21 MB | ~630 MB, ~0,7 Mbps rata-rata |
| Permintaan puncak | ~30 perangkat, ~200 permintaan per perangkat per hari | ~6 permintaan per detik |
| Egress MBTiles per rilis | 30 × 500 MB | ~15 GB |
| Egress MBTiles per tahun | 4 rilis per tahun | ~60 GB, dibulatkan ke 100 GB |

### Kesimpulan kapasitas

- **Database:** kecil. PostgreSQL 2 vCPU dan 4 GB RAM cukup untuk beban sekarang. Ukuran tidak menjadi masalah dalam 5 tahun.
- **Backend:** beban rendah. Dua instance kecil sudah cukup. Ketersediaan lebih penting daripada kapasitas.
- **Penyimpanan:** foto sekitar 300 GB dalam 5 tahun. Anggaran ruang 350 GB.
- **Jaringan:** beban sinkron rata-rata di bawah 1 Mbps. Egress MBTiles adalah biaya terbesar per GB.
- **Risiko kapasitas:** angka 50.000 pohon per tahun adalah angka pilot. Jika data resmi perusahaan lebih besar, hitung ulang. Skala 10 kali lipat masih relatif kecil untuk arsitektur ini.

---

## 6. Estimasi Biaya

Hosting tetap Tencent Cloud Jakarta. Untuk anggaran, perkiraan memakai harga Azure Indonesia Central sebagai proxy: sekitar USD 496 per bulan dengan HA, atau sekitar USD 5.950 per tahun. Rinciannya ada di [estimasi-biaya-azure.md](estimasi-biaya-azure.md). Angka ini bukan harga Tencent. Bagian di bawah tetap kerangka untuk Tencent Cloud yang belum berharga.

> **Harga belum terverifikasi.** Pencarian web tidak menemukan daftar harga resmi Tencent Cloud region Jakarta untuk CVM dan PostgreSQL. Harga COS Jakarta juga tidak lengkap. Skill `cost-estimation` ditujukan untuk Azure dan tidak bisa dipakai untuk Tencent Cloud. Kolom harga di bawah dibiarkan kosong sampai diisi dari kalkulator resmi Tencent.

| Item | Spesifikasi | Kuantitas | Dasar hitung | Harga satuan (USD/bulan) | Estimasi bulanan |
|---|---|---|---|---|---|
| Instance backend | 4 vCPU, 8 GB | 2 | per instance | TBD | TBD |
| Load balancer (CLB) | Public, TLS | 1 | per instance | TBD | TBD |
| PostgreSQL managed | 2 vCPU, 4 GB, primary + standby | 1 | per instans | TBD | TBD |
| Penyimpanan database | SSD, ~20 GB awal | 1 | per GB | TBD | TBD |
| Object storage COS | Standard, ~300 GB | 300 GB | per GB | TBD | TBD |
| Egress COS | ~100 GB per tahun | ~8 GB per bulan | per GB | ~0,12 (tidak terverifikasi) | ~1 |
| Backup database | Snapshot harian, retensi 30 hari | ~30 GB | per GB | TBD | TBD |
| Observabilitas | Log dan metrik | Sesuai pemakaian | per GB | TBD | TBD |
| CDN untuk dashboard | Statis | Sesuai pemakaian | per GB | TBD | TBD |
| Domain dan sertifikat TLS | 1 domain | 1 | per tahun | TBD | TBD |

**Harga yang perlu diminta ke Tencent:**

1. Harga CVM 4 vCPU/8 GB region Jakarta, dengan pembayaran bulanan atau tahunan.
2. Harga TencentDB for PostgreSQL primary dan standby di Jakarta.
3. Harga COS standard dan egress di Jakarta.
4. Apakah multi-zona tersedia di Jakarta, dan berapa biayanya.
5. Mata uang penagihan (USD atau CNY).

**Biaya di luar infrastruktur (perlu masuk proposal):** pengembangan aplikasi mobile, pengembangan backend, pengembangan dashboard, integrasi GIS (bergantung kontrak), pengujian di perangkat lapangan, pelatihan petugas, dan operasi berkelanjutan.

---

## 7. Diagram

Diagram sistem ada di [diagrams/system-design.html](diagrams/system-design.html). Diagram ini memuat sembilan node: aplikasi, load balancer, API dan worker, database, COS, dashboard, GIS korporasi, observabilitas dan backup, serta admin/supervisor sebagai pengguna.

---

## 8. Celah dan Keputusan yang Belum Lengkap

Ini daftar yang harus ditutup sebelum TDD. Urutan dari yang paling mendesak.

| ID | Celah | Dampak | Usulan penutupan | Pemilik |
|---|---|---|---|---|
| G1 | Kontrak API GIS masih TBD (protokol, auth, skema, EPSG). Pemilik sudah dikonfirmasi: tim reclaim-geo | Integrasi GIS tidak bisa didesain | Lengkapi kolom TBD di [kontrak-api-gis.md](kontrak-api-gis.md) | Tim reclaim-geo |
| G2 | Urutan `status_terkini` bergantung pada jam perangkat | Status bisa salah jika jam perangkat keliru | Simpan `server_received_at` dan `device_recorded_at`; urutkan dengan `server_received_at` | Tim backend |
| G3 | Enkripsi data lokal dan kehilangan perangkat belum ditetapkan | Data pohon dan foto bisa bocor jika perangkat dicuri | ADR-002 dengan SQLCipher; putuskan kebijakan kehilangan perangkat | Tim mobile dan keamanan |
| G4 | RPO, RTO, dan SLA belum ditetapkan | Tidak ada target pemulihan untuk diuji | Usulkan RPO 24 jam dan RTO 4 jam, lalu konfirmasi | Penanggung jawab proyek |
| G5 | Ketersediaan multi-zona di Tencent Jakarta belum diverifikasi | Desain HA mungkin tidak bisa dipenuhi | Cek ke Tencent sebelum finalisasi ADR-011 | Tim infrastruktur |
| G6 | Mekanisme distribusi MBTiles (siapa mengunggah, versi, dan unduhan) belum ditetapkan | Peta bisa usang atau rusak di perangkat | Versi per site di tabel metadata, unduhan lewat COS dengan hash | Tim backend dan GIS |
| G7 | Backup terenkripsi dengan kata sandi petugas: kehilangan kata sandi berarti data tidak bisa dipulihkan | Risiko kehilangan data | Peringatkan saat ekspor; pertimbangkan kunci pemulihan oleh admin | Penanggung jawab proyek |
| G8 | Ekspor backup ke SD card berisiko kebocoran | Data bisa dicuri dari perangkat yang tidak terkendali | Batasi lokasi ekspor, atau enkripsi kuat dengan kunci dari server | Keamanan |
| G9 | Pengembalian blok nomor yang tidak terpakai belum diatur | Nomor terbuang | Kebijakan hangus setelah masa tertentu, atau pengembalian manual oleh admin | Penanggung jawab proyek |
| G10 | Lingkungan (dev, staging, prod) dan CI/CD | Risiko rilis tidak aman | Rancangan ada di bagian 8a; perlu persetujuan dan dibangun sebelum MVP | Tim DevOps |
| G11 | Observabilitas dan alert belum ditetapkan | Kegagalan sinkron tidak terdeteksi | Metrik antrean, latensi, dan galat sinkron; alert ke tim | Tim DevOps |
| G12 | Integritas foto: hash belum diwajibkan | Foto bisa dimanipulasi setelah diambil | Hash SHA-256 saat pengambilan, diverifikasi di server | Tim mobile dan backend |
| G13 | Bahasa backend dan dashboard belum dipilih | Estimasi dan tim bergantung pada ini | Usulkan TypeScript dan React; konfirmasi | Penanggung jawab teknis |
| G14 | Harga Tencent belum terverifikasi | Proposal biaya tidak bisa dikirim | Minta penawaran resmi dari Tencent | Penanggung jawab proyek |
| G15 | Pilihan database: managed atau self-managed di VPS | Biaya dan beban operasi berbeda | Putuskan setelah harga diketahui (ADR-006) | Penanggung jawab teknis |

---

## 8a. Lingkungan, DevOps, dan Kesiapan Produksi

Proyek ini dikerjakan end-to-end oleh tim reclaim-geo, dari mobile, dashboard, backend, sistem GIS, sampai operasi. Target: siap dipakai pengguna di produksi, dengan staging dan production terpisah.

### Lingkungan

| Lingkungan | Tujuan | Infrastruktur | Data | Akses |
|---|---|---|---|---|
| Dev | Pengembangan lokal | Docker Compose lokal; simulator dan perangkat uji | Data sintetis | Tim |
| Staging | Uji integrasi, UAT, uji beban, dan gladi rilis | VPS Tencent Jakarta terpisah, topologi sama dengan produksi | Data sintetis atau anonim. Data produksi tidak boleh masuk | Tim dan penguji UAT |
| Production | Operasional | VPS Tencent Jakarta dengan HA penuh | Data nyata | Terbatas, tercatat di audit |

Aturan lingkungan:

- Konfigurasi per lingkungan diambil dari secret manager, tidak ditulis di repositori.
- Aplikasi mobile dibedakan dengan flavor. Build staging (misalnya `reclaim-geo-staging`) memakai base URL staging, sehingga tidak tertukar dengan build produksi.
- Lingkungan staging dan production memakai infrastruktur yang sama, dibuat dari kode yang sama, agar uji di staging mewakili produksi.

### Alur rilis

1. Pengembangan di branch fitur, lalu pull request.
2. CI menjalankan lint, uji unit, uji integrasi, build, dan pemindaian dependensi.
3. Merge ke `main` memicu deploy otomatis ke staging.
4. UAT di staging. Uji beban dan uji restore database dijalankan di sini.
5. Tag rilis dibuat, dan deploy ke production dilakukan setelah persetujuan manual.
6. Aplikasi mobile: build Android (AAB) dan iOS (IPA) dari CI. Distribusi uji lewat Play Console internal track dan TestFlight. Produksi lewat Play Store dan App Store.

### Kompatibilitas dan migrasi

- Aplikasi di lapangan bisa tertinggal berminggu-minggu. API harus tetap menerima versi aplikasi yang lebih lama.
- API diberi versi (`/v1`). Perubahan kontrak sinkron harus kompatibel mundur. Perubahan yang tidak kompatibel memerlukan versi baru.
- Server menetapkan versi minimum aplikasi yang didukung. Aplikasi di bawah versi itu diminta memperbarui, tetapi data lokalnya tetap aman dan tetap bisa disinkronkan setelah update.
- Migrasi database memakai pola expand-contract: kolom atau tabel baru ditambahkan lebih dulu, lalu kode lama dihapus setelah semua aplikasi diperbarui.

### Infrastruktur sebagai kode

- Terraform dengan provider Tencent Cloud untuk VPS, database, COS, CLB, jaringan, dan DNS. Satu konfigurasi per lingkungan.
- Secret disimpan di secret manager. File `.env` sudah diabaikan oleh `.gitignore`.

### Kesiapan produksi (syarat sebelum go-live)

- **Backup dan pemulihan:** restore database diuji di staging. Target RPO 24 jam dan RTO 4 jam (usulan, perlu persetujuan).
- **Observabilitas:** metrik antrean sinkron, latensi, galat, dan kapasitas disk, dengan alert ke penanggung jawab.
- **Uji beban:** 30 perangkat sinkron bersamaan, ditambah kueri dashboard pada data sintetis lima tahun.
- **Keamanan:** uji keamanan dasar sesuai OWASP ASVS, pemindaian dependensi, dan uji penetrasi sebelum rilis pertama.
- **Rollback:** versi sebelumnya siap dideploy ulang. Migrasi yang tidak bisa dibalik harus lewat expand-contract.
- **Health check:** endpoint liveness dan readiness dipakai oleh load balancer.
- **Retensi:** log dan jejak audit disimpan sesuai Q25 (permanen untuk jejak audit).
- **Runbook:** sinkron gagal, GIS tidak tersedia, failover database, dan kehilangan perangkat.
- **Uji perangkat nyata:** beberapa model Android dan iOS, termasuk uji GNSS di bawah kanopi.
- **Dukungan:** pelatihan petugas dan kanal bantuan selama masa awal operasi.

### Keputusan baru (usulan, perlu disetujui)

- **ADR-012:** tiga lingkungan terpisah (dev, staging, production). Staging memakai topologi yang sama dengan produksi.
- **ADR-013:** trunk-based development dengan deploy otomatis ke staging dan persetujuan manual untuk production.
- **ADR-014:** Terraform untuk seluruh infrastruktur.

**Dampak biaya:** staging menambah biaya infrastruktur. Angkanya belum dihitung dan perlu ditambahkan ke [estimasi-biaya-azure.md](estimasi-biaya-azure.md) sebagai bagian dari perkiraan anggaran.

## 9. Risiko

| Risiko | Kemungkinan | Dampak | Mitigasi |
|---|---|---|---|
| Kontrak GIS terlambat | Tinggi | Jadwal MVP mundur | Integrasi di belakang adapter; sinkronisasi petugas tidak bergantung pada GIS |
| Perangkat hilang sebelum sinkron | Sedang | Data hilang | Enkripsi lokal, backup mandiri, peringatan sinkron rutin |
| Konflik data master | Rendah | Data tertimpa | Riwayat versi dan jejak audit |
| Kehilangan kata sandi backup | Sedang | Data tidak bisa dipulihkan | Peringatan saat ekspor, kebijakan pemulihan |
| Ketergantungan pada Flutter plugin GNSS dan MBTiles | Sedang | Modul tertentu bermasalah di satu platform | Uji awal di perangkat nyata, siapkan jalur native |
| Biaya egress lebih besar dari perkiraan | Rendah | Biaya bulanan naik | Pantau egress, batasi rilis MBTiles |
| Beban puncak lebih besar dari perkiraan | Rendah | Sinkron lambat | Antrean dan batas kecepatan unggah |

---

## 10. Langkah Berikutnya

1. Penanggung jawab proyek menetapkan RPO, RTO, dan bahasa backend (G4, G13).
2. Tim proyek melengkapi kontrak GIS (G1).
3. Minta penawaran resmi Tencent untuk Jakarta (G14, G5).
4. Setelah itu, susun TDD dengan ADR yang sudah disetujui.
