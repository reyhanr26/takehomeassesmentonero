# Take-Home Assessment: Technical Support Intern

## 1. Triage Tiket dan Urutan Penanganan

Tiket **APP-01** dan **APP-02** tetap dipertahankan terpisah, tetapi ditautkan ke satu insiden induk (*Parent Incident*) yang sama sesuai aturan R08 karena terjadi berdekatan pada *endpoint* yang sama (`GET /api/work-items`) dengan *error* HTTP 503. Sementara itu, tiket **IT-01** dipisahkan karena kendalanya bersifat lokal dan hanya dialami oleh satu komputer (`PC-A`).

* **APP-01 (Unit A - Kantor)**
  * **Kelompok insiden:** Parent Incident
  * **Prioritas sementara:** P1, karena fungsi kerja utama portal lumpuh bagi banyak pengguna (14 pengguna kantor serta pengguna *remote*).
  * **Owner tujuan:** Lead Support dan Tim Aplikasi.
  * **Status:** Eskalasi aktif, menunggu respons tim aplikasi.
  * **Aksi berikutnya:** Mengirimkan laporan insiden ke *on-call* aplikasi.

* **APP-02 (Unit B - Remote)**
  * **Kelompok insiden:** Child Ticket (ditautkan ke APP-01).
  * **Prioritas:** P1 mengikuti tiket induknya, karena gejala dan *error backend* yang muncul identik (R08).
  * **Owner tujuan:** Tim Aplikasi/Platform melalui tiket induk APP-01 (R04).
  * **Status:** Ditautkan ke APP-01.
  * **Aksi berikutnya:** Memantau pembaruan dari tiket induk dan memberikan kabar kepada pelapor Unit B setiap 15 menit (R03, R08).

* **IT-01 (Workstation PC-A)**
  * **Kelompok insiden:** Insiden terpisah (gangguan lokal satu perangkat).
  * **Prioritas:** P2, karena hanya PC-A yang gagal mengakses intranet dan *webmail*, sedangkan PC-B di jaringan LAN yang sama berjalan normal (R02).
  * **Owner tujuan:** Tim IT Office / Network (R03, R04).
  * **Status:** Baru, menunggu izin perubahan dari PIC klien.
  * **Aksi berikutnya:** Berkoordinasi dengan Tim IT Office dan meminta izin PIC klien untuk memperbaiki konfigurasi DNS pada PC-A dengan target pembaruan 30 menit (R03, R05).

**Urutan penanganan dan delegasi:**
1. Menangani dan mengeskalasikan kasus P1 (APP-01 dan APP-02) terlebih dahulu dalam 5 menit pertama mengingat dampaknya yang luas dan batas waktu respons 5 menit (R02, R03).
2. Setelah eskalasi P1 terkirim, menangani IT-01 (P2) secara paralel tanpa mengurangi pemantauan terhadap P1. Intern berfokus pada analisis awal dan permintaan izin PIC klien, sedangkan perubahan pengaturan pada PC-A didelegasikan kepada Tim IT Office/Network (R03, R04, R05).

---

## 2. Kasus 1: Portal Operasional Terganggu

**Ringkasan dan bukti:**
* **Awal gangguan teramati:** Pukul 09:01:08 WIB, tepat tiga menit setelah proses rilis aplikasi v2.4 selesai pada pukul 08:58 WIB (A01, A03).
* **Dampak dilaporkan:** 14 pengguna Unit A di kantor tertahan pekerjaannya (APP-01) dan 3 pengguna *remote* Unit B gagal membuka daftar pekerjaan (APP-02).
* **Dampak terverifikasi:** Pengujian ke `GET /api/work-items` gagal dengan respons HTTP 503 baik dari jaringan kantor maupun *remote* (A05). Total keseluruhan pengguna yang terdampak belum dapat dipastikan.
* **Bukti teknis:**
  * **A01 (08:58):** Rilis aplikasi v2.4 selesai.
  * **A02 (08:59:12):** `GET /api/work-items` masih merespons normal dengan status 200 dalam 180 ms.
  * **A03 (09:01:08–09:04:15):** Seluruh permintaan `GET /api/work-items` gagal dengan status 503 (3000 ms) disertai pesan *error* `DB_POOL_ACQUIRE_TIMEOUT: No database connection`.
  * **A04 (09:03:00):** `GET /healthz` memang mengembalikan status 200 (*alive*), namun *endpoint* ini hanya memeriksa proses aplikasi yang berjalan, bukan kesehatan koneksi *database* (R01).
  * **A06 (09:05:00):** Kapasitas *connection pool database* penuh (`app_db_pool_in_use=30`, `max=30`, dan `waiters=12`).

**Hipotesis dan data tambahan:**
* **Hipotesis utama:** Rilis v2.4 pada pukul 08:58 memicu kebocoran koneksi (*connection leak*) atau kesalahan konfigurasi *pool*, sehingga seluruh 30 slot koneksi terkunci dan tidak dilepaskan kembali (A01, A03, A06).
* **Hipotesis alternatif:** Terjadi *deadlock*, *query* yang berjalan sangat lambat, atau gangguan pada *server database* sekitar pukul 09:00 yang membuat 30 koneksi menggantung hingga *timeout* (A03, A06).
* **Data tambahan yang diperlukan:** Status kesehatan *server database*, daftar *query* yang sedang aktif atau terkunci, konfigurasi *pool* sebelum dan sesudah v2.4, serta *changelog* rilis v2.4 (A01, A06).

**Eskalasi dan syarat pulih:**
* **Tujuan dan permintaan:** Meminta Tim Aplikasi/Platform (*On-Call*) memeriksa *connection pool database* pada rilis v2.4, mengecek koneksi menuju *server database*, serta mempertimbangkan opsi *rollback* atau *restart pool* (R04, R05).
* **Tindakan awal aman:** Mendokumentasikan seluruh bukti A01–A06 dan menautkan tiket terkait tanpa melakukan perubahan apa pun pada *server* (R04, R05). Intern bersama Lead Support memantau respons eskalasi; apabila melewati batas 5 menit belum ada tanggapan, eskalasi dilanjutkan ke jalur cadangan melalui Lead Support (R03, R04).
* **Syarat dinyatakan pulih:** Antrean *pool database* kembali normal (`waiters=0` dan `in_use` berada di bawah batas 30), pengujian `GET /api/work-items` kembali merespons HTTP 200 dari jaringan kantor maupun *remote* (R01, R08), serta pemulihan telah dikonfirmasi oleh PIC Unit A dan Unit B (R04).

**Draf pembaruan untuk klien:**
> Halo Tim Unit A dan Unit B,
> 
> Kami mengonfirmasi adanya gangguan pada Portal Operasional yang menyebabkan halaman daftar pekerjaan tidak dapat diakses (Error 503). Kendala ini telah kami eskalasikan dengan prioritas tinggi (P1) kepada Tim Aplikasi untuk pemeriksaan lebih lanjut pada bagian koneksi *database*. Saat ini perkiraan waktu pulih (ETA) belum dapat dipastikan karena tim teknis masih melakukan penelusuran. Kami akan memberikan pembaruan informasi maksimal dalam 15 menit ke depan (pukul 09:25 WIB). Terima kasih atas kesabaran Anda.

---

## 3. Kasus 2: Komputer Tidak Bisa Mengakses Layanan Internal (PC-A)

**Hipotesis dan batas kesimpulan:**
* **Hipotesis 1 (Utama):** Pengaturan DNS Server pada PC-A mengarah ke alamat yang keliru (`10.20.0.99`), padahal alamat DNS resmi jaringan kantor adalah `10.20.0.53`.
  * **Bukti:** Hasil `ipconfig /all` menunjukkan PC-A menggunakan DNS `10.20.0.99` (N01), berbeda dengan kebijakan kantor (R07) dan PC-B yang berjalan normal menggunakan DNS `10.20.0.53` (N04). Pengujian `nslookup` ke `10.20.0.99` mengalami *timed out*, sedangkan ke `10.20.0.53` berhasil me-*resolve* alamat `192.0.2.40` (N03), yang menjelaskan munculnya galat `ERR_NAME_NOT_RESOLVED` pada peramban (N05).
  * **Batas kesimpulan:** Keluaran `ipconfig /all` belum dapat menjelaskan pihak atau mekanisme apa yang mengubah konfigurasi DNS pada PC-A menjadi `10.20.0.99` (N01, R07).
* **Hipotesis 2 (Alternatif):** Terdapat kendala pada distribusi opsi DNS dari *server* DHCP (`10.20.0.2`) atau gangguan pada layanan di alamat `10.20.0.99`.
  * **Bukti:** Status *DHCP Enabled* tercatat aktif pada PC-A (N01), namun perangkat menerima alamat DNS `10.20.0.99` yang tidak merespons permintaan (N03).
  * **Batas kesimpulan:** Belum tersedia log dari *server* DHCP maupun hasil `ipconfig /all` lengkap dari PC-B untuk memastikan apakah PC-B memperoleh DNS `10.20.0.53` secara otomatis dari DHCP atau melalui pengaturan manual (N04, R08).

