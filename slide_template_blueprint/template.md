<link rel="stylesheet" href="./style.css">

<!-- 
================================================================
SLIDE 1: COVER SLIDE / HALAMAN JUDUL
================================================================
-->
<div class="slide cover">
<!-- Top Minimalist Brand Indicator -->
<div class="header-nav" style="border: none;">
<div class="logo">
<svg class="logo-icon" viewBox="0 0 24 24" width="26" height="26" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round">
<path d="M12 22V12" />
<path d="M12 12C12 12 7.5 9 7.5 5S12 2 12 2S12 2 12 5s4.5 4 4.5 7" />
<path d="M12 15C12 15 17 14 19 11S20 7 20 7S20 7 17 8s-5 4-5 7" />
</svg>
<span>EduGreen Presentation</span>
</div>
<div class="slide-date" style="font-family: var(--font-accent); font-size: 10pt; font-weight: 600; opacity: 0.6;">Mei 2026</div>
</div>

<!-- Centered Presentation Title & Presenter Info -->
<div class="hero-container" style="grid-template-columns: 1fr; text-align: center; height: 100%; margin-top: 20px;">
<div class="hero-left" style="align-items: center; text-align: center;">
<h1 class="hero-title" style="font-size: 32pt; margin-bottom: 8px;">Tumbuh Bersama<br><span class="highlight">Pengetahuan Alam.</span></h1>
<p class="hero-desc" style="max-width: 75%; font-size: 12pt; margin-bottom: 22px;">Panduan Konservasi Lingkungan, Edukasi Ekologi, dan Teknologi Monitoring Hijau</p>

<!-- Presenter Meta Box -->
<div style="background: rgba(255, 255, 255, 0.5); border: 1px solid var(--card-border); border-radius: 20px; padding: 12px 35px; box-shadow: 0 8px 25px rgba(35, 58, 37, 0.02); display: inline-block; text-align: center; backdrop-filter: blur(10px);">
<strong style="color: var(--text-primary); font-size: 11.5pt; font-family: var(--font-accent); display: block; margin-bottom: 2px;">Nama Lengkap Anda, M.Sc.</strong>
<span style="color: var(--text-secondary); font-size: 9.5pt; display: block; opacity: 0.9;">Departemen Ekologi & Konservasi Hayati • Universitas Indonesia</span>
<em style="color: var(--accent-green); font-size: 8.5pt; font-style: normal; font-weight: 600; display: block; margin-top: 2px;">Email: alamat.emailmu@domain.com</em>
</div>
</div>
</div>
</div>

<!-- 
================================================================
SLIDE 2: AGENDA / TABLE OF CONTENTS (Daftar Topik)
================================================================
-->
<div class="slide">
<div class="slide-header"><span>Daftar Isi</span><span>Slide 02</span></div>

<h2 class="title">📋 Agenda Pembahasan</h2>

Berikut adalah alur pembahasan materi yang akan kita pelajari hari ini:

<div class="card-container">
  <div class="card">
    <h4>01. Fondasi Ekologi</h4>
    <p>Pengenalan ekosistem hutan dan interaksi spesies endemik.</p>
  </div>
  <div class="card">
    <h4>02. Masalah Iklim</h4>
    <p>Analisis kerusakan lingkungan akibat cara-cara konvensional lama.</p>
  </div>
  <div class="card">
    <h4>03. Solusi & Teknologi</h4>
    <p>Pilar konservasi hijau berbasis pemantauan digital IoT.</p>
  </div>
  <div class="card">
    <h4>04. Analisis & Tahapan</h4>
    <p>Perbandingan reboisasi dan langkah implementasi taktis lapangan.</p>
  </div>
</div>

<div class="slide-footer"><span>Slide Template Blueprint</span><span>Hal. 2</span></div>
</div>

<!-- 
================================================================
SLIDE 3: SECTION DIVIDER / TRANSITION (Bab Baru)
================================================================
-->
<div class="slide accent">
  <p style="text-transform: uppercase; font-family: var(--font-accent); letter-spacing: 0.2em; font-size: 10pt; opacity: 0.7; margin-bottom: 10px;">Bagian Pertama</p>
  <h1>🍃 "Pergilah jauh ke dalam alam, dan kemudian Anda akan memahami segalanya dengan lebih baik."</h1>
  <p style="margin-top: 10px;">— Albert Einstein</p>
</div>

<!-- 
================================================================
SLIDE 4: STANDARD BULLET POINTS (Penyajian Informasi)
================================================================
-->
<div class="slide">
<div class="slide-header"><span>Topik Utama</span><span>Slide 04</span></div>

<h2 class="title">💡 Mengapa Slide MD + HTML?</h2>

Menyusun presentasi kini jauh lebih efisien menggunakan teks Markdown terstruktur dengan visualisasi HTML5 modern:

*   **100% Portabel**: Presentasi disimpan sebagai file teks biasa `.md` yang bisa dibuka dan diedit di mana saja.
*   **Bebas Tool Rumit**: Cukup buka VS Code Markdown Preview (`Ctrl + Shift + V`). Tidak perlu menginstal PowerPoint atau Keynote.
*   **Aksen Responsif**: CSS otomatis menangani penempatan teks, warna cerah, dan keselarasan layar.
*   **Fokus Konten**: Menghilangkan hambatan proses desain layout manual, biarkan tulisan Anda memimpin.

<div class="slide-footer"><span>Slide Template Blueprint</span><span>Hal. 4</span></div>
</div>

<!-- 
================================================================
SLIDE 5: SPLIT COLUMN LAYOUT (Komparasi Masalah vs Solusi)
================================================================
-->
<div class="slide">
<div class="slide-header"><span>Struktur Layout</span><span>Slide 05</span></div>

<h2 class="title">📊 Penataan Kolom Berdampingan</h2>

<div class="columns">
<div>

### ⚠️ Tantangan Cara Lama
* **Proses Lambat**: Menghabiskan waktu merapikan kotak teks secara manual di PowerPoint.
* **Ukuran Bengkak**: File `.pptx` membengkak karena aset visual terpendam di dalamnya.
* **Susah Git**: Sulit digabungkan dengan Git untuk kolaborasi tim developer.

</div>
<div>

### 🌿 Solusi EduGreen
* **Pemisahan Kolom**: Cukup pisahkan dengan kolom menggunakan tag HTML `<div>` sederhana.
* **Ukuran Ringan**: Ukuran file sangat kecil (beberapa Kilobyte saja).
* **Pelacakan Git**: Versi perubahan tercatat rapi, memudahkan kolaborasi multi-author.

</div>
</div>

<div class="slide-footer"><span>Slide Template Blueprint</span><span>Hal. 5</span></div>
</div>

<!-- 
================================================================
SLIDE 6: MULTI-CARD GRID (Pilar Fitur Utama / Struktur Tiga Pilar)
================================================================
-->
<div class="slide">
<div class="slide-header"><span>Strategi Utama</span><span>Slide 06</span></div>

<h2 class="title">🌿 Tiga Pilar Konservasi Hijau</h2>

Model pilar taktis untuk membangun masa depan ekosistem yang seimbang dan berkelanjutan:

<div class="three-cols-grid">
  <div class="card" style="display: flex; flex-direction: column; justify-content: space-between; height: 100%;">
    <div>
      <h4>🌱 1. Edukasi</h4>
      <p>Menyebarluaskan literasi ekologi kepada generasi muda secara digital.</p>
    </div>
    <a href="#" style="font-size: 8.5pt; margin-top: 8px; border: none; font-weight: 700; color: var(--accent-green) !important; display: inline-block;">Modul Kelas ➜</a>
  </div>
  <div class="card" style="display: flex; flex-direction: column; justify-content: space-between; height: 100%;">
    <div>
      <h4>🌳 2. Restorasi</h4>
      <p>Penanaman pohon kembali pada wilayah hutan gundul & kritis.</p>
    </div>
    <a href="#" style="font-size: 8.5pt; margin-top: 8px; border: none; font-weight: 700; color: var(--accent-green) !important; display: inline-block;">Peta Reboisasi ➜</a>
  </div>
  <div class="card" style="display: flex; flex-direction: column; justify-content: space-between; height: 100%;">
    <div>
      <h4>🌍 3. Sinergi</h4>
      <p>Kolaborasi dengan komunitas lokal dan regulasi kebijakan hijau.</p>
    </div>
    <a href="#" style="font-size: 8.5pt; margin-top: 8px; border: none; font-weight: 700; color: var(--accent-green) !important; display: inline-block;">Program Mitra ➜</a>
  </div>
</div>

<div class="slide-footer"><span>Slide Template Blueprint</span><span>Hal. 6</span></div>
</div>

<!-- 
================================================================
SLIDE 7: KEY STATISTICS / ANGKA BESAR (Dampak Metrik Visual)
================================================================
-->
<div class="slide">
<div class="slide-header"><span>Laporan Data</span><span>Slide 07</span></div>

<h2 class="title">📈 Metrik & Dampak Ekologis</h2>

Pencapaian riil kampanye pelestarian alam EduGreen selama periode berjalan:

<div class="stats-container">
  <div class="stat-card">
    <div class="stat-number">98%</div>
    <div class="stat-label">Tingkat Kelangsungan</div>
    <div class="stat-desc">Bibit pohon tumbuh optimal berkat pemantauan IoT berkala.</div>
  </div>
  <div class="stat-card">
    <div class="stat-number">15K+</div>
    <div class="stat-label">Pohon Tertanam</div>
    <div class="stat-desc">Tersebar di 12 wilayah konservasi kritis nasional.</div>
  </div>
  <div class="stat-card">
    <div class="stat-number">2.4x</div>
    <div class="stat-label">Kenaikan Keterlibatan</div>
    <div class="stat-desc">Partisipasi relawan aktif naik signifikan dibanding tahun lalu.</div>
  </div>
</div>

<div style="font-size: 8.5pt; opacity: 0.7; text-align: center; margin-top: 15px; font-family: var(--font-accent);">
  📊 Dataset real-time dan log sensor wilayah dapat diakses terbuka di: <a href="#">edugreen.org/dashboard</a>
</div>

<div class="slide-footer"><span>Slide Template Blueprint</span><span>Hal. 7</span></div>
</div>

<!-- 
================================================================
SLIDE 8: SPLIT IMAGE/GRAPHIC & TEXT SHOWCASE
================================================================
-->
<div class="slide">
<div class="slide-header"><span>Elemen Visual</span><span>Slide 08</span></div>

<h2 class="title">🎨 Visualisasi Aset & Ilustrasi</h2>

<div class="columns">
<div>
  
  ### Representasi Grafis
  * **Desain Minimalis**: Menggunakan sudut bulat modern (`32px`) dan warna terkurasi.
  * **Ikonografi Terarah**: Simbolisme dedaunan menandakan komitmen keanekaragaman hayati.
  * **Rotasi Dinamis**: Efek `transform` memberikan dimensi visual yang dinamis.
  
</div>
<div style="display: flex; align-items: center; justify-content: center;">
  
  <!-- Aset Ornamen Grafis Representatif Tilted Card -->
  <div style="background: #d1e4bd; border: 1px solid rgba(255,255,255,0.4); border-radius: 24px; padding: 20px; width: 180px; height: 120px; transform: rotate(-3deg); box-shadow: 0 10px 25px rgba(35,58,37,0.08); display: flex; flex-direction: column; justify-content: center; align-items: center; text-align: center;">
    <svg viewBox="0 0 24 24" style="width: 45px; height: 45px; fill: #4a752c; margin-bottom: 6px;">
      <path d="M17,8C8,10 5.9,16.17 3.82,21.34L5.71,22L6.66,19.7C8.38,19.9 10.21,19.66 12,18.88C18,16.2 21,10 21,10C21,10 15,10 12,12.75C9.75,14.81 8.8,17.27 8.8,17.27C8.8,17.27 10.5,14.3 14.5,12.5C18.5,10.7 20,8 20,8C20,8 19,8 17,8Z" />
    </svg>
    <strong style="font-size: 10pt; color: #233a25; font-family: var(--font-accent);">ECOSYSTEM</strong>
  </div>
  
</div>
</div>

<div class="slide-footer"><span>Slide Template Blueprint</span><span>Hal. 8</span></div>
</div>

<!-- 
================================================================
SLIDE 9: TECHNICAL & CODE EMBED
================================================================
-->
<div class="slide">
<div class="slide-header"><span>Presentasi Teknis</span><span>Slide 09</span></div>

<h2 class="title">💻 Integrasi Cuplikan Kode</h2>

Sangat bersahabat untuk menyajikan parameter teknis atau kode pemrograman sistem pemantau kelembapan tanah:

```python
# Algoritma pembacaan sensor kelembapan tanah
def read_soil_moisture(pin):
    raw_value = analog_read(pin)
    moisture_percentage = map(raw_value, 1023, 0, 0, 100)
    if moisture_percentage < 30:
        trigger_irrigation_solenoid(state=True)
    return moisture_percentage
```

<div style="font-size: 8.5pt; opacity: 0.7; margin-top: 6px; font-family: var(--font-accent);">
  💾 Repositori Kode Sumber Sensor: <a href="#">github.com/edugreen/soil-monitoring-core</a>
</div>

<div class="slide-footer"><span>Slide Template Blueprint</span><span>Hal. 9</span></div>
</div>

<!-- 
================================================================
SLIDE 10: COMPARISON TABLE / MATRIX DATA
================================================================
-->
<div class="slide">
<div class="slide-header"><span>Analisis Data</span><span>Slide 10</span></div>

<h2 class="title">📊 Matriks Metode & Perbandingan</h2>

Perbandingan beberapa pendekatan dalam penanaman hutan kembali secara presisi:

| Metode Reboisasi | Efisiensi Biaya | Tingkat Keberhasilan | Durasi Dampak |
| :--- | :---: | :---: | :---: |
| Konvensional Manual | Rendah | 65.4% | Lambat (5-7 tahun) |
| Penyebaran Benih Udara | **Tinggi** | 42.1% | Sedang (3-5 tahun) |
| **Sistem Terpadu EduGreen** | **Sangat Tinggi** | **96.8%** | **Sangat Cepat (1-2 tahun)** |

$$\text{Indeks Keberhasilan} = \frac{\sum(\text{Bibit Tumbuh})}{\text{Total Tanam}} \times 100\%$$

<div style="font-size: 8.5pt; opacity: 0.7; margin-top: 8px; font-family: var(--font-accent); text-align: center;">
  📚 Formula & Metode Reboisasi Terintegrasi dirujuk dari: <em>"Green Restorations" (IEEE Ecology Journal, 2025)</em>
</div>

<div class="slide-footer"><span>Slide Template Blueprint</span><span>Hal. 10</span></div>
</div>

<!-- 
================================================================
SLIDE 11: TIMELINE / CHRONOLOGICAL PROCESS (Alur Langkah-Langkah)
================================================================
-->
<div class="slide">
<div class="slide-header"><span>Tahapan Program</span><span>Slide 11</span></div>

<h2 class="title">⏳ Alur Implementasi Program</h2>

Fase kronologis penyebaran program restorasi dari tahap riset hingga pemeliharaan mandiri:

<div class="timeline-container">
  <div class="step-card">
    <div class="step-badge">1</div>
    <h4>Fase Riset</h4>
    <p>Pemetaan kondisi tanah dan seleksi spesies pohon endemik lokal.</p>
  </div>
  <div class="step-card">
    <div class="step-badge">2</div>
    <h4>Fase Tanam</h4>
    <p>Pemberdayaan masyarakat untuk menanam bibit secara massal.</p>
  </div>
  <div class="step-card">
    <div class="step-badge">3</div>
    <h4>Fase Mandiri</h4>
    <p>Pemantauan IoT diserahkan penuh kepada kader tani lingkungan.</p>
  </div>
</div>

<div class="slide-footer"><span>Slide Template Blueprint</span><span>Hal. 11</span></div>
</div>

<!-- 
================================================================
SLIDE 12: CLOSING SLIDE / TERIMA KASIH
================================================================
-->
<div class="slide cover">
  <!-- Top Navigation bar -->
  <div class="header-nav">
    <div class="logo">
      <svg class="logo-icon" viewBox="0 0 24 24" width="28" height="28" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round">
        <path d="M12 22V12" />
        <path d="M12 12C12 12 7.5 9 7.5 5S12 2 12 2S12 2 12 5s4.5 4 4.5 7" />
        <path d="M12 15C12 15 17 14 19 11S20 7 20 7S20 7 17 8s-5 4-5 7" />
      </svg>
      <span>EduGreen</span>
    </div>
  </div>

  <!-- Hero Content and Showcase -->
  <div class="hero-container" style="grid-template-columns: 1fr; text-align: center;">
    <div class="hero-left" style="align-items: center; text-align: center;">
      <h1 class="hero-title">Terima Kasih! <span class="highlight">🙌</span></h1>
      <p class="hero-desc" style="max-width: 80%; margin-bottom: 22px;">Mari bersama menjaga kelestarian bumi dan mengembangkan pengetahuan tanpa batas.</p>
      <div class="btn-group">
        <a href="#" class="btn btn-primary">📖 Unduh Buku Panduan</a>
        <a href="file:///d:/Project/Paper%20Template/IEEE_Template_Blueprint.md" class="btn btn-secondary">💬 Ajukan Kolaborasi</a>
      </div>
    </div>
  </div>
</div>
