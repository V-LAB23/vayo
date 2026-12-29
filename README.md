# VAYO • Generator SPPD 1.1

## Pemasangan

1. Ekstrak ZIP, unggah semua isinya ke root repositori GitHub. Pastikan index.html berada sejajar dengan folder lib.
2. Di Settings → Pages pilih Deploy from a branch, main, /(root), lalu Save.
3. Buka alamat Pages. Klik Impor VAYO-Privat.json lalu pilih paket privat dari perangkat. Impor paket menyimpan otomatis. Simpan file privat di luar repositori karena berisi master dan identitas pejabat. JSON ini tidak dienkripsi.
4. Buka Setelan untuk menambahkan database pegawai dari Excel atau rekening. Klik Simpan dan tunggu status Tersimpan. Perubahan tersimpan di IndexedDB browser ini. Profil browser lain, alamat situs berbeda atau penghapusan data situs memerlukan penyiapan kembali. Tidak ada sinkronisasi Drive. Gunakan Setelan → Sistem untuk mengekspor konfigurasi setelah revisi. Simpan juga PDF dan Excel terpisah.
5. Saat memperbarui kode, pertahankan alamat situs. Jangan impor ulang paket awal jika ingin mempertahankan perubahan. Jika ada backup JSON yang lebih baru, impor lewat Sistem setelah pemasangan master, lalu klik Simpan.

## Alur

1. Kosongan — pilih A4 atau F4, jumlah pelaksana dan jumlah salinan secara terpisah. Satu formulir menampung seorang pelaksana utama dan maksimal empat pengikut. Cetak kosongan untuk dicap.
2. Impor SPT — pilih PDF. Periksa nomor dan pelaksana hasil ekstraksi. Untuk scan, OCR membutuhkan akses internet untuk komponen bahasa dan mesin OCR. Jika gagal, gunakan input manual.
3. Lengkapi data — periksa kolom oranye, tujuan, tanggal, pengikut, perjalanan dan rekening. Gunakan Ringkasan atau lihat PDF di sebelah kanan.
4. Cetak isian — periksa tampilan lengkap dan peringatan teks bertumpuk atau terlalu panjang. Masukkan kembali kertas yang sudah dicap sesuai arah printer. Pilih Cetak → Isian saja. Mode Lengkap juga mencetak formulir. Unduh PDF tersedia untuk ketiga mode.

## Uji printer

Pakai landscape, ukuran aktual 100%, tanpa penyesuaian otomatis. Samakan ukuran kertas printer dengan dimensi aktual master yang ditunjukkan aplikasi. Uji satu lembar biasa sebelum menggunakan kertas bercap. Periksa offset melalui Setelan → Printer. Teks yang sudah tertanam di dalam PDF master tidak berubah ketika profil penandatangan diedit. Gunakan master yang sesuai bila pejabat berubah.

## NARA 1.0 dan VAYO 1.1

Gunakan dua repo terpisah bernama persis NARA dan VAYO pada akun GitHub Pages yang sama. Buka alamat dengan akhiran /NARA/ dan /VAYO/ di profil browser yang sama. Jika memakai server sendiri, tempatkan kedua folder sejajar pada origin yang sama. Membuka file secara langsung dari disk tidak mendukung integrasi.

Unggah SPT resmi sekali di aplikasi pertama. Koreksi, lalu klik ikon aplikasi tujuan untuk membuka tab baru. Jika sudah mencetak atau mengunduh, tombol SPT terakhir juga dapat memuat data itu di aplikasi tujuan. Untuk mengirim revisi lanjutan, klik kembali ikon tujuan setelah mengedit. Pada tab lama, gunakan Periksa pembaruan. Data tidak ditimpa secara langsung saat mengetik. Saat berpindah ke SPT lain, selesaikan pekerjaan sebelumnya.

Tombol pengingat berdenyut setelah permintaan cetak atau unduh dokumen berisi data. Di VAYO, menutup pratinjau cetak isian dengan × juga menyalakan pengingat. Batal dan formulir kosong tidak memicunya. Browser tidak memberi kepastian kertas telah tercetak. Klik ikon untuk meneruskan. Setelah keluaran keduanya dipicu untuk data yang sama, pengingat berhenti. VAYO menampung paling banyak lima pelaksana per formulir.

Struktur bersama arc.perdin.v1 di localStorage memuat satu rekaman versi 1. Data berisi no, issued, start, end, to, purpose, people. Metadata mencakup rev, time, from, done dan seen. Hanya token revisi masuk fragmen URL. PDF sumber, foto, narasi, rekening, pemetaan koordinat dan setelan tidak dikirim ke aplikasi lain.

Data termasuk NIP tersimpan lokal tanpa enkripsi dan dapat dibaca aplikasi lain di origin yang sama. Gunakan profil kerja tepercaya. Klik × di sebelah SPT terakhir untuk menghapus rekaman bersama setelah selesai. Reset sesi berbeda dari penghapusan rekaman bersama. Tidak ada sinkronisasi antarperangkat.
