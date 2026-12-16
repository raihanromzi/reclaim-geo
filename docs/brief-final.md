Brief Kebutuhan Pembuatan Aplikasi Geotagging & Barcode Tanaman (Area Reklamasi Pertambangan)
Atribut Dokumen
	Rincian Keterangan
	Nama Proyek
	Aplikasi Mobile Geotagging & Barcode Tanaman Reklamasi Tambang (Offline-First)
	Tanggal Penyusunan
	16 Desember 2026
	Status Dokumen
	Draft Brief Kebutuhan (Requirement Brief), direvisi setelah sesi grilling
	Fokus Arsitektur
	Offline-First Mobile App + Sinkronisasi Otomatis ke Database & Web Dashboard
	1. Latar Belakang & Ringkasan Eksekutif
Kegiatan reklamasi dan revegetasi di area pertambangan membutuhkan pendataan setiap pohon secara akurat, mulai dari penanaman awal, pemantauan berkala, hingga riwayat pemeliharaan. Kendala utama di lapangan adalah kondisi area pertambangan yang sering berada di wilayah blank spot (sulit atau tidak tersedia jaringan seluler/internet).


Dokumen ini merumuskan kebutuhan fungsional dan teknis pembuatan aplikasi mobile berbasis smartphone untuk pemindaian barcode dan geotagging tanaman yang dirancang khusus dengan pendekatan Offline-First. Seluruh data atribut pohon, koordinat GNSS/GPS, serta dokumentasi foto dapat direkam secara stabil dan disimpan pada memori lokal perangkat saat tidak ada jaringan. Data tersebut selanjutnya akan ditransmisikan ke basis data pusat dan disajikan pada dashboard web interaktif, baik secara otomatis ketika sinyal terdeteksi maupun secara manual atas instruksi pengguna.
2. Tujuan & Ruang Lingkup Proyek
2.1 Tujuan Utama
* Operasional Mandiri Tanpa Sinyal: Memastikan pendataan pohon di area reklamasi tetap berjalan tanpa kendala ketergantungan koneksi internet di lapangan.
* Presisi Identitas dan Spasial: Menjamin keunikan identitas fisik pohon dan koordinat presisi (lintang–bujur) berbasis kode barcode dan sensor GNSS internal.
* Visibilitas Pertumbuhan Terpadu: Mempermudah pemantauan tingkat kelangsungan hidup (survival rate), evaluasi pertumbuhan morfologi, deteksi dini gangguan alam/biologis, serta pencatatan tindakan silvikultur.
* Tata Kelola Data Terpusat: Menyediakan platform pelaporan berbasis web untuk manajemen progres reklamasi, audit internal, serta pemenuhan standar regulasi lingkungan pertambangan.
2.2 Ruang Lingkup Sistem
* Aplikasi Mobile (Petugas Lapangan): Beroperasi penuh secara offline untuk registrasi awal, pencarian data pohon, pemindaian kode, perekaman koordinat GNSS, pengisian survei berkala, pengambilan foto terkompresi, penyimpanan database lokal, dan pengelola antrean transmisi (sync queue).
* Backend & Database Pusat: Berfungsi menerima paket sinkronisasi inkremental dari banyak perangkat secara paralel, menyediakan verifikasi integritas data, mencegah duplikasi kode unik, serta mengelola penyimpanan data tabular dan media foto. Backend di-hosting pada VPS Tencent Cloud (region Jakarta) sehingga data tetap berada di Indonesia, dan terhubung ke API sistem GIS korporasi (lihat 9.1).
* Web Dashboard & Manajemen Data: Antarmuka berbasis browser yang memuat modul Web-GIS (peta sebaran pohon), manajemen data referensi (master data), mesin cetak nomor barcode, agregasi analitik perkembangan tanaman, serta fitur ekspor laporan.
3. Alur Kerja Operasional (End-to-End)
3.1 Pra-Lapangan (Saat Ada Sinyal)
* Petugas melakukan autentikasi pada aplikasi mobile saat berada di kantor operasional atau area berfasilitas internet.
* Aplikasi secara otomatis mengunduh atau menyinkronkan data master terbaru (struktur IUP/perusahaan, site, petak/blok reklamasi, taksonomi jenis tanaman, dan batch pembibitan) ke memori lokal smartphone.
* Label fisik barcode disiapkan atau dicetak dari web dashboard sesuai skema penomoran terstandarisasi untuk dibawa ke lokasi penanaman.
3.2 Di Lapangan (Mode Offline / Tanpa Sinyal)
* Petugas memindai label barcode pada pohon menggunakan kamera smartphone. Jika fisik label mengalami kendala (sobek, tertutup lumpur), petugas dapat mengetikkan kode unik melalui opsi input manual.
* Modul GNSS perangkat membaca koordinat geografis (latitude, longitude) langsung dari konstelasi satelit tanpa memakai pulsa data seluler.
* Petugas mengisi formulir registrasi tanam, evaluasi monitoring, atau form riwayat tindakan, serta mengambil foto kondisi fisik tanaman secara in-app.
* Seluruh data teks, nilai spasial, dan berkas gambar disimpan ke penyimpanan database lokal dengan penandaan status "Belum Tersinkron".
3.3 Pasca-Lapangan (Mode Online / Ada Sinyal)
* Begitu perangkat mendeteksi jaringan data seluler atau Wi-Fi yang stabil, aplikasi secara otomatis memulai sinkronisasi latar belakang (atau melalui pemicu manual tombol "Sinkronkan Sekarang").
* Teks dan foto boleh dikirim melalui data seluler tanpa batas kuota harian.
* Sistem menerapkan prioritas antrean: data tabular teks dikirimkan terlebih dahulu guna efisiensi bandwidth, disusul transmisi berkas foto secara bertahap (chunked queue).
* Setelah server pusat memberikan konfirmasi penerimaan (acknowledgment), status record di smartphone diperbarui menjadi "Tersinkron", dan visualisasi data langsung terdistribusi pada Web Dashboard.
4. Spesifikasi Data Lapangan (8 Kategori Wajib)
No
	Kategori Data
	Rincian Atribut & Ketentuan Input
	1
	ID/Barcode Pohon
	Format kode unik per individu tanaman, misal: TGS-2027-43-00001 (Nama Areal-Tahun-Blok-Nomor Urut). Mendukung tangkapan kamera internal dan pengetikan manual dilengkapi verifikasi anti-duplikasi. Nomor urut dialokasikan server dalam blok 500 nomor per perangkat sehingga label dapat dicetak sebelum lapangan. Pendaftaran ganda (ID yang sama dari dua perangkat) ditolak oleh server dan masuk antrean karantina untuk diputuskan supervisor.
	2
	Identitas Lokasi
	Nama IUP/Perusahaan, Site penambangan, Blok/Petak reklamasi, serta koordinat GPS (Latitude dan Longitude). Terisi semi-otomatis melalui seleksi master lokasi dan sensor GPS perangkat.
	3
	Data Tanaman
	Kategori jenis/spesies, nama lokal, nama ilmiah/botani, asal persemaian (nursery), dan nomor identitas batch bibit. Diinput melalui antarmuka dropdown atau autocomplete guna mencegah salah ketik (human error).
	4
	Data Penanaman
	Tanggal aktual penanaman, tahun realisasi, pola/jarak tanam (misal: 3x3 m, 4x4 m), serta klasifikasi tahapan reklamasi (reklamasi awal, revegetasi lanjut).
	5
	Kondisi Awal
	Parameter morfologi saat ditanam meliputi tinggi awal (cm), diameter batang dasar (cm/mm jika relevan), dan kondisi visual kesehatan bibit saat dipindahkan ke tanah.
	6
	Monitoring Berkala
	Tanggal inspeksi, pertambahan tinggi terkini, pembesaran diameter, status hidup/mati, evaluasi kesehatan umum, identifikasi agen perusak (serangan hama, kekeringan, genangan, longsor, kebakaran), dan lampiran foto kondisi riil.
	7
	Status Tanaman
	Penilaian ringkas klasifikasi pohon: Hidup, Mati, Perlu Penyulaman, Telah Disulam, Tumbuh Baik, atau Tumbuh Kurang Baik.
	8
	Riwayat Tindakan
	Log intervensi silvikultur yang meliputi pemupukan berkala, penyulaman bibit baru, penyiangan gulma, pemberantasan hama, beserta rekaman tanggal dan identitas personel pelaksana.
	5. Kebutuhan Fungsional Aplikasi Mobile (Offline-First)
5.1 Autentikasi & Sesi Offline
* Penyimpanan Token Terenkripsi: Autentikasi akun dilakukan saat online; kredensial divalidasi dan token sesi disimpan pada secure storage perangkat sehingga pengguna tidak di-logout paksa ketika bekerja berminggu-minggu di area blank spot. Sesi offline berlaku 30 hari sejak autentikasi online terakhir; setelah itu petugas wajib login ulang saat online, sedangkan data lokal tetap tersimpan. Akun yang dinonaktifkan admin ikut terkunci saat sinkronisasi berikutnya.
* Penetapan Penanggung Jawab: Setiap entri data, perubahan status, dan dokumentasi foto secara sistematis mengikat User ID petugas lapangan yang sedang aktif login.
5.2 Pemindaian Barcode & Penanganan Kode
* Mesin Pemindai Cepat: Modul pemindai kamera responsif yang mendukung simbologi Barcode 1D (Code 128) dan 2D (QR Code), dilengkapi toggle lampu senter (flash) terintegrasi untuk mendukung pencahayaan di area berkanopi lebat.
* Pencarian Alternatif: Fitur quick search dan entri manual disediakan jika label fisik pada pohon rusak, kotor oleh lumpur, atau hilang.
* Logika Percabangan Input:
   * Jika barcode belum terindeks di memori perangkat: aplikasi membuka antarmuka pendaftaran pohon baru (New Plant Registration).
   * Jika barcode telah tercatat: sistem menampilkan ringkasan histori dan menyodorkan aksi lanjut: "Tambah Monitoring Berkala" atau "Catat Tindakan Pemeliharaan".
