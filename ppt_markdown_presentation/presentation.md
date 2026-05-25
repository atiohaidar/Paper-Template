---
marp: true
theme: gaia
paginate: true
header: "Pusat Teknologi & Inovasi 2026"
footer: "Presentasi Markdown Kece — Antigravity"
style: |
  @import "custom-style.css";
---

<!-- _class: cover -->
<!-- _paginate: false -->
<!-- _header: "" -->
<!-- _footer: "" -->

# MENULIS SLIDE DENGAN MD + CSS

### ⚡ Menggabungkan Kecepatan Markdown & Fleksibilitas CSS ⚡

Presenter: **Nama Anda di Sini**
*Project Paper Template Showcase*

---

## 📌 Mengapa Memisahkan File CSS?

Dengan memisahkan file Markdown (`.md`) dan stylesheet (`.css`), file presentasi Anda tetap sangat bersih dan mudah dikelola.

### 🌟 Manfaat Utama:
* **Konsistensi Tema**: Anda bisa menggunakan file `custom-style.css` yang sama untuk puluhan berkas presentasi Markdown berbeda.
* **Kolaborasi Bersih**: Tim Anda fokus menulis materi di file Markdown, sementara tim desainer fokus mempercantik CSS.
* **Masa Depan Terjamin**: Mudah diganti temanya di masa mendatang cukup dengan mengganti nama file CSS yang di-import.

---

<!-- _class: glass -->

## 💎 Layout 1: Tampilan Glassmorphism Card

Kita bisa membuat card semi-transparan yang memukau dengan memanfaatkan kelas `card` dan `card-container` yang sudah didefinisikan di file CSS.

<div class="card-container">
<div class="card">

#### 🐳 Docker Container
Teknologi virtualisasi tingkat OS yang ringan untuk mengemas aplikasi beserta dependensinya agar berjalan konsisten di mana saja.
</div>
<div class="card">

#### 🚀 Kubernetes
Platform orkestrasi container open-source untuk otomatisasi deployment, penskalaan, dan pengelolaan aplikasi dalam container.
</div>
</div>

*Catatan: Layout di atas menggunakan tag HTML `div` dengan `class="card-container"`.*

---

<!-- _class: split -->

## 📊 Layout 2: Split Grid (Kiri & Kanan)

Jika Anda ingin membandingkan dua buah ide, diagram, atau menyandingkan penjelasan dengan gambar secara seimbang.

<div class="columns">
<div>

### 🔴 Sebelum (PowerPoint)
* **Drag-and-drop manual** yang memakan waktu lama.
* Ukuran file raksasa (ber-megabyte).
* Versi file berantakan (`v1_final_revisi_FIX.pptx`).
* Susah digabungkan lewat Git.

</div>
<div>

### 🟢 Sesudah (Marp + CSS)
* **Fokus 100%** pada teks Markdown.
* Ukuran file sangat kecil (beberapa kilobyte saja).
* Pelacakan perubahan versi sangat rapi menggunakan Git.
* Tampilan dijamin **konsisten** di setiap layar komputer.

</div>
</div>

---

<!-- _class: accent -->
<!-- _paginate: false -->
<!-- _header: "" -->
<!-- _footer: "" -->

# 📢 "Desain hebat tidak lahir dari alat yang rumit, melainkan dari struktur yang rapi."

— Filosofi Desain As-Code

---

## ⚡ Eksekusi Kode Langsung

Tentu saja, *syntax highlighting* bawaan tema premium ini menggunakan font monospace **Fira Code** yang sangat mudah dibaca.

```python
import numpy as np

# Melakukan inisialisasi bobot jaringan saraf tiruan secara acak
def initialize_weights(input_size, output_size):
    return np.random.randn(input_size, output_size) * 0.01

weights = initialize_weights(4, 3)
print("Matriks Bobot:\n", weights)
```

---

<!-- _class: cover -->
<!-- _paginate: false -->
<!-- _header: "" -->
<!-- _footer: "" -->

# TERIMA KASIH! 🙌

### Selamat Berkreasi dengan Markdown & CSS

Ada pertanyaan? Yuk kita diskusikan!

[Kembali ke File CSS](file:///d:/Project/Paper%20Template/ppt_markdown_presentation/custom-style.css) | [Lihat Marp Demo Utama](file:///d:/Project/Paper%20Template/marp_demo.md)
