# Product Requirements Document (PRD) — KuroFin

| Metadata | Detail |
| :--- | :--- |
| **Nama Produk** | KuroFin — Personal Finance Management System |
| **Versi** | 1.0 |
| **Platform Target** | Desktop Standalone (Java 17+, Java Swing, SQLite Embedded) |
| **Arsitektur** | Model-View-Controller (MVC), Offline-First, Single-User |

---

## 1. Latar Belakang & Pernyataan Masalah (*Problem Statement*)
Banyak individu kesulitan memantau arus kas harian dan mengendalikan pengeluaran karena pencatatan masih dilakukan secara manual atau tersebar di berbagai catatan. Di sisi lain, sebagian pengguna membutuhkan aplikasi pencatatan keuangan yang:
- **Berjalan penuh secara lokal (*offline*)** tanpa ketergantungan server, koneksi internet, atau penyimpanan *cloud* pihak ketiga.
- **Ringan dan cepat** tanpa proses autentikasi berlapis untuk penggunaan pribadi pada satu perangkat.
- **Proaktif mengendalikan anggaran** melalui peringatan dini (*budget alert*) sebelum pengeluaran melebihi batas bulanan/mingguan/harian.

---

## 2. Tujuan Produk & Metrik Keberhasilan (*Goals & Success Metrics*)
| Tujuan | Indikator Keberhasilan |
| :--- | :--- |
| Mempermudah pencatatan transaksi harian | Pengguna dapat mencatat transaksi baru dalam <= 3 langkah dengan waktu simpan <= 1 detik (`NFR-02`). |
| Memberikan visibilitas arus kas real-time | Dashboard memuat ringkasan saldo, pemasukan, pengeluaran, dan status anggaran dalam <= 2 detik (`NFR-01`). |
| Mencegah *overspending* | Sistem mengevaluasi batas anggaran otomatis setiap kali pengeluaran dicatat dan memicu alert pada ambang **80%** dan **>100%**. |
| Menjamin keamanan & portabilitas data lokal | Pengguna dapat melakukan *backup* dan *restore* file `.db` secara mandiri serta mengekspor laporan ke **PDF/CSV**. |

---

## 3. Target Pengguna (*User Persona*)
- **Pengguna Utama (*Single User*):** Individu yang mengelola keuangan pribadi pada komputer/laptop pribadi (Windows 10/11, Linux, atau macOS dengan JRE 17+), memiliki literasi komputer dasar, dan mengutamakan privasi data lokal.

---

## 4. Ruang Lingkup Fitur (*Scope*)

### In-Scope (Versi 1.0)
1. **Dashboard & Ringkasan Saldo (`UC-01`, `UC-07`):** Menampilkan saldo bersih (*total income - total expense*), total pemasukan, total pengeluaran, serta ringkasan status batas anggaran aktif.
2. **Manajemen Transaksi (`UC-02`–`UC-06`):** Pencatatan, riwayat terurut terbaru, penyuntingan, penghapusan dengan konfirmasi, serta validasi input (`nominal > 0`, kategori valid) dan pembaruan saldo otomatis.
3. **Manajemen Kategori (`UC-08`):** Tambah, ubah, dan hapus kategori dengan proteksi integritas referensial (tidak dapat dihapus jika digunakan oleh transaksi aktif).
4. **Pengaturan Batas Pengeluaran & Budget Alert (`UC-09`–`UC-11`):** Pengaturan batas pengeluaran total maupun per kategori (Harian/Mingguan/Bulanan) dengan notifikasi peringatan kuning (`>= 80%` hingga `<= 100%`) dan peringatan merah (`> 100%`).
5. **Laporan & Visualisasi Tren (`UC-12`–`UC-14`):** Rekapitulasi periode harian/mingguan/bulanan, rincian per kategori, grafik tren keuangan, serta ekspor ke PDF/CSV.
6. **Manajemen Basis Data Lokal (`UC-15`, `UC-16`):** *Backup* manual file `.db` ke direktori pilihan pengguna dan *restore* dengan validasi integritas file.

### Out-of-Scope (Roadmap / Future Iteration)
- Autentikasi multi-pengguna & sinkronisasi *cloud* antar perangkat.
- Integrasi notifikasi *system tray* OS dan ekspor/impor `.xlsx`.
- Modul *financial planning* / target tabungan jangka panjang.

---

## 5. User Stories & Kriteria Penerimaan (*Acceptance Criteria*)

| ID | User Story | Acceptance Criteria |
| :--- | :--- | :--- |
| **US-01** | Sebagai pengguna, saya ingin mencatat pemasukan dan pengeluaran dengan kategori tertentu agar arus kas tercatat rapi. | Nominal > 0, kategori tervalidasi, tersimpan via *auto-commit* ke SQLite, saldo dashboard langsung diperbarui. |
| **US-02** | Sebagai pengguna, saya ingin menerima peringatan otomatis saat pengeluaran mendekati atau melewati batas anggaran. | Alert muncul otomatis setelah transaksi pengeluaran disimpan jika akumulasi periode mencapai >= 80% (peringatan) atau > 100% (*overbudget*). |
| **US-03** | Sebagai pengguna, saya ingin melihat laporan dan grafik tren per periode agar bisa mengevaluasi pola belanja. | Laporan mendukung filter Harian/Mingguan/Bulanan, menampilkan tabel & grafik, serta dapat diekspor ke PDF/CSV. |
| **US-04** | Sebagai pengguna, saya ingin mencadangkan dan memulihkan file database lokal agar data aman saat pindah perangkat atau terjadi kerusakan. | Backup menyalin file `.db` aktif ke lokasi pilihan; Restore meminta konfirmasi penimpaan dan menolak file korup/tidak valid. |

---

## 6. Batasan & Asumsi Teknis
- Aplikasi berjalan 100% *offline* menggunakan arsitektur **MVC** dengan **Java Swing** (UI) dan **SQLite via JDBC** (penyimpanan lokal).
- Spesifikasi perangkat minimum: RAM 2 GB, ruang penyimpanan kosong 200 MB, dan JRE 17+.
- Seluruh detail spesifikasi teknis dan aturan bisnis mengacu pada [KuroFin_SRS.pdf](reference/KuroFin_SRS.pdf) dan [ERD.md](ERD.md).