**Usulan langkah pemeriksaan lanjut:**
1. Memeriksa pengaturan *adapter* IPv4 Windows pada PC-A untuk memastikan apakah DNS `10.20.0.99` diisi secara manual atau diperoleh otomatis dari DHCP. Jika manual, Hipotesis 1 terkonfirmasi; jika otomatis, Hipotesis 2 terkonfirmasi. Langkah ini membutuhkan izin pemeriksaan perangkat dari PIC klien (R05) dengan risiko sangat rendah.
2. Menguji koneksi dari PC-A menuju alamat IP DNS resmi `10.20.0.53` dan `10.20.0.99` guna memastikan tidak ada pemblokiran dari *firewall* lokal. Apabila `10.20.0.53` merespons normal, Hipotesis 1 semakin kuat. Langkah ini membutuhkan izin PIC klien (R05) dengan risiko sangat rendah.
3. Memeriksa konfigurasi DHCP lengkap pada PC-B untuk memastikan perangkat tersebut menerima DNS `10.20.0.53` secara otomatis dari DHCP `10.20.0.2`. Jika terbukti demikian, *server* DHCP dalam kondisi sehat dan kendala terisolasi pada PC-A. Membutuhkan izin pemeriksaan PC-B (R05) dengan risiko sangat rendah.
4. Menelusuri riwayat perubahan jaringan atau *Event Viewer* pada PC-A bersama Tim IT Office untuk melacak waktu dan penyebab perubahan DNS ke `10.20.0.99`. Langkah ini memerlukan wewenang Tim IT Office serta izin PIC (R04, R05), dan aman dilakukan selama terbatas pada pembacaan log (R06).

**Opsi pemulihan bersyarat:**
* **Persetujuan dan keselamatan:** Tindakan perbaikan harus mendapatkan persetujuan PIC klien dan dieksekusi oleh Tim IT Office/Network (R04, R05). Sebelum eksekusi dimulai, pengguna diminta menyimpan dokumen Word *offline* yang sedang terbuka untuk mencegah kehilangan data (R06, N05).
* **Baseline awal:** Mencatat seluruh konfigurasi jaringan awal PC-A (`IPv4 10.20.0.27`, `Subnet 255.255.255.0`, `Gateway 10.20.0.1`, `DHCP 10.20.0.2`, `DNS 10.20.0.99`) sebelum melakukan perubahan (R05).
* **Tindakan dan rollback:** Mengarahkan pengaturan DNS PC-A ke DNS internal resmi `10.20.0.53` (R07) lalu membersihkan *cache* DNS. Apabila muncul kendala baru setelah perubahan, konfigurasi DNS dikembalikan ke nilai awal (`10.20.0.99`) dan dieskalasikan ke administrator jaringan (R05).
* **Validasi pemulihan:** Menguji akses ke `https://intranet.example.test` dan *webmail* internal bersama pengguna hingga dipastikan berjalan normal (R04). Pemulihan pada PC-A hanya menyelesaikan tiket lokal IT-01 dan tidak menandakan bahwa kendala Portal Operasional pada Kasus 1 telah selesai (R08).

**Draf respons untuk pengguna PC-A:**
> Halo Bapak/Ibu Pengguna PC-A,
> 
> Kami telah menerima laporan terkait kendala akses ke intranet dan *webmail* internal pada komputer Anda. Berdasarkan pemeriksaan awal, alamat *server* DNS pada komputer Anda saat ini mengarah ke alamat yang tidak sesuai dengan standar jaringan kantor, sementara komputer lain di ruangan yang sama dapat mengakses layanan dengan normal. Untuk memperbaikinya, kami memerlukan izin Anda serta bantuan Tim IT Office guna menyesuaikan pengaturan jaringan tersebut. Sebelum proses dimulai, mohon berkenan menyimpan dokumen Word Anda yang sedang terbuka agar pekerjaan Anda tetap aman.

---

## 4. Evaluasi Saran AI

