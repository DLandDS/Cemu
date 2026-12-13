# Remote GamePad Protocol v1

Spesifikasi ini adalah kontrak bersama untuk aplikasi Android dan Input API baru di Cemu. **Ini bukan DSU/Cemuhook dan tidak memakai magic, port, atau parser DSU.** Susunan snapshot mengambil ide dari DSU: tombol, stick, sentuh, dan motion dikirim dalam satu paket. Rumble berjalan pada arah balik. Brief Android ada di [android-gamepad-ui-brief.md](android-gamepad-ui-brief.md); brief Cemu ada di [cemu-remote-gamepad-brief.md](cemu-remote-gamepad-brief.md).

## Peran dan transport

- Android adalah **server UDP**, default bind `0.0.0.0:9701`. Cemu adalah klien UDP yang mengirim `HELLO` ke IP Android dan port tersebut. Android mengirim `STATE` ke alamat IP **dan port sumber** `HELLO`, bukan ke port tetap di PC.
- Android juga menjadi listener SRT, default bind `0.0.0.0:9700`. Alamat bind kedua layanan dapat dipilih terpisah. Cemu mengirim video ke `srt://<IP-Android>:9700?mode=caller`. SRT bukan pembawa paket input atau rumble.
- V1 hanya mendukung satu Cemu aktif. Satu datagram UDP berisi tepat satu pesan. Ukuran maksimum datagram v1 adalah 256 byte.
- Semua bilangan bulat memakai **little-endian**. Semua `float32` memakai IEEE 754 little-endian. Offset dimulai dari nol. Tidak ada padding atau struktur C/C++ mentah pada wire.

## Header umum: 20 byte

| Offset | Ukuran | Tipe | Nilai |
| ---: | ---: | --- | --- |
| 0 | 4 | byte ASCII | `CGPD` (`43 47 50 44` hex) |
| 4 | 2 | `u16` | Versi, harus `1` |
| 6 | 2 | `u16` | Jenis pesan |
| 8 | 2 | `u16` | Panjang payload setelah header; panjang datagram harus tepat `20 + panjang payload` |
| 10 | 2 | `u16` | Reserved, kirim `0`, penerima abaikan |
| 12 | 4 | `u32` | ID sesi; `0` hanya untuk `HELLO`, selain itu ID nonzero dari `WELCOME` |
| 16 | 4 | `u32` | Nomor urut per pengirim dan sesi; `0` untuk `HELLO`/`WELCOME`, naik untuk pesan berikutnya |

Jenis pesan: `1 HELLO`, `2 WELCOME`, `3 KEEPALIVE`, `4 STATE`, `5 RUMBLE`. Abaikan jenis tak dikenal pada versi yang didukung. Tolak ukuran tidak tepat, versi tak didukung, nilai non-finite pada motion, `touch_active` selain 0/1, atau ID sesi yang tidak cocok. Datagram dari sumber yang bukan pasangan sesi aktif diabaikan.

## Handshake dan siklus sesi

1. Cemu mengirim `HELLO` ke endpoint Android tiap 500 ms sampai mendapat `WELCOME`. Header `session_id=0` dan `sequence=0`.
2. `HELLO` payload 12 byte: offset 0 `client_nonce:u64` acak; offset 8 `requested_features:u32`.
3. Android memilih `session_id:u32` acak nonzero, menyimpan endpoint pengirim `HELLO`, lalu membalas `WELCOME` ke endpoint itu. Header `sequence=0`.
4. `WELCOME` payload 16 byte: offset 0 `client_nonce:u64` yang sama; offset 8 `enabled_features:u32`; offset 12 `state_rate_hz:u16` bernilai `180`; offset 14 `reserved:u16` bernilai `0`. Cemu hanya menerima balasan dengan nonce yang cocok dan dari IP/port Android yang dikonfigurasi.
5. Setelah `WELCOME`, Android mengirim `STATE` sekitar 180 Hz. Cemu mengirim `KEEPALIVE` tanpa payload setiap 1 detik. `KEEPALIVE` total 20 byte.
6. Android mengakhiri sesi bila 3 detik tidak menerima `KEEPALIVE` atau `HELLO` dari endpoint itu. Android lalu menghentikan rumble. `HELLO` ulang dengan nonce sama dari endpoint sama membalas `WELCOME` untuk sesi yang sama; nonce baru dari endpoint sama mengganti sesi lama. `HELLO` dari endpoint lain diabaikan selama sesi aktif.
7. Cemu menetralkan tombol, stick, dan sentuh bila tidak menerima `STATE` valid selama 250 ms. Setelah 1 detik tanpa `STATE`, Cemu memulai `HELLO` baru. Semua state dan penghitung paket direset saat ID sesi berubah.

