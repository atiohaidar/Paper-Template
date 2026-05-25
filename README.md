# Panduan Penggunaan Template Paper Akademis - Pure Markdown

Selamat datang di repositori template paper akademis berbasis **pure Markdown**! Repositori ini menyediakan template dengan tingkat kesamaan (fidelity) tinggi yang dilengkapi dengan stylesheet CSS canggih untuk **mensimulasikan kertas cetak PDF fisik asli** langsung pada panel Preview VS Code Anda (kertas melayang, margin standar penerbit, font presisi, dan layout profesional).

Saat ini, repositori memiliki empat template utama:
1. **[IEEE Conference Paper Template](file:///d:/Project/Paper%20Template/ieee_conference/template.md)** - Standar layout 2 kolom Times New Roman.
2. **[Elsevier Journal Paper Template](file:///d:/Project/Paper%20Template/elsevier_journal/template.md)** - Standar layout jurnal A4 1 kolom (ScienceDirect style) dengan grid abstrak.
3. **[ACM Conference Paper Template](file:///d:/Project/Paper%20Template/acm_conference/template.md)** - Standar layout SIGCONF 2 kolom (Letter size) menggunakan font Libertine & Biolinum.
4. **[MDPI Journal Paper Template](file:///d:/Project/Paper%20Template/mdpi_journal/template.md)** - Standar layout jurnal A4 dengan sidebar info artikel di kolom kiri, font Palatino Linotype, dan aksen hijau khas MDPI.

---

## 🚀 1. Cara Mengaktifkan Preview Layout Fisik

Untuk melihat keindahan sesungguhnya dari template ini (simulasi kertas PDF melayang di atas latar belakang abu-abu):
1. Buka file template pilihan Anda: **[ieee_conference/template.md](file:///d:/Project/Paper%20Template/ieee_conference/template.md)**, **[elsevier_journal/template.md](file:///d:/Project/Paper%20Template/elsevier_journal/template.md)**, **[acm_conference/template.md](file:///d:/Project/Paper%20Template/acm_conference/template.md)**, atau **[mdpi_journal/template.md](file:///d:/Project/Paper%20Template/mdpi_journal/template.md)**.

2. Di pojok kanan atas editor VS Code, klik ikon **"Open Preview to the Side"** (ikon dokumen dengan simbol kaca pembesar di atasnya).
3. Atau, tekan tombol pintasan: 
   * **`Ctrl + Shift + V`** (Windows)
   * **`Cmd + Shift + V`** (Mac)

---

## ✍️ 2. Panduan Penulisan Struktur IEEE

### A. Data Penulis (Grid Grid 3-Kolom)
Nama-nama penulis diatur menggunakan **HTML Grid** yang bersih (tanpa garis tabel hitam yang jelek).
* Baris pertama menampung Penulis 1, 2, dan 3.
* Baris kedua menampung Penulis 4, 5, dan 6.
* **Jika Penulis kurang dari 6**: Cukup hapus blok `div` penulis yang tidak diperlukan di dalam kode HTML. Contoh menghapus penulis ke-6:
  ```html
  <!-- Cukup hapus bagian ini -->
  <div class="ieee-author">
    ...
  </div>
  ```

### B. Posisi Abstrak
Sesuai standar **IEEE Conference** asli, bagian **Abstract** dan **Index Terms** diletakkan di **kolom kiri paling atas**, bukan melintang penuh di tengah. Di template ini, kode abstrak diletakkan langsung di dalam container `.ieee-columns` agar otomatis duduk manis di kolom kiri.

### C. Aturan Tab / Indentasi Paragraf
* **Otomatis**: Semua paragraf (`p`) yang berada di dalam area kolom ganda akan otomatis memiliki tab masuk (indentasi) sebesar **`1.5em`** di awal kalimatnya.
* **Tidak Ada Indentasi Paksa**: Sesuai dengan aturan format IEEE asli, tidak ada perbedaan indentasi antara paragraf pertama dan paragraf berikutnya—semuanya menjorok masuk secara konsisten.
* **Pengecualian**: Bagian judul, penulis, abstrak, tabel, dan gambar diatur agar **tidak** menjorok masuk (`text-indent: 0`).

---

## 🧮 3. Kamus Praktis Rumus Matematika (LaTeX Math Cheat-Sheet)

Penulisan persamaan matematika di Markdown menggunakan sintaks LaTeX yang diapit tanda dolar (`$`). Berikut adalah kamus praktis untuk menyalin simbol-simbol penting:

### A. Persamaan di Dalam Kalimat (Inline Math)
Diapit oleh satu simbol dolar. Contoh: `$E = mc^2$` akan ter-render sebagai $E = mc^2$ menyatu dengan teks.

### B. Persamaan Utama Berdiri Sendiri (Block Math & Numbering)
Di IEEE, persamaan utama diletakkan di tengah kolom dengan nomor rumus rata di sebelah kanan. Gunakan format tabel HTML tak terlihat yang sudah disiapkan di template:
```html
<table style="width: 100%; border: none; margin: 6px 0; border-collapse: collapse; font-family: 'Times New Roman', serif; font-size: 10pt;">
    <tr>
        <td style="text-align: center; width: 90%; border: none; padding: 0; font-style: italic;">a + b = &gamma;</td>
        <td style="text-align: right; width: 10%; border: none; padding: 0;">(1)</td>
    </tr>
</table>
```

### C. Kode Simbol yang Sering Digunakan
Anda bisa langsung menyalin kode LaTeX berikut ke dalam tanda `$` Anda:

| Kategori | Nama Simbol | Kode LaTeX | Hasil Render |
| :--- | :--- | :--- | :--- |
| **Yunani (Kecil)** | alpha | `\alpha` | $\alpha$ |
| | beta | `\beta` | $\beta$ |
| | gamma | `\gamma` | $\gamma$ |
| | theta | `\theta` | $\theta$ |
| | lambda | `\lambda` | $\lambda$ |
| | pi | `\pi` | $\pi$ |
| | sigma | `\sigma` | $\sigma$ |
| **Yunani (Besar)** | Delta | `\Delta` | $\Delta$ |
| | Omega | `\Omega` | $\Omega$ |
| **Operasi/Simbol** | Perkalian | `\times` | $\times$ |
| | Kurang Lebih | `\pm` | $\pm$ |
| | Kuadrat / Pangkat | `x^2` atau `e^{j\omega t}` | $x^2$ atau $e^{j\omega t}$ |
| | Subskrip (Bawah) | `x_i` atau `x_{min}` | $x_i$ atau $x_{min}$ |
| | Pecahan | `\frac{a}{b}` | $\frac{a}{b}$ |
| | Integral | `\int_{a}^{b}` | $\int_{a}^{b}$ |
| | Sigma (Jumlah) | `\sum_{i=1}^{n}` | $\sum_{i=1}^{n}$ |
| | Turunan Parsial | `\partial` | $\partial$ |
| | Akar Kuadrat | `\sqrt{x}` | $\sqrt{x}$ |

---

## 📊 4. Format Gambar & Tabel

### A. Tabel Resmi IEEE
Tabel IEEE tidak menggunakan garis kisi vertikal hitam, melainkan hanya menggunakan **garis horizontal tebal** di bagian paling atas, batas kepala kolom, dan bagian paling bawah. Gunakan struktur HTML berikut di file draf Anda:
```html
<div class="ieee-table-container">
    <div class="ieee-table-title">TABLE I<br>JUDUL TABEL KAMU</div>
    <table class="ieee-table">
        <thead>
            <tr>
                <th style="text-align: left;">Header Kiri</th>
                <th>Header Tengah</th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <td style="text-align: left;">Data Kiri 1</td>
                <td>Data Tengah 1</td>
            </tr>
            <tr class="last-row"> <!-- Gunakan class="last-row" untuk garis bawah tebal -->
                <td style="text-align: left;">Data Kiri 2</td>
                <td>Data Tengah 2</td>
            </tr>
        </tbody>
    </table>
</div>
```

### B. Gambar Resmi IEEE
Keterangan gambar diletakkan di **bawah** gambar dengan format diawali kata *Fig. X.* miring:
```html
<div class="ieee-figure-container">
    <img src="path/ke/gambar.png" style="width: 100%; max-height: 200px;" alt="Gambar">
    <div class="ieee-figure-caption"><i>Fig. 1.</i>  Deskripsi gambar Anda ditulis lengkap rata kanan-kiri di bawah gambar.</div>
</div>
```

---

## 📚 5. Mengatur Daftar Pustaka (References)

Format referensi IEEE menggunakan gaya **Hanging Indent** (baris kedua menjorok masuk ke dalam). 
Untuk membuatnya di Markdown, apit setiap baris referensi menggunakan tag paragraf `<p>` di dalam div `.references-list`:
```html
<div class="references-list">
  <p>[1] G. Eason, B. Noble, and I. N. Sneddon, “On certain integrals...”</p>
  <p>[2] J. Clerk Maxwell, *A Treatise on Electricity and Magnetism*...</p>
</div>
```
Ini akan otomatis menghasilkan format daftar pustaka yang sangat rapi dan presisi di preview Anda!

---

## 🌐 6. Fitur Baru: Dynamic Web Previewer & GitHub Pages Support

Repositori ini sekarang dilengkapi dengan **Academic Blueprint Suite** ([index.html](file:///d:/Project/Paper%20Template/index.html)), sebuah Single Page Application (SPA) berbasis web murni yang sangat responsif dan premium. Fitur ini memungkinkan Anda atau siapa pun untuk melihat preview interaktif dari seluruh template paper langsung melalui web browser!

### Keunggulan Fitur Ini:
* **Dashboard Modern:** Beranda interaktif dengan visual *dark mode* berkelas, kartu representasi setiap template, hover glowing, dan micro-animation.
* **Viewer Dinamis:** Bar navigasi tab terpadu untuk berganti template (IEEE, ACM, Elsevier, MDPI) secara cepat, panel bantuan melayang, dan notifikasi salin instan.
* **Cetak PDF Langsung:** Tombol *Cetak PDF* akan langsung memicu menu print browser Anda untuk menghasilkan file PDF paper fisik yang 100% presisi (berkat media print stylesheet bawaan).
* **Salin & Download Instan:** Anda dapat menyalin kode draf Markdown, mengunduh file `.md` secara langsung, atau melihat *source code*-nya dari halaman preview web.

### Cara Menjalankan Secara Lokal:
Karena pembatasan keamanan browser (CORS Policy), Anda tidak bisa membuka file `index.html` langsung dari file explorer (`file://`). Anda harus menjalankannya lewat server web lokal:
1. Buka folder proyek ini di **VS Code**.
2. Klik kanan file `index.html` dan pilih **Open with Live Server** (memerlukan extension Live Server).
3. Halaman preview interaktif premium akan otomatis terbuka di browser Anda!

### Cara Deploy ke GitHub Pages:
Agar draf paper Anda bisa diakses secara global:
1. Push proyek ini ke repositori **GitHub** Anda.
2. Buka halaman repositori Anda di GitHub, pilih tab **Settings** -> **Pages**.
3. Di bawah bagian **Build and deployment**, ubah Source menjadi **Deploy from a branch**.
4. Pilih branch `main` (atau branch utama Anda) dan folder `/ (root)`, lalu klik **Save**.
5. Tunggu 1-2 menit, GitHub Pages Anda siap diakses di: `https://<username-anda>.github.io/<nama-repo>/`

---

## 💾 7. Cara Ekspor ke PDF / Microsoft Word

Ketika draf paper Markdown Anda selesai ditulis, Anda bisa mengekspornya ke dokumen final dengan cara:

### Cara 1: Ekspor PDF Langsung lewat VS Code (Sangat Direkomendasikan)
1. Instal ekstensi VS Code bernama **Markdown PDF**.
2. Buka file draf Anda (`ieee_conference/template.md`, `elsevier_journal/template.md`, `acm_conference/template.md`, atau `mdpi_journal/template.md`).

3. Klik kanan di dalam kode dokumen, lalu pilih **Markdown PDF: Export (pdf)**.
4. File PDF berukuran standar (Letter untuk IEEE, A4 untuk Elsevier) dengan layout persis seperti di preview akan langsung dibuat di folder yang sama!

### Cara 2: Copy-Paste ke Microsoft Word Resmi
Jika penerbit/panitia mewajibkan file dalam bentuk `.docx` / Microsoft Word:
1. Buka preview Markdown Anda di VS Code (`Ctrl + Shift + V`).
2. Tekan `Ctrl + A` lalu `Ctrl + C` (Copy) seluruh tampilan preview yang rapi itu.
3. Buka dokumen kosong template resmi Word (IEEE / Elsevier) yang Anda unduh dari situs resmi penerbit.
4. Tekan `Ctrl + V` (Paste). Semua struktur Heading, Bold, Tabel, dan Persamaan matematika Anda akan otomatis teraplikasikan ke gaya Microsoft Word tanpa berantakan!

---

*Selamat menulis! Draf Anda sekarang siap diubah menjadi paper berkelas dunia!*
