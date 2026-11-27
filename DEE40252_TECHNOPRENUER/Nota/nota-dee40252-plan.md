# Plan: Tambah Nota Kursus DEE40252 ke Dashboard

## Gambaran Keseluruhan

Menambah bahagian **Nota Kuliah** kursus DEE40252 (Asas Keusahawanan, Politeknik Malaysia) ke dalam dashboard pelajar dan pentadbir sahaja, menggunakan data contoh berdasarkan topik-topik standard silibus politeknik. Nota akan disusun mengikut bab/topik dan boleh dikembang-rungkai (accordion) untuk kemudahan navigasi.

Skop: `dashboard-pelajar.html`, `dashboard-pentadbir.html` *(dashboard-pensyarah.html tidak termasuk)*

---

## Sub-Tugas

---

### Sub-Tugas 1 — Cipta halaman nota standalone `nota-dee40252.html`

**Intent:**
Hasilkan satu halaman HTML penuh yang mengandungi nota-nota kursus DEE40252 berdasarkan 6 topik standard silibus politeknik Malaysia. Halaman ini akan berdiri sendiri dan boleh dilinkkan daripada ketiga-tiga dashboard.

**Expected Outcomes:**
- Fail `nota-dee40252.html` wujud dalam workspace
- Mengandungi 6 bab/topik dengan nota ringkas, poin utama, dan contoh
- Reka bentuk selaras dengan dashboard sedia ada (warna, fon, kad)
- Setiap topik menggunakan accordion (klik untuk buka/tutup)

**Topik DEE40252 (Standard Politeknik):**
1. Bab 1 — Konsep Keusahawanan (definisi, ciri usahawan, jenis perniagaan)
2. Bab 2 — Peluang Perniagaan (cara kenal pasti peluang, analisis SWOT)
3. Bab 3 — Pelan Perniagaan (komponen, struktur, contoh)
4. Bab 4 — Pemasaran (4P, strategi, pemasaran digital)
5. Bab 5 — Pengurusan Kewangan (aliran tunai, untung rugi, bajet)
6. Bab 6 — Undang-Undang Perniagaan (pendaftaran, jenis syarikat, SSM)

**Todo List:**
- [ ] Cipta `nota-dee40252.html` dengan 6 bab accordion
- [ ] Tambah CSS accordion interaktif (JavaScript toggle)
- [ ] Isi nota kandungan untuk setiap bab
- [ ] Tambah pautan kembali ke dashboard

**Relevant Context:**
- Warna tema: `#1e3a5f` (gelap), `#3b82d4` (biru), `#f0f2f5` (latar)
- Reka bentuk: `.card`, `.section-title`, `.pill` dari dashboard sedia ada
- Fail sasaran: `nota-dee40252.html` (fail baru)

**Status:** `[ ] pending`

---

### Sub-Tugas 2 — Tambah bahagian "Nota Kursus" ke `dashboard-pelajar.html`

**Intent:**
Masukkan panel ringkasan nota dan pautan ke halaman nota penuh dalam dashboard pelajar, supaya pelajar boleh akses nota terus dari dashboard mereka.

**Expected Outcomes:**
- Seksyen baharu "📚 Nota Kursus DEE40252" muncul dalam `dashboard-pelajar.html`
- Menunjukkan senarai 6 topik dengan status nota (selesai/dalam proses)
- Butang "Lihat Nota Penuh" yang link ke `nota-dee40252.html`

**Todo List:**
- [ ] Tambah seksyen nota selepas blok "Peringatan Penting" di `dashboard-pelajar.html`
- [ ] Senaraikan 6 topik dengan pill status
- [ ] Tambah butang pautan ke `nota-dee40252.html`

**Relevant Context:**
- Tambah selepas baris 240 (blok `<!-- Peringatan -->`) dalam `dashboard-pelajar.html`
- Guna gaya `.card` dan `.section-title` sedia ada

**Status:** `[ ] pending`

---

### Sub-Tugas 3 — Tambah ringkasan nota ke `dashboard-pentadbir.html`

**Intent:**
Masukkan panel ringkasan penggunaan nota dalam dashboard pentadbir untuk memberi gambaran keseluruhan tentang penggunaan bahan kursus.

**Expected Outcomes:**
- Seksyen baharu "📚 Penggunaan Nota Kursus" dalam `dashboard-pentadbir.html`
- Statistik ringkas: jumlah topik, akses nota, topik paling popular
- Pautan ke `nota-dee40252.html`

**Todo List:**
- [ ] Tambah seksyen nota sebelum "Ringkasan Eksekutif" dalam `dashboard-pentadbir.html`
- [ ] Tambah 3 kad statistik nota
- [ ] Tambah pautan ke halaman nota

**Relevant Context:**
- Tambah sebelum blok "Ringkasan Eksekutif" dalam `dashboard-pentadbir.html`
- Guna gaya `.stat-card`, `.card` sedia ada

**Status:** `[ ] pending`

---

## Susunan Pelaksanaan

```
Sub-Tugas 1 → Sub-Tugas 2 → Sub-Tugas 3
```

Sub-Tugas 1 perlu siap dahulu kerana Sub-Tugas 2 dan 3 bergantung kepada kewujudan `nota-dee40252.html`.
