# moodify-frontend

**Moodify** adalah aplikasi web jurnal mood harian yang dilengkapi rekomendasi lagu sesuai suasana hati, serta grafik perkembangan emosi dan tingkat energi mingguan.

Repositori ini **khusus berisi aplikasi frontend** (Single Page Application). REST API dikelola terpisah di repositori **[moodify-backend](https://github.com/Rafaelhtp/moodify-backend)**. Frontend berkomunikasi dengan backend melalui HTTP menggunakan base URL yang diatur lewat variabel `VITE_API_URL`.

> Sebelumnya repositori ini bernama `ifs24040-pabwe2026-proyek1`.

---

## Tautan Terkait

| Item | Tautan |
| :--- | :--- |
| **Live Demo (Vercel)** | _Belum tersedia — isi dengan URL deployment Vercel_ |
| **Backend API URL** | _Belum tersedia — isi dengan URL backend yang sudah dideploy (Render/Railway)_ |
| **Repositori Backend** | [github.com/Rafaelhtp/moodify-backend](https://github.com/Rafaelhtp/moodify-backend) |

---

## Arsitektur

```text
┌──────────────────────────┐   HTTPS + JWT (Bearer)   ┌──────────────────────────┐
│  moodify-frontend        │ ───────────────────────► │  moodify-backend         │
│  React + Vite (Vercel)   │   ${VITE_API_URL}/api/*  │  Express + Turso/libSQL  │
└──────────────────────────┘                          └──────────────────────────┘
```

- **Frontend (repositori ini)**: React 18, Vite, Tailwind CSS. Berupa build statis yang di-deploy ke Vercel.
- **Backend ([moodify-backend](https://github.com/Rafaelhtp/moodify-backend))**: Express.js dengan database Turso/libSQL (`@libsql/client`), autentikasi JWT, upload gambar (Multer). Berjalan di port `5000` secara default.

---

## Tech Stack

- **Framework & Build**: React 18, Vite 6
- **Styling**: Tailwind CSS 3, `lucide-react` (ikon), `@fontsource-variable/plus-jakarta-sans`
- **Routing & Data**: React Router DOM v6, Axios (interceptor JWT dan penanganan error global), Recharts
- **Testing**: Vitest + Testing Library + jsdom, coverage `v8` (`coverage/lcov.info`)
- **CI/CD**: Jenkins (Trivy Security Scan, SonarQube Analysis, Quality Gate), deployment Vercel

---

## Struktur Proyek

```text
moodify-frontend/
├── public/               # Aset statis (_redirects, robots.txt)
├── src/
│   ├── components/       # Komponen UI (auth, common, entries, form, layout, moods, songs)
│   ├── constants/        # Konfigurasi global, warna, pesan, dan route
│   ├── context/          # AuthContext (sesi JWT)
│   ├── hooks/            # Custom hooks (useFetch, useDebounce, useMoods, dll.)
│   ├── pages/            # Halaman (Login, Register, Dashboard, Journal, EntryForm, Stats, Songs, Moods)
│   ├── services/         # Axios client (client.js) dan modul pemanggil API
│   ├── tests/            # Unit test Vitest
│   └── utils/            # Helper tanggal, validasi, URL gambar
├── .env.example          # Contoh variabel lingkungan (VITE_API_URL)
├── vite.config.js
├── vitest.config.js
├── vercel.json           # Konfigurasi build & rewrite SPA di Vercel
├── Jenkinsfile
└── sonar-project.properties
```

---

## Instalasi & Menjalankan Lokal

### Prasyarat

- Node.js `>= 22` (atau [Bun](https://bun.sh))
- Backend [moodify-backend](https://github.com/Rafaelhtp/moodify-backend) berjalan secara lokal (default `http://localhost:5000`) atau sudah dideploy. Lihat README repositori backend untuk cara menjalankannya.

### Langkah-langkah

```bash
# 1. Clone repositori
git clone <URL_REPOSITORI_MOODIFY_FRONTEND>
cd moodify-frontend

# 2. Instal dependensi
bun install        # atau: npm install

# 3. Salin file environment
cp .env.example .env          # macOS / Linux / Git Bash
copy .env.example .env        # Windows CMD / PowerShell

# 4. Atur VITE_API_URL di .env (lihat bagian Konfigurasi Environment)

# 5. Jalankan dev server di http://localhost:5173
bun run dev        # atau: npm run dev
```

### Konfigurasi Environment

| Variabel | Contoh | Keterangan |
| :--- | :--- | :--- |
| `VITE_API_URL` | `http://localhost:5000` | Base URL backend **tanpa** akhiran `/api`; prefix `/api` ditambahkan otomatis oleh `src/services/client.js`. |

- Saat development, jika `VITE_API_URL` dikosongkan, frontend memakai fallback `http://localhost:5000`.
- Pada build produksi **tidak ada fallback ke localhost**: tanpa `VITE_API_URL`, request diarahkan ke `/api` pada origin yang sama. Karena itu, `VITE_API_URL` wajib diatur saat build untuk deployment.
- Nilai `VITE_*` ditanam ke bundle saat build. Setelah mengubahnya, jalankan ulang dev server atau build ulang.

### Menjalankan Unit Test

```bash
bun run test       # atau: npm test  (menjalankan: vitest run --coverage)
npx vitest         # mode watch saat development
```

Laporan coverage dihasilkan di `coverage/lcov.info` dan dipakai oleh SonarQube.

### Daftar Script

| Perintah | Deskripsi |
| :--- | :--- |
| `bun run dev` / `npm run dev` | Menjalankan dev server Vite di `http://localhost:5173` |
| `bun run build` / `npm run build` | Membangun aset produksi ke folder `dist/` |
| `bun run preview` / `npm run preview` | Menjalankan preview hasil build di `http://localhost:4173` |
| `bun run test` / `npm test` | Menjalankan unit test Vitest beserta coverage |

---

## Akun Demo

Backend **moodify-backend** membuat akun demo secara otomatis (seed) saat database masih kosong pada inisialisasi pertama. Akun ini juga dipakai oleh tombol **"Masuk dengan Akun Demo (1 Klik)"** di halaman Login.

| Field | Nilai |
| :--- | :--- |
| **Email** | `demo@moodify.com` |
| **Password** | `demo12345` |

> Kredensial di atas adalah nilai default seed backend. Akun demo hanya tersedia jika backend yang dipakai sudah menjalankan seed, dan tidak berlaku bila operator backend mengubahnya lewat variabel `DEMO_EMAIL` / `DEMO_CREDENTIAL`. Jangan simpan data pribadi di akun demo karena dapat diakses siapa saja.

---

## Deploy ke Vercel

1. Import repositori ini ke Vercel. Pengaturan build sudah tersedia di `vercel.json` (`bun install`, `bun run build`, output `dist`, rewrite SPA ke `index.html`).
2. Di **Project Settings → Environment Variables**, tambahkan `VITE_API_URL` berisi URL backend yang sudah dideploy (tanpa `/api`).
3. Di sisi backend, isi variabel `CLIENT_URL` dengan origin Vercel (mis. `https://moodify-frontend.vercel.app`, tanpa `/` di akhir) agar lolos konfigurasi CORS. Backend saat ini hanya menerima **satu** origin di `CLIENT_URL`; nilai berisi beberapa URL dipisah koma tidak akan berfungsi.
4. Deploy ulang setiap kali `VITE_API_URL` diubah.
