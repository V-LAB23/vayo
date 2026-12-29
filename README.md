# VAYO • Generator SPPD 1.0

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
