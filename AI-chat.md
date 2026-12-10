# Riwayat Penggunaan AI (AI-CHAT.md)

Dokumen ini berisi catatan penggunaan kecerdasan buatan (Google Gemini) selama proses penyusunan *Take-Home Assessment: Technical Support Intern*, sebagai bentuk transparansi dan akuntabilitas atas hasil analisis yang dikumpulkan.

---

## 1. Tujuan dan Batasan Penggunaan AI

* **Peran AI:** Membantu merapikan struktur penulisan laporan, memverifikasi pemetaan kode bukti log terhadap aturan simulasi (`R01`–`R08`), mengevaluasi kelengkapan draf komunikasi pengguna, serta memperbaiki format *Markdown* untuk tampilan GitHub.
* **Peran Kandidat:** Melakukan analisis log secara mandiri, menentukan klasifikasi insiden (*Parent/Child*), menetapkan prioritas (`P1`/`P2`), mengevaluasi kelayakan saran `AI-1` hingga `AI-4`, serta memvalidasi setiap keluaran AI agar tidak ada asumsi fiktif di luar data *snapshot* (Hari H pukul 09:10 WIB).

---

## 2. Ringkasan Log Interaksi

### Sesi 1: Validasi Pemetaan Bukti & Aturan Simulasi
* **Prompt Kandidat:** *"Bantu periksa apakah pemetaan bukti log kasus 1 (A01–A06) dan kasus 2 (N01–N05) dalam draf analisis saya sudah selaras dengan aturan simulasi R01–R08, serta pastikan tidak ada klaim yang melampaui data snapshot pukul 09:10 WIB."*
* **Ringkasan Respons AI:** Memberikan masukan untuk memperjelas perbedaan antara *endpoint* `/healthz` (yang hanya mengecek proses aplikasi hidup) dengan `/api/work-items` (fungsi bisnis utama) sesuai aturan `R01`, serta menegaskan batas wewenang *intern* dalam melakukan perubahan konfigurasi PC-A tanpa izin PIC klien (`R05`).
* **Tindak Lanjut Kandidat:** Menambahkan penjelasan eksplisit mengenai batas kesimpulan pada Hipotesis 1 dan Hipotesis 2 di Kasus 2, serta memastikan seluruh langkah perbaikan menyertakan syarat persetujuan PIC klien dan pencatatan *baseline* awal.

### Sesi 2: Penyusunan Draf Komunikasi Klien
* **Prompt Kandidat:** *"Bantu perhalus draf pesan pembaruan insiden untuk pengguna Unit A & B (Kasus 1) dan pengguna PC-A (Kasus 2) agar terdengar profesional, empatik, dan memenuhi batas waktu pembaruan tanpa menjanjikan ETA yang belum pasti."*
* **Ringkasan Respons AI:** Menyusun dua draf komunikasi yang mencantumkan konfirmasi gangguan, status eskalasi, komitmen pembaruan informasi maksimal 15 menit (pukul 09:25 WIB) untuk kasus P1, serta imbauan penyimpanan dokumen Word *offline* sebelum eksekusi perbaikan PC-A (`R06`).
* **Tindak Lanjut Kandidat:** Menyesuaikan sapaan dan istilah teknis pada draf pesan agar sesuai dengan konteks pengguna internal perusahaan.

### Sesi 3: Peninjauan Struktur Laporan & Format Markdown
* **Prompt Kandidat:** *"Apakah draf jawaban ini sudah layak dikumpulkan untuk posisi Technical Support Intern? Tolong bantu rapikan struktur dan format Markdown-nya agar rapi saat ditampilkan di GitHub."*
* **Ringkasan Respons AI:** Mengoreksi beberapa kesalahan sintaks *Markdown* (seperti tanda hubung kosong dan ukuran *heading* bagian kedua) serta menyelaraskan pilihan kata agar konsisten formal dari awal hingga akhir.
* **Tindak Lanjut Kandidat:** Memeriksa ulang seluruh isi [README.md](https://github.com/reyhanr26/takehomeassesmentonero/blob/main/README.md) setelah pembaruan format dilakukan dan memastikan seluruh kode bukti tetap akurat.