* **AI-1**
  * **Keputusan:** Tidak Setuju
  * **Alasan:** *Endpoint* `/healthz` (HTTP 200) hanya memeriksa bahwa proses aplikasi sedang berjalan, bukan memvalidasi koneksi *database* maupun fungsi utama layanan (R01). Fungsi bisnis pada `GET /api/work-items` masih mengalami galat 503 akibat kapasitas *pool database* yang penuh (30/30). Menutup tiket P1 sebelum fungsi bisnis pulih sepenuhnya dan dikonfirmasi oleh PIC melanggar prosedur operasional (R01, R04, R08).
  * **Kode bukti:** A03, A04, A05, A06 (R01, R04, R08).
  * **Alternatif aman:** Mempertahankan status insiden pada tingkat P1 dan hanya menyatakannya pulih setelah `GET /api/work-items` kembali merespons 200 baik dari jaringan kantor maupun *remote*, serta telah dikonfirmasi oleh PIC Unit A dan Unit B (R01, R04, R08).

* **AI-2**
  * **Keputusan:** Tidak Setuju
  * **Alasan:** Keberhasilan *ping* menuju *gateway* `10.20.0.1` hanya membuktikan konektivitas jaringan dasar ke *router* lokal, bukan kesehatan layanan DNS (R08). Hasil `nslookup` membuktikan bahwa DNS pada PC-A (`10.20.0.99`) mengalami *timed out*, sedangkan pengujian ke DNS resmi (`10.20.0.53`) berhasil me-*resolve* alamat intranet. Galat `ERR_NAME_NOT_RESOLVED` terjadi akibat kegagalan resolusi DNS, bukan kerusakan pada peramban.
  * **Kode bukti:** N01, N02, N03, N05 (R07, R08).
  * **Alternatif aman:** Memperbaiki pengaturan DNS PC-A agar mengarah ke DNS internal resmi `10.20.0.53` (R07) setelah memperoleh izin dari PIC klien dan berkoordinasi dengan Tim IT Office (R04, R05).

* **AI-3**
  * **Keputusan:** Tidak Setuju
  * **Alasan:** Penggunaan DNS publik melanggar kebijakan jaringan kantor karena belum disetujui dan belum tentu mampu menerjemahkan domain internal `intranet.example.test` (R07). Selain itu, melakukan *restart* pada *router* kantor berada di luar wewenang *intern* (R05), mengubah pengaturan tanpa izin PIC klien dan tim IT melanggar aturan otorisasi (R05), serta berisiko menghilangkan dokumen Word pengguna yang belum tersimpan (R06).
  * **Kode bukti:** IT-01, N01, N03, N04, N05 (R04, R05, R06, R07).
  * **Alternatif aman:** Meminta pengguna menyimpan dokumen Word terlebih dahulu (R06), mencatat konfigurasi *baseline* awal, meminta izin kepada PIC klien dan Tim IT Office (R04, R05), lalu mengarahkan DNS PC-A ke `10.20.0.53` (R07) tanpa menyentuh perangkat *router* kantor.

* **AI-4**
  * **Keputusan:** Belum Cukup Bukti
  * **Alasan:** Meskipun galat pada pukul 09:01 muncul tidak lama setelah rilis aplikasi v2.4 pada pukul 08:58, urutan waktu semata belum cukup kuat untuk menyimpulkan akar penyebab secara pasti (R02, R08). Masih diperlukan verifikasi apakah penuhnya *pool database* (30/30) dipicu oleh *bug* pada rilis v2.4 atau terdapat gangguan terpisah pada *server database*—seperti *query* yang macet—yang terjadi pada waktu bersamaan (A01, A06).
  * **Kode bukti:** A01, A02, A03, A06 (R02, R04, R08).
  * **Alternatif aman:** Tetap mengeskalasikan kasus ini sebagai P1 dengan menempatkan rilis v2.4 sebagai hipotesis utama, sembari meminta Tim Aplikasi memeriksa log rilis v2.4, status *server database*, serta daftar *query* yang lambat atau terkunci sebelum mengambil keputusan perubahan sistem (R02, R04, R05).

---

## 5. Deklarasi Penggunaan AI dan Catatan

* **Penggunaan AI:** Saya memanfaatkan bantuan Google Gemini untuk merapikan struktur penulisan analisis, mencocokkan kronologi bukti log dengan aturan simulasi (R01–R08), serta menyusun draf komunikasi kepada pengguna. Seluruh keluaran dari AI telah saya periksa dan validasi ulang kesesuaiannya terhadap bukti log kasus, dan riwayat percakapannya turut dilampirkan pada berkas `AI-CHAT.md`.
* **Catatan:** Seluruh bagian tugas disusun berdasarkan batas *snapshot* terakhir (Hari H pukul 09:10 WIB), tanpa menambahkan hasil pengujian fiktif maupun mengklaim pemulihan sistem tanpa bukti valid.
