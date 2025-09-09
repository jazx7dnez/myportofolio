# Portfolio — Jaz

Template **React + Vite + TailwindCSS** untuk portfolio pribadi.  
Sudah diisi dengan nama **Jaz** dan contoh konten. Siap diupload ke GitHub dan dideploy ke Vercel.

## Fitur
- Hero section (foto + nama + tagline)
- About, Skills, Projects, Contact
- Dark mode toggle
- Responsif (mobile/tablet/desktop)
- Siap deploy (Vite)

---

## Cara cepat (tanpa install di lokal)
1. Download dan extract `portfolio_jaz.zip`.
2. Buka folder `portfolio_jaz`.
3. **Upload seluruh isi folder** (bukan folder yang membungkusnya) ke repository GitHub baru.
4. Import repo ke Vercel → Deploy → Selesai (akan menghasilkan URL `https://<project>.vercel.app`).

## Menjalankan di komputer (opsional)
Jika ingin menjalankan di lokal:
1. Pastikan **Node.js v16+** terpasang.
2. Buka terminal di folder project:
   ```bash
   npm install
   npm run dev
   ```
3. Buka browser `http://localhost:5173`.

Untuk build & preview:
```bash
npm run build
npm run preview
```

## Cara upload ke GitHub (2 cara)

### A. (Paling mudah) Upload lewat web GitHub
1. Login ke https://github.com
2. Klik **New repository** → beri nama (misal `portfolio`) → Create repository.
3. Buka repo yang baru dibuat → klik **Add file** → **Upload files**.
4. Drag & drop semua file dari dalam folder `portfolio_jaz` (pastikan kamu menyeret **isi folder**, bukan folder `portfolio_jaz` itu sendiri).
5. Setelah upload selesai, klik **Commit changes**.
6. Sekarang repo sudah berisi project.

### B. (Pakai Git CLI) — kalau kamu nyaman pakai terminal
Ganti `username` dan `portfolio` sesuai milikmu:
```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/username/portfolio.git
git push -u origin main
```

## Deploy ke Vercel (step-by-step)
1. Buat akun di https://vercel.com (sign in pakai GitHub agar terhubung).
2. Di dashboard Vercel, klik **New Project** → pilih repo GitHub `portfolio`.
3. Vercel biasanya **auto-detect** framework (Vite). Jika diminta:
   - Framework Preset: **Vite**
   - Build Command: `npm run build`
   - Output Directory: `dist`
4. Klik **Deploy**.
5. Tunggu proses selesai, klik **Visit** untuk membuka situsmu. URL contoh: `https://portfolio-username.vercel.app`.

> Setiap kali kamu **push** perubahan ke GitHub (branch utama), Vercel akan otomatis redeploy.

## Mengubah isi (personalize)
- Ganti nama, bio, foto, dan proyek di: `src/App.jsx`
  - `Halo, aku Jaz` → ganti ke bio kamu.
  - Ubah `youremail@example.com` di bagian Contact.
  - Untuk foto: ganti `src` pada tag `<img src="https://via.placeholder.com/260" />` dengan link foto kamu atau file lokal (mis. `src/assets/profile.jpg`).
- Untuk menambah proyek: edit bagian `Projects` di `src/App.jsx` — ganti daftar dan deskripsi, serta link Demo/Code.

## Troubleshooting singkat
- Error saat `npm install` → pastikan Node.js versi 16+.
- Gagal deploy di Vercel → periksa build logs di dashboard Vercel (biasanya missing dependency atau build command salah).
- Jika tampilan Tailwind tidak muncul → pastikan `index.css` sudah ada dan `tailwind.config.cjs` berisi path yang tepat.

---

Kalau mau, aku bisa:
- Edit langsung `src/App.jsx` dengan bio, foto, dan link yang kamu berikan (kirim foto atau URL + email + 3 proyek).
- Atau bantu 1–1 langkah upload ke GitHub: aku jelaskan tiap klik sesuai tampilan web GitHub.
