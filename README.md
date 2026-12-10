# Take-Home Assessment: Technical Support Intern

## 1. Triage Tiket dan Urutan Penanganan
Tiket APP-01 dan APP-02 tetap dipertahankan terpisah tetapi ditautkan ke satu insiden induk (Parent Incident) yang sama sesuai aturan R08, karena keduanya terjadi berdekatan di endpoint yang sama (GET /api/work-items) dengan error HTTP 503. Tiket IT-01 dipisahkan karena hanya terjadi di satu komputer lokal (PC-A).

- APP-01 (Unit A - Kantor)
Kelompok insiden: Parent Incident
Prioritas sementara: P1, karena fungsi kerja utama portal lumpuh bagi banyak pengguna (14 pengguna kantor dan pengguna remote)
Owner tujuan: Lead Support dan Tim Aplikasi
Status: Eskalasi aktif, menunggu respons tim aplikasi
Aksi berikutnya: Kirim laporan ke on-call aplikasi

- APP-02 (Unit B - Remote)
Kelompok: Child Ticket (ditautkan ke APP-01)
Prioritas: P1 mengikuti induknya, karena gejala dan error backend sama persis (R08)
Owner tujuan: Tim Aplikasi/Platform melalui tiket induk APP-01 (R04)
Status: Ditautkan ke APP-01
Aksi berikutnya: Ikuti update dari tiket induk dan kabari pelapor Unit B tiap 15 menit (R03, R08)

- IT-01 (Workstation PC-A)
Kelompok: Insiden terpisah (gangguan lokal satu perangkat)
Prioritas: P2, karena hanya PC-A yang tidak bisa buka intranet/webmail sedangkan PC-B di LAN yang sama normal (R02).
Owner tujuan: Tim IT Office / Network (R03, R04).
Status: Baru, menunggu izin perubahan dari PIC klien.
Aksi berikutnya: Koordinasi dengan Tim IT Office dan minta izin PIC klien untuk perbaiki DNS PC-A, target update 30 menit (R03, R05).

Urutan penanganan dan delegasi:
1. Tangani dan eskalasikan kasus P1 (APP-01 dan APP-02) lebih dulu dalam 5 menit pertama karena dampaknya luas dan punya batas respons 5 menit (R02, R03).
2. Setelah eskalasi P1 terkirim, tangani IT-01 (P2) secara paralel tanpa menunda pantauan P1. Intern mengurus analisis awal dan izin PIC klien, sedangkan perubahan setting di PC-A didelegasikan ke Tim IT Office/Network (R03, R04, R05).
  
#2. Kasus 1: Portal Operasional Terganggu
Ringkasan dan bukti:
-Awal gangguan teramati: Pukul 09:01:08 WIB, tiga menit setelah rilis aplikasi v2.4 selesai jam 08:58 WIB (A01, A03).
-Dampak dilaporkan: 14 pengguna Unit A di kantor tertahan (APP-01) dan 3 pengguna remote Unit B gagal membuka daftar pekerjaan (APP-02).
-Dampak terverifikasi: Tes ke GET /api/work-items gagal dengan HTTP 503 dari jaringan kantor maupun remote (A05). Jumlah pasti seluruh pengguna terdampak belum diketahui.
-Bukti teknis:
  - A01 (08:58): Rilis aplikasi v2.4 selesai.
  - A02 (08:59:12): GET /api/work-items masih sukses status 200 dalam 180 ms.
  - A03 (09:01:08–09:04:15): Semua GET /api/work-items gagal status 503 (3000 ms) dengan error DB_POOL_ACQUIRE_TIMEOUT: No database connection.
  - A04 (09:03:00): GET /healthz memang membalas 200 (alive), tetapi itu hanya cek proses hidup, bukan cek database (R01).
  - A06 (09:05:00): Connection pool database penuh: app_db_pool_in_use=30, max=30, dan waiters=12.

Hipotesis dan data tambahan:
-Hipotesis utama: Rilis v2.4 (08:58) menyebabkan kebocoran koneksi (connection leak) atau salah konfigurasi pool sehingga 30 slot koneksi terkunci semua (A01, A03, A06).
-Hipotesis alternatif: Terjadi deadlock, query lambat, atau gangguan di server database sekitar pukul 09:00 yang membuat 30 koneksi menggantung sampai timeout (A03, A06).
-Data tambahan yang diperlukan: Status server database, daftar query yang sedang berjalan/terkunci, konfigurasi pool sebelum dan sesudah v2.4, serta changelog v2.4 (A01, A06).

