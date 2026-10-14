# Integrasi Projek 2: Multi Link Contact

Integrasi proyek kedua ke dalam profil portofolio Firman QA, mengonfigurasi nama projek menjadi **Multi Link Contact**, mengatur slug routing menjadi `/projek/multi-link-contact`, serta menghubungkan repositori GitHub dan akses live demo.

## User Review & Critical Decisions

> [!IMPORTANT]
> **Keputusan Terkonfirmasi dari Tanya Jawab Tahap 1:**
> - **Nama Projek & Slug**: Ditampilkan sebagai **Multi Link Contact** dengan slug routing URL `/projek/multi-link-contact`.
> - **Navigasi Interaktif**: Menggunakan routing halaman detail projek khusus di dalam aplikasi (bukan sekadar link eksternal langsung).
> - **Tautan Proyek**: Menggunakan URL Live Demo Web (misal Vercel) terintegrasi dengan akses repositori GitHub (`https://github.com/nopevbf/multi-link-contact`).
> - **Tindakan Lanjutan**: Jika Anda telah memiliki domain live Vercel spesifik (misal `https://multi-link-contact-*.vercel.app`), Anda dapat memasukkan URL persisnya, atau aplikasi akan menyediakan tombol live demo terkonfigurasi beserta tautan source code repositori GitHub.

---

## 1. Overview & Core Concept

- **Fungsi Utama**: Memperbarui slot `projek-2` pada daftar projek portofolio sehingga menampilkan judul **Multi Link Contact**, deskripsi sistem manajemen kontak properti mitra, tautan repositori GitHub resmi (`https://github.com/nopevbf/multi-link-contact`), dan navigasi ke halaman detail projek.
- **Audiens**: Perekrut (*recruiters*), klien, dan pengunjung portofolio yang ingin meninjau hasil karya pengujian QA dan aplikasi web yang telah dibangun oleh Firman QA.
- **Nilai Tambah**: Memperluas showcase portofolio nyata dengan navigasi URL yang konsisten, bersih, dan mendukung akses langsung (*direct URL access*) serta riwayat navigasi (*browser back/forward*).

---

## 2. User Experience & Visual Design

- **Alur Pengguna (User Flow)**:
  1. Pengunjung membuka portofolio Firman QA dan melihat daftar projek.
  2. Kartu **Projek 2** kini tampil dengan judul **Multi Link Contact** (sebelumnya placeholder "Projek 2").
  3. Saat tombol diklik, URL browser diperbarui ke `/projek/multi-link-contact` tanpa reload penuh halaman (*SPA navigation*).
  4. Halaman menampilkan detail projek:
     - Header dengan tombol **⬅️ Kembali ke Beranda** dan nama projek.
     - Pratinjau aplikasi / live demo iframe atau launcher interaktif.
     - Badge/tautan langsung ke repositori GitHub: `https://github.com/nopevbf/multi-link-contact`.
     - Penjelasan singkat: "Dashboard Mitra - Manajemen Kontak Properti".
- **Identitas Visual**:
  - Konsisten dengan palet warm modern portofolio: latar `#FAF7F1`, teks utama `#2A2823`, aksen `#3F5A46` dan `#EFC9AE`.
  - Tipografi elegan menggunakan *Plus Jakarta Sans* dan *Manrope*.
  - Clean unboxed metadata tanpa visual clutter atau pill berlapis (*zero-pill discipline*).

---

## 3. Key Product Decisions & Trade-Offs

- **Sinkronisasi Routing & History API**:
  - *Pendekatan*: Memanfaatkan state router SPA yang telah dibangun di `src/App.tsx` dengan sinkronisasi `window.history.pushState` dan listener `popstate`.
  - *Alasan*: Pengunjung dapat membagikan tautan langsung `/projek/multi-link-contact` dan tombol Back browser bekerja secara alami.
- **Konfigurasi Data di `profileData.ts`**:
  - *Pendekatan*: Memperbarui entri `projek-2` di array `projectsList` secara sentral dengan `name: 'Multi Link Contact'`, `slug: 'multi-link-contact'`, `githubUrl: 'https://github.com/nopevbf/multi-link-contact.git'`, serta `url` untuk live demo.
  - *Alasan*: Menjaga *single source of truth* data profil tanpa hardcode berulang di komponen UI.

---

## 4. Technical Architecture & Data Strategy

```
┌─────────────────────────────────────────────────────────────┐
│                      Browser / URL                          │
│          /projek/multi-link-contact                         │
└──────────────────────────────┬──────────────────────────────┘
                               │ Popstate / Direct Link
                               ▼
┌─────────────────────────────────────────────────────────────┐
│                         App.tsx                             │
│   - activeProject state (id: 'projek-2', slug: ...)         │
│   - Routing Sync (popstate, hash, query params)             │
│   - Document Title update: "Multi Link Contact — Firman QA" │
└──────────────┬───────────────────────────────┬──────────────┘
               │                               │
               ▼                               ▼
┌──────────────────────────────┐ ┌────────────────────────────┐
│      Main Portfolio View     │ │     Project Detail View    │
│  - Profile Card              │ │  - Topbar & Back Button    │
│  - Projects Grid List        │ │  - Live Demo / Iframe View │
│    [1. Upload Foto Properti] │ │  - GitHub Repo Link Button │
│    [2. Multi Link Contact]   │ │  - Tech stack & details    │
└──────────────────────────────┘ └────────────────────────────┘
```

- **Perubahan Data (`src/data/profileData.ts`)**:
  - Memperbarui objek `projek-2` dalam `projectsList`:
    ```ts
    {
      id: 'projek-2',
      name: 'Multi Link Contact',
      slug: 'multi-link-contact',
      url: 'https://github.com/nopevbf/multi-link-contact',
      githubUrl: 'https://github.com/nopevbf/multi-link-contact',
      description: 'Dashboard Mitra - Manajemen Kontak Properti'
    }
    ```
- **Penanganan SPA di Vercel (`vercel.json` & `public/404.html`)**:
  - Konfigurasi rewrite rule telah aktif sehingga `/projek/multi-link-contact` otomatis diarahkan ke `index.html`.