5.3 Geotagging Offline (GPS/GNSS)
* Penerimaan Satelit Murni: Ekstraksi koordinat lintang dan bujur murni bersumber dari hardware chipset GNSS perangkat tanpa dependensi assisted-GPS berbasis sinyal internet.
* Indikator Akurasi Spasial: Visualisasi tingkat deviasi akurasi (dalam satuan meter). Disertai peringatan visual jika deviasi horizontal berada di atas ambang batas 10 meter untuk mencegah pergeseran titik plot. Peringatan ini tidak memblokir penyimpanan; nilai akurasi dan tanda akurasi rendah ikut tersimpan pada record.
* Peta Citra Offline: Kemampuan memuat layer peta dasar offline (offline tile package / MBTiles) dari area konsesi sehingga petugas dapat memverifikasi sebaran titik dan batas petak tanpa jaringan internet. Paket tile dibatasi per area konsesi dengan ukuran maksimum 500 MB per site.
5.4 Dokumentasi Foto & Watermark
* Kamera Terintegrasi (In-App Camera): Mengharuskan pengambilan gambar langsung melalui aplikasi untuk menjamin otentisitas waktu, arah, dan posisi geografis, serta menonaktifkan upload dari galeri publik.
* Optimalisasi Kompresi Otomatis: Berkas foto dikompresi langsung ke kisaran 200–500 KB per gambar dengan mempertahankan resolusi detail tanaman, sehingga tidak membebani memori ponsel dan mempercepat proses antrean data.
* Penerapan Stempel Visual (Watermark): Penempelan data permanen pada gambar hasil jepretan, mencakup: ID Barcode Pohon, Nilai Koordinat GPS, Waktu/Tanggal Perekaman, serta Identitas Petugas/Site Reklamasi, dan akurasi GPS (meter).
5.5 Penyimpanan Lokal & Mekanisme Sinkronisasi
* Database Lokal Terstruktur: Penggunaan database relasional lokal (SQLite) yang mampu mengelola ribuan data atribut dan jalur berkas secara acid-compliant tanpa risiko kehilangan data saat aplikasi ditutup paksa atau kehabisan daya.
* Dasbor Status Antrean (Sync Queue): Menu khusus yang memperlihatkan klasifikasi data: "Belum Tersinkron", "Sedang Mengunggah", "Gagal (Menunggu Retry)", dan "Tersinkron".
* Algoritma Resume & Retry: Penanganan kegagalan unggah secara adaptif; apabila sinyal putus di tengah proses transfer, transmisi akan dijeda dan dilanjutkan secara otomatis dari paket terakhir saat koneksi stabil kembali.
* Fitur Cadangan Mandiri (Manual Backup): Opsi ekspor arsip data terenkripsi (format JSON/ZIP) ke penyimpanan eksternal atau SD card sebagai protokol mitigasi apabila ponsel mengalami kerusakan fisik sebelum proses sinkronisasi terlaksana.
6. Kebutuhan Fungsional Web Dashboard & Database Pusat
6.1 Peta Sebaran Interaktif (GIS)
* Menampilkan titik koordinat seluruh pohon reklamasi di atas peta satelit dan layer topografi tambang.
* Fitur penyaringan spasial dan tabular berdasarkan multi-parameter: Nama IUP, Site Operasi, Blok/Petak Reklamasi, Tahun Tanam, dan Spesies Tanaman.
* Skema pewarnaan pin dinamis berdasarkan Status Tanaman (Hijau: Hidup/Baik, Kuning: Perlu Penyulaman, Merah: Mati, Biru: Selesai Disulam).
* Interaksi klik pada pin memunculkan jendela pop-up profil pohon, riwayat monitoring berkala kronologis, histori tindakan silvikultur, serta komparasi foto perkembangan.
6.2 Manajemen Data Master & Generator Barcode
* Manajemen penuh data entitas master: Data IUP, Area Site, Pemetaan Petak Reklamasi, Klasifikasi Tahapan Revegetasi, Taksonomi Jenis Pohon, serta Nomor Batch Bibit.
* Modul pembuatan nomor seri barcode otomatis berbasis aturan format baku (Nama Areal-Tahun-Blok-Nomor Pohon) dilengkapi fitur cetak label massal siap guna dalam format lembar cetak stiker/PDF.
6.3 Analitik & Pemantauan Reklamasi
* Papan metrik utama menampilkan: Total Tegakan Pohon Tertanam, Persentase Tingkat Keberhasilan Hidup (Survival Rate) per blok/umur tanam, dan Rekapitulasi Kebutuhan Bibit Sulaman.
* Grafik sebaran jenis gangguan lapangan (intensitas hama, kekeringan tanah, bahaya erosi/longsor).
* Diagram tren laju pertumbuhan rata-rata tanaman (kurva pertambahan tinggi dan diameter batang dari waktu ke waktu).
6.4 Ekspor Data & Laporan
* Ekspor data transaksional dan rekapitulasi ke format spreadsheet (.xlsx) dan format terbuka (.csv) sesuai filter aktif untuk kebutuhan audit dan pelaporan operasional.
* Ekspor data spasial ke dalam format industri GIS (Shapefile/SHP, GeoJSON, KML) untuk integrasi dengan sistem informasi geografis divisi Mine Plan & Environmental perusahaan.
6.5 Manajemen Pengguna & Hak Akses
* Petugas Lapangan: Hak akses aplikasi mobile untuk perekaman data lapangan, penelusuran histori lokal, dan monitoring inventarisasi pribadi.
* Supervisor / Koordinator Reklamasi: Hak akses web dashboard untuk verifikasi entri lapangan (opsional; data sah sejak tersinkron), pengelolaan master data blok, ekspor laporan berkala, dan pelacakan progres tim.
* Admin Sistem: Kontrol penuh atas arsitektur aplikasi, pengaturan otorisasi IUP/Site, pencadangan basis data, dan konfigurasi server.
7. Kebutuhan Non-Fungsional
* Keandalan Offline & Integritas Data: Menjamin ketiadaan data yang hilang (zero data loss) pada mode offline. Server pusat dilengkapi mekanisme resolusi konflik (conflict resolution) guna mencegah data ganda apabila terjadi pengiriman identitas pohon yang sama oleh perangkat berbeda. Untuk data master yang diubah dua perangkat saat offline, berlaku aturan terakhir disinkron menang dengan jejak audit lengkap.
* Desain Antarmuka Lapangan (Field UX): Tata letak antarmuka mobile dirancang dengan komponen visual kontras tinggi agar tetap terbaca jelas di bawah terik matahari, tombol sentuh berukuran ergonomis, serta minim pengetikan manual melalui penerapan selector list.
* Bahasa Antarmuka: Aplikasi mobile dan dashboard web tersedia dalam Bahasa Indonesia dan Bahasa Inggris.
* Spesifikasi Perangkat Minimal: Optimal untuk dijalankan pada smartphone Android (minimum Android versi 10.0) atau iOS (minimum iOS 16), kelas komersial menengah, yang memiliki modul GPS/GLONASS bawaan serta kamera dengan fitur fokus otomatis.
* Keamanan & Jejak Audit (Audit Trail): Seluruh komunikasi transmisi data dilindungi protokol enkripsi HTTPS/TLS 1.3. Basis data mencatat atribut metadata secara ketat (timestamp pembuatan, timestamp sinkronisasi, dan User ID) di setiap siklus modifikasi data. Jejak audit disimpan permanen dan tidak boleh dihapus. Cadangan mandiri (JSON/ZIP) dienkripsi dengan kata sandi yang dibuat petugas saat ekspor.
8. Ringkasan Struktur Data Inti
Pemisahan skema basis data antara tabel induk (entitas statis) dan tabel riwayat (entitas dinamis berkala) disusun untuk menjamin kecepatan kueri dan keandalan sinkronisasi:


