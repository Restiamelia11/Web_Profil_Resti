# Rekapitulasi Proyek Ujian Akhir Semester Semantik Web

## Informasi Mahasiswa
- **Nama:** Resti Amelia
- **NIM:** F1G123058
- **Program Studi:** Ilmu Komputer
- **Universitas:** Universitas Halu Oleo

---

## File yang Telah Dibuat
1. **`index.html`**
   File HTML utama yang memuat kerangka website, konten data diri, serta *script* JSON-LD Schema.org di bagian `<head>`.
2. **`style.css`**
   File CSS untuk mengatur tampilan visual menggunakan prinsip UI/UX modern (Desain responsif, *Dark Mode*, *Glassmorphism*, warna gradien).
3. **`script.js`**
   File JavaScript untuk mengatur interaktivitas website (animasi memunculkan elemen saat di-*scroll*, dan menu *navbar* interaktif untuk *mobile*).

---

## Pemenuhan Kriteria Rubrik (Target: Sangat Bagus)

### 1. Tampilan & Kualitas Website (A1)
- Desain telah dibuat sangat rapi dan sepenuhnya responsif (tampil dengan baik di *desktop* dan *mobile*).
- Menggunakan tipografi keluarga *Outfit* dari Google Fonts agar bersih dan konsisten.
- Terdapat interaksi modern (*reveal on scroll*, *hover effects*) agar website terasa hidup (dinamis).
- *Source code* HTML, CSS, dan JS disusun dengan rapi dan terstruktur.

### 2. Kelengkapan Informasi Profil (A2)
Seluruh **4 elemen wajib** sudah terakomodasi dalam halaman website secara lengkap:
- **Identitas Diri:** Ditampilkan mencolok pada bagian *Hero section* paling atas.
- **Riwayat Pendidikan:** Dirangkum elegan dalam bentuk *timeline* vertikal yang memuat riwayat dari SDN 2 Onembute, MTs Mujahidin Trimuliya, SMA N 1 Kolaka Timur, hingga Universitas Halu Oleo.
- **Daftar Skill/Minat:** Divisualisasikan dengan *grid card* interaktif untuk minat olahraga (Bola Voli, Bulutangkis, Renang, Tenis Meja).
- **Keterlibatan Organisasi:** Terdapat penjabaran pengalaman menjabat sebagai Sekretaris Umum di Himpunan Mahasiswa Program Studi Ilmu Komputer (HMPS).

### 3. Implementasi Schema.org (A3)
Telah disisipkan *script* data terstruktur dengan format **JSON-LD** pada file `index.html`.
- **Skema Wajib:** Menggunakan tipe objek `Person` untuk individu dan `CollegeOrUniversity` untuk perguruan tinggi.
- **Nilai plus (Kriteria Sangat Baik):** Menambahkan minimal 2 *schema* opsional. Dalam hal ini, kita menggunakan tipe `EducationalOrganization` (untuk data sekolah SD, SMP, SMA) dan tipe `Organization` (untuk mendefinisikan himpunan mahasiswa).

### 4. Relasi Semantik Data (A4) - Penjelasan Makalah
Sesuai dengan kriteria Sangat Bagus (Nilai A) dari rubrik Anda, struktur datanya disusun agar sangat kaya. Ini adalah "contekan" relasi SPO (*Subject - Predicate - Object*) yang nantinya **wajib Anda tulis dan jelaskan di dalam makalah Anda**:

1. **Relasi Pendidikan (Kampus & Sekolah)**
   - **Subject:** `Person` (Resti Amelia)
   - **Predicate:** `alumniOf` (Menerangkan bahwa subjek adalah alumni dari atau pernah bersekolah di institusi berikut)
   - **Object:** `CollegeOrUniversity` (Universitas Halu Oleo) & `EducationalOrganization` (SMA N 1 Kolaka Timur, MTs Mujahidin Trimuliya, SDN 2 Onembute)
2. **Relasi Keanggotaan / Organisasi**
   - **Subject:** `Person` (Resti Amelia)
   - **Predicate:** `memberOf` (Menerangkan bahwa subjek merupakan anggota aktif dari sebuah grup/organisasi)
   - **Object:** `Organization` (Himpunan Mahasiswa Program Studi Ilmu Komputer)
3. **Relasi Keahlian/Minat Olahraga**
   - **Subject:** `Person` (Resti Amelia)
   - **Predicate:** `knowsAbout` (Menerangkan bahwa subjek memiliki pengetahuan, kemampuan, atau menguasai bidang tertentu)
   - **Object:** Bola Voli, Bulutangkis, Renang, Tenis Meja

---

## Panduan Validasi JSON-LD (Wajib untuk Makalah)
Sesuai aturan rubrik, kode JSON-LD tersebut harus divalidasi dan *screenshot* hasil validasinya wajib dilampirkan di makalah. 

**Berikut adalah cara mudah untuk melakukan validasi:**
1. Buka situs **Google Rich Results Test** (https://search.google.com/test/rich-results) atau **Schema.org Validator** (https://validator.schema.org/). Sangat disarankan menggunakan *Google Rich Results Test*.
2. Pada halaman tersebut, perhatikan opsi jenis inputan, pilih tab **"Code"**.
3. *Copy* (salin) seluruh baris kode yang ada di dalam *file* `index.html` Anda.
4. *Paste* (tempel) kode tersebut ke dalam kotak teks yang disediakan di situs validasi.
5. Klik tombol **"Test Code"** (atau "Run Test").
6. Tunggu proses analisis selesai. Nanti akan muncul status di sebelah kanan layar (biasanya dengan tanda centang hijau) yang menandakan bahwa struktur data JSON-LD Anda berhasil dibaca dan valid.
7. **Silakan *Screenshot* seluruh halaman hasil validasi tersebut, dan masukkan gambarnya ke dalam makalah Anda sebagai bukti.**

---

## Langkah Selanjutnya (To-Do List Mahasiswa)
Untuk menyelesaikan ujian akhir secara keseluruhan, berikut langkah yang harus Anda selesaikan secara mandiri:

- [ ] Memasukkan foto asli ke dalam file `index.html`.
- [ ] Melakukan *hosting* (meng-online-kan) folder website ini ke platform gratis seperti GitHub Pages atau Netlify.
- [ ] Melakukan validasi kode JSON-LD sesuai panduan di atas dan menyimpan *screenshot*-nya.
- [ ] Menyusun **Makalah** mengikuti format jurnal **ATIK** yang mencakup penjelasan poin-poin SPO di atas dan melampirkan *screenshot* (website & hasil validasi).
- [ ] Memastikan *link* video presentasi tercantum pada halaman pertama makalah.
- [ ] Membuat dan mengunggah **Video Presentasi (8-15 menit)** ke YouTube yang memuat pengenalan, demo kode Schema JSON-LD, penjelasan SPO, serta manfaat keterbacaan mesin.

---
*Dokumen ini digenerate secara otomatis sebagai rangkuman pengerjaan proyek mata kuliah Semantik Web.*