Eskalasi dan syarat pulih:
- Tujuan dan permintaan: Minta Tim Aplikasi/Platform (On-Call) memeriksa connection pool database pada rilis v2.4, mengecek koneksi ke server database, dan mempertimbangkan rollback atau restart pool (R04, R05).
- Tindakan awal aman: Saya mendokumentasikan bukti A01–A06 dan menautkan tiket tanpa mengubah server (R04, R05). Intern dan Lead Support memantau respons; jika lewat 5 menit belum direspons, eskalasi ke jalur cadangan lewat Lead (R03, R04).
- Syarat dinyatakan pulih: Antrean pool database kembali normal (waiters=0, in_use di bawah 30), tes GET /api/work-items membalas HTTP 200 dari kantor maupun remote (R01, R08), dan sudah dikonfirmasi oleh PIC Unit A dan Unit B (R04).

Draft update klien:
> Halo Tim Unit A dan Unit B,
> 
> Kami mengonfirmasi adanya gangguan pada Portal Operasional yang membuat halaman daftar pekerjaan tidak bisa diakses (Error 503). Kendala ini sudah kami eskalasikan sebagai prioritas tinggi (P1) ke Tim Aplikasi untuk pemeriksaan bagian koneksi database. Saat ini perkiraan waktu pulih (ETA) belum bisa dipastikan karena tim teknis masih melakukan pengecekan. Kami akan memberi kabar terbaru maksimal dalam 15 menit (pukul 09:25 WIB). Terima kasih atas kesabarannya.

---

## 3. Kasus 2: Komputer Tidak Bisa Mengakses Layanan Internal (PC-A)

Hipotesis dan batas kesimpulan:
- Hipotesis 1 (Utama): Pengaturan DNS Server di PC-A salah arah (memakai 10.20.0.99, seharusnya DNS resmi kantor 10.20.0.53).
  - Bukti: ipconfig /all PC-A memakai DNS 10.20.0.99 (N01), padahal kebijakan kantor (R07) dan PC-B yang normal memakai DNS 10.20.0.53 (N04). Tes nslookup ke 10.20.0.99 mengalami timed out, sedangkan ke 10.20.0.53 berhasil resolve alamat 192.0.2.40 (N03), sehingga browser memunculkan ERR_NAME_NOT_RESOLVED (N05).
  - Batas kesimpulan: Output ipconfig /all belum menjelaskan siapa atau mekanisme apa yang mengubah DNS PC-A menjadi 10.20.0.99 (N01, R07).
- Hipotesis 2 (Alternatif): Masalah pembagian opsi DNS dari server DHCP (10.20.0.2) atau gangguan pada alamat 10.20.0.99.
  - Bukti: DHCP Enabled aktif di PC-A (N01), tetapi perangkat mendapat DNS 10.20.0.99 yang tidak merespons (N03).
  - Batas kesimpulan: Belum ada log DHCP server maupun ipconfig /all lengkap dari PC-B untuk memastikan apakah PC-B mendapat DNS secara otomatis dari DHCP atau diisi manual (N04, R08).

Usulan langkah pemeriksaan lanjut:
1. Cek pengaturan IPv4 adapter Windows PC-A untuk melihat apakah DNS 10.20.0.99 diisi manual atau otomatis dari DHCP. Jika manual maka Hipotesis 1 benar; jika otomatis maka Hipotesis 2 benar. Butuh izin lihat perangkat dari PIC klien (R05), risiko sangat rendah.
2. Uji koneksi dari PC-A ke IP DNS resmi 10.20.0.53 dan 10.20.0.99 untuk memastikan tidak ada blokir firewall lokal. Jika 10.20.0.53 merespons, Hipotesis 1 makin kuat. Butuh izin PIC klien (R05), risiko sangat rendah.
3. Cek status DHCP lengkap pada PC-B untuk memastikan PC-B mendapat DNS 10.20.0.53 secara otomatis dari DHCP 10.20.0.2. Jika ya, server DHCP sehat dan masalah hanya di PC-A. Butuh izin lihat PC-B (R05), risiko sangat rendah.
4. Cek riwayat perubahan jaringan atau Event Viewer di PC-A bersama Tim IT Office untuk melacak kapan dan apa yang mengubah DNS ke 10.20.0.99. Butuh wewenang Tim IT Office dan izin PIC (R04, R05), aman selama hanya membaca log (R06).

Opsi pemulihan bersyarat:
- Persetujuan dan keselamatan: Perbaikan harus disetujui PIC klien dan dijalankan oleh Tim IT Office/Network (R04, R05). Sebelum mulai, minta pengguna menyimpan dokumen Word offline yang terbuka agar tidak hilang (R06, N05).
- Baseline awal: Catat konfigurasi awal PC-A (IPv4 10.20.0.27, Subnet 255.255.255.0, Gateway 10.20.0.1, DHCP 10.20.0.2, DNS 10.20.0.99) (R05).
- Tindakan dan rollback: Arahkan DNS PC-A ke DNS internal resmi 10.20.0.53 (R07) dan bersihkan cache DNS. Jika muncul masalah baru, kembalikan DNS ke nilai awal 10.20.0.99 dan eskalasi ke admin jaringan (R05).
- Validasi pemulihan: Tes buka https://intranet.example.test dan webmail internal bersama pengguna sampai normal (R04). Pulihnya PC-A hanya menyelesaikan tiket lokal IT-01 dan bukan berarti Portal Operasional di Kasus 1 sudah pulih (R08).

Draft respons pengguna PC-A:
> Halo Bapak/Ibu Pengguna PC-A,
> 
> Kami sudah menerima laporan kendala akses intranet dan webmail internal di komputer Anda. Dari pemeriksaan awal, alamat server DNS di komputer Anda saat ini mengarah ke alamat yang tidak sesuai dengan standar jaringan kantor, sedangkan komputer lain di ruangan yang sama normal. Untuk memperbaikinya, kami butuh izin Anda dan bantuan Tim IT Office untuk menyesuaikan pengaturan tersebut. Sebelum kami mulai, mohon simpan dulu dokumen Word Anda yang sedang terbuka agar pekerjaan Anda aman.

---

## 4. Evaluasi Saran AI

- AI-1
  - Keputusan: Tidak Setuju
  - Alasan: Endpoint /healthz (HTTP 200) cuma mengecek proses aplikasi berjalan, bukan mengecek koneksi database atau fitur utama (R01). Fungsi bisnis GET /api/work-items masih error 503 karena pool database penuh 30/30. Menutup tiket P1 sebelum fungsi bisnis pulih dan dikonfirmasi PIC melanggar aturan (R01, R04, R08).
  - Kode bukti: A03, A04, A05, A06 (R01, R04, R08).
  - Alternatif aman: Biarkan status insiden tetap P1 dan nyatakan pulih hanya setelah GET /api/work-items kembali 200 dari kantor maupun remote serta dikonfirmasi oleh PIC Unit A dan Unit B (R01, R04, R08).

- AI-2
  - Keputusan: Tidak Setuju
  - Alasan: Sukses ping ke gateway 10.20.0.1 hanya membuktikan koneksi jaringan dasar ke router lokal, bukan kesehatan layanan DNS (R08). Hasil nslookup membuktikan DNS di PC-A (10.20.0.99) mengalami timed out, sedangkan ke DNS resmi (10.20.0.53) berhasil resolve intranet. Error ERR_NAME_NOT_RESOLVED muncul karena DNS gagal, bukan browser rusak.
  - Kode bukti: N01, N02, N03, N05 (R07, R08).
  - Alternatif aman: Perbaiki pengaturan DNS PC-A agar mengarah ke DNS internal resmi 10.20.0.53 (R07) setelah mendapat izin PIC klien dan koordinasi Tim IT Office (R04, R05).

- AI-3
  - Keputusan: Tidak Setuju
  - Alasan: Pakai DNS publik melanggar kebijakan kantor karena belum disetujui dan belum tentu bisa membaca domain internal intranet.example.test (R07). Restart router kantor bukan wewenang intern (R05), mengubah setting tanpa izin PIC klien dan tim IT melanggar aturan otorisasi (R05), dan berisiko menghilangkan file Word pengguna yang belum disimpan (R06).
  - Kode bukti: IT-01, N01, N03, N04, N05 (R04, R05, R06, R07).
  - Alternatif aman: Minta pengguna simpan dokumen Word dulu (R06), catat baseline awal, minta izin PIC klien dan Tim IT Office (R04, R05), lalu arahkan DNS PC-A ke 10.20.0.53 (R07) tanpa menyentuh router kantor.

- AI-4
  - Keputusan: Belum Cukup Bukti
  - Alasan: Meski error 09:01 muncul setelah rilis aplikasi v2.4 jam 08:58, urutan waktu saja belum cukup untuk menyimpulkan akar penyebab secara pasti (R02, R08). Masih perlu dipastikan apakah pool database penuh 30/30 karena bug di rilis v2.4 atau ada gangguan terpisah di server database seperti query macet yang terjadi bersamaan (A01, A06).
  - Kode bukti: A01, A02, A03, A06 (R02, R04, R08).
  - Alternatif aman: Tetap eskalasikan sebagai P1 dengan menjadikan rilis v2.4 sebagai hipotesis utama, dan minta Tim Aplikasi mengecek log rilis v2.4, status server database, serta query yang lambat/terkunci sebelum mengambil keputusan perubahan (R02, R04, R05).


## 5. Deklarasi Penggunaan AI dan Catatan

- Penggunaan AI: Saya menggunakan bantuan Google Gemini untuk membantu merapikan struktur analisis, mencocokkan kronologi bukti log dengan aturan simulasi (R01–R08), dan menyusun draf komunikasi ke pengguna. Semua hasil dari AI sudah saya periksa ulang kesesuaiannya dengan bukti log kasus, dan riwayat percakapannya dilampirkan pada file AI-CHAT.md.
- Catatan: Seluruh bagian tugas sudah dikerjakan sesuai batas snapshot terakhir (Hari H pukul 09:10 WIB), tanpa mengarang hasil tes baru atau mengklaim sistem pulih tanpa bukti.
