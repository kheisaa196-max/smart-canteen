<div align="center">

#  SmartCanteen Backend API
*Sistem Backend Kantin Digital & Manajemen Pesanan Berbasis RESTful*

[![NestJS](https://img.shields.io/badge/NestJS-11-E0234E?logo=nestjs&logoColor=white)](https://nestjs.com)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-316192?logo=postgresql&logoColor=white)](https://www.postgresql.org)
[![Supabase](https://img.shields.io/badge/Database-Supabase-3ECF8E?logo=supabase&logoColor=white)](https://supabase.com)
[![Swagger](https://img.shields.io/badge/API-Swagger-85EA2D?logo=swagger&logoColor=black)](https://swagger.io)

</div>

---

##  Tentang Proyek Ini

**SmartCanteen API** adalah proyek *backend* yang saya bangun untuk menyelesaikan masalah klasik di kantin sekolah: antrean yang terlalu panjang dan pencatatan transaksi yang masih manual. 

Sistem ini dirancang menggunakan arsitektur modular dari **NestJS**, menggunakan **TypeORM** untuk manajemen database yang aman, serta **Supabase (PostgreSQL)** sebagai pusat penyimpanan data di *cloud*. Fokus utamanya adalah menyediakan sistem autentikasi JWT yang aman, manajemen menu fleksibel untuk admin, dan alur pemesanan makanan secara *real-time* bagi siswa.

---

##  Tech Stack

Di bawah ini adalah teknologi utama yang saya gunakan dalam pengembangan *backend* ini:
* **Framework:** NestJS (Node.js framework dengan arsitektur modular)
* **Language:** TypeScript (Strict type-checking)
* **Database & ORM:** PostgreSQL via Supabase & TypeORM
* **Authentication:** JWT (JSON Web Token) & Passport.js
* **Security & Validation:** Bcrypt (password hashing) & Class-Validator
* **Documentation:** Swagger OpenAPI 3.0

---

##  Arsitektur & Penjelasan Modul (`src/`)

Struktur kode saya bagi berdasarkan *domain-driven design* agar mudah dibaca dan dikembangkan:

* `src/auth/` — Menangani proses login, validasi token JWT, dan pengamanan *endpoint*.
* `src/users/` — Mengelola data akun pengguna dan proses registrasi dengan enkripsi *bcrypt*.
* `src/menu/` — Pusat data katalog makanan/minuman (mendukung operasi CRUD lengkap).
* `src/orders/` — Menangani transaksi pemesanan makanan, riwayat, dan pembaruan status pesanan.
* `src/common/` — Berisi *custom guards*, *decorators*, dan *filter* error global agar respons API konsisten.
* `src/database/` — Konfigurasi koneksi utama ke database Supabase.

---

##  Alur Kerja Sistem (System Flowchart)

```mermaid
graph TD
    classDef clientStyle fill:#f0fdf4,stroke:#22c55e,stroke-width:2px,color:#0f172a,font-weight:bold;
    classDef guardStyle fill:#fef9c3,stroke:#eab308,stroke-width:2px,color:#0f172a;
    classDef moduleStyle fill:#f8fafc,stroke:#cbd5e1,stroke-width:2px,color:#0f172a;
    classDef dbStyle fill:#eff6ff,stroke:#3b82f6,stroke-width:2px,color:#0f172a,font-weight:bold;

    Client["💻 Client / Swagger UI"]:::clientStyle -->|"HTTP Request + Bearer Token"| Guard["🛡️ JwtAuthGuard & ValidationPipe"]:::guardStyle

    Guard --> Modules

    subgraph Modules ["⚙️ NestJS Core Modules"]
        direction TB
        Auth["🔐 Auth Module"]:::moduleStyle
        User["👤 Users Module"]:::moduleStyle
        Menu["🍔 Menu Module"]:::moduleStyle
        Order["📦 Orders Module"]:::moduleStyle
    end

    Auth --> DB[("🗄️ PostgreSQL Supabase")]:::dbStyle
    User --> DB
    Menu --> DB
    Order --> DB

    DB -->|"JSON Response"| Client
```

---

##  Skema Relasi Database (ERD)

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

##  Struktur Direktori

```text
smart-canteen/
├── src/
│   ├── auth/
│   ├── common/
│   ├── database/
│   ├── menu/
│   ├── orders/
│   ├── users/
│   ├── app.module.ts
│   └── main.ts
├── .env
├── package.json
└── tsconfig.json
```

---

##  Cara Menjalankan Proyek (Installation)

Ikuti langkah-langkah ini jika ingin menjalankan kodenya di komputer lokal:

1. **Clone repositori ini**
   ```bash
   git clone https://github.com/kheisaa196-max/smart-canteen.git
   cd smart-canteen
   ```

2. **Install semua dependencies**
   ```bash
   npm install
   ```

3. **Konfigurasi Environment (`.env`)**
   Buat file `.env` di root folder, lalu sesuaikan dengan kredensial database kamu:
   ```env
   PORT=3000
   DB_HOST=db.xxxx.supabase.co
   DB_PORT=5432
   DB_USER=postgres
   DB_PASSWORD=password_kamu
   DB_NAME=postgres
   JWT_SECRET=rahasia_banget
   ```

4. **Jalankan server dalam mode development**
   ```bash
   npm run start:dev
   ```

---

##  Daftar Endpoint API

Semua endpoint menggunakan awalan `/api`. Endpoint dengan simbol 🔒 wajib menyertakan token JWT di header (`Authorization: Bearer <token>`).

| Modul | Method | Endpoint | Akses | Deskripsi |
| :--- | :--- | :--- | :--- | :--- |
| **Auth** | `POST` | `/api/auth/login` | Publik | Login ke sistem untuk mendapatkan JWT |
| **Users** | `POST` | `/api/users/register` | Publik | Pendaftaran akun baru |
| **Menu** | `GET` | `/api/menu` | Publik | Melihat daftar menu kantin |
| **Menu** | `POST` | `/api/menu` | 🔒 Login | Menambah menu baru (Admin) |
| **Menu** | `PATCH` | `/api/menu/:id` | 🔒 Login | Mengubah data menu |
| **Menu** | `DELETE` | `/api/menu/:id` | 🔒 Login | Menghapus menu |
| **Orders** | `POST` | `/api/orders` | 🔒 Login | Membuat pesanan baru |
| **Orders** | `GET` | `/api/orders/my-orders` | 🔒 Login | Melihat riwayat pesanan saya |
| **Orders** | `PATCH` | `/api/orders/:id/status` | 🔒 Login | Update status pesanan |

---

##  Cara Pengujian di Swagger UI

1. Nyalakan server (`npm run start:dev`), lalu buka browser ke:
   `http://localhost:3000/api`
2. Lakukan registrasi via **`POST /api/users/register`** atau langsung login via **`POST /api/auth/login`** untuk mengambil token.
3. Klik tombol **Authorize** di pojok kanan atas Swagger, lalu masukkan token dengan format: `Bearer <token_kamu>`.
4. Sekarang kamu bisa bebas menguji endpoint seperti menambah menu atau membuat pesanan secara interaktif!

---
<div align="center">
  <i>Dikembangkan untuk mendigitalisasi operasional kantin dan mendukung efisiensi transaksi di lingkungan institusi Indonesia 🇮🇩</i>
</div>
