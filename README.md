# KuroFin — Personal Finance Management System

**KuroFin** adalah studi kasus perancangan sistem aplikasi manajemen keuangan pribadi berbasis desktop (*offline-first*, *single-user*) dengan arsitektur **Model-View-Controller (MVC)** menggunakan **Java Swing** dan basis data lokal **SQLite**.

Repositori ini mendokumentasikan artefak analisis kebutuhan, pemodelan perilaku dan data sistem, audit spesifikasi, serta prototipe antarmuka pengguna secara terstruktur.

---

## Ringkasan Sistem

- **Tujuan:** Membantu pengguna mencatat arus kas harian (pemasukan & pengeluaran), mengelompokkan kategori, memantau batas pengeluaran (*budget limit*) dengan peringatan dini otomatis, serta menghasilkan laporan keuangan secara mandiri tanpa ketergantungan koneksi internet.
- **Arsitektur Target:** Desktop Standalone (Java 17+, Java Swing, SQLite via JDBC, pola MVC).
- **Cakupan Fungsional (16 Use Case / 23 Functional Requirements):**
  1. **Dashboard & Ringkasan Saldo** (`UC-01`, `UC-07`) — Kalkulasi saldo bersih otomatis.
  2. **Manajemen Transaksi** (`UC-02`–`UC-06`) — Pencatatan, riwayat, penyuntingan, penghapusan, dan validasi input.
  3. **Manajemen Kategori** (`UC-08`) — Pengelolaan kategori dengan proteksi integritas referensial.
  4. **Batas Pengeluaran & Budget Alert** (`UC-09`–`UC-11`) — Batas total/per kategori dengan peringatan ambang **80%** dan **>100%**.
  5. **Laporan & Grafik Tren** (`UC-12`–`UC-14`) — Rekap harian/mingguan/bulanan dan ekspor lokal (PDF/CSV).
  6. **Manajemen Data Lokal** (`UC-15`, `UC-16`) — *Backup* dan *restore* basis data `.db`.

---

## Artefak Analisis & Perancangan

### 1. Dokumentasi Kebutuhan & Basis Data
| Dokumen | Deskripsi | Tautan |
| :--- | :--- | :--- |
| **Product Requirements Document (PRD)** | Ringkasan masalah, metrik keberhasilan, ruang lingkup, dan *user stories*. | [docs/PRD.md](docs/PRD.md) |
| **SRS Audit & Traceability Matrix (RTM)** | Audit spesifikasi kebutuhan, catatan *edge case*, dan pemetaan `FR` ke `UC`. | [docs/SRS_Audit_and_RTM.md](docs/SRS_Audit_and_RTM.md) |
| **Entity Relationship Diagram (ERD)** | Pemodelan entitas, *data dictionary*, dan skema DDL SQLite. | [docs/ERD.md](docs/ERD.md) |
| **Software Requirements Specification (SRS)** | Spesifikasi kebutuhan lengkap (IEEE 29148 / Karl Wiegers). | [docs/reference/KuroFin_SRS.pdf](docs/reference/KuroFin_SRS.pdf) |
| **Use Case Description** | Skenario alur utama dan alternatif untuk `UC-01` s/d `UC-16`. | [docs/reference/UseCase_Description.pdf](docs/reference/UseCase_Description.pdf) |

### 2. Pemodelan Diagram (UML)
- **Use Case Diagram:** [PNG](diagrams/use-case/KuroFin_UseCase_Diagram.png) · [PDF](diagrams/use-case/KuroFin_UseCase_Diagram.pdf) · [PlantUML Source](diagrams/use-case/usecase_diagram.puml)
- **Activity Diagram:** [PDF](diagrams/activity/Activity_Diagram_KuroFin.pdf)
- **State Machine Diagram:** [JPEG](diagrams/state-machine/State_Machine_KuroFin.jpeg)
- **Sequence Diagrams (`UC-01`–`UC-16`):** [PlantUML Sources](diagrams/sequence/puml) · [Rendered PNGs](diagrams/sequence/png) · [Compiled PDF](diagrams/sequence/Sequence_Diagram_KuroFin.pdf)

![KuroFin Use Case Diagram](diagrams/use-case/KuroFin_UseCase_Diagram.png)

### 3. Prototipe Antarmuka (UI/UX)
Prototipe HTML interaktif yang merepresentasikan 6 layar utama aplikasi (Dashboard, Transaksi, Kategori, Laporan, Pengaturan Batas Pengeluaran, dan Manajemen Data):
- **Bundled Multi-Theme Prototype:** [prototype/kurofin.html](prototype/kurofin.html)
- **Variasi Tema Individual:** [tampilan-1.html](prototype/tampilan-1.html) · [tampilan-2.html](prototype/tampilan-2.html) · [tampilan-3.html](prototype/tampilan-3.html) · [tampilan-4.html](prototype/tampilan-4.html) · [tampilan-5.html](prototype/tampilan-5.html)

---

## Struktur Repositori

```text
.
├── README.md
├── docs/
│   ├── PRD.md
│   ├── SRS_Audit_and_RTM.md
│   ├── ERD.md
│   └── reference/
│       ├── KuroFin_SRS.pdf
│       └── UseCase_Description.pdf
├── diagrams/
│   ├── use-case/
│   ├── activity/
│   ├── state-machine/
│   └── sequence/
│       ├── puml/
│       └── png/
└── prototype/
    ├── kurofin.html
    ├── tampilan-1.html .. tampilan-5.html
    └── assets/
```
