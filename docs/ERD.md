# Entity Relationship Diagram (ERD) & Skema Basis Data — KuroFin

Dokumen ini melengkapi **Appendix B (Analysis Models)** pada [KuroFin_SRS.pdf](reference/KuroFin_SRS.pdf) dengan rancangan relasional basis data **SQLite** untuk sistem KuroFin.

---

## 1. Entity Relationship Diagram (Mermaid)

```mermaid
erDiagram
    CATEGORIES ||--o{ TRANSACTIONS : "mengelompokkan"
    CATEGORIES ||--o{ BUDGET_LIMITS : "membatasi (opsional)"

    CATEGORIES {
        INTEGER category_id PK "Auto-increment"
        TEXT name UK "Nama kategori unik"
        TEXT type "INCOME | EXPENSE"
        TEXT created_at "ISO-8601 timestamp"
    }

    TRANSACTIONS {
        INTEGER transaction_id PK "Auto-increment"
        INTEGER category_id FK "Ref -> CATEGORIES.category_id"
        TEXT type "INCOME | EXPENSE"
        REAL amount "Nominal > 0"
        TEXT transaction_date "YYYY-MM-DD"
        TEXT description "Keterangan opsional"
        TEXT created_at "ISO-8601 timestamp"
        TEXT updated_at "ISO-8601 timestamp"
    }

    BUDGET_LIMITS {
        INTEGER budget_id PK "Auto-increment"
        INTEGER category_id FK "Nullable (NULL = batas total)"
        TEXT period_type "DAILY | WEEKLY | MONTHLY"
        REAL limit_amount "Nominal batas > 0"
        INTEGER warning_threshold "Default 80 (%)"
        INTEGER is_active "1 = aktif, 0 = nonaktif"
        TEXT created_at "ISO-8601 timestamp"
        TEXT updated_at "ISO-8601 timestamp"
    }
```

> **Catatan Desain (*Single-User Offline*):**
> Sesuai `NFR-16` dan `SRS 2.5`, KuroFin berjalan sebagai aplikasi *single-user* tanpa login/autentikasi. Oleh karena itu, entitas `User` tidak memerlukan tabel akun terpisah di SQLite (identitas pengguna bersifat implisit pada level instalasi lokal), sementara tabel inti berfokus pada `categories`, `transactions`, dan `budget_limits`.

---

## 2. Kamus Data (*Data Dictionary*)

### A. Tabel `categories`
Menyimpan daftar kategori transaksi pemasukan maupun pengeluaran (`FR-07`–`FR-10`, `UC-08`).

| Kolom | Tipe Data | Constraint | Keterangan |
| :--- | :--- | :--- | :--- |
| `category_id` | `INTEGER` | `PRIMARY KEY AUTOINCREMENT` | ID unik kategori. |
| `name` | `TEXT` | `NOT NULL, UNIQUE` | Nama kategori (mis. Makanan, Transportasi, Gaji). |
| `type` | `TEXT` | `NOT NULL, CHECK (type IN ('INCOME','EXPENSE'))` | Memisahkan kategori pemasukan & pengeluaran agar validasi input akurat. |
| `created_at` | `TEXT` | `NOT NULL, DEFAULT CURRENT_TIMESTAMP` | Waktu pembuatan kategori. |

### B. Tabel `transactions`
Menyimpan seluruh catatan transaksi pemasukan dan pengeluaran (`FR-01`–`FR-06`, `UC-02`–`UC-05`).

| Kolom | Tipe Data | Constraint | Keterangan |
| :--- | :--- | :--- | :--- |
| `transaction_id` | `INTEGER` | `PRIMARY KEY AUTOINCREMENT` | ID unik transaksi. |
| `category_id` | `INTEGER` | `NOT NULL, FOREIGN KEY -> categories(category_id) ON DELETE RESTRICT` | Menjamin `FR-09` & `NFR-13`: kategori yang dipakai transaksi aktif tidak bisa dihapus. |
| `type` | `TEXT` | `NOT NULL, CHECK (type IN ('INCOME','EXPENSE'))` | Jenis transaksi. |
| `amount` | `REAL` | `NOT NULL, CHECK (amount > 0)` | Menjamin `NFR-15`: nominal harus lebih besar dari nol. |
| `transaction_date` | `TEXT` | `NOT NULL` | Tanggal transaksi format `YYYY-MM-DD` untuk pengurutan & agregasi laporan. |
| `description` | `TEXT` | `NULL` | Catatan/keterangan tambahan transaksi. |
| `created_at` | `TEXT` | `NOT NULL, DEFAULT CURRENT_TIMESTAMP` | Waktu pencatatan. |
| `updated_at` | `TEXT` | `NOT NULL, DEFAULT CURRENT_TIMESTAMP` | Waktu pembaruan terakhir. |

### C. Tabel `budget_limits`
Menyimpan aturan batas pengeluaran global maupun per kategori (`FR-16`–`FR-20`, `UC-09`–`UC-11`).

| Kolom | Tipe Data | Constraint | Keterangan |
| :--- | :--- | :--- | :--- |
| `budget_id` | `INTEGER` | `PRIMARY KEY AUTOINCREMENT` | ID unik aturan batas pengeluaran. |
| `category_id` | `INTEGER` | `NULL, FOREIGN KEY -> categories(category_id) ON DELETE RESTRICT` | `NULL` menandakan batas pengeluaran **total**; terisi menandakan batas **per kategori**. |
| `period_type` | `TEXT` | `NOT NULL, CHECK (period_type IN ('DAILY','WEEKLY','MONTHLY'))` | Periode evaluasi anggaran. |
| `limit_amount` | `REAL` | `NOT NULL, CHECK (limit_amount > 0)` | Batas nominal pengeluaran maksimal (`UC-09`). |
| `warning_threshold` | `INTEGER` | `NOT NULL, DEFAULT 80, CHECK (warning_threshold BETWEEN 1 AND 100)` | Ambang batas peringatan awal dalam persen (`FR-18`). |
| `is_active` | `INTEGER` | `NOT NULL, DEFAULT 1, CHECK (is_active IN (0,1))` | Status aktif aturan anggaran. |
| `created_at` | `TEXT` | `NOT NULL, DEFAULT CURRENT_TIMESTAMP` | Waktu pembuatan aturan. |
| `updated_at` | `TEXT` | `NOT NULL, DEFAULT CURRENT_TIMESTAMP` | Waktu pembaruan aturan. |

---

## 3. Skema DDL SQLite (*Reference Implementation*)

```sql
PRAGMA foreign_keys = ON;

CREATE TABLE IF NOT EXISTS categories (
    category_id INTEGER PRIMARY KEY AUTOINCREMENT,
    name        TEXT    NOT NULL UNIQUE,
    type        TEXT    NOT NULL CHECK (type IN ('INCOME', 'EXPENSE')),
    created_at  TEXT    NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE IF NOT EXISTS transactions (
    transaction_id   INTEGER PRIMARY KEY AUTOINCREMENT,
    category_id      INTEGER NOT NULL,
    type             TEXT    NOT NULL CHECK (type IN ('INCOME', 'EXPENSE')),
    amount           REAL    NOT NULL CHECK (amount > 0),
    transaction_date TEXT    NOT NULL,
    description      TEXT,
    created_at       TEXT    NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at       TEXT    NOT NULL DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (category_id) REFERENCES categories(category_id) ON DELETE RESTRICT
);

CREATE TABLE IF NOT EXISTS budget_limits (
    budget_id         INTEGER PRIMARY KEY AUTOINCREMENT,
    category_id       INTEGER,
    period_type       TEXT    NOT NULL CHECK (period_type IN ('DAILY', 'WEEKLY', 'MONTHLY')),
    limit_amount      REAL    NOT NULL CHECK (limit_amount > 0),
    warning_threshold INTEGER NOT NULL DEFAULT 80 CHECK (warning_threshold BETWEEN 1 AND 100),
    is_active         INTEGER NOT NULL DEFAULT 1 CHECK (is_active IN (0, 1)),
    created_at        TEXT    NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at        TEXT    NOT NULL DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (category_id) REFERENCES categories(category_id) ON DELETE RESTRICT
);

CREATE INDEX IF NOT EXISTS idx_transactions_date ON transactions(transaction_date DESC);
CREATE INDEX IF NOT EXISTS idx_transactions_category ON transactions(category_id);
CREATE INDEX IF NOT EXISTS idx_budget_limits_period ON budget_limits(period_type, is_active);
```
