# LIVE STREAM PRO — Android 14+ starter project

**Target: Android 14+ (API 34) dan lebih baru. Status: prototipe sumber Android, belum APK siap pasang dan belum tersambung ke TikTok LIVE.**

## Fitur demo yang sudah ada
- TTS Android Bahasa Indonesia; sapaan `Selamat Datang <username>`.
- Form simulasi komentar `username|!play judul`, `!skip`, `!pause`, `!queue`.
- `!skip` dan `!pause` hanya lolos untuk username yang sebelumnya diberi gift melalui tombol simulasi gift.
- Alert gift menggunakan nada sistem acak.
- `!play` membuka hasil pencarian di YouTube Music.

## Batasan penting
- Event komentar, join, dan gift belum diambil langsung dari TikTok. Koneksi event perlu adapter LIVE yang diuji dan dipelihara; library komunitas TikTok LIVE bukan API resmi dan dapat berubah.
- YouTube Music tidak menyediakan kontrol pemutaran lagu pihak ketiga yang bebas melalui URL pencarian. Tombol membuka hasil pencarian YouTube Music; play/pause/skip otomatis lintas aplikasi belum diintegrasikan.
- Agar suara terdengar saat TikTok LIVE berjalan di HP yang sama, uji audio focus, output speaker, mikrofon, izin notifikasi, dan pembatasan baterai pada perangkat target. Android dapat membatasi audio latar belakang.
- Suara wanita bergantung pada engine TTS dan voice pack yang tersedia di perangkat. Pasang voice Bahasa Indonesia melalui pengaturan Text-to-Speech Android bila belum tersedia.

## Membuka project
1. Ekstrak ZIP.
2. Buka folder `LIVE_STREAM_PRO_ANDROID` di Android Studio.
3. Tunggu Gradle sync; gunakan JDK 17 dan Android SDK Platform 35. Minimum perangkat: Android 14 (API 34).
4. Sambungkan HP dengan USB debugging atau gunakan emulator, lalu tekan Run.

## Format command
- `!play <judul lagu>`: tambah antrean dan buka pencarian YouTube Music bila belum ada lagu aktif.
- `!skip`: khusus akun yang tercatat mengirim gift selama sesi demo.
- `!pause`: khusus akun yang tercatat mengirim gift selama sesi demo.
- `!queue`: baca antrean.

Untuk produksi, perlu mengganti simulasi event dengan konektor LIVE yang legal/diizinkan, mengimplementasikan autentikasi/validasi role gift berbasis event nyata, serta mekanisme pemutar musik yang mematuhi ketentuan YouTube.
