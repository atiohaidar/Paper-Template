<style>
/* ==========================================
   CSS STYLING - IEEE 2-COLUMN PAPER BLUEPRINT
   ==========================================
   CSS ini dirancang khusus untuk mensimulasikan lembaran cetak
   PDF paper ilmiah IEEE langsung pada preview Markdown VS Code.
*/

body {
    background-color: #525659 !important; /* Latar belakang abu-abu khas PDF Reader */
    margin: 0 !important;
    padding: 30px 0 !important;
}

.ieee-page, 
.ieee-page * {
    font-family: "Times New Roman", Times, serif !important;
}

/* Link Styling: Memaksa link/tautan berwarna hitam agar senada dengan kertas cetak fisik */
.ieee-page a {
    color: #000000 !important;
    text-decoration: none !important;
}
.ieee-page a:hover {
    text-decoration: underline !important;
}

.ieee-page {
    background: #ffffff !important;
    width: 8.5in;
    min-height: 11in;
    margin: 0 auto !important;
    padding: 0.75in 0.625in 1.0in 0.625in !important; /* Standar Resmi IEEEtran: Top 0.75", Bottom 1.0", Left/Right 0.625" */
    box-shadow: 0 4px 20px rgba(0,0,0,0.4);
    box-sizing: border-box;
    color: #000000 !important;
    font-size: 10pt;
    line-height: 1.15;
}

.ieee-journal-header {
    font-size: 8pt;
    font-style: italic;
    border-bottom: 0.5px solid #000;
    padding-bottom: 3px;
    margin-bottom: 25px;
    text-align: left;
    display: flex;
    justify-content: space-between;
}

.ieee-title {
    font-size: 24pt;
    font-weight: normal;
    text-align: center;
    margin-top: 15px;
    margin-bottom: 12px;
    line-height: 1.15;
}

.ieee-authors {
    font-size: 11pt;
    text-align: center;
    margin-bottom: 24px;
    line-height: 1.3;
}
.ieee-authors .author-name {
    font-size: 11pt;
    font-weight: normal;
}
.ieee-authors .author-affil {
    font-size: 10pt;
    font-style: italic;
}

.ieee-abstract-section {
    margin: 0 0.5in 25px 0.5in;
    font-size: 9pt;
    text-align: justify;
    line-height: 1.2;
}
.ieee-abstract-title {
    font-weight: bold;
    font-style: italic;
}
.ieee-abstract-text {
    font-weight: bold;
}
.ieee-keywords-title {
    font-weight: bold;
    font-style: italic;
}

.ieee-columns {
    column-count: 2;
    column-gap: 0.24in;
    text-align: justify;
    text-justify: inter-word;
    hyphens: auto;
    -webkit-hyphens: auto;
    -ms-hyphens: auto;
}

/* Aturan Indentasi Paragraf IEEE */
.ieee-columns p {
    text-indent: 1.5em; /* Paragraf kedua dst otomatis menjorok */
    margin-top: 0 !important;
    margin-bottom: 0 !important; /* Rapat vertikal */
    text-align: justify;
}

/* Paragraf pertama setelah Heading TIDAK di-indent */
.ieee-columns h2 + p, 
.ieee-columns h3 + p, 
.ieee-columns .no-indent {
    text-indent: 0 !important;
}

/* Drop Cap untuk Huruf Pertama di Section I */
.drop-cap::first-letter {
    font-size: 32pt;
    float: left;
    margin-top: 2px;
    margin-right: 4px;
    line-height: 0.85;
    font-weight: bold;
}

/* Heading 1 (Angka Romawi, Huruf Kapital Kecil, Tengah) */
.ieee-columns h2 {
    font-variant: small-caps;
    text-align: center;
    font-size: 10pt;
    font-weight: normal;
    margin-top: 12px !important;
    margin-bottom: 4px !important;
    border: none !important;
    padding: 0;
    line-height: 1.2;
}

