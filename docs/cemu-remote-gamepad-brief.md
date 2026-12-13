# Brief implementasi Remote GamePad di Cemu

Android companion sudah menjalankan listener SRT dan server UDP. Tugas Cemu adalah mengirim layar GamePad ke Android dan menerima tombol, stick, sentuh, motion, serta mengirim rumble melalui [Remote GamePad Protocol v1](remote-gamepad-protocol-v1.md). Android dapat didaftarkan sebagai **Input API baru** bernama **Remote GamePad** untuk emulated controller **Wii U GamePad (VPAD)**. Brief ini hanya mencakup sisi Cemu.

## Nama dan letak menu

Ganti dua item di `Options`:

| Label saat ini | Label baru | Fungsi |
| --- | --- | --- |
| `Stream GamePad to SRT` | **`Enable Remote GamePad`** | Toggle sesi Remote GamePad: mulai/hentikan koneksi input dan pengiriman video |
| `SRT stream settings...` | **`Remote GamePad Settings...`** | Buka dialog untuk endpoint input, URI video, dan encoder |

Di `Options > Input settings > Add input API`, tampilkan **`Remote GamePad`** sebagai API baru. Gunakan nama yang sama pada pesan kesalahan. Istilah `SRT` dan `UDP` tetap boleh tampil sebagai label teknis di dalam dialog pengaturan.

`Enable Remote GamePad` menunjukkan permintaan pengguna untuk menjalankan sesi; tanda centang tidak berarti kedua jalur sudah terhubung. Jika satu jalur gagal, tampilkan pesan singkat yang menyebut jalur dan penyebabnya. Mematikannya menghentikan sesi input, rumble, dan stream video; profil controller tetap tersimpan. Pada awal Cemu dijalankan, sesi dalam keadaan mati sampai pengguna mengaktifkannya.

## Dialog Remote GamePad Settings

| Field | Perilaku |
| --- | --- |
| `Input server` | Satu endpoint `<host>:<port>`, contoh `192.168.1.42:9701`; Cemu mengirim `HELLO` ke sini |
| `Video URL` | URI SRT lengkap, contoh `srt://192.168.1.42:9700?mode=caller`; Cemu mengirim video ke sini |
| `Encoder` | Pilihan Cemu saat ini: Automatic, Intel Quick Sync, Software OpenH264 |

Kedua field adalah alamat **tujuan Cemu**, sesuai dua alamat yang ditampilkan aplikasi Android. `0.0.0.0` adalah alamat bind listener Android dan tidak valid sebagai tujuan. `127.0.0.1` hanya cocok bila server berjalan pada PC yang sama; untuk ponsel gunakan IP ponsel yang dapat dicapai PC. Validasi host dan port input saat menyimpan; validasi URI SRT dan `mode=caller` saat menyimpan atau mengaktifkan sesi. Simpan URI penuh beserta opsi query, termasuk passphrase, tanpa membocorkannya ke log atau dialog kesalahan. Pertahankan URI SRT lama yang tersimpan, tetapi jangan memakai URI `mode=listener` atau `0.0.0.0` sebagai tujuan Android tanpa koreksi pengguna.

Saat endpoint input berubah ketika sesi aktif, tutup sesi UDP lama, lepaskan state input dan rumble, lalu mulai handshake baru. Perubahan Video URL atau encoder hanya memulai ulang video. Menyimpan pengaturan tidak otomatis mengganti mapping input pengguna.

## Alur pengguna di Cemu

1. Di Android, mulai listener SRT dan server UDP. Salin alamat input dan URI video yang ditampilkan aplikasi.
2. Di `Remote GamePad Settings...`, tempel alamat input pada `Input server` dan URI SRT pada `Video URL`.
3. Di `Input settings`, pilih emulated controller **Wii U GamePad** untuk player yang diinginkan. Tambahkan Input API **Remote GamePad** dan pilih satu device virtual **Remote GamePad**. Device tetap dapat ditambahkan sebelum Android tersambung.
4. Cemu menawarkan mapping bawaan tombol, stick, dan kontrol khusus VPAD. Pengguna tetap dapat mengubah mapping dan menyimpannya dalam profil biasa.
5. Centang `Enable Remote GamePad`. Cemu melakukan handshake UDP dan memulai video. Jika ada kegagalan, Cemu menyebut jalur yang gagal.

Input API tidak mengambil alih profil, player, atau mapping lain secara otomatis. Satu device virtual cukup untuk protokol v1 yang hanya mendukung satu Cemu aktif. ID API yang tersimpan di profil harus stabil, misalnya `RemoteGamePad`; label yang terlihat pengguna tetap `Remote GamePad`.

## Perilaku Input API baru

- Buat provider/controller baru yang memakai `InputAPI::Type` sendiri. Jangan merutekan paket ini melalui `DSUControllerProvider` atau menafsirkan magic protokol sebagai DSU.
- Provider mengurai `Input server` menjadi host dan port, mengirim `HELLO` ke endpoint itu, menerima `WELCOME` darinya, lalu memproses `STATE` dari sesi aktif. Ikuti ukuran, nomor urut, fitur, dan timeout persis sesuai [spesifikasi v1](remote-gamepad-protocol-v1.md).
- `get_controllers()` mengembalikan satu device virtual yang stabil walau Android belum terhubung. `is_connected()` benar setelah `WELCOME` dan `STATE` valid yang masih segar; socket UDP yang berhasil dibuka saja belum berarti terhubung.
- Peta bit tombol `STATE` ke tombol internal Cemu dan mapping VPAD bawaan: A/B/X/Y, L/R/ZL/ZR, Plus/Minus, D-pad, klik stick, Home, Screen, dan Mic. Bit Mic hanya mengendalikan status tombol mic yang sudah ada di VPAD; protokol v1 tidak membawa audio mikrofon.
- Konversi stick `i16` ke rentang `[-1, 1]`. Konversi touch `u16` ke koordinat `[0, 1]` untuk `VPADController::update_touch()`. Touch dilepas ketika `touch_active=0` atau koneksi basi.
- Integrasikan setiap sampel motion yang valid saat paket diterima, dengan timestamp per sesi. `WiiUMotionHandler` menerima gyro dalam rad/s; wire memakai derajat/detik. Konversi sumbu Android yang telah didefinisikan di protokol ke orientasi VPAD diuji pada perangkat nyata. Polling controller dapat membaca snapshot terbaru tanpa membuang sampel motion antara dua poll.
- `has_motion()`, `has_position()`, dan `has_rumble()` mengikuti fitur yang dinegosiasikan dan state aktif. Motion Remote GamePad perlu aktif secara bawaan ketika fitur tersedia; pengguna masih dapat mematikannya di Input settings. Rumble harus berfungsi tanpa mengharuskan pengguna menaikkan slider Cemu dari nilai nol; intensitas akhir diatur aplikasi Android.
- `start_rumble()` dan `stop_rumble()` mengirim `RUMBLE` hanya untuk sesi yang menegosiasikan fitur tersebut. Kirim perubahan segera, refresh saat hidup sesuai protokol, dan kirim mati saat sesi dihentikan. Android juga punya TTL sebagai pengaman.
- Bila tidak ada `STATE` valid selama 250 ms, semua tombol, stick, dan touch menjadi netral. Bila sesi berubah atau Android berpindah alamat/port, buang paket lama dan reset integrasi motion.

## Hubungan video dan input

Video tetap memakai `GamePadSrtStreamer` yang sudah ada, kini diarahkan ke `Video URL` dengan `mode=caller`. Protokol input berjalan pada UDP terpisah. Kegagalan video tidak boleh mengubah paket input atau merusak profil controller. Jika build tidak memiliki GStreamer SRT atau backend bukan Vulkan, tampilkan kesalahan video sekali dan biarkan Input API tetap dapat dipakai. Stream video Cemu saat ini adalah H.264/MPEG-TS 854×480, nominal 60 fps, tanpa audio.

Tidak perlu menampilkan status koneksi di dialog Settings. Aplikasi Android sudah menampilkannya. Simpan kondisi input dan video secara internal untuk diagnostik dan tampilan ImGui di masa depan. Bila tampilan itu dibuat, tampilkan **satu status Remote GamePad**: `Connected` hanya ketika input menerima `STATE` yang masih segar dan video benar-benar tersambung; bila salah satu belum siap atau gagal, sebut `Input` atau `Video` beserta alasannya. Menu toggle tetap menunjukkan enable/disable, bukan status koneksi.

## Titik integrasi Cemu

- `src/gui/wxgui/MainWindow.cpp` dan `.h`: label menu, dialog endpoint/URI, toggle sesi, dan pesan kesalahan.
- `src/gui/wxgui/wxCemuConfig.cpp` dan `.h`: endpoint input, Video URL, encoder, dan preservasi nilai URI SRT lama; status aktif tetap hanya untuk sesi berjalan.
- `src/input/api/InputAPI.h`, `src/input/InputManager.cpp/.h`, `src/input/ControllerFactory.cpp`, `src/input/CMakeLists.txt`: enum, registrasi, pembuatan provider/controller, dan build.
- `src/input/api/RemoteGamePad/`: codec paket v1, UDP client provider, controller, validasi, timeout, dan rumble.
- `src/gui/wxgui/input/InputAPIAddWindow.cpp` serta `src/gui/wxgui/input/InputSettings2.cpp`: API baru terlihat dan device dapat dipilih saat offline; endpoint input dibaca dari Remote GamePad Settings.
- `src/input/emulated/VPADController.cpp`: mapping bawaan Remote GamePad, termasuk Home, Screen, dan Mic.
- `src/input/motion/MotionHandler.h` serta `src/input/emulated/VPADController.cpp`: gunakan jalur motion dan touch VPAD yang sudah ada.

## Urutan implementasi dan kriteria selesai

1. **Input API:** handshake, `STATE`, mapping VPAD, sentuh, motion, timeout, dan reconnect. Verifikasi terhadap Android yang sudah berjalan. `WELCOME` harus mengiklankan 180 Hz sesuai spesifikasi saat ini.
2. **Rumble:** `RUMBLE` hidup/mati dan refresh, lalu uji bahwa getaran berhenti pada disconnect atau TTL.
3. **UI:** dua label baru, dialog berisi dua alamat lengkap dan encoder, konfigurasi caller SRT, serta Input API yang dapat dipilih dalam profil. Tampilan status ImGui dikerjakan terpisah nanti.

Selesai bila tombol dan stick bekerja bersamaan dengan sentuh, Home/Screen/Mic masuk ke mapping yang benar, motion tidak terbalik, rumble hidup/mati, state netral setelah timeout, profil bertahan setelah restart, serta video dan input dapat pulih secara terpisah setelah koneksi terputus. Uji build dan diagnostik Visual Studio dilakukan dengan hasil ringkas sesuai aturan proyek.
