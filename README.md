# 🚀 PulseFi Tailwind

![Tailwind CSS](https://img.shields.io/badge/tailwindcss-%2338B2AC.svg?style=for-the-badge&logo=tailwind-css&logoColor=white)
![NodeJS](https://img.shields.io/badge/node.js-6DA55F?style=for-the-badge&logo=node.js&logoColor=white)

PulseFi adalah platform keuangan modern yang dibangun menggunakan teknologi web terkini untuk memberikan pengalaman pengguna yang cepat, responsif, dan elegan. Project ini menggunakan **Tailwind CSS** sebagai sistem desain antarmukanya.

---

## 🌿 Branching Strategy (`main` & `staging`)

Repository ini memisahkan alur kerja ke dalam dua *branch* utama:

*   **`main`** 🔒
    *   Berisi kode produksi yang stabil (*production-ready*).
    *   Semua fitur di sini sudah melewati tahap pengujian menyeluruh.
    *   **Jangan push langsung ke branch ini!** Perubahan hanya boleh masuk melalui proses *Merge/Pull Request* dari branch `staging` saat rilis.
*   **`staging`** 🚧
    *   Berisi fitur-fitur terbaru yang sedang dalam tahap pengujian (*QA/Staging*).
    *   Branch ini adalah **target utama** untuk semua *Pull Request* dari fitur baru atau perbaikan *bug*.

---

## 🚀 Cara Clone & Menjalankan Project

Ikuti langkah-langkah berikut untuk mengunduh dan menjalankan PulseFi di *local environment* Anda.

### 1. Clone Repository & Masuk ke Folder
Buka terminal dan jalankan:
```bash
git clone https://github.com/username-anda/pulsefi-tailwind.git
cd pulsefi-tailwind
```
*(Ganti URL di atas dengan URL repository GitHub Anda yang sebenarnya)*

### 2. Pilih Branch yang Tepat
**Untuk pengembangan fitur (Development):**
```bash
git checkout staging
git pull origin staging
```
**Untuk melihat versi stabil (Production):**
```bash
git checkout main
git pull origin main
```

### 3. Install Dependencies
Gunakan *package manager* pilihan Anda (contoh menggunakan npm):
```bash
npm install
```

### 4. Setup Environment
Salin file *environment variables*:
```bash
cp .env.example .env
```
*(Sesuaikan variabel di dalam file `.env` dengan kredensial lokal Anda)*

### 5. Jalankan Development Server
```bash
npm run dev
```
Aplikasi bisa diakses melalui `http://localhost:3000` atau port lain yang tertera di terminal Anda.

---

## 🤝 Alur Kontribusi (Git Workflow)

Jika Anda ingin menambahkan fitur baru atau memperbaiki bug, ikuti langkah berikut:

1. Pastikan Anda berada di branch `staging` yang paling *up-to-date*:
   ```bash
   git checkout staging
   git pull origin staging
   ```
2. Buat branch baru untuk fitur atau *bugfix*:
   ```bash
   git checkout -b fitur/nama-fitur-baru
   ```
3. Lakukan *commit* untuk setiap perubahan Anda:
   ```bash
   git add .
   git commit -m "feat: menambah fitur dashboard admin"
   ```
4. *Push* branch fitur tersebut ke repository:
   ```bash
   git push origin fitur/nama-fitur-baru
   ```
5. Buat **Pull Request (PR)** di GitHub dari branch fitur Anda menuju branch **`staging`**.
