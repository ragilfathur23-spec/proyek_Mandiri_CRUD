# Catat dan Simpan Kontak Teman

Mockup aplikasi web desktop untuk mencatat kontak teman (nama, e-mail, nomor ponsel) dengan fitur tambah, ubah, hapus, dan cari. Dibuat di Figma sebagai portofolio desain UI/UX bereferensi dari mata kuliah Interaksi Manusia dan Komputer (IMK).

![Tampilan utama](assets/01-tabel-utama.jpg)

| | |
|---|---|
| **Jenis karya** | Mockup statis, 6 frame desktop |
| **Alat** | Figma |
| **Fokus** | Pewarnaan, urutan penting pada tampilan, dan dialog konfirmasi |
| **Acuan** | Rangkuman materi IMK: Desain UI/UX Berorientasi Visual |
| **File Figma** | [https://www.figma.com/design/ed120ffJ28KQdLaDtOiq11/ProyekMandiri_CRUD?node-id=0-1&t=3zVa4eaXLWXEuYBb-1] |

## Alur Pengguna

| Menambah kontak | Mengubah kontak | Menghapus kontak |
|---|---|---|
| ![Form tambah](assets/02-form-tambah.jpg) | ![Form edit](assets/04-form-edit.jpg) | ![Konfirmasi hapus](assets/06-konfirmasi-hapus.jpg) |
| **Form tambah** | **Form edit** | **Konfirmasi hapus** |
| ![Konfirmasi tambah](assets/03-konfirmasi-tambah.jpg) | ![Konfirmasi simpan](assets/05-konfirmasi-simpan.jpg) | |
| **Konfirmasi tambah** | **Konfirmasi simpan** | |

Semua alur berawal dari halaman utama yang berisi tabel kontak, kolom pencarian, dan tombol **+ Tambah**.

- **Menambah:** tekan **+ Tambah**, isi form, tekan **Tambah**, lalu jawab pertanyaan "Tambahkan Teman?".
- **Mengubah:** tekan **Edit** pada baris kontak, ubah data di form, tekan **Simpan**, lalu jawab pertanyaan "Simpan Perubahan?".
- **Menghapus:** tekan **Hapus** pada baris kontak, lalu jawab peringatan "Konfirmasi Hapus!".
- **Mencari:** ketik nama, e-mail, atau nomor ponsel di kolom **Cari**.

## Prinsip yang Diterapkan

- **Urutan penting jelas.** Judul dan header tabel dibuat tebal, isi tabel dibuat biasa, sehingga mata tahu apa yang dibaca lebih dulu.
- **Teks mudah dibaca.** Teks putih di latar gelap dan teks hitam di latar putih.
- **Kolom isian tampak bisa diisi.** Contoh isian berwarna abu dan miring, sehingga mudah dibedakan dari isian asli.
- **Tombol tambah mudah ditemukan.** Berlabel "+ Tambah" dan berwarna biru.
- **Penghapusan dilindungi.** Ada peringatan dengan ikon dan penjelasan akibat sebelum data dihapus.
- **Data kosong terlihat jelas.** Tulisan "Belum terisi" berwarna abu dan miring.
- **Tampilan konsisten.** Letak tombol, label form, dan jarak tepi tabel sama di semua frame.

## Rencana Iterasi Berikutnya

1. **Arti warna tombol dirapikan.** Merah hanya untuk hal berbahaya, Batal dan Kembali dibuat netral, dan tombol konfirmasi hapus berlabel "Hapus", bukan "Ya".
2. **Tata letak dibersihkan.** Tombol "+ Tambah" tidak lagi menutupi tabel, dan kolom Hapus dibuat tidak terlalu mencolok.
3. **Dialog diseragamkan.** Satu gaya kotak dan latar untuk semua dialog, dengan isi yang lebih jelas, termasuk nama kontak yang akan dihapus.
4. **Tampilan kondisi tertentu ditambahkan.** Saat kursor di atas tombol, saat kolom dipilih, saat isian salah, saat tombol belum bisa ditekan, serta saat pencarian atau tabel kosong.
5. **Tahap prototype.** Respons instan setelah aksi, penggunaan keyboard, tampilan di ukuran layar lain, dan uji coba ke pengguna.

## Catatan

Evaluasi desain pada proyek ini dilakukan dengan bantuan AI (Claude), berdasarkan materi IMK di atas.

## Referensi

- Rangkuman materi IMK: Desain UI/UX Berorientasi Visual