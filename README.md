# AI VC Candidate — Riwayat Harga Sembako

Ruang kerja riset pasar & produk untuk **"Smart Sembako Tracker"** — layanan pelacakan dan perbandingan riwayat harga bahan pokok (sembako) lintas warung kelontong, pasar tradisional, minimarket, supermarket, dan e-grocery.

> **🌐 Situs demo interaktif:** [`index.html`](index.html) (landing) + [`app.html`](app.html) (aplikasi demo) — **live di Vercel:**
> - 🚀 Production: **https://sembako-tracker.vercel.app**
> - 📦 Repo terhubung → **setiap push ke `main` otomatis ter-deploy** (preview deployment untuk setiap PR)
>
> **Catatan:** `source_original.pdf` adalah karya penulis repositori ini dan dipublikasikan secara terbuka — tidak lagi berstatus rahasia. Versi bahasa Inggris dari seluruh dokumen riset tersedia di folder [`en/`](en/).

---

## 🌐 Situs (Demo Interaktif)

| Berkas | Deskripsi |
|---|---|
| **`index.html`** | Landing page — hero animasi, ticker harga, statistik (count-up), 6 fitur, cara kerja, grafik riwayat harga animasi, FAQ, CTA, footer. Desain pasar segar (hijau tua + amber + krem), responsif, aksesibel. |
| **`app.html`** | Demo aplikasi — pencarian dengan sinonim lokal ("migor", "brambang"), halaman SKU dengan grafik interaktif 7/30/90/365 hari + tooltip, daftar toko dengan badge kesegaran, modal alert & lapor, keranjang dengan perbandingan total antar toko, simulasi pindai struk (laser + tabel ekstraksi editable). |
| **`styles.css`** | Design system lengkap (503 baris) — token warna, komponen, animasi, responsif, `prefers-reduced-motion`. |
| **`app.js`** | Logika demo — data ilustrasi 10 SKU & 5 toko, riwayat harga deterministik, render grafik SVG halus, keranjang, scanner. |
| **`vercel.json`** | Konfigurasi Vercel — clean URLs + header keamanan. |
| **`favicon.svg`** | Ikon merek (keranjang + centang). |

### 🚀 Vercel — sudah terpasang & ter-deploy
| Item | Nilai |
|---|---|
| **Production URL** | https://sembako-tracker.vercel.app |
| **Deployment URL** | https://sembako-tracker-q5uvtrdzy-green-s-cool-sites.vercel.app |
| **Project** | `green-s-cool-sites/sembako-tracker` |
| **Git integration** | ✅ Terhubung ke repo GitHub ini |
| **Auto-deploy** | ✅ Setiap `git push` ke `main` → production; setiap PR → preview URL |
| **Framework preset** | Other (static — tanpa build step) |
| **Deployment Protection** | Nonaktif (situs dapat diakses publik) |

**Cara update situs:** cukup `git push` — Vercel otomatis build & deploy (±10–30 detik). Cek status: `vercel ls`.

**Deploy manual (opsional):** `vercel --prod --yes` di root repo.

> ⚠️ Semua harga & toko di demo adalah **data ilustrasi** (berbasis riset Des 2026) — bukan data live. Label "Demo · Data ilustrasi" ditampilkan di aplikasi.

### 🧪 Pengujian
Uji otomatis (jsdom) tersedia di `tests/` — lihat [`tests/README.md`](tests/README.md). Status: **semua uji lulus (0 error runtime)**.


---

## 📁 Isi repositori

| Berkas | Ukuran | Deskripsi |
|---|---|---|
| **`ANALYSIS.md`** | 25,7 KB | Analisis mendalam atas laporan riset pasar 20 halaman (2026) — tabel uji fakta dengan status verifikasi, kritik per bagian, verifikasi eksternal (APJII, BPS, CNBC, DataReportal), interpretasi strategis, dan panduan build-vs-partner. |
| **`ADDENDUM.md`** | 24,3 KB | Riset lanjutan penambal celah — kompetitor yang terlewat (Snapcart, lanskap app store, iPrice/Priceza, Astro, Kopdes), snapshot pasar live Des 2026, ekonomi kanal, model finansial & unit economics, kelayakan teknis (OCR/SKU), hukum (UU PDP + PP 33/2026), benchmark monetisasi, lanskap pendanaan, register risiko yang diperluas, dan **sertifikasi kelengkapan riset**. |
| **`UX_RESEARCH.md`** | 42,1 KB | Metodologi ilmiah & basis bukti untuk UX situs layanan — paradigma riset, hierarki bukti, instrumen pengukuran (SUS/SEQ/HEART), standar desain eksperimen, dua belas hukum situs efektif berbasis bukti, bukti domain (price comparison/grocery/receipt apps), model keefektifan UX berbobot, blueprint desain, anggaran performa/aksesibilitas, dan rencana validasi & eksperimentasi lengkap. |
| **`MVP_SPEC.md`** | ~30 KB | **Spesifikasi MVP lengkap (v1.0, 12 Des 2026)** — tujuan & KPI gerbang, ruang lingkup P0/P1/P2, user stories + kriteria terima, 9 kebutuhan fungsional (FR-01..09), alur pengguna, arsitektur informasi & layar, NFR (performa WCAG 2.2, keamanan, privasi UU PDP), model data & taksonomi SKU, usulan stack teknologi, standar desain & arsitektur kepercayaan, taksonomi analitik, rencana peluncuran & milestone M0–M6, rencana pengujian & validasi, risiko MVP, tim & anggaran, dan launch checklist. |
| **`PITCH_DECK.html`** | ~40 KB | **Pitch deck 15 slide siap presentasi** (self-contained, Bahasa Indonesia) — navigasi keyboard/sentuh, progress bar, ekspor PDF via print (Ctrl+P). Struktur: masalah → celah → why now → solusi → flywheel → pasar → kompetisi → model bisnis → GTM → bukti → tim & ask → risiko → dampak → penutup. |
| **`PITCH_DECK.md`** | ~14 KB | **Naskah + catatan pembicara** per slide (15 slide + Q&A investor + aset pendukung). Durasi target 10–12 menit. |


| **`MEMORY.md`** | 18,3 KB | "Kartu memori" terpadat — seluruh angka kunci, peta kompetitor, benchmark, GTM, risiko, plus sorotan addendum dan UX (17 bagian). Referensi untuk sesi mendatang. |
| **`facts.json`** | 16,1 KB | Fakta terstruktur yang dapat dibaca mesin (JSON tervalidasi, 22 kunci top-level): pasar, inflasi, digital, konsumen, kompetitor, analisis celah, TAM/SAM/SOM, GTM, monetisasi, risiko, delta verifikasi, data addendum, standar riset UX. |
| **`sembako_full_text.txt`** | 20,7 KB | Teks lengkap hasil ekstraksi PDF asli 20 halaman (seluruh bagian, bahasa Indonesia). |
| **`source_original.pdf`** | 2,16 MB | Laporan riset asli yang utuh (tertanggal 23 Nov 2026). |
| `en/` | — | Versi bahasa Inggris dari seluruh dokumen riset (arsip). |
| `LICENSE` | 1,2 KB | Lisensi MIT. |
| `CONNECTION_TEST.md` | 128 B | Verifikasi akses git end-to-end (disimpan untuk riwayat). |

---

## 🔑 Temuan utama sekilas

- **Pasar:** grocery Indonesia ≈ **$101–102 M** (perdagangan tradisional ~$77 M; modern ~$24 M; e-grocery ~$5 M; ~5% YoY). *(M = miliar USD)*
- **Celah inti:** belum ada aplikasi konsumen terpadu yang membandingkan **riwayat harga sembako lintas warung, pasar, dan ritel modern** — terkonfirmasi di level app store (pemindaian 14 aplikasi, Des 2026) dan level berita.
- **Sinyal permintaan:** inflasi pangan bergejolak **6,21%** (2025) vs headline **2,92%**; cabai **Rp105.900–120.000/kg** (Des 2026); beras **+13,01% YoY**; 58% aktif mencari perbandingan harga (YouGov, sumber tunggal).
- **Incumbent yang perlu diwaspadai:** **Snapcart** (data B2B hasil pemindaian struk; klien Nestlé, Wardah, L'Oréal) — calon mitra/kompetitor, bukan pembanding harga konsumen.
- **Produk yang direkomendasikan:** "Smart Sembako Tracker" — AI receipt scanner + riwayat harga + crowd-sourcing komunitas + notifikasi pintar + perbandingan keranjang.
- **Standar UX:** model keefektifan berbobot **Performance 20 · Clarity 20 · Trust 20 · Ease 15 · Habit 15 · Inclusion 10**; target peluncuran ≥75/100; LCP ≤2,5 dtk, SUS ≥75, WCAG 2.2 AA.

## 🧭 Cara menggunakan

1. **Lihat situs:** buka `index.html` lalu `app.html` (atau deploy ke Vercel).
2. **Recall cepat:** baca `MEMORY.md` (seluruh angka + strategi dalam 17 bagian).
3. **Pendalaman:** `ANALYSIS.md` → `ADDENDUM.md` → `UX_RESEARCH.md`.
4. **Eksekusi produk:** `MVP_SPEC.md` (spesifikasi lengkap) + `PITCH_DECK.html`.
5. **Penggunaan programatik:** parsing `facts.json` (skema tervalidasi).
6. **Sumber asli:** `source_original.pdf` / `sembako_full_text.txt`.
7. **Versi Inggris:** folder `en/`.

## 📌 Status

- Riset meja (desk research): **selesai** untuk pasar, kompetitor, konsumen, teknologi, hukum, finansial, dan UX (per 12 Des 2026).
- Spesifikasi MVP: **selesai** (`MVP_SPEC.md` 19 bagian).
- Situs demo: **selesai** (landing + aplikasi interaktif, siap Vercel).
- Sisa ketidakpastian memerlukan **riset primer** (pilot): WTP konsumen, CAC/LTV/retensi aktual, cakupan SKU/format struk, kesediaan mitra, opini hukum.
- Langkah berikutnya: **design system & prototipe Figma** berdasarkan `MVP_SPEC.md` §11 dan `UX_RESEARCH.md` §6–7.

