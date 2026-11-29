# 🚀 SmartCanteen Backend API
### *High-Performance Digital Canteen Ecosystem & Order Management REST API*

[![NestJS](https://img.shields.io/badge/NestJS-11-E0234E?logo=nestjs&logoColor=white)](https://nestjs.com)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-316192?logo=postgresql&logoColor=white)](https://www.postgresql.org)
[![Supabase](https://img.shields.io/badge/Database-Supabase-3ECF8E?logo=supabase&logoColor=white)](https://supabase.com)
[![TypeORM](https://img.shields.io/badge/TypeORM-0.3-FE0803?logo=typeorm&logoColor=white)](https://typeorm.io)
[![JWT](https://img.shields.io/badge/Auth-JWT-000000?logo=jsonwebtokens&logoColor=white)](https://jwt.io)
[![Swagger](https://img.shields.io/badge/Docs-Swagger_OpenAPI-85EA2D?logo=swagger&logoColor=black)](https://swagger.io)

---

## 📋 Daftar Isi (Table of Contents)

- [Deskripsi Proyek](#deskripsi-proyek)
- [Tech Stack & Arsitektur](#tech-stack--arsitektur)
- [Fitur & Penjelasan Modul Kode](#fitur--penjelasan-modul-kode)
- [Alur Kerja Sistem (System Flowchart)](#alur-kerja-sistem-system-flowchart)
- [Skema Relasi Database (ERD)](#skema-relasi-database-erd)
- [Struktur Direktori Proyek](#struktur-direktori-proyek)
- [Prasyarat / Kebutuhan Sistem (Requirements)](#prasyarat--kebutuhan-sistem-requirements)
- [Cara Instalasi & Menjalankan Server (Installation)](#cara-instalasi--menjalankan-server-installation)
- [Dokumentasi & Daftar Endpoint API](#dokumentasi--daftar-endpoint-api)
- [Panduan Pengujian di Swagger UI](#panduan-pengujian-di-swagger-ui)
- [Kontribusi (Contributing)](#kontribusi-contributing)

---

## 📌 Deskripsi Proyek

**SmartCanteen API** berfungsi sebagai mesin pemrosesan data (*core backend*) di balik ekosistem kantin digital. Layanan ini dirancang untuk menyelesaikan permasalahan utama transaksi dan pengelolaan kantin di lingkungan sekolah atau institusi:

1. **Digital Order Management Engine**: Menyediakan API terstruktur agar pengguna dapat memesan makanan secara mandiri, mengurangi antrean fisik, dan memantau status pesanan secara *real-time*.
2. **Dynamic Menu Inventory System**: Memungkinkan pengelolaan katalog menu makanan dan minuman secara dinamis (tambah, ubah, hapus, dan lihat menu) yang terintegrasi langsung dengan basis data.
3. **Secure Authentication & Authorization**: Menerapkan proteksi endpoint menggunakan *JSON Web Token (JWT)* dan sistem peran (*Role-Based Access Control*) untuk membedakan hak akses.
4. **Interactive API Documentation**: Menyediakan dokumentasi pengujian otomatis dan interaktif menggunakan Swagger UI agar pengujian endpoint menjadi lebih mudah dan transparan.

---

## 🛠️ Tech Stack & Arsitektur

- **Runtime & Language**: Node.js & TypeScript
- **Backend Framework**: NestJS (Modular Architecture)
- **Database & ORM**: PostgreSQL (Supabase) & TypeORM
- **Autentikasi & Enkripsi**: `@nestjs/jwt`, `passport-jwt`, `bcrypt`
- **Validasi Data**: `class-validator` & `class-transformer`
- **Dokumentasi Interaktif**: `@nestjs/swagger` (OpenAPI 3.0)

---

## 📂 Fitur & Penjelasan Modul Kode

Setiap folder di dalam `src/` dipisahkan berdasarkan domain bisnis agar mudah dipelihara (*maintainable*) dan diskalakan:

- **1. Auth Module (`src/auth`)**
  - Menangani proses autentikasi login (`POST /api/auth/login`) yang menghasilkan token akses `access_token` JWT.
  - Berisi `JwtStrategy` dan `JwtAuthGuard` untuk memvalidasi token pada setiap permintaan data yang terproteksi.
- **2. Users Module (`src/users`)**
  - Mengelola entitas `User` beserta proses registrasi akun baru (`POST /api/users/register`) dengan *hashing* password menggunakan `bcrypt`.
- **3. Menu Module (`src/menu`)**
  - Mengelola entitas `Menu` untuk inventaris makanan dan minuman kantin (kategori, nama, harga, dan deskripsi).
  - Menyediakan operasi CRUD: melihat daftar menu secara publik (`GET /api/menu`), menambah menu baru (`POST /api/menu`), memperbarui menu (`PATCH /api/menu/:id`), dan menghapus menu (`DELETE /api/menu/:id`).
- **4. Orders Module (`src/orders`)**
  - Mengelola entitas `Order` untuk transaksi pemesanan menu oleh pengguna.
  - Menyediakan fitur pembuatan pesanan baru (`POST /api/orders`), melihat riwayat pesanan pribadi (`GET /api/orders/my-orders`), serta memperbarui status siklus pesanan (`PATCH /api/orders/:id/status`).
- **5. Common & Database Module (`src/common` & `src/database`)**
  - `src/common`: Berisi *custom decorators*, *Guards*, dan *Exception Filters* untuk menyeragamkan penanganan error dan otorisasi.
  - `src/database`: Mengatur konfigurasi koneksi TypeORM ke PostgreSQL Supabase.

---

## 🔄 Alur Kerja Sistem (System Flowchart)

```mermaid
graph TD
    classDef clientStyle fill:#e0f2fe,stroke:#0284c7,stroke-width:2px,color:#0f172a,font-weight:bold;
    classDef securityStyle fill:#fef3c7,stroke:#d97706,stroke-width:2px,color:#0f172a;
    classDef moduleStyle fill:#f1f5f9,stroke:#64748b,stroke-width:2px,color:#0f172a;
    classDef dbStyle fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#0f172a,font-weight:bold;

    Client["💻 Client / Frontend / Swagger UI"]:::clientStyle -->|"HTTP Request + Bearer Token 🔑"| Guard["🛡️ JwtAuthGuard & ValidationPipe"]:::securityStyle

    Guard --> SubSystem

    subgraph SubSystem ["⚙️ SmartCanteen Backend Core Modules"]
        direction TB
        AuthMod["🔐 Auth Module<br><i>POST /api/auth/login</i>"]:::moduleStyle
        UserMod["👤 Users Module<br><i>POST /api/users/register</i>"]:::moduleStyle
        MenuMod["🍔 Menu Module<br><i>CRUD Menu</i>"]:::moduleStyle
        OrderMod["📦 Orders Module<br><i>Orders & Status</i>"]:::moduleStyle
    end

    AuthMod --> DB[("🗄️ PostgreSQL Database (Supabase)")]:::dbStyle
    UserMod --> DB
    MenuMod --> DB
    OrderMod --> DB

    DB -->|"JSON Response / Status 200/201"| Client
```

---

## 🗂️ Skema Relasi Database (ERD)

```mermaid
erDiagram
    USERS ||--o{ ORDERS : "melakukan"
    MENU ||--o{ ORDERS : "dipesan_dalam"

    USERS {
        int id PK
        string email
        string password
        string role
        timestamp createdAt
    }
    MENU {
        int id PK
        string category
        string name
        decimal price
        string description
        timestamp createdAt
    }
    ORDERS {
        int id PK
        int userId FK
        int menuId FK
        string status
        timestamp createdAt
    }
```

---

## 📁 Struktur Direktori Proyek

```text
smart-canteen/
├── src/
│   ├── auth/                  # Modul login, JwtStrategy & JwtAuthGuard
│   ├── common/                # Kumpulan decorators, guards, & exception filters
│   ├── database/              # Konfigurasi koneksi TypeORM
│   ├── menu/                  # Modul CRUD katalog menu makanan & minuman
│   ├── orders/                # Modul manajemen pesanan & status transaksi
│   ├── users/                 # Modul registrasi & profil pengguna
│   ├── app.module.ts          # Root module & registrasi seluruh modul aplikasi
│   └── main.ts                # Entry point server, global prefix (/api), CORS & Swagger
├── .env                       # Konfigurasi environment variables (tidak di-push ke Git)
├── .gitignore                 # Daftar file/folder yang diabaikan Git
├── package.json               # Daftar dependensi dan skrip NPM
└── tsconfig.json              # Konfigurasi compiler TypeScript
```

---

## Prasyarat / Kebutuhan Sistem (Requirements)

Sebelum menjalankan backend secara lokal, pastikan lingkungan pengembangan Anda memenuhi spesifikasi berikut:

- **Node.js**: Versi `18.x` atau `20.x+`
- **Package Manager**: `npm` (v9.x+)
- **Database**: Instance PostgreSQL aktif (direkomendasikan menggunakan **Supabase** dengan *Connection Pooler URL*)
- **Akses Internet**: Diperlukan untuk koneksi ke database Supabase

---

## ⚙️ Cara Instalasi & Menjalankan Server (Installation)

1. **Clone Repositori**
   ```bash
   git clone [https://github.com/kheisaa196-max/smart-canteen.git](https://github.com/kheisaa196-max/smart-canteen.git)
   cd smart-canteen
   ```

2. **Install Dependensi**
   ```bash
   npm install
   ```

3. **Konfigurasi Environment Variables**
   Buat berkas `.env` pada direktori root proyek dan sesuaikan dengan kredensial database Supabase serta secret JWT Anda:
   ```env
   PORT=3000
   DB_HOST=db.xxxx.supabase.co
   DB_PORT=5432
   DB_USER=postgres
   DB_PASSWORD=password_supabase_kamu
   DB_NAME=postgres
   JWT_SECRET=super_secret_jwt_smart_canteen
   JWT_EXPIRES_IN=7d
   ```

4. **Jalankan Server**
   ```bash
   # Mode development (dengan auto-reload saat kode diubah)
   npm run start:dev

   # Build & jalankan mode produksi
   npm run build
   npm run start:prod
   ```

5. **Verifikasi Server Berjalan**
   Setelah server menyala tanpa error, akses dokumentasi interaktif Swagger di browser:
   ```text
   http://localhost:3000/api
   ```

---

## 📚 Dokumentasi & Daftar Endpoint API

Semua endpoint menggunakan prefix global `/api`. Endpoint bertanda 🔒 membutuhkan header `Authorization: Bearer <access_token>`.

| Modul | Method | Endpoint | Akses | Deskripsi |
| :--- | :--- | :--- | :--- | :--- |
| **Auth** | `POST` | `/api/auth/login` | Publik | Masuk ke sistem dan mendapatkan token JWT |
| **Users** | `POST` | `/api/users/register` | Publik | Mendaftarkan akun pengguna baru |
| **Menu** | `GET` | `/api/menu` | Publik | Menampilkan seluruh daftar menu makanan/minuman |
| **Menu** | `POST` | `/api/menu` | 🔒 Login | Menambahkan menu baru ke katalog (Admin) |
| **Menu** | `PATCH` | `/api/menu/:id` | 🔒 Login | Memperbarui data menu berdasarkan ID (Admin) |
| **Menu** | `DELETE` | `/api/menu/:id` | 🔒 Login | Menghapus menu dari katalog berdasarkan ID (Admin) |
| **Orders** | `POST` | `/api/orders` | 🔒 Login | Membuat transaksi pesanan baru |
| **Orders** | `GET` | `/api/orders/my-orders` | 🔒 Login | Menampilkan riwayat pesanan pengguna yang sedang login |
| **Orders** | `PATCH` | `/api/orders/:id/status` | 🔒 Login | Memperbarui status siklus pesanan |

---

## 🧪 Panduan Pengujian di Swagger UI

1. Buka `http://localhost:3000/api` di browser setelah server berjalan.
2. Jalankan **`POST /api/users/register`** untuk membuat akun baru, lalu lakukan **`POST /api/auth/login`** untuk mengambil string `access_token` dari respons JSON.
3. Klik tombol **Authorize** (ikon gembok di kanan atas Swagger), masukkan token dengan format `Bearer <access_token>`, lalu klik **Authorize**.
4. Uji fitur utama secara interaktif:
   - Menambah menu: **`POST /api/menu`**
   - Membuat pesanan: **`POST /api/orders`**
   - Melihat riwayat: **`GET /api/orders/my-orders`**

---

## 🤝 Kontribusi (Contributing)

Kontribusi untuk pengembangan **SmartCanteen API** sangat terbuka:

1. Fork repositori ini.
2. Buat *feature branch* baru (`git checkout -b feature/NamaFitur`).
3. Simpan perubahan Anda (`git commit -m "Menambahkan fitur baru"`).
4. Push ke branch tersebut (`git push origin feature/NamaFitur`).
5. Buat **Pull Request** baru menuju branch `main`.

---
<div align="center">
  <i>Dikembangkan sebagai Backend Service untuk Ekosistem Kantin Digital Modern 🇮🇩</i>
</div>