Bit fitur: bit 0 `TOUCH`, bit 1 `MOTION`, bit 2 `RUMBLE`. Tombol dan stick selalu tersedia. `requested_features` dikirim Cemu; `enabled_features` adalah irisan fitur yang diminta dengan kemampuan Android dan sakelar pengaturan pengguna. Bit lain harus nol saat dikirim. Jika `MOTION` tidak aktif, timestamp dan keenam float motion pada `STATE` bernilai nol. Jika `TOUCH` tidak aktif, `touch_active=0`.

## STATE: Android ke Cemu

Payload tepat **50 byte**, sehingga datagram total **70 byte**. Header menggunakan ID sesi aktif. Android mengirim seluruh state pada setiap paket, bukan delta. Nomor urut naik satu untuk setiap `STATE`. Cemu hanya menerapkan `STATE` yang lebih baru; untuk rollover `u32`, anggap `new` lebih baru jika `int32(new - old) > 0` dalam aritmetika 32-bit.

| Offset payload | Ukuran | Tipe | Isi |
| ---: | ---: | --- | --- |
| 0 | 4 | `u32` | Bit tombol yang sedang ditekan |
| 4 | 2 | `i16` | Stick kiri X |
| 6 | 2 | `i16` | Stick kiri Y |
| 8 | 2 | `i16` | Stick kanan X |
| 10 | 2 | `i16` | Stick kanan Y |
| 12 | 1 | `u8` | `touch_active`: 0 atau 1 |
| 13 | 1 | `u8` | `touch_id`; tetap selama satu kontak, boleh berganti pada kontak berikutnya |
| 14 | 2 | `u16` | Touch X |
| 16 | 2 | `u16` | Touch Y |
| 18 | 8 | `u64` | Timestamp sampel motion, mikrodetik dari clock monotonic Android |
| 26 | 4 | `f32` | Akselerometer X, satuan g |
| 30 | 4 | `f32` | Akselerometer Y, satuan g |
| 34 | 4 | `f32` | Akselerometer Z, satuan g |
| 38 | 4 | `f32` | Giroskop X, derajat/detik |
| 42 | 4 | `f32` | Giroskop Y, derajat/detik |
| 46 | 4 | `f32` | Giroskop Z, derajat/detik |

Bit tombol `u32`:

| Bit | Kontrol | Bit | Kontrol | Bit | Kontrol |
| ---: | --- | ---: | --- | ---: | --- |
| 0 | A | 1 | B | 2 | X |
| 3 | Y | 4 | L | 5 | R |
| 6 | ZL | 7 | ZR | 8 | Plus |
| 9 | Minus | 10 | Home | 11 | D-pad Up |
| 12 | D-pad Right | 13 | D-pad Down | 14 | D-pad Left |
| 15 | Stick kiri ditekan | 16 | Stick kanan ditekan | 17 | Screen |
| 18 | Mic | 19–31 | Reserved, kirim nol |  |  |

- Stick adalah `-32767..32767`, netral `0`, X positif ke kanan, Y positif ke atas. Nilai `-32768` tidak dikirim. ZL/ZR adalah tombol digital pada v1.
- Touch X/Y adalah `0..65535` di **area gambar video**, bukan layar ponsel. X bertambah ke kanan; Y bertambah ke bawah. Untuk mengubah posisi lokal: `round(clamp(relative, 0, 1) * 65535)`. Saat touch tidak aktif, pertahankan koordinat terakhir jika ada.
- Koordinat sensor mengacu pada **layar bermain landscape yang terlihat**: X ke kanan, Y ke atas, Z keluar dari layar menuju pemain. Putar data dari koordinat sensor bawaan Android ke kerangka ini. Putaran positif mengikuti aturan tangan kanan. Cemu menangani transformasi selanjutnya ke VPAD.
- Pakai `TYPE_ACCELEROMETER` yang **termasuk gravitasi**, bukan `TYPE_LINEAR_ACCELERATION`. Ubah m/s² ke g dengan membagi `9.80665`. Ubah giroskop rad/s ke derajat/detik dengan mengalikan `180/pi`. Bila motion aktif, timestamp harus naik pada setiap `STATE` meskipun sampel sensor terakhir belum berubah; gunakan clock monotonic saat membuat snapshot. Cemu menghitung selisih timestamp hanya dalam satu sesi.
- Android mengirim nol untuk semua field motion bila fitur `MOTION` tidak aktif. Penerima menolak NaN dan infinity.
- UI boleh menerima banyak pointer sekaligus untuk tombol dan stick, tetapi payload hanya punya satu titik sentuh GamePad. Pilih satu pointer area video sampai pointer itu dilepas.

## RUMBLE: Cemu ke Android

Payload tepat **4 byte**, total datagram **24 byte**. Kirim hanya jika fitur `RUMBLE` aktif. Header memakai ID sesi aktif.

| Offset payload | Ukuran | Tipe | Isi |
| ---: | ---: | --- | --- |
| 0 | 1 | `u8` | Kekuatan `0..255`; v1 Cemu memakai `0` atau `255` |
| 1 | 1 | `u8` | Reserved, kirim `0` |
| 2 | 2 | `u16` | TTL getaran dalam milidetik; `0` bila kekuatan `0` |

Cemu mengirim perubahan hidup/mati segera. Saat hidup, Cemu mengulang kekuatan `255`, TTL `250 ms`, setiap `100 ms`. Saat mati, kirim kekuatan `0`, TTL `0`. Android menghentikan getaran pada pesan mati, TTL habis, sesi putus, atau aplikasi berhenti. Slider intensitas Android mengalikan kekuatan paket; bila perangkat tidak mendukung kontrol amplitudo, perlakukan kekuatan nonzero sebagai hidup. Paket `RUMBLE` lama diabaikan berdasarkan nomor urut terakhir untuk jenis pesan ini. Implementasi v1 mengejar getaran yang responsif; kesamaan persis dengan pola motor GamePad tidak dijanjikan.

Paket hidup berulang memperpanjang TTL tanpa memulai ulang getaran jika kekuatannya tetap. Pengaturan sistem Android, termasuk mode hemat baterai pada beberapa perangkat, dapat menahan getaran walaupun fitur `RUMBLE` ternegosiasi.

## Validasi dan perilaku jaringan

- Android hanya mengirim `STATE` kepada endpoint Cemu yang mengirim `HELLO` sesi aktif. Cemu hanya menerima `WELCOME`/`STATE` dari endpoint Android yang dikonfigurasi.
- Data yang rusak atau salah ukuran diabaikan tanpa mengubah state terakhir. Timeout tetap berjalan; paket rusak tidak memperpanjang sesi.
- Setelah app kehilangan fokus, kirim `STATE` netral bila sesi masih hidup. Setelah bind IP/port berubah, tutup listener lama, hentikan rumble, dan minta handshake baru.
- `session_id` dan nomor urut mencegah state lama dipakai setelah koneksi ulang. V1 ditujukan untuk LAN tepercaya dan tidak menyertakan autentikasi atau enkripsi pada UDP input; jangan mengekspos port input ke internet.
- Jangan mengirim input lewat koneksi SRT. SRT khusus video Cemu ke Android.

## Contoh paket HELLO

`client_nonce = 0x0102030405060708`, fitur diminta `0x00000007`. Panjang 32 byte. Spasi hanya pemisah byte:

```text
43 47 50 44  01 00  01 00  0c 00  00 00  00 00 00 00  00 00 00 00
08 07 06 05 04 03 02 01  07 00 00 00
```

## Yang dikerjakan di kedua proyek

**Android:** listener SRT dan pemutar H.264/MPEG-TS; server UDP protokol ini; snapshot kontrol; pembacaan sensor; penerima rumble; pengaturan bind, port, dan layout. `VIBRATE` permission diperlukan untuk getaran.

**Cemu:** Input API `RemoteGamePad` baru; UDP client handshake dan penerima `STATE`; pemetaan ke `ControllerState`, posisi sentuh, dan `WiiUMotionHandler`; pengirim `RUMBLE`; field `Input server` berformat `<host>:<port>` dan `Video URL` berformat URI SRT `mode=caller`. Parser DSU tetap terpisah.

## Kriteria interoperabilitas

1. Android mengikat SRT `:9700` dan UDP `:9701`; Cemu memakai URI SRT caller dan endpoint input yang ditampilkan aplikasi.
2. `HELLO` contoh di atas diterima; `WELCOME` mengembalikan nonce sama, ID sesi nonzero, dan fitur yang benar.
3. Tombol A, dua stick, serta satu touch diterima bersamaan. Melepas satu kontrol tidak menghapus kontrol lain.
4. Posisi touch di keempat sudut gambar sesuai, termasuk saat mode Fit menyisakan tepi hitam.
5. Motion diam menghasilkan sekitar 1 g pada arah gravitasi yang benar; rotasi kiri/kanan tidak terbalik setelah transformasi ke VPAD.
6. Rumble hidup/mati terasa; cabut koneksi saat rumble hidup dan pastikan berhenti paling lambat setelah TTL `250 ms`.
7. Hilangkan seluruh `STATE` selama lebih dari `250 ms`: Cemu melepas semua input. Paket sesi lama dan nomor urut lama diabaikan setelah koneksi ulang.

Sebelum Input API Cemu tersedia, uji server Android dengan klien probe protokol v1 dari komputer pada LAN yang sama. Periksa `WELCOME` 180 Hz, laju `STATE`, endpoint kedua yang ditolak, timeout sesi, dan handshake ulang. Jika fitur rumble aktif, periksa getaran hidup/mati pada ponsel. Setelah Input API tersedia, ulangi pengujian dengan Cemu sebagai klien.

Referensi satuan sensor Android: [SensorEvent](https://developer.android.com/reference/android/hardware/SensorEvent), [motion sensors](https://developer.android.com/develop/sensors-and-location/sensors/sensors_motion), [SystemClock](https://developer.android.com/reference/android/os/SystemClock). Referensi getaran: [Android haptics APIs](https://developer.android.com/develop/ui/views/haptics/haptics-apis).
