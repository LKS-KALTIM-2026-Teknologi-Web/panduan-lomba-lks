# Panduan Push Project ke Organization GitHub

Dokumen ini berisi panduan langkah demi langkah untuk membuat repositori baru, melakukan commit, dan melakukan push project ke dalam Organization GitHub [LKS-KALTIM-2026-Teknologi-Web](https://github.com/LKS-KALTIM-2026-Teknologi-Web).

## 📌 Aturan Penting Struktur & Penamaan Repositori

### 1. Aturan Format Nama Repositori
Nama repositori **wajib** menggunakan format berikut:
```text
nama-peserta-nama-sekolah
```

Ketentuan Tambahan:

- Menggunakan huruf kecil semua (lowercase).

- Tidak boleh menggunakan spasi atau atribut simbol lain, kecuali garis bawah (_) atau tanda hubung (-). Contoh yang Benar: budi-smkn-1-samarinda
- Jika nama perserta terdapat 3 kata maka cukup menggunakan nama panggilan Contoh : Muhammad Ramzi Ramadhan menjadi *ramzi-smkn-1-samarinda*

###2. Aturan Struktur Folder Project
Jika Anda memiliki 2 project aplikasi yang berbeda, Anda hanya boleh membuat 1 repositori. Masukkan kedua project tersebut ke dalam sub-folder di dalam repositori yang sama.

Contoh Struktur Direktori:

````
ramzi-smkn-1-samarinda/         <-- (Nama repositori Anda)
├── biodata.md                  <-- (File ini, berisi biodata Anda)
├── project-aplikasi-1/         <-- (Sub-folder Aplikasi Pertama)
│   ├── src/
│   └── package.json
└── project-aplikasi-2/         <-- (Sub-folder Aplikasi Kedua)
    ├── src/
    └── package.json
````

### 3. Biodata Peserta

Pada bagian struktur ini terdapat 1 file yang masukkan ke dalam repository di luar folder project dengan nama file biodata.md yang wajib untuk di buat dan diisi dengan biodata peserta:


1. **Nama Lengkap:** [Isi Nama Lengkap Anda di Sini]
2. **Nama Sekolah:** [Isi Nama Sekolah Anda di Sini]
3. **Kota Asal:** [Isi Kota/Kabupaten Asal Anda di Sini]
4. **Alamat Sekolah:** [Isi Alamat Lengkap Sekolah di Sini]
5. **Email:** [Isi Alamat Email Aktif Anda di Sini]

---

## 🚀 Langkah-Langkah Mengunggah Project
### Langkah 1: Buat Repositori Baru di GitHub Organization
1. Buka halaman Organization: **LKS-KALTIM-2026-Teknologi-Web**. 
2. Klik tombol **"New Repository"**. 
3. Isi Repository name dengan format: nama-peserta-nama-sekolah (pastikan huruf kecil semua tanpa simbol terlarang). 
4. Atur visibilitas menjadi Public (atau sesuai instruksi panitia). 
5. Jangan centang "Add a README file" karena Anda akan menggunakan file README.md ini dari komputer lokal. 
6. Klik Create repository.

### Langkah 2: Inisialisasi Git di Komputer Lokal
Buka terminal, command prompt, atau Git Bash, lalu masuk ke folder utama tempat Anda menyimpan file biodata.md dan kedua sub-folder project tersebut.

```bash
### Masuk ke folder utama yang menampung project-project Anda
cd /path/to/folder-utama-anda

# Inisialisasi git di folder utama tersebut
git init

# Tambahkan semua file dan folder ke staging area
git add .

# Lakukan commit pertama
git commit -m "Initial commit: menambahkan biodata dan project aplikasi"

```
###Langkah 3: Hubungkan ke GitHub & Push Code
Salin URL repositori yang baru saja Anda buat di GitHub, lalu jalankan perintah berikut di terminal:

```bash
# Mengubah branch utama menjadi 'main'
git branch -M main

# Menghubungkan repositori lokal dengan repositori di GitHub Organization
# (Ganti 'nama_peserta_nama_sekolah' sesuai dengan nama repo yang Anda buat)
git remote add origin [https://github.com/LKS-KALTIM-2026-Teknologi-Web/nama_peserta_nama_sekolah.git](https://github.com/LKS-KALTIM-2026-Teknologi-Web/nama_peserta_nama_sekolah.git)

# Melakukan push (unggah) file ke GitHub
git push -u origin main

```

### Prosedur Lainnya

Jika ingin langsung melakukan remote dan push dengan menggunakan IDE atau Code Editor seperti Visual Studio Code, Anda dapat menggunakan fitur Git bawaan dari IDE tersebut. Pastikan Anda sudah login ke akun GitHub Anda melalui IDE.

## 🔄 Melakukan Perubahan (Update Code)
Jika Anda melakukan perubahan pada code, gunakan perintah standar berikut untuk memperbaruinya di GitHub:

```bash
# Cek file apa saja yang berubah
git status

# Tambahkan semua perubahan
git add .

# Commit perubahan dengan pesan yang jelas
git commit -m "Update: menyesuaikan konfigurasi pada project 1"

# Push perubahan ke GitHub
git push origin main

```