* Master_Lokasi: id_lokasi, nama_iup, site, blok_petak, luas_area, tahap_reklamasi.
* Master_Tanaman: id_tanaman, jenis_tanaman, nama_lokal, nama_ilmiah, asal_persemaian, nomor_batch.
* Pohon (Tabel Induk): id_barcode (Primary Key), id_lokasi, latitude, longitude, id_tanaman, tanggal_tanam, tahun_tanam, pola_tanam, tinggi_awal, diameter_awal, status_terkini (diturunkan otomatis dari record monitoring atau tindakan terbaru), akurasi_gps, flag_akurasi_rendah, created_by, created_at.
* Log_Monitoring (Tabel Riwayat Berkala): id_monitoring (Primary Key), id_barcode (Foreign Key), tanggal_monitoring, tinggi_terkini, diameter_terkini, status_hidup, kondisi_kesehatan, jenis_gangguan, catatan_gangguan, file_foto_path, user_id_petugas, synced_at.
* Log_Tindakan (Tabel Riwayat Pemeliharaan): id_tindakan (Primary Key), id_barcode (Foreign Key), jenis_tindakan (pemupukan/penyulaman/penyiangan), tanggal_tindakan, keterangan_tindakan, user_id_pelaksana, synced_at.
9. Rekomendasi Tahapan Implementasi & Poin Diskusi Lanjutan
9.1 Tahapan Pengembangan yang Disarankan
Fase 1: Minimum Viable Product (MVP) - Fungsi Utama
* Pembangunan aplikasi mobile lintas platform (Flutter) untuk Android 10+ dan iOS 16+ dengan kapabilitas Offline-First (penyimpanan lokal SQLite, modul scan barcode/QR, pembacaan koordinat GNSS, kompresi foto otomatis, dan antrean sinkronisasi).
* Pembangunan Backend API dan basis data terpusat untuk penanganan sinkronisasi data teks dan file media.
* Web Dashboard fungsional awal untuk visualisasi tabular, peta sebaran titik sederhana, dan ekspor laporan tabular (.xlsx/.csv).
* Peta dasar offline berbasis MBTiles (maksimum 500 MB per site) pada aplikasi mobile petugas.
* Integrasi API ke GIS korporasi (kontrak API disusun tim proyek sebelum TDD selesai; berisiko terhadap jadwal).
Fase 2: Peningkatan Kapabilitas & Analitik Lanjutan
* Fitur batch barcode generator langsung ke templat label siap cetak pada dashboard web.
* Dashboard analitik metrik pertumbuhan, evaluasi survival rate, dan agregasi gangguan reklamasi.
* Modul ekspor spasial GIS (Shapefile, GeoJSON, KML) untuk integrasi lintas departemen.
9.2 Daftar Pertanyaan Konfirmasi untuk Tim Operasional / Vendor
Sebelum melangkah ke tahap perancangan arsitektur teknis detail (Technical Design Document) dan penetapan jadwal kerja, beberapa aspek berikut memerlukan keputusan final:

Status: seluruh pertanyaan di bawah sudah dijawab pada sesi grilling 16 Desember 2026. Jawaban: (1) QR Code dan Code 128 keduanya didukung; (2) Android dan iOS sejak awal, iOS 16+; (3) tile MBTiles masuk MVP; (4) 50.000 pohon per tahun dan 30 perangkat sinkron bersamaan; (5) API ke GIS korporasi masuk MVP, spesifikasi disusun tim proyek.


1. Standarisasi Fisik Label Barcode: Apakah penanda fisik di lapangan diputuskan menggunakan Barcode 1D (Code 128) atau QR Code 2D (disarankan QR Code karena memiliki koreksi kesalahan visual terhadap kotoran, lumpur, dan lecet)?
2. Dukungan Platform Sistem Operasi: Apakah pengembangan mobile difokuskan penuh pada ekosistem Android, atau ada kebutuhan khusus untuk perangkat berbasis iOS?
3. Penyediaan Peta Spasial Offline: Apakah petugas lapangan wajib melihat visualisasi peta satelit/vektor batas petak di layar ponsel saat offline, atau cukup penanda koordinat numerik dan status akurasi GPS?
4. Estimasi Beban Data & Konkurensi: Berapa kisaran volume total pohon yang akan didata setiap tahunnya, dan berapa jumlah personil lapangan yang berpotensi melakukan sinkronisasi secara bersamaan saat jam kerja berakhir?
5. Kebutuhan Integrasi Sistem Eksisting: Apakah arsitektur backend perlu dihubungkan secara langsung melalui API ke sistem ERP perusahaan, sistem GIS korporasi, atau sistem basis data lingkungan yang telah beroperasi saat ini?


10. Referensi Aplikasi Serupa (Benchmark: SW Maps)
Sebagai acuan perancangan pengalaman pengguna (user experience) dan arsitektur spasial mandiri, aplikasi mobile ini mengadopsi pola kerja aplikasi survei lapangan ternama, yakni SW Maps (GIS & Data Collector), khususnya dalam keandalan pengumpulan data geografis secara penuh di area tanpa jangkauan sinyal internet (blank spot).
10.1 Fitur Kunci SW Maps yang Diadopsi sebagai Standar Referensi
* Peta Dasar & Layer Offline: Kemampuan memuat peta citra satelit atau topografi lokal berbasis paket tile offline (format MBTiles), penayangan batas petak/blok konsesi tambang melalui overlay layer vektor (Shapefile, KML, GeoJSON), serta pelacakan posisi personel lapangan secara real-time di peta tanpa memerlukan koneksi data.
* Formulir Atribut Terstruktur (Template): Mekanisme pengisian data atribut terstandarisasi melalui skema formulir kustom (pilihan dropdown, checklist, input numerik, catatan teks, dan foto tersemat geotag) guna menjamin konsistensi kualitas entri data di seluruh tim lapangan.
* Indikator Akurasi GPS/GNSS & Dukungan Perangkat Eksternal: Pemantauan deviasi akurasi posisi (dalam meter) secara langsung, serta ketersediaan opsi konektivitas ke antena atau receiver GNSS eksternal (via Bluetooth atau USB) apabila diperlukan akurasi tinggi tingkat survei/RTK.
* Rekam Jejak & Ekspor Spasial: Pencatatan koordinat titik pohon secara presisi serta kemudahan ekspor paket data ke dalam format industri spasial terstandarisasi (Shapefile, GeoJSON, KML/KMZ, maupun spreadsheet Excel/CSV).
10.2 Nilai Tambah & Pembeda Utama Aplikasi yang Dibangun
* Pemindaian Barcode/QR Terintegrasi: Berbeda dengan SW Maps yang menitikberatkan pada digitasi titik spasial umum, aplikasi ini memfokuskan alur kerja pada pemindaian barcode unik pohon (contoh: TGS-2027-43-00001). Fitur ini langsung memanggil riwayat pohon, memblokir potensi duplikasi kode, dan memudahkan pencatatan monitoring berkala maupun riwayat silvikultur secara berulang pada pohon yang sama.
* Sinkronisasi Otomatis ke Database & Web Dashboard Pusat: Menghilangkan kebutuhan ekspor file manual (.shp/.kmz) dan pengiriman berkas mandiri dari ponsel ke pengawas. Seluruh entri dan foto tersimpan aman di database lokal (SQLite) dan langsung masuk antrean sinkronisasi latar belakang ke server pusat secara otomatis segera setelah perangkat mendeteksi jaringan internet.