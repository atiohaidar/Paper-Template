# Panduan Penggunaan Template IEEE Conference Paper - Pure Markdown

Selamat datang di template **IEEE Conference Paper** berbasis **pure Markdown**! 

Template ini telah dilengkapi dengan stylesheet CSS canggih yang **mensimulasikan kertas cetak PDF fisik asli** langsung pada panel Preview VS Code Anda (kertas putih melayang, margin standar IEEE, teks 2 kolom, dan font Times New Roman).

Dokumen ini berisi panduan lengkap mengenai cara menulis, menggunakan rumus, menyusun gambar, hingga cara mengekspor dokumen ini.

---

## 🚀 1. Cara Mengaktifkan Preview Layout 2 Kolom

Untuk melihat keindahan sesungguhnya dari template ini (simulasi kertas PDF melayang di atas latar belakang abu-abu):
1. Buka file **[ieee_conference_template.md](file:///d:/Project/Paper%20Template/ieee_conference_template.md)** di VS Code.
2. Di pojok kanan atas editor, klik ikon **"Open Preview to the Side"** (ikon dokumen dengan simbol kaca pembesar di atasnya).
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

## 💾 6. Cara Ekspor ke PDF / Microsoft Word

Ketika draf paper Markdown Anda selesai ditulis, Anda bisa mengekspornya ke dokumen final dengan cara:

### Cara 1: Ekspor PDF Langsung lewat VS Code (Sangat Direkomendasikan)
1. Instal ekstensi VS Code bernama **Markdown PDF**.
2. Buka file draf Anda (`ieee_conference_template.md`).
3. Klik kanan di dalam kode dokumen, lalu pilih **Markdown PDF: Export (pdf)**.
4. File PDF berukuran Letter standard IEEE dengan layout 2-kolom persis seperti di preview akan langsung terbuat di folder yang sama!

### Cara 2: Copy-Paste ke Microsoft Word Resmi IEEE
Jika penyelenggara konferensi mewajibkan file dalam bentuk `.docx` / Microsoft Word:
1. Buka preview Markdown Anda di VS Code (`Ctrl + Shift + V`).
2. Tekan `Ctrl + A` lalu `Ctrl + C` (Copy) seluruh tampilan preview yang rapi itu.
3. Buka dokumen kosong template resmi Word IEEE yang diunduh dari situs IEEE.
4. Tekan `Ctrl + V` (Paste). Semua struktur Heading, Bold, Tabel, dan Persamaan matematika Anda akan otomatis teraplikasikan ke gaya Microsoft Word tanpa berantakan!

---

*Selamat menulis! Draf Anda sekarang siap diubah menjadi paper konferensi tingkat dunia!*