/* Heading 2 (Huruf Abjad, Miring, Menjorok) */
.ieee-columns h3 {
    font-size: 10pt;
    font-style: italic;
    font-weight: normal;
    text-align: left;
    text-indent: 1.5em; /* Indentasi sub-bab */
    margin-top: 10px !important;
    margin-bottom: 3px !important;
    line-height: 1.2;
}

/* List Item */
.ieee-columns ul, .ieee-columns ol {
    margin-top: 0 !important;
    margin-bottom: 0 !important;
    padding-left: 20px;
}
.ieee-columns li {
    margin-bottom: 0 !important;
    text-indent: 0;
}

/* Heading References (Tanpa angka Romawi) */
.ieee-columns h2.references-heading {
    margin-top: 18px !important;
    font-variant: small-caps;
    text-align: center;
}

/* Spacing Daftar Pustaka */
.references-list {
    font-size: 8.5pt;
    line-height: 1.2;
    margin-top: 8px;
}
.references-list p {
    text-indent: -1.5em !important;
    padding-left: 1.5em !important;
    margin-bottom: 4px !important;
}

.ieee-footer {
    text-align: center;
    font-size: 10pt;
    margin-top: 40px;
    border-top: none !important; /* Dihapus agar nomor halaman bersih tanpa garis horizontal non-IEEE */
    padding-top: 10px;
}

/* Penyesuaian Media Cetak (Print & PDF Export) */
@media print {
    body {
        background-color: #ffffff !important;
        background: none !important;
        padding: 0 !important;
        margin: 0 !important;
    }
    .ieee-page {
        width: 100% !important;
        max-width: 100% !important;
        margin: 0 auto !important;
        padding: 0 !important;
        box-shadow: none !important;
        background: #ffffff !important;
    }
    @page {
        size: letter;
        margin: 0.75in !important; /* Margin cetak resmi IEEE */
    }
    .ieee-journal-header {
        margin-bottom: 15px !important;
    }
}
</style>

<div class="ieee-page">

<!-- BAGIAN KEPALA SURAT (HEADER JURNAL) -->
<div class="ieee-journal-header">
    <span>NAMA WADAH SECOND BRAIN KAMU, VOL. X, NO. Y, BULAN TAHUN</span>
    <span>JUDUL PENDEK PAPER KAMU</span>
</div>

<!-- JUDUL UTAMA PAPER -->
<div class="ieee-title">Tulis Judul Catatan Utama Kamu di Sini</div>

<!-- INFORMASI PENULIS (AFFILIATION) -->
<div class="ieee-authors">
    <span class="author-name"><strong>Nama Lengkap Kamu</strong></span><br>
    <span class="author-affil">Nama Divisi / Departemen Pengembang Diri<br>
    Nama Universitas / Organisasi, Kota, Negara<br>
    Email: alamat.emailmu@domain.com</span>
</div>

<!-- KOTAK ABSTRAK & KATA KUNCI (ABSTRACT & KEYWORDS) -->
<div class="ieee-abstract-section">
    <span class="ieee-abstract-title"><i>Abstract</i>—</span><span class="ieee-abstract-text">Ganti teks tebal ini dengan abstrak tulisan kamu. Abstrak harus merangkum seluruh isi dokumen secara padat, jelas, dan berkisar antara 150 hingga 250 kata dalam satu paragraf tunggal. Abstrak berfungsi memberikan gambaran umum kepada pembaca tentang esensi pilar-pilar penting, metode analisis, dan kesimpulan dari catatan atau second brain yang kamu susun ini.</span>
    <br><br>
    <span class="ieee-keywords-title"><i>Keywords</i>—</span>Second Brain, Kata Kunci 1, Kata Kunci 2, Kata Kunci 3 (Pisahkan dengan koma).
</div>

<!-- MEMULAI AREA KOLOM GANDA (TWO-COLUMN AREA) -->
<div class="ieee-columns">

## I. TULIS JUDUL BAB PERTAMA DI SINI

<p class="no-indent drop-cap">P<span style="font-variant: small-caps;">aragraf</span> pertama di bawah Bab I diawali dengan Drop Cap (huruf pertama berukuran besar) dan sisa kata pertamanya ditulis menggunakan huruf kapital kecil (Small Caps) khas paper IEEE. Kamu bisa menyesuaikan kata pembuka ini dengan teks catatan kamu sendiri dengan mengganti huruf "P" dan kata "aragraf" di dalam kode HTML paragraf ini.</p>

Paragraf kedua dan paragraf-paragraf selanjutnya di bawah bab yang sama secara otomatis akan memiliki indentasi di baris pertama tanpa perlu ditambahkan spasi manual. Teks akan berbaris rapat dan rata kanan-kiri (*justified*) secara otomatis. Untuk melakukan sitasi ilmiah, cukup gunakan angka berurutan di dalam kurung siku seperti ini [1].

### A. Tulis Judul Sub-Bab Pertama di Sini
Paragraf di bawah sub-bab (Heading 2) yang diawali dengan huruf kapital abjad (seperti *A.*) posisinya akan miring dan menjorok ke kanan. Paragraf pertama tepat di bawah sub-bab ini juga tidak memiliki indentasi di baris pertamanya.

Namun, untuk paragraf kedua di bawah sub-bab ini, ia akan otomatis menjorok lagi seperti biasa. Kamu bisa melakukan sitasi multi-referensi dengan cara memisahkan angka memakai koma, contohnya [1], [2] atau [1]–[3].

### B. Aturan Penulisan Daftar / Poin (List)
Jika kamu ingin membuat poin-poin daftar, gunakan sintaks list markdown standar. Jarak vertikalnya sudah diatur sangat padat agar pas di kolom:
*   **Poin Pertama:** Tulis detail penjelasannya di sini.
*   **Poin Kedua:** Pastikan teks tercetak rapat ke bawah tanpa jeda kosong.

## II. TULIS JUDUL BAB KEDUA DI SINI

Pilar atau bab kedua menyambung langsung di bawah bab sebelumnya secara vertikal tanpa menggunakan garis horizontal pemisah (`---`), agar alirannya menyerupai paper penelitian jurnal asli.

### A. Sub-Bab Eksekusi dan Produktivitas
Tulis ide-ide taktis atau metodologi tindakan kamu pada sub-bab ini. Penggunaan Times New Roman ukuran 10pt dengan spasi baris 1.15pt akan memuat banyak informasi dalam satu halaman kertas.

Di bawah ini adalah contoh penyajian Tabel resmi sesuai standar IEEE (hanya menggunakan garis horizontal atas, bawah, dan pembatas kolom header, tanpa garis vertikal):

<div style="text-align: center; margin: 8px 0;">
    <p style="font-size: 8pt; font-variant: small-caps; text-align: center; text-indent: 0; margin-bottom: 2px;">TABLE I<br>Perbandingan Metode Belajar</p>
    <table style="width: 100%; border-collapse: collapse; font-size: 8pt; font-family: 'Times New Roman', serif; margin: 0 auto; border: none !important;">
        <thead>
            <tr style="border: none !important;">
                <th style="text-align: left; padding: 3px 2px; border-top: 1.5px solid #000 !important; border-bottom: 1px solid #000 !important; border-left: none !important; border-right: none !important; font-weight: bold;">Metode</th>
                <th style="text-align: center; padding: 3px 2px; border-top: 1.5px solid #000 !important; border-bottom: 1px solid #000 !important; border-left: none !important; border-right: none !important; font-weight: bold;">Retensi</th>
                <th style="text-align: center; padding: 3px 2px; border-top: 1.5px solid #000 !important; border-bottom: 1px solid #000 !important; border-left: none !important; border-right: none !important; font-weight: bold;">Effort</th>
            </tr>
        </thead>
        <tbody>
            <tr style="border: none !important;">
                <td style="padding: 3px 2px; border: none !important; text-align: left;">Active Recall</td>
                <td style="text-align: center; padding: 3px 2px; border: none !important;">Tinggi</td>
                <td style="text-align: center; padding: 3px 2px; border: none !important;">Sedang</td>
            </tr>
            <tr style="border: none !important;">
                <td style="padding: 3px 2px; border-bottom: 1.5px solid #000 !important; border-top: none !important; border-left: none !important; border-right: none !important; text-align: left;">Baca Pasif</td>
                <td style="text-align: center; padding: 3px 2px; border-bottom: 1.5px solid #000 !important; border-top: none !important; border-left: none !important; border-right: none !important;">Rendah</td>
                <td style="text-align: center; padding: 3px 2px; border-bottom: 1.5px solid #000 !important; border-top: none !important; border-left: none !important; border-right: none !important;">Rendah</td>
            </tr>
        </tbody>
    </table>
</div>

### B. Sitasi Sumber Dokumen Lain
Setiap kali kamu mengutip dari file catatan lain (misalnya dari Google Keep, Notion, dll), ganti rujukan file tersebut dengan angka urut baru (misalnya `[3]`), lalu daftarkan detail file tersebut di bagian **REFERENCES** di paling bawah dokumen.

Jika catatanmu menyertakan diagram atau gambar, gunakan format gambar IEEE berikut (keterangan gambar diletakkan di **bawah** gambar, diawali dengan *Fig. X* dalam format miring):

<div style="text-align: center; margin: 8px 0;">
    <div style="width: 100%; height: 80px; background-color: #eee; border: 0.5px solid #ccc; text-align: center; line-height: 80px; font-size: 8pt; color: #555; font-style: italic;">[Area Gambar / Chart / Grafik]</div>
    <p style="font-size: 8pt; text-align: justify; text-indent: 0; margin-top: 4px; line-height: 1.1;"><i>Fig. 1.</i>  Skema umpan balik sistem Second Brain dalam menyaring informasi harian.</p>
</div>

## III. TULIS JUDUL BAB KETIGA DI SINI

Tulis pilar batiniah atau filosofi hidup kamu di sini secara komprehensif.

### A. Hubungan Batin dan Kedamaian
Tulis penjelasan detailnya di sini. Manfaatkan rasio kolom kiri dan kanan yang seimbang untuk menyajikan poin perbandingan yang jernih.

Jika ingin memasukkan rumus matematika, gunakan format penulisan rumus sejajar tengah dengan nomor persamaan rata kanan khas IEEE:

<table style="width: 100%; border: none; margin: 6px 0; border-collapse: collapse; font-family: 'Times New Roman', serif; font-size: 10pt;">
    <tr>
        <td style="text-align: center; width: 90%; border: none; padding: 0; font-style: italic;">E = mc<sup>2</sup></td>
        <td style="text-align: right; width: 10%; border: none; padding: 0;">(1)</td>
    </tr>
</table>

<h2 class="references-heading">Acknowledgment</h2>

Tulis ucapan terima kasih kepada pihak-pihak yang membantu penyusunan framework atau riset ini di sini. Bagian ini ditulis tanpa nomor Romawi di depannya (persis seperti standar bab Acknowledgment pada paper IEEE asli).

<h2 class="references-heading">References</h2>

<!-- DAFTAR PUSTAKA / REFERENCES LIST 
     Gunakan tag <p> manual untuk setiap daftar rujukan agar 
     efek "Hanging Indent" (baris kedua menjorok) dapat aktif.
-->
<div class="references-list">

[1] J. K. Author, "Name of Paper," *Abbrev. Title of Periodical*, vol. x, no. x, pp. xxx–xxx, Month, Year.

[2] A. B. Writer, "Title of Notes," *Journal of Second Brain*, vol. 1, no. 2, pp. 12-18, Jan. 2026.

[3] C. D. Researcher, "Sistem Otomatisasi Produktivitas," *Tech. Rep. 405*, Org. Name, 2026.

</div>

<div class="ieee-footer">
    1 <!-- Nomor Halaman -->
</div>

</div>
