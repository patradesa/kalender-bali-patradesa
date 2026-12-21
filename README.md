# Kalender Bali Patra Desa

Aplikasi kalender Bali **offline** (PWA) untuk keluarga: rerainan, otonan, odalan, ala ayuning dewasa, oton & watak, persiapan upacara, dan dana upacara. Gratis, dipersembahkan oleh [Perkumpulan Patra Desa](https://patradesa.id).

**Buka & instal:** https://patradesa.github.io/kalender-bali-patradesa/

## Cara instal di HP
- **Android (Chrome):** buka alamat di atas → menu ⋮ → **Instal aplikasi**.
- **iPhone (Safari):** buka alamat di atas → **Bagikan** → **Tambahkan ke Layar Utama**.

Setelah terpasang, aplikasi berjalan offline. Semua data (acara, rencana, transaksi) tersimpan di HP masing-masing — tidak ada data yang dikirim ke server atau ke repo ini.

## Fitur
- Kalender Pawukon & Saka: wuku, eka–dasa wara, sasih, penanggal/pangelong, purnama/tilem
- Rerainan & hari raya otomatis, ingkel, jejepan, pancasuda, lintang
- Ala ayuning dewasa dan **Cari hari baik** per kegiatan
- Otonan & odalan keluarga dengan pengingat, **Oton & Watak**
- Persiapan upacara (tugas H-n + anggaran) dan catatan dana upacara
- Sinkron antar-HP lewat file, ekspor ke kalender HP (.ics), backup JSON
- Panduan lengkap di dalam aplikasi (Lainnya → Panduan) dan di [`PANDUAN.md`](PANDUAN.md)

## Isi repo
| File | Fungsi |
|---|---|
| `index.html` | Aplikasi (satu file) |
| `manifest.webmanifest` | Nama, ikon, warna aplikasi |
| `sw.js` | Service worker untuk mode offline |
| `icon-*.png` | Ikon aplikasi |
| `PANDUAN.md` | Panduan penggunaan, batasan, sumber & referensi |
| `LICENSE` | Lisensi CC BY-NC 4.0 |
| `.nojekyll` | Agar GitHub Pages menyajikan file apa adanya |

## Memperbarui aplikasi
1. Ganti `index.html` (dan file lain yang berubah).
2. Naikkan nama cache di `sw.js`, mis. `kalbali-v10` → `kalbali-v11`.
3. Commit & push. HP pengguna mengambil versi baru setelah aplikasi ditutup dan dibuka lagi.

## Lisensi
© 2026 Perkumpulan Patra Desa — [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/).
Boleh dipakai dan dimodifikasi untuk keperluan **non-komersial** dengan mencantumkan atribusi. Penggunaan komersial memerlukan izin tertulis. Data kalender dan pengetahuan lontar mengikuti sumbernya — lihat bagian *Sumber & referensi* di `PANDUAN.md`.
