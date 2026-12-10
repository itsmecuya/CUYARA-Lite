# Changelog — CUYARA Lite

Semua perubahan rilis publik resmi **CUYARA Lite** (`com.cuyara.lite`) serta pembaruan aktif pada branch pengembangan (`SC-CUYARA-Lite`) dicatat di dokumen ini.

---

## [v1.1.0] — Rilis Publik Stabil (`versionCode: 7`, Tag `v1.1.0`, Artefak `CUYARA.Lite.v1.1.0.7.apk`)

> Catatan: Promosi stabil dari kandidat rilis `1.1.0-rc.1` (`versionCode: 6`) untuk pemasangan baru maupun pembaruan langsung (*in-place update*) di atas `com.cuyara.lite` (`v1.0.0` Build 5 / `1.1.0-rc.1` Build 6) dengan sertifikat penandatanganan permanen CUYARA Lite yang sama. Pengujian perangkat Android fisik dan koneksi WhatsApp nyata telah dikonfirmasi selesai dan aman oleh pemilik proyek sebelum promosi stabil.

### Fitur & Peningkatan Baru di v1.1.0
- **Group Automation Suite (34 Fitur Terpusat):**
  - Registri 34 fitur (`CUYARA_FEATURE_REGISTRY`) dengan pewarisan bertingkat `Safe Defaults < Global < Account < Group < Feature` serta tombol reset per grup.
  - Manajemen & aksi grup (`#tagall`, `#hidetag`, Auto-Delete Command selektif saat bot admin, `#tagadmin`, `#groupinfo`, `#promote`, `#demote`, `#resetlink`, `#setname`, `#setdesc`, `#rules`, Welcome/TagNewMember, Poll native WhatsApp, Pin/Unpin).
  - Moderasi & proteksi (`AntiLink`, `AntiSpam`, `AntiToxic` berbasis aturan deterministik, `Warning` TTL + Auto-Kick, `AntiFloodMention`, `GroupLock`/`Unlock`, serta `AntiDelete` grup berbasis sesi aktif).
  - Otomasi & utilitas grup (`AutoReply` & `AutoReact` terisolasi per grup, `AFK Group Mention`, `AutoRead`/`AutoTyping`/`AutoRecording`, `GroupStats` & `ActivityTimeline` berbasis aktivitas nyata, `Config Backup/Restore`, serta `Local ChatBackup` terenkripsi AES-256-GCM / TXT / JSON).
- **Enam Peningkatan Group Intelligence (`CUYARA-ADVANCED-GROUP-INTELLIGENCE-01`):**
  1. **Reliability & Capability Center:** Diagnostik runtime/storage serta matriks status kapabilitas 34 fitur (`SUPPORTED`, `AVAILABLE`, `CONFIGURED`, `PERMISSION_GRANTED`, `VERIFIED`).
  2. **Advanced Audit & Recovery:** Log audit terstruktur dengan redaksi data sensitif (`[REDACTED]`), hingga 25 snapshot otomatis konfigurasi, dan pratinjau diff rollback (dengan pengingat bahwa pesan/kick WhatsApp yang sudah terkirim bersifat permanen).
  3. **Multi-Account Automation Manager:** Isolasi sesi, konfigurasi, jadwal, dan listener antar-akun WhatsApp tanpa pengiriman silang, lengkap dengan sinkronisasi `effectivePolicy` di dashboard.
  4. **Smart Moderation Intelligence:** Penilaian risiko berbasis aturan deterministik (`LOW`/`MEDIUM`/`HIGH`/`CRITICAL`) — tanpa klaim AI/ML palsu — lengkap dengan kebijakan `OBSERVE_ONLY`/`WARN`/`DELETE`/`ESCALATE`, allow/deny list anggota, simulasi dry-run, dan guard izin admin bot.
  5. **Visual Automation Builder:** 5 template workflow deklaratif berbasis aksi registri yang diawasi schema (bukan eksekusi JavaScript sembarang), kondisi terstruktur, cooldown & anti-loop, `SCHEDULE_TICK` persisten, sandbox dry-run, dan riwayat eksekusi.
  6. **Advanced Group Dashboard:** Telemetri observasi nyata, pencarian & filter grup (`ALL`, `BOT_ADMIN`, `NOT_ADMIN`, `CUSTOM_OVERRIDE`), indikator kesegaran data (`>45s`), status loading/empty/error, dan polling hemat daya.
- **Pemulihan Runtime Node.js, Pairing & Konektivitas (`CUYARA-NODE-RUNTIME-RESTART-LOOP-FIX-01` & `CUYARA-WA-PAIRING-CODE-FIX-01`):**
  - Perbaikan watchdog anti-restart-loop (circuit breaker & exponential backoff), toleransi tunda loopback HTTP saat event-loop JS masih aktif, penundaan tugas berat pasca-connect, serta pemulihan jaringan via `ConnectivityManager` (`/api/bots/network-recovered`).
  - Penautan Pairing Code 8 digit & Scan QR menunggu kesiapan penuh WebSocket + Noise handshake Baileys (`HTTP 409 PAIRING_IN_PROGRESS` anti-duplikasi), normalisasi nomor E.164 (`00`/`0`/`620`), serta sinkronisasi flush `creds.json` melintasi `515 restartRequired`.
- **Flexible Command Trigger & Privasi Resmi WhatsApp:**
  - Parser perintah *case-insensitive* mendukung `#`, `/`, `.`, `!`, atau tanpa prefix (`menu`, `#menu`, `/MENU`) dengan pelindung *false positive* kalimat natural, ditambah kontrol privasi resmi WhatsApp (`Last Seen`, `Online`, `Read Receipts`).
- **Private Chat Forwarder & Personal Tools (100% Lokal Tanpa API Key Gemini):**
  - **Private Chat Forwarder:** Penerusan chat pribadi 1-on-1 beserta media asli, timestamp `Asia/Jakarta`, format `[ PENERUSAN CHAT PRIBADI ]`, multi-tujuan (`OWNER`/`NUMBER`/`GROUP`), pengecualian kontak, dan mode Edit/Uji Koneksi.
  - **Message Scheduler (`#jadwal`)**, **Personal Reminder & To-Do (`#ingat`, `#todo`)**, serta **Personal Vault (`#save`, `#vault`)** untuk arsip pesan/media lokal.
- **Media, QRIS & Sinkronisasi Versi Tunggal:**
  - Perbaikan **Audio Sticker (`#sa`)** dan **PDF Maker (`#pdf`/`#topdf`)** termasuk konversi teks/dokumen ringan lokal, dukungan **Static QRIS & Dynamic Local EMVCo QRIS (`#qris`)**, serta sumber versi tunggal `1.1.0 (Build 7)` di `AboutView`, `BotDashboardView`, `GitHubPage`, `WelcomePopupModal`, `UpdateAvailableModal`, dan `AppUpdateManager.kt` (tanpa label RC/beta).

### Keterbatasan yang Diketahui (`Known Issues`)
- Pembatasan latar belakang agresif oleh pabrikan HP (MIUI/HyperOS, ColorOS, FuntouchOS, XOS/HiOS) tetap memerlukan izin **Auto-Start** dan baterai **Tanpa Pembatasan** di pengatur Android perangkat pengguna.
- Konversi dokumen `.docx`/`.xlsx` kompleks lewat `#pdf` menggunakan ekstraksi teks lokal sehingga tata letak visual rumit tidak identik dengan renderer desktop.
- Fitur `AntiDelete` grup menangkap pesan selama sesi runtime berjalan aktif (tidak memulihkan pesan yang dihapus sebelum aplikasi dibuka).

### Spesifikasi Teknis Rilis v1.1.0
| Parameter | Nilai Rilis |
| :--- | :--- |
| **Versi Publik** | `v1.1.0` (Stabil) |
| **Application ID** | `com.cuyara.lite` |
| **Version Code** | `7` |
| **Nama Artefak APK** | `CUYARA.Lite.v1.1.0.7.apk` |
| **Minimum Android** | Android 8.0 Oreo (`minSdk 26`) |
| **Target SDK** | Android 16 (`targetSdk 36`) |
| **Arsitektur (ABI)** | `arm64-v8a` |
| **Kompatibilitas Native** | 16 KB ELF Page-Size Aligned (Android 15+) |
| **Signing Scheme** | APK Signature Scheme v2 & v3 (Sertifikat permanen `com.cuyara.lite`) |

### Panduan Update In-Place (`v1.0.0` Build 5 / `1.1.0-rc.1` Build 6 → `v1.1.0` Build 7)
1. **Jangan uninstall** aplikasi `com.cuyara.lite` sebelumnya agar sesi WhatsApp, PIN Owner, Vault, Reminder, dan konfigurasi grup tetap tersimpan.
2. Pasang `CUYARA.Lite.v1.1.0.7.apk` langsung di atas versi terpasang (baik melalui pembaruan in-app maupun pemasangan APK manual dari GitHub Releases resmi).
3. Verifikasi aplikasi terbuka pada versi `v1.1.0 (Build 7)` dan jalankan kembali bot dengan sesi yang sudah tertaut.

---

## [v1.0.0] — Rilis Publik Pertama (`versionCode: 5`)

**CUYARA Lite v1.0.0** adalah rilis publik perdana aplikasi **Standalone On-Device WhatsApp Bot Host** untuk Android. Aplikasi ini memungkinkan Anda menjalankan bot WhatsApp Multi-Device secara penuh langsung di HP Android Anda sendiri — **tanpa sewa VPS, tanpa panel berbayar, tanpa server eksternal, dan tanpa setup Termux**.

---

### Keunggulan Utama On-Device Android

- **100% Lokal & Mandiri:** Runtime Node.js (Javet), engine WhatsApp Baileys, media processor FFmpegKit, dan penyimpanan sesi berjalan langsung di perangkat Android Anda.
- **Tanpa Biaya Server Bulanan:** Tidak memerlukan VPS, hosting, domain, atau tunnel pihak ketiga.
- **Privasi Terkendali:** Kredensial sesi WhatsApp, konfigurasi bot, dan media tersimpan di ruang internal terisolasi aplikasi (`filesDir`), bukan di server pihak ketiga.
- **Akses Panel Web Lokal (`#DASBOR`):** Kendalikan dashboard bot dari laptop atau perangkat lain dalam satu jaringan Wi-Fi lokal menggunakan token akses sementara.

---

### Fitur Utama yang Tersedia

- **Dashboard & Monitoring 3-Lapis:**
  - Pemantauan terpisah dan real-time untuk **Runtime Engine** (Node.js/Baileys), **Background Service** (Android Foreground Service & status izin sistem), serta **Daya & Termal** (mode baterai & suhu perangkat).
- **Pairing & Pemulihan Sesi Persisten:**
  - Mendukung penautan **Pairing Code (8 karakter)** dan **Scan QR**.
  - Mendukung pemulihan sesi otomatis saat runtime restart maupun pembaruan APK tanpa menghapus data sesi pengguna.
- **Arsitektur Multi-Bot Terisolasi:**
  - Kelola beberapa akun WhatsApp dalam ruang data dan sesi yang saling terpisah.
- **Command Handling & Moderasi Grup:**
  - Dukungan perintah interaktif (`#menu`, `#tujuan`, `#pengumuman`, `#DASBOR`, `#pinreset`, dll.), Group Guard, Anti-Link, dan Welcome/Goodbye.
- **Story Tools:**
  - **Auto Read & Auto Like Status** dengan penjadwalan adaptif dan filter cerdas.
  - **Download Media Status**, **ViewOnce Saver**, serta pencatatan **Anti-Delete & Anti-Edit Pesan**.
- **Sticker & Media Tools:**
  - Pembuatan stiker gambar dan video ringan langsung di perangkat menggunakan engine FFmpegKit native Android.
- **Message Forwarding & Destination Manager:**
  - Penerusan pesan otomatis yang terstruktur dengan hierarki prioritas rute **`CONTACT > PLUGIN > CATEGORY > DEFAULT`**.
  - Mendukung edit tujuan, toggle aktif/nonaktif cepat, serta dialog konfirmasi penghapusan.
- **Manajemen Daya, Scheduler & Termal:**
  - **Adaptive Non-Overlapping Scheduler** untuk mencegah penumpukan tugas latar belakang.
  - **3 Mode Daya (`BatteryMode`):** `BATTERY_SAVER`, `BALANCED`, dan `PERFORMANCE` dengan pengendalian konkurensi antrean dinamis.
  - **ThermalGovernor & Telemetri PowerManager Android** dengan mekanisme histeresis untuk melindungi perangkat dari panas berlebih.
- **Keamanan Owner Lokal:**
  - Kunci PIN/Password Owner lokal, 6 kode pemulihan darurat (`CYR-XXXX-XXXX`), serta reset PIN aman via OTP WhatsApp (`#pinreset`).

---

### Perbaikan Stabilitas & Penguatan Rilis

- **Abstraksi Identitas Grup Terpusat:**
  - Pemisahan identitas grup internal kanonik dari format transport JID WhatsApp (`@g.us`) yang kini diisolasi khusus pada lapisan adaptor Baileys.
  - Deduplikasi entri grup serta migrasi otomatis konfigurasi, aturan forwarding, jadwal, dan izin grup lama tanpa kehilangan data.
- **Pencegahan Kebocoran Memori & Keamanan Proses:**
  - Bounded cache pada pemantauan pesan/story serta pembersihan jadwal non-esensial saat mode hemat daya atau suhu tinggi.
- **Penguatan Konfigurasi Signing Rilis:**
  - Konfigurasi tanda tangan APK Release v2 & v3 dengan sertifikat permanen `com.cuyara.lite` dan validasi otomatis pada pipeline build.

---

### Fitur yang Masih Dalam Perbaikan (Diketahui)

Demi transparansi kepada pengguna pada rilis publik **v1.0.0**, dua fitur berikut masih dalam tahap penyempurnaan:

1. **Audio Sticker (`#sa`):** Masih dalam tahap perbaikan dan **belum dijamin berfungsi normal** pada seluruh perangkat maupun skenario chat WhatsApp.
2. **PDF Maker (Dokumen ke PDF):** Masih dalam tahap perbaikan dan **hasil konversinya belum dijamin** akurat untuk seluruh format tata letak dokumen.

---

### Spesifikasi Teknis Android

| Parameter | Nilai Rilis |
| :--- | :--- |
| **Versi Publik** | `v1.0.0` |
| **Application ID** | `com.cuyara.lite` |
| **Version Code** | `5` |
| **Minimum Android** | Android 8.0 Oreo (`minSdk 26`) |
| **Target SDK** | Android 16 (`targetSdk 36`) |
| **Arsitektur (ABI)** | `arm64-v8a` |
| **Kompatibilitas Native** | 16 KB ELF Page-Size Aligned (Android 15+) |
| **Signing Scheme** | APK Signature Scheme v2 & v3 |

---

### Panduan Instalasi & Pembaruan

#### 1. Pengguna Baru (Instalasi Perdana)
1. Unduh file **`app-release.apk`** (`arm64-v8a`) dari halaman **Releases** resmi CUYARA Lite.
2. Izinkan pemasangan dari sumber tidak dikenal jika diminta sistem Android.
3. Buka aplikasi, aktifkan izin **Notifikasi** agar Foreground Service berjalan stabil, serta atur baterai CUYARA Lite ke **Tanpa Pembatasan (*Unrestricted*)**.
4. Buat **PIN Owner** lokal dan simpan **6 Kode Pemulihan (`CYR-XXXX-XXXX`)** di tempat aman.
5. Lakukan **Pairing WhatsApp** melalui QR Code atau Pairing Code 8 digit.

#### 2. Pembaruan dari Versi Sebelumnya (`versionCode 4` → `versionCode 5`)
1. **Jangan mencopot pemasangan (uninstall)** aplikasi CUYARA Lite lama agar sesi WhatsApp, konfigurasi bot, dan data lokal tetap aman.
2. Unduh dan pasang langsung APK **v1.0.0 (`versionCode 5`)** yang ditandatangani dengan sertifikat rilis resmi `com.cuyara.lite`.
3. Android akan mengenali paket ini sebagai pembaruan langsung (*in-place update*) dan mempertahankan seluruh data pada direktori internal aplikasi.
4. Saat pertama kali dibuka setelah pembaruan, aplikasi akan otomatis menyegarkan aset runtime lokal tanpa menimpa sesi Baileys yang sudah tertaut.
