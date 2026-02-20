# Aris Thofan Portfolio

Website portfolio profesional untuk IT Operations & Network Specialist.

## 🚀 Deploy ke GitHub Pages (Domain Gratis)

Ikuti langkah-langkah berikut untuk mendapatkan domain gratis `username.github.io/aris-thofan`:

### Langkah 1: Buat Repository GitHub

1. Buka [github.com](https://github.com) dan login ke akun Anda
2. Klik tombol **"+"** di pojok kanan atas → **"New repository"**
3. Isi nama repository: `aris-thofan`
4. Pilih **"Public"**
5. Klik **"Create repository"**

### Langkah 2: Upload File

**Opsi A - Upload ZIP (Mudah):**
1. Download file `aris-thofan.zip` dari hasil ini
2. Extract ZIP file di komputer Anda
3. Buka repository GitHub yang baru dibuat
4. Klik **"Add file"** → **"Upload files"**
5. Drag & drop semua file yang sudah di-extract
6. Klik **"Commit changes"**

**Opsi B - Push dengan Git:**
```bash
# Di folder project
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/USERNAME/aris-thofan.git
git push -u origin main
```

### Langkah 3: Aktifkan GitHub Pages

1. Di repository GitHub, klik tab **"Settings"**
2. Di sidebar kiri, klik **"Pages"**
3. Di bagian **"Source"**, pilih **"GitHub Actions"**
4. Selesai! GitHub Actions akan otomatis deploy website

### Langkah 4: Tunggu Deploy

1. Klik tab **"Actions"** di repository
2. Tunggu workflow "Deploy to GitHub Pages" selesai (biasanya 2-3 menit)
3. Setelah selesai, website bisa diakses di:
   ```
   https://username.github.io/aris-thofan
   ```
   (Ganti `username` dengan username GitHub Anda)

## 📁 Struktur File

```
aris-thofan/
├── .github/
│   └── workflows/
│       └── deploy.yml      # Auto-deploy ke GitHub Pages
├── dist/                    # Build output (auto-generated)
├── public/                  # Assets (gambar)
├── src/                     # Source code
│   ├── sections/            # Section components
│   ├── components/          # UI components
│   └── ...
├── index.html
├── package.json
├── vite.config.ts
├── tailwind.config.js
└── README.md
```

## 🛠️ Teknologi

- **React** + **TypeScript** + **Vite**
- **Tailwind CSS** untuk styling
- **GSAP** untuk animasi scroll
- **shadcn/ui** components

## 📝 Customisasi

### Ganti Informasi Kontak
Edit file `src/sections/ContactSection.tsx`:
- Email
- Nomor telepon
- Lokasi

### Ganti Foto
Ganti file di folder `public/`:
- `hero_tools.jpg` - Foto hero section
- `server_room_left.jpg` - Section career
- dll.

### Ganti Warna
Edit file `src/index.css`:
- Background: `#070A12`
- Accent: `#FF4D6D`
- Text: `#F4F6FF`

## 📞 Kontak

- **Email:** mscthofan@gmail.com
- **Phone:** +62 813 6072 7313
- **Location:** Medan, Indonesia

---

Dibuat dengan ❤️ untuk Aris Thofan
