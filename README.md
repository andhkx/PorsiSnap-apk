# PorsiSnap APK

Aplikasi Android PorsiSnap (pembungkus WebView `https://porsisnap.web.id`).
Saat dibuka langsung ke **Beranda `/home`**, bukan ke landing page marketing.

## Rilis

APK terbaru ada di tab **[Releases](../../releases/latest)** repo ini.
`main` menyimpan salinan terakhir (`PorsiSnap.apk` + `PorsiSnap_v<versi>.apk`).

| Versi | Isi |
| --- | --- |
| 1.9 (code 9) | **Notifikasi versi baru di dalam aplikasi**: APK melaporkan versinya sendiri (`window.PorsiSnapVersi`), halaman membandingkan dengan rilis terbaru di GitHub, lalu muncul ajakan unduh kalau ada versi lebih tinggi. Banner "Download Aplikasi PorsiSnap" TIDAK muncul lagi di dalam aplikasi (hanya di browser). |
| 1.8 (code 8) | **Tombol unduh berfungsi di aplikasi**: simpan QRIS, foto makanan, dan bukti transfer ke folder **Download** (WebView dulu tidak melakukan apa-apa saat menekan unduh). Ada cadangan DownloadListener untuk tautan biasa. |
| 1.4 (code 5) | PorsiSport: impor hasil olahraga dari screenshot Strava / Samsung Health / app lain (AI baca jenis, durasi, jarak, kalori); tombol "Tes notifikasi" di Pengaturan > Notifikasi & pengingat; pengingat makan dibunyikan Android langsung (tanpa blok Alarm terpisah) |
| 1.3 (code 4) | Alarm Makan = notifikasi BERDERING lewat AlarmManager (`res/raw/nada_makan`), tetap bunyi walau aplikasi di-swipe dari recents; tombol Tunda 5 menit & Buka PorsiSnap; pengumuman server masuk jadi notifikasi (dicek tiap 15 menit, bisa telat ~15 menit atau lebih kalau HP doze/penghemat baterai agresif) |
| 1.2 (code 3) | Beranda langsung saat buka (`server.appStartPath="/home"`), izin kamera/mikrofon, login Google kembali ke aplikasi, ikon PorsiSnap |
| 1.0 (code 1) | Versi pertama |

Unduh langsung:

https://github.com/andhkx/porsisnap-apk/releases/latest/download/PorsiSnap_v1.9.apk

## Pasang

1. Buka tautan APK di browser HP, tekan **Download**.
2. Buka file `PorsiSnap_v1.9.apk` di notifikasi / aplikasi Files.
3. Kalau diminta, izinkan **Install unknown apps** untuk browser/Files.
4. Tekan **Install** lalu **Open**. Memasang di atas versi lama TIDAK menghapus data (sertifikat debug sama).

## Di mana berkas yang diunduh?

Folder **Download** HP. Buka aplikasi **Files** / **File Manager** >
**Download** > nama berkasnya, mis. `PorsiSnap-QRIS-1008.png` atau nama foto makanan.
Kalau folder Download tidak bisa ditulis, berkas disimpan di
`Android/data/id.porsisnap.app/files/Download` (File Manager bawaan
Android 11+ kadang menyembunyikan folder `Android/data`; pakai aplikasi
File Manager pihak ketiga kalau perlu).

## Notifikasi versi baru

Mulai 1.9 aplikasi membaca versi dirinya sendiri dan membandingkannya dengan
rilis terbaru di repo ini. Kalau ada versi lebih tinggi, muncul ajakan
**"Versi baru PorsiSnap x.y!"** dengan tombol Unduh. Tekan "Nanti" untuk
menyamarkan pengingat versi itu (versi berikutnya tetap diberitahukan).

## Catatan

- Build debug, belum di Play Store, belum bertanda tangan rilis.
- Package `id.porsisnap.app`, `minSdk 24`.
- Aplikasi membungkus situs web produksi, jadi fitur web terbaru langsung ikut
  tanpa memasang APK baru. Pasang ulang APK hanya kalau ada perubahan kode
  native atau izin (seperti tombol unduh di 1.8 dan notifikasi versi di 1.9).
- Login Google di aplikasi butuh Redirect URL
  `id.porsisnap.app://auth-callback` terdaftar di Supabase
  (Authentication > URL Configuration).