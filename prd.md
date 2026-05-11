# Product Requirements Document (PRD): SIAKAD 5.0 (Updated)

| Status | Draft / v1.1 |
| :--- | :--- |
| **Project** | SIAKAD 5.0 |
| **New Modules** | Manajemen Skripsi/TA & Kelulusan (Wisuda) |

---

## 1. Tambahan Fitur Utama (Functional Requirements)

### 3.5 Modul Skripsi / Tugas Akhir (TA)
* **Pengajuan Judul:** Mahasiswa mengunggah draf judul dan sinopsis penelitian secara sistem.
* **Plotting Pembimbing:** Admin BAAK atau Kaprodi menentukan Dosen Pembimbing 1 & 2.
* **E-Bimbingan (Logbook):** Pencatatan riwayat konsultasi bimbingan antara mahasiswa dan dosen (digital logbook).
* **Pendaftaran Sidang:** Verifikasi otomatis syarat sidang (Lunas SPP, Minimal SKS terpenuhi, & Approval Pembimbing).
* **Input Nilai Sidang:** Dosen penguji menginput nilai hasil sidang secara langsung ke sistem untuk kalkulasi transkrip final.

### 3.6 Modul Wisuda & Kelulusan
* **Verifikasi Kelulusan (Yudisium):** Cek otomatis kelengkapan nilai, bebas pustaka, dan bebas tunggakan keuangan.
* **Pendaftaran Wisuda Online:** Mahasiswa mengunggah berkas persyaratan (Foto, Ijazah terakhir, bukti TOEFL, dll).
* **Manajemen Kuota Wisuda:** Pengaturan gelombang wisuda dan nomor kursi/urut peserta.
* **Penomoran Ijazah Nasional (PIN):** Sinkronisasi atau pencatatan nomor ijazah yang terintegrasi dengan PDDIKTI.

## 2. Pembaruan Alur Kerja (Workflow Kelulusan)
1. **Pengajuan TA:** Mahasiswa aktif -> Daftar TA -> Penunjukan Pembimbing.
2. **Proses:** Bimbingan tercatat di sistem -> Syarat Sidang terpenuhi -> Daftar Sidang.
3. **Pasca Sidang:** Input Nilai TA -> Status berubah menjadi "Lulus" secara sistem.
4. **Wisuda:** Mahasiswa daftar wisuda -> Verifikasi keuangan & administrasi -> Cetak SKPI & Transkrip Final.

---

## 3. Spesifikasi Teknis Tambahan (Untuk Antigravity)
* **File Management:** Diperlukan penyimpanan cloud (seperti S3 atau Google Drive API) untuk dokumen draf skripsi dan berkas wisuda mahasiswa yang berukuran besar.
* **Notification System:** Notifikasi via WhatsApp/Email saat judul disetujui atau jadwal sidang diterbitkan.