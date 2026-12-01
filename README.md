# PorsiSnap APK

Aplikasi Android PorsiSnap (pembungkus WebView `https://porsisnap.web.id`).
Saat dibuka langsung ke **Beranda `/home`**, bukan ke landing page marketing
(landing itu untuk pengunjung baru lewat Google).

## Rilis

APK terbaru ada di tab **[Releases](../../releases/latest)** repo ini
(nama file `PorsiSnap.apk`). `main` menyimpan salinan terakhir.

| Versi | Isi |
| --- | --- |
| 1.3 (code 4) | Alarm Makan = notifikasi BERDERING lewat AlarmManager (`res/raw/nada_makan`), tetap bunyi walau aplikasi di-swipe dari recents; tombol Tunda 5 menit & Buka PorsiSnap; pengumuman server masuk jadi notifikasi (dicek tiap 15 menit, bisa telat ~15 menit atau lebih kalau HP doze/penghemat baterai agresif) |
| 1.2 (code 3) | Beranda langsung saat buka (`server.appStartPath="/home"`), izin kamera/mikrofon, login Google kembali ke aplikasi, ikon PorsiSnap |
| 1.0 (code 1) | Versi pertama |

Atau unduh langsung (tautan ini selalu menunjuk rilis terbaru):

https://github.com/andhkx/porsisnap-apk/releases/latest/download/PorsiSnap.apk

## Pasang

1. Buka tautan APK di browser HP, tekan **Download**.
2. Buka file `PorsiSnap.apk` di notifikasi / aplikasi Files.
3. Kalau diminta, izinkan **Install unknown apps** untuk browser/Files.
4. Tekan **Install** lalu **Open**.
5. Saat aplikasi pertama dibuka: izinkan **notifikasi** (Alarm Makan),
   lalu **kamera** dan **mikrofon** (scan foto & Voice Note).

## Catatan

- Build debug, belum di Play Store, belum bertanda tangan rilis.
- Package `id.porsisnap.app`, `minSdk 24`.
- Versi 1.3: izin **Alarms & reminders** (notifikasi terjadwal tepat waktu)
  bisa dinyalakan di Pengaturan aplikasi. Kalau dimatikan, alarm tetap jalan
  tapi bisa meleset beberapa menit.
- Pengumuman dari server dicek tiap 15 menit; HP yang menghemat baterai
  sangat agresif bisa menunda pengecekan. Matikan optimasi baterai untuk
  PorsiSnap kalau ingin pengumuman lebih cepat sampai.
- Notifikasi alarm: nada `nada_makan` (bawaan APK, sekitar 20 detik). Pilihan
  nada lain di aplikasi hanya berlaku saat halaman web dibuka; di APK alarm
  memakai nada bawaan itu.
- Aplikasi membungkus situs web produksi, jadi fitur web terbaru langsung ikut
  tanpa memasang APK baru. Pasang ulang APK hanya kalau ada perubahan kode
  native atau izin.
- Login Google di aplikasi butuh Redirect URL
  `id.porsisnap.app://auth-callback` terdaftar di Supabase
  (Authentication > URL Configuration).
