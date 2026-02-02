# 📱 Ionic CRUD Mahasiswa - Local Storage

Aplikasi CRUD (Create, Read, Update, Delete) data mahasiswa berbasis Ionic Angular dengan penyimpanan data menggunakan Local Storage. Dibangun sebagai tugas praktikum mata kuliah Pemrograman Bergerak.

## 👨‍🎓 Identitas Pengembang

| Keterangan | Informasi |
|------------|-----------|
| **Nama**   | Muhammad Hidayat |
| **NIM**    | 220511088 |
| **Kelas**  | TI22D |
| **Mata Kuliah** | Pemrograman Bergerak |

## 🚀 Fitur Utama

- ✅ **Create**: Tambah data mahasiswa baru
- 📖 **Read**: Tampilkan semua data mahasiswa
- ✏️ **Update**: Edit data mahasiswa yang ada
- 🗑️ **Delete**: Hapus data mahasiswa
- 💾 **Local Storage**: Penyimpanan data lokal menggunakan Capacitor Preferences
- 📱 **Responsive Design**: Tampilan optimal di semua perangkat

## 🛠️ Teknologi

- **Ionic Framework 7**
- **Angular 17**
- **TypeScript**
- **Capacitor Preferences**
- **Reactive Forms**
- **Ionic Components**

## 📋 Prasyarat

- Node.js (v16 atau lebih baru)
- npm (v8 atau lebih baru)
- Ionic CLI

## ⚙️ Instalasi & Menjalankan

### 1. Clone Repository
```bash
git clone https://github.com/MuhHidayatt/ionic-save-data-local.git
cd ionic-save-data-local
```

### 2. Install Dependencies
```bash
npm install
```

### 3. Install Ionic CLI (jika belum terinstall)
```bash
npm install -g @ionic/cli
```

### 4. Jalankan Aplikasi
```bash
ionic serve
```

Aplikasi akan terbuka di browser pada alamat: `http://localhost:8100`

## 🎯 Cara Penggunaan

### Menambah Data Mahasiswa
1. Klik tombol **+** di pojok kanan bawah
2. Isi form dengan data mahasiswa:
   - Nama (minimal 5 karakter)
   - NIM (hanya angka)
   - Jurusan (pilih dari dropdown)
3. Klik **Simpan**

### Mengedit Data
1. Klik kartu mahasiswa yang ingin diedit
2. Data akan terisi otomatis di form
3. Ubah data yang diperlukan
4. Klik **Update**

### Menghapus Data
1. Klik ikon tong sampah pada kartu mahasiswa
2. Konfirmasi penghapusan di dialog yang muncul
3. Data akan terhapus dari penyimpanan

