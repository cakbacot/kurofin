# SRS Audit & Requirements Traceability Matrix (RTM) — KuroFin

Dokumen ini merangkum hasil audit terhadap **Software Requirements Specification (SRS v1.0)** KuroFin ([KuroFin_SRS.pdf](reference/KuroFin_SRS.pdf)) serta memetakan ketertelusuran (*traceability*) antara kebutuhan fungsional (`FR-01`–`FR-23`), *Use Case* (`UC-01`–`UC-16`), dan modul antarmuka.

---

## 1. Ringkasan Audit SRS

| Aspek Audit | Status | Catatan & Rekomendasi Perbaikan |
| :--- | :--- | :--- |
| **Struktur & Standar (IEEE 29148 / Wiegers)** | **Baik** | Penomoran `FR-01`–`FR-23` dan `NFR-01`–`NFR-16` konsisten, terukur (*testable*), dan menggunakan kalimat wajib (*"Sistem harus..."*). |
| **Kelengkapan Ruang Lingkup** | **Baik** | Mendefinisikan dengan jelas arsitektur *standalone desktop* (Java Swing + MVC + SQLite *offline single-user*). |
| **Kelengkapan Artefak Model (Appendix B)** | **Perlu Dilengkapi** | Appendix B mencantumkan ERD, namun diagram & skema basis data belum tersedia sebelumnya (kini dilengkapi di [ERD.md](ERD.md)). |
| **Konsistensi Use Case Diagram** | **Perlu Perbaikan Minor** | Ditemukan ketidaksesuaian notasi & relasi pada [usecase_diagram.puml](../diagrams/use-case/usecase_diagram.puml) (lihat rincian di Bagian 2). |
| **Kejelasan Aturan Bisnis & Edge Case** | **Perlu Klarifikasi** | Beberapa aturan (*delete category vs budget limit*, *NFR-07 file protection*, dan *trigger budget alert saat edit transaksi*) perlu dipertegas. |

---

## 2. Temuan Spesifik & Rekomendasi

### A. Konsistensi Diagram & Deskripsi Use Case
1. **Arah Relasi `<<extend>>` pada `usecase_diagram.puml`:**
   - Tertulis `UC_Alert <.. UC_AddTx : <<extend>>` dan `UC_ExportReport <.. UC_ViewReport : <<extend>>`.
   - Pada notasi UML/PlantUML, panah `<<extend>>` harus mengarah **dari *extension* ke *base use case*** (`UC_AddTx <.. UC_Alert : <<extend>>` dan `UC_ViewReport <.. UC_ExportReport : <<extend>>`).
2. **Relasi `<<include>>` yang Hilang pada `UC-04`:**
   - Pada [UseCase_Description.pdf](reference/UseCase_Description.pdf), `UC-04 (Mengubah Data Transaksi)` menyertakan `(Include UC-06) Validasi Input & Kategori`, tetapi relasi `UC_EditTx ..> UC_Validate : <<include>>` belum tergambar di diagram Use Case.
3. **Evaluasi *Budget Alert* saat Edit Transaksi (`UC-04`):**
   - Saat ini `UC-11 (Budget Alert)` hanya dipicu dari `UC-02 (Mencatat Transaksi Baru)`. Sebagai pengamanan konsistensi anggaran, `UC-04` (jika pengguna mengubah nominal pengeluaran menjadi lebih besar) sebaiknya juga memicu evaluasi ulang *budget alert*.

### B. Klarifikasi Kebutuhan Fungsional & Non-Fungsional
1. **NFR-07 (Proteksi File SQLite):**
   - SRS menyatakan *"file basis data SQLite hanya dapat diakses dan diubah melalui aplikasi KuroFin, bukan diedit langsung oleh aplikasi lain."*
   - **Audit Note:** File `.db` SQLite standar pada OS lokal tetap dapat dibuka oleh *DB browser* eksternal. Jika proteksi keras diperlukan, perlu ditambahkan enkripsi (mis. SQLCipher) atau validasi integritas (*checksum*/PRAGMA). Untuk cakupan v1.0, cukup ditegaskan sebagai kontrol akses aplikasi + mekanisme *auto-commit* & *backup/restore*.
2. **FR-09 vs FR-16 (Penghapusan Kategori Terkait Batas Anggaran):**
   - `FR-09` melarang penghapusan kategori jika masih dipakai transaksi aktif, tetapi belum mengatur jika kategori tersebut sedang terikat pada aturan `BudgetLimit`. Disarankan agar sistem juga memblokir atau meminta konfirmasi penghapusan aturan *budget* terkait (*cascading rule*).
3. **Pemisahan Tipe Kategori (`INCOME` vs `EXPENSE`):**
   - Untuk mencegah kesalahan input pada `FR-01` & `FR-10` (misal memilih kategori *"Gaji"* untuk transaksi pengeluaran), entitas `categories` perlu memiliki atribut `type` (`INCOME` | `EXPENSE`) agar *dropdown* kategori terfilter otomatis sesuai jenis transaksi.

---

## 3. Requirements Traceability Matrix (RTM)

| Requirement ID | Deskripsi Singkat | Use Case ID | Halaman UI Target |
| :--- | :--- | :--- | :--- |
| **FR-01, FR-02** | Form input & simpan transaksi ke SQLite | `UC-02`, `UC-06` | Transaksi |
| **FR-03** | Daftar riwayat transaksi terurut terbaru | `UC-03` | Transaksi |
| **FR-04** | Edit data transaksi tersimpan | `UC-04`, `UC-06` | Transaksi |
| **FR-05** | Hapus transaksi dengan dialog konfirmasi | `UC-05` | Transaksi |
| **FR-06** | Hitung & tampilkan total saldo otomatis | `UC-01`, `UC-07` | Dashboard |
| **FR-07, FR-08, FR-09, FR-10** | CRUD kategori transaksi & daftar kategori | `UC-08`, `UC-06` | Kategori |
| **FR-11, FR-12, FR-14** | Laporan harian/mingguan/bulanan & rincian kategori | `UC-12` | Laporan |
| **FR-13** | Visualisasi grafik tren pemasukan & pengeluaran | `UC-13` | Laporan / Dashboard |
| **FR-15** | Ekspor laporan ke format lokal (PDF / CSV) | `UC-14` | Laporan |
| **FR-16, FR-20** | Atur, ubah, dan hapus batas pengeluaran | `UC-09`, `UC-10` | Budget Limit |
| **FR-17, FR-18, FR-19** | Pantau akumulasi & notifikasi alert (80% / >100%) | `UC-11` | Pop-up Alert / Dashboard |
| **FR-21, FR-22, FR-23** | Backup & restore database lokal + konfirmasi | `UC-15`, `UC-16` | Manajemen Data |
