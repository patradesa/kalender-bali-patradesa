# Panduan Kalender Bali Patra Desa

## 1. Mulai cepat
1. Buka tab **Lainnya → Data & sinkron**, isi **Nama perangkat** (mis. *HP Gus*).
2. Buka tab **Keluarga → Tambah acara**, catat otonan setiap anggota keluarga (cukup tanggal lahir).
3. Catat odalan merajan, pura desa, dan pura lain yang Anda ikuti.
4. Buka tab **Persiapan**, tekan **+** pada hari raya terdekat untuk membuat daftar tugas dan anggaran.
5. Buka **Lainnya → Pengingat di HP → Ekspor .ics** agar pengingat masuk ke kalender HP.
6. Lakukan **Unduh backup** atau **Bagikan data** secara rutin, minimal sebulan sekali.

## 2. Instal sebagai aplikasi (PWA)
- **Syarat:** aplikasi harus dibuka dari alamat **https**. File HTML yang dibuka langsung dari HP tetap bisa dipakai offline, tetapi tidak bisa diinstal.
- **Hosting gratis:** Cloudflare Pages → *Create* → *Upload assets* → seret seluruh isi folder paket → *Deploy*. Alternatif: Netlify Drop atau GitHub Pages.
- **Android (Chrome):** buka alamat https → menu **⋮ → Instal aplikasi**, atau tombol **Instal** di tab Lainnya.
- **iPhone (Safari):** buka alamat https → tombol **Bagikan** → **Tambahkan ke Layar Utama**.
- **Memperbarui aplikasi:** unggah ulang file baru ke hosting, lalu tutup dan buka aplikasi dua kali. Pengembang wajib menaikkan nama cache di `sw.js` (mis. `kalbali-v5`).

## 3. Membaca kalender
- **Baris minggu** selalu mulai hari Minggu (Redite). Label **WUKU** di atas baris menunjukkan wuku minggu itu.
- **Angka besar** = tanggal Masehi. **Teks kecil** = pancawara (Umanis, Paing, Pon, Wage, Kliwon).
- **Bulatan kuning** di pojok = Purnama. **Bulatan hitam** = Tilem.
- **Titik di bawah tanggal:** koral = hari raya, kuning = rerainan, hijau sage = rutin (Kajeng Kliwon, Anggara Kasih, Buda Kliwon/Cemeng), teal = acara keluarga.
- **Latar koral muda** = hari ini. **Latar teal** = tanggal yang sedang dipilih.
- **Ketuk tanggal** untuk melihat detail: sapta–panca–wuku, penanggal/pangelong, sasih, tahun Saka, urip, eka sampai dasa wara, serta daftar rerainan dan acara hari itu.
- Tombol **‹ ›** pindah bulan. Tombol bulat di kartu oranye kembali ke hari ini.

## 4. Mencatat otonan, odalan, dan acara
Buka **Keluarga → Tambah acara**, lalu isi jenis, judul, dan pola ulang.

| Pola ulang | Contoh | Cara isi |
|---|---|---|
| Tiap 210 hari (Pawukon) | Otonan, odalan berdasarkan wuku | Isi tanggal lahir/odalan terakhir, **atau** pilih wuku + saptawara |
| Purnama/Tilem sasih tertentu | Odalan Purnama Kapat | Pilih Purnama/Tilem dan sasih |
| Setiap Purnama / Tilem / Kajeng Kliwon | Banten rutin keluarga | Pilih polanya saja |
| Tahunan (Masehi) | Ulang tahun pernikahan | Pilih tanggal |
| Sekali | Metatah, pawiwahan | Pilih tanggal |

- **Ingatkan H-berapa:** tulis angka dipisah koma, mis. `7, 3, 1`. Angka `0` = pada hari H.
- **Template persiapan:** biarkan *otomatis* atau pilih template (Otonan, Odalan, Galungan, dll.).
- Ketuk kartu acara untuk **mengubah** atau **menghapus**. Tombol **+** di kartu membuat rencana persiapan untuk jadwal berikutnya.
- Otonan yang dicatat dari tanggal lahir otomatis menampilkan **otonan ke-n**.

## 5. Pengingat
- **Di dalam aplikasi:** daftar *Pengingat* muncul di Kalender dan Agenda; angka merah di menu Agenda menunjukkan jumlahnya. Isinya: acara keluarga sesuai H-n, hari raya (H-7, H-3, H-1, H), dan tugas persiapan yang jatuh tempo atau terlambat.
- **Notifikasi browser:** Lainnya → *Notifikasi browser* → izinkan. Notifikasi hanya muncul saat aplikasi sedang terbuka.
- **Paling andal — ekspor .ics:** Lainnya → *Ekspor .ics (12 bulan)*. File berisi acara keluarga, hari raya (opsional), dan tugas persiapan, lengkap dengan alarm.
  - Android: buka file .ics → pilih aplikasi Kalender. Untuk Google Calendar: buka calendar.google.com di browser → *Setelan → Impor & ekspor → Impor*.
  - iPhone: buka file .ics → *Tambahkan semua*.
  - Ulangi ekspor setiap menambah acara baru. Impor ulang bisa membuat duplikat; hapus kalender lama bila perlu.

## 6. Persiapan upacara
- Tekan **+** pada hari raya atau acara (di Kalender, Agenda, Keluarga, atau Persiapan) untuk membuat **rencana persiapan**.
- Rencana berisi **tugas H-n** sesuai template dan **pos anggaran**. Semua bisa ditambah, diubah, atau dihapus.
- Centang tugas yang selesai. Tugas lewat tanggal yang belum dicentang ditandai **terlambat**.
- Isi angka **Rencana (Rp)** di setiap pos anggaran. Tekan **Catat pengeluaran** untuk mencatat realisasi yang langsung tertaut ke rencana.
- **Rencana bebas** (tombol di kartu oranye Persiapan) untuk acara di luar kalender: ngaben, metatah, pawiwahan, dll.
- Template bersifat umum. Sesuaikan dengan desa, kala, patra dan tradisi keluarga.

## 7. Dana upacara
Buka **Lainnya → Dana Upacara**.
- **Catat transaksi:** pilih pengeluaran/pemasukan, tanggal, jumlah, kategori, dan (opsional) rencana terkait.
- **Saldo dana** = total pemasukan − total pengeluaran yang dicatat.
- **Sisa kebutuhan 120 hari** = total anggaran rencana mendatang − realisasinya.
- Aplikasi menghitung **berapa yang perlu disisihkan per minggu** agar semua rencana terdanai tepat waktu.
- Ganti bulan di kotak bulan untuk melihat transaksi dan grafik per kategori. Ketuk transaksi untuk mengubah atau menghapus.

## 8. Rencana waktu kerja
- Lainnya → *Rencana waktu kerja* menampilkan 12 minggu ke depan dengan label **Ringan / Sedang / Padat adat**.
- Gunakan untuk menghindari tenggat kerja, perjalanan dinas, atau rapat penting di minggu *Padat*, dan untuk mengajukan cuti lebih awal.

## 9. Pengaturan
| Pengaturan | Lokasi | Fungsi |
|---|---|---|
| Nama perangkat | Lainnya → Data & sinkron | Penanda asal data saat berbagi |
| Pengingat default | Lainnya → Pengingat di HP | H-n bawaan untuk acara baru |
| Notifikasi browser | Lainnya → Pengingat di HP | Izin notifikasi saat aplikasi terbuka |
| Sertakan hari raya di .ics | Lainnya → Pengingat di HP | Hari raya ikut diekspor ke kalender HP |
| Rentang & rutin di Agenda | Tab Agenda (tombol pil) | 30–365 hari; tampilkan/sembunyikan rerainan rutin |

## 10. Ekspor & impor data
| Tombol | Hasil | Kapan dipakai |
|---|---|---|
| **Bagikan data** | File .json lewat WhatsApp/Drive | Sinkron dengan HP anggota keluarga |
| **Gabungkan data** | Menggabungkan file .json ke data HP ini | Menerima data dari HP lain |
| **Unduh backup** | File .json di HP | Cadangan rutin |
| **Ganti semua…** | Menimpa seluruh data HP ini | Hanya untuk pindah HP / pemulihan total |
| **Ekspor .ics** | File kalender dengan alarm | Pengingat di aplikasi Kalender HP |
| **Ekspor CSV** (di Dana) | Tabel transaksi | Diolah di Excel/Google Sheets |

**Sinkron keluarga (dua HP):**
1. HP A: *Bagikan data* → kirim ke HP B.
2. HP B: simpan file → *Gabungkan data* → cek ringkasan → *Gabungkan*.
3. HP B: *Bagikan data* → kirim ke HP A → HP A *Gabungkan data*.

**Aturan gabung:** item baru ditambahkan; item yang diubah di dua HP memakai versi **terakhir diubah**; item yang dihapus ikut terhapus dan tidak muncul lagi; menggabungkan file yang sama dua kali tidak membuat data dobel. Rencana persiapan digabung **per rencana** — untuk satu rencana, sebaiknya satu orang yang mengurus.

**Pindah HP:** di HP lama *Unduh backup* → pindahkan file → di HP baru *Ganti semua…* (atau *Gabungkan data* bila HP baru sudah berisi data).

## 11. Dewasa, ingkel, hari baik & watak
- **Detail hari** (ketuk tanggal) kini menampilkan **Ingkel**, **Jejepan**, **Pancasuda**, dan **Ala ayuning dewasa** hari itu.
  - Titik **hijau** = dewasa baik, **koral** = perlu dihindari, **kuning** = campuran (baik untuk satu hal, buruk untuk hal lain).
  - Ringkasan *Cenderung baik untuk* dan *Hindari* disusun otomatis dari daftar dewasa.
- **Ingkel** berganti setiap wuku: Wong (manusia), Sato (hewan berkaki empat), Mina (ikan), Manuk (unggas), Taru (pohon), Buku (tumbuhan beruas). Pada minggu ingkel tertentu, hindari memulai kegiatan yang berkaitan dengan unsur itu.
- **Cari hari baik** (Lainnya → Cari hari baik): pilih kegiatan dan rentang waktu. Yang tampil hanya hari dengan minimal satu dewasa baik untuk kegiatan itu **dan** tanpa dewasa yang perlu dihindari. Tekan **+** untuk langsung membuat rencana persiapan.
  - Tombol **Alternatif** menampilkan hari yang punya dewasa baik tetapi juga satu dewasa yang bertentangan.
  - Untuk **pawiwahan**, hari yang memenuhi syarat memang jarang (beberapa kali setahun). Dewasa pernikahan umumnya ditetapkan bersama sulinggih.
- **Oton & Watak** (Lainnya → Oton & Watak, atau tombol *Lihat watak* di kartu otonan): masukkan tanggal lahir untuk melihat oton (saptawara–pancawara–wuku), urip, pancasuda, ingkel, jejepan, tiga otonan berikutnya, ringkasan watak (saptawara, pancawara, triwara, wuku, pancasuda, **lintang**), serta **dewa penguasa** saptawara & pancawara menurut lontar. Kelahiran Tumpek Wayang diberi catatan upacara Sapuh Leger.
  - Bagian tenung penyakit dan caru dari lontar sengaja tidak ditampilkan; untuk bayuh oton mohon petunjuk sulinggih/balian.
- **Batasan:** aplikasi memuat 104 dewasa utama (dari ±200 dewasa di Wariga). Hasilnya acuan umum; untuk pawiwahan, ngaben, melaspas, dan upacara besar lain tetap konsultasikan dewasa ayu ke sulinggih/pemangku. Watak bersifat tradisional, untuk refleksi — bukan penilaian pasti atas seseorang.

## 12. Tanya jawab
- **Data hilang setelah membersihkan browser?** Data tersimpan di browser HP. Pulihkan dari file backup terakhir. Karena itu backup rutin itu wajib.
- **Data di versi HTML tidak muncul di aplikasi yang diinstal?** Keduanya penyimpanan terpisah. Unduh backup dari versi HTML, lalu *Gabungkan data* di aplikasi.
- **Tanggal purnama/sasih berbeda dengan desa?** Aplikasi memakai data rujukan untuk 2025–2028 (lihat *Sumber & referensi*). Ikuti ketetapan desa adat bila berbeda.
- **Tahun 2029 ke atas tertulis "perkiraan"?** Purnama/Tilem di luar 2025–2028 dihitung astronomis (bisa ±1 hari) tanpa nama sasih. Pawukon tetap akurat untuk tahun berapa pun.
- **Notifikasi tidak muncul?** Notifikasi browser hanya aktif saat aplikasi terbuka, dan tidak didukung di semua HP (terutama iPhone). Pakai ekspor .ics.
- **Tombol Bagikan hanya mengunduh file?** Browser tidak mendukung berbagi file langsung. Kirim file hasil unduhan secara manual lewat WhatsApp/Drive.

## 13. Batasan & cara hitung
- **Pawukon** (wuku, wewaran, urip, rerainan wuku) dihitung algoritmis dengan siklus 210 hari — berlaku untuk tahun berapa pun.
- **Purnama/Tilem & sasih** akurat untuk 2025–2028. Di luar rentang itu: perkiraan astronomis ±1 hari tanpa nama sasih.
- **Siwaratri** = sehari sebelum Tilem Kepitu; **Nyepi** = sehari setelah Tilem Kesanga. Melasti tidak dihitung (jadwal desa adat berbeda).
- **Penanggal/pangelong** dihitung mundur dari Purnama/Tilem berikutnya (memperhitungkan ngunaratri).
- **Ingkel** dihitung dari wuku (siklus 6), **jejepan** dari sadwara, **lintang** dari pertemuan saptawara–pancawara (35 lintang).
- **Pancasuda** memakai tabel 35 kombinasi saptawara–pancawara, diuji terhadap 25 tanggal.
- **Ala ayuning dewasa:** 104 dewasa utama dari ±200 di Wariga.
- Belum memuat: seluruh dewasa, jadwal Melasti, ala ayuning berbasis otonan pribadi, dan libur nasional non-Hindu.
- Semua hasil adalah **acuan umum**. Untuk dewasa ayu upacara besar dan bayuh oton, tetap konsultasikan ke sulinggih/pemangku.

## 14. Sumber & referensi

**Data kalender**
- **kalenderbali.org** — I Wayan Nuarsa, Universitas Udayana: tanggal Purnama/Tilem dan nama sasih 2025–2028, syarat ala ayuning dewasa, karakter kelahiran (watak wewaran, wuku, pancasuda).
- **Pembanding:** kalenderbali.web.id dan kalenderbali.info — cek silang tanggal purnama/tilem dan rerainan.

**Lontar & kajian watak oton**
- **Lontar Wrhaspati Kalpa** — tenung berdasarkan oton (saptawara & pancawara): dewa penguasa, tenung penyakit, caru penebusan. Transkripsi daring: ibgwiyana.wordpress.com (2021).
- **Lontar Tenung Pawetuan** — tenung kelahiran per saptawara (ciri, dewa pelindung, pohon). Naskah koleksi I Wayan Wandra, Gianyar; katalog DREAMSEA/HMML DS 0125 00058.
- **Palelintangan** — 35 lintang dan wataknya. All Skies Encyclopaedia (Azkarrula & Hoffmann); Tim Kajian Palelintangan, Museum Bali (2021); Maaß (1929).
- **Lontar Tenung Wetu ning Wang tekaning Lara** — tenung kelahiran dan datangnya penyakit. ANU Digital Collections (hanya untuk riset; isinya tidak diambil).
- **Lontar Sang Hyang Aji Nyug** dan **Lontar Wariga Catur Winasa Sari** — dirujuk dalam kajian akademik tentang pemayuh oton dan praktik wariga di desa adat (jurnal Cetta; Dharmasmrti, UNHI).

**Atribusi & hak cipta**
- Aplikasi ini **independen** dan tidak berafiliasi dengan kalenderbali.org, kalenderbali.web.id, kalenderbali.info, atau penerbit kalender Bali cetak.
- Yang diambil dari sumber hanya **data dan sistem** kalender (tanggal purnama/tilem, nama sasih, nama lintang, syarat dewasa berupa kombinasi wewaran–wuku–penanggal). Data dan sistem tidak dilindungi hak cipta menurut UU 28/2014 Pasal 41 huruf b.
- Deskripsi dewasa, watak kelahiran, dan watak lintang **ditulis ulang** secara ringkas dengan kata-kata sendiri, tidak disalin.
- Pengetahuan Wariga dan lontar adalah ekspresi budaya tradisional Bali. Hormati maknanya dan tetap rujuk sulinggih/pemangku.
- Kode, desain, ikon, siluet candi bentar, template persiapan, dan panduan dibuat sendiri untuk aplikasi ini.

**Lisensi**
- Kalender Bali Patra Desa © 2026 Perkumpulan Patra Desa, dilisensikan dengan **CC BY-NC 4.0** (Creative Commons Atribusi–NonKomersial 4.0 Internasional): https://creativecommons.org/licenses/by-nc/4.0/
- **Boleh:** memakai, menyalin, membagikan, dan memodifikasi untuk keperluan pribadi, keluarga, komunitas, dan pendidikan yang **bukan komersial**.
- **Syarat:** cantumkan atribusi "Kalender Bali Patra Desa — Perkumpulan Patra Desa" beserta tautan lisensi, dan sebutkan bila ada perubahan.
- **Tidak boleh:** menjual, menyewakan, atau memakai aplikasi/turunannya untuk keuntungan komersial tanpa izin tertulis Patra Desa.
- Lisensi ini hanya mencakup karya Patra Desa (kode, desain, teks). Data kalender dan pengetahuan lontar tetap mengikuti sumber dan tradisinya.

**Pengembang**
- Dikembangkan dan dibagikan gratis oleh **Perkumpulan Patra Desa** — https://patradesa.id
- Kode sumber & instalasi: https://github.com/patradesa/kalender-bali-patradesa
