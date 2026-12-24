<div align="center">

[English](https://github.com/ebayybe/DemoScope/blob/main/CHANGELOG/en_CHANGELOG.md) · [Български](https://github.com/ebayybe/DemoScope/blob/main/CHANGELOG/bg_CHANGELOG.md) · [Magyar](https://github.com/ebayybe/DemoScope/blob/main/CHANGELOG/hu_CHANGELOG.md) · [Tiếng Việt](https://github.com/ebayybe/DemoScope/blob/main/CHANGELOG/vi_CHANGELOG.md) · [Ελληνικά](https://github.com/ebayybe/DemoScope/blob/main/CHANGELOG/el_CHANGELOG.md) · [Dansk](https://github.com/ebayybe/DemoScope/blob/main/CHANGELOG/da_CHANGELOG.md) · **Bahasa Indonesia** · [Español (España)](https://github.com/ebayybe/DemoScope/blob/main/CHANGELOG/es-ES_CHANGELOG.md) · [Español (Latinoamérica)](https://github.com/ebayybe/DemoScope/blob/main/CHANGELOG/es-419_CHANGELOG.md) · [Italiano](https://github.com/ebayybe/DemoScope/blob/main/CHANGELOG/it_CHANGELOG.md) · [繁體中文](https://github.com/ebayybe/DemoScope/blob/main/CHANGELOG/zh-TW_CHANGELOG.md) · [简体中文](https://github.com/ebayybe/DemoScope/blob/main/CHANGELOG/zh-CN_CHANGELOG.md) · [한국어](https://github.com/ebayybe/DemoScope/blob/main/CHANGELOG/ko_CHANGELOG.md) · [Deutsch](https://github.com/ebayybe/DemoScope/blob/main/CHANGELOG/de_CHANGELOG.md) · [Nederlands](https://github.com/ebayybe/DemoScope/blob/main/CHANGELOG/nl_CHANGELOG.md) · [Norsk](https://github.com/ebayybe/DemoScope/blob/main/CHANGELOG/no_CHANGELOG.md) · [Polski](https://github.com/ebayybe/DemoScope/blob/main/CHANGELOG/pl_CHANGELOG.md) · [Português (Portugal)](https://github.com/ebayybe/DemoScope/blob/main/CHANGELOG/pt-PT_CHANGELOG.md) · [Português (Brasil)](https://github.com/ebayybe/DemoScope/blob/main/CHANGELOG/pt-BR_CHANGELOG.md) · [Română](https://github.com/ebayybe/DemoScope/blob/main/CHANGELOG/ro_CHANGELOG.md) · [Русский](https://github.com/ebayybe/DemoScope/blob/main/CHANGELOG/ru_CHANGELOG.md) · [ไทย](https://github.com/ebayybe/DemoScope/blob/main/CHANGELOG/th_CHANGELOG.md) · [Türkçe](https://github.com/ebayybe/DemoScope/blob/main/CHANGELOG/tr_CHANGELOG.md) · [Українська](https://github.com/ebayybe/DemoScope/blob/main/CHANGELOG/uk_CHANGELOG.md) · [Suomi](https://github.com/ebayybe/DemoScope/blob/main/CHANGELOG/fi_CHANGELOG.md) · [Français](https://github.com/ebayybe/DemoScope/blob/main/CHANGELOG/fr_CHANGELOG.md) · [Čeština](https://github.com/ebayybe/DemoScope/blob/main/CHANGELOG/cs_CHANGELOG.md) · [Svenska](https://github.com/ebayybe/DemoScope/blob/main/CHANGELOG/sv_CHANGELOG.md) · [日本語](https://github.com/ebayybe/DemoScope/blob/main/CHANGELOG/ja_CHANGELOG.md)

</div>

# DemoScope v1.3.1

**Tema hari raya otomatis dan manual dengan pratinjau langsung.**

### Ditambahkan

- Di Pengaturan → Hari raya dan suasana, pilih otomatis, nonaktif, atau tema. Animasi, dekorasi, dan tanggal dapat diaktifkan, intensitas dapat diatur, dan bagian ini dapat direset. Reset global juga memulihkan pilihan ini.
- Tanggal otomatis memakai waktu setempat. Black Friday berlangsung dari Kamis keempat November hingga Cyber Monday. Tahun Baru Imlek memiliki tanggal untuk 2026–2032 dan tetap bisa dipilih manual setelahnya. Setelah periode berakhir, tanggal berikutnya tampil dalam format DD.MM. Saat tanggal dinonaktifkan, tanggal tetap ada di tooltip tema. Teks baru tersedia dalam 29 bahasa yang didukung.
- Tema diterapkan sebelum layar awal. Dekorasi tetap di header dan motif tengah disembunyikan pada layar sempit. Sorotan putusan tetap oranye. Nonaktif mengembalikan palet CS2.

### Diperbaiki

- Tema hari jadi memakai permukaan grafit dan detail logam. Penanda berdenyut dan berputar, sementara label harga berayun. Pengurangan gerakan menghentikan efek.

# DemoScope v1.3.0

**Layar pemuatan terlokalisasi, kontrol seluler, pemformatan angka, serta halaman masuk dan undangan yang diperbarui.**

### Ditambahkan

- **Layar pemuatan.** Muncul sebelum inisialisasi pada halaman yang didukung, lalu menghilang saat DemoScope siap. Pengaman 6 detik memulihkan halaman Valve jika inisialisasi macet.
- **Tampilan angka dan alat seluler.** Penghitung klip berlabel mendukung pemisah lokal, notasi ringkas dan ilmiah, nama bilangan besar, profil, dan kontrol sentuh.
- **Halaman masuk dan undangan.** Halaman saat keluar akun serta /vacnet/intro, /vacnet/join, dan /vacnet/acceptinvite memakai gaya dan terjemahan DemoScope.

### Diperbaiki

- **Posisi pemuatan.** Lapisan tetap berada di tengah area browser yang terlihat saat ukuran berubah, halaman digulir, atau layar diputar.
- **Layar sempit.** Header dan halaman undangan menyesuaikan lebar ponsel dan tablet.

# DemoScope v1.2.0

Rilis perlindungan mandiri: DemoScope kini menangani perubahan halaman VACNet alih-alih rusak di tengah proses, serta memberi tahu Anda dan pengembang tentang penyebabnya.

Penyempurnaan pengaturan, halaman undangan, dan teks putusan.

Pintasan, animasi, dan perbaikan pemuatan.

Dukungan untuk tugas satu pertanyaan VACNet.

Kompatibilitas dengan halaman peninjauan VACNet yang didesain ulang.

### Ditambahkan

- **Langkah penyiapan terisolasi.** Setiap langkah tata letak dan instalasi berjalan sendiri. Jika gagal, kegagalan dicatat dan langkah lainnya tetap berjalan.
- **Pencarian alternatif** untuk wadah video, wadah putusan, dan area pengiriman. Jika VACNet mengganti nama kelas wadah video, DemoScope menemukannya melalui elemen pemutar.
- **Penonaktifan yang aman.** Jika video atau formulir putusan tidak ada, atau lima langkah penyiapan atau lebih gagal, DemoScope membatalkan perubahannya sendiri, memulihkan footer VACNet, menyisakan jendela pengaturan, dan menampilkan pemberitahuan satu kali. Halaman antrean kosong tetap dikenali seperti sebelumnya dan tidak memicu penonaktifan.
- **Laporan diagnostik** (Settings → Diagnostics → Copy diagnostics): versi, waktu, bahasa, browser, jenis halaman dan tugas, 22 pemeriksaan elemen (`ok` / `MISSING`), kegagalan langkah, serta struktur halaman sebelum dan setelah DemoScope mengubahnya. Struktur hanya memuat tag, ID, dan kelas; tidak ada teks halaman. Jika clipboard diblokir, laporan muncul di kotak yang dapat dipilih.
- Tunggu hingga 2 s sebelum menilai halaman yang baru dimuat sebagian.

- **Tombol tutup halaman undangan.** Tanda × di sudut kartu kembali ke klip seperti “Done”.
- **Pintasan halaman undangan:** `Enter` menjalankan “Done”, `Esc` menutup halaman. Pintasan diabaikan saat tombol, tautan, kolom, dialog, atau daftar bahasa sedang fokus. Keduanya dapat diubah di Hotkeys, grup “Invite page”.
- **Konflik tombol berdasarkan halaman.** Halaman undangan tidak memiliki pemutar, jadi `Enter` / `Esc` di sana tidak lagi berbenturan dengan tombol yang sama di halaman peninjauan. Tombol pengaturan tetap berlaku global.
- **Scrollbar gelap dan tipis** pada pengaturan, jendela tambahan, dan daftar putusan, serta color-scheme gelap.

- **Jendela Hotkeys** (Settings → Hotkeys): seluruh 18 pintasan dapat diubah, dikelompokkan berdasarkan tindakan, disertai deskripsi dan tombol reset. “Reset all” meminta konfirmasi kedua.
  - **Penanganan konflik.** Jika tombol sudah dipakai, tindakan, grup, dan fungsinya ditampilkan; pilih Replace, Swap, atau Cancel.
  - `Esc` dapat ditetapkan dan tidak menutup jendela saat tombol sedang direkam. `Tab`, tombol modifier, Caps Lock, `F5`, `F11`, dan `F12` ditolak; `Shift` hanya diizinkan untuk tindakan tahan “Speed boost”.
  - Petunjuk di bawah video, lencana, dan tombol Continue/Cancel mengikuti pemetaan tombol.
- `Esc` membatalkan putusan yang menunggu konfirmasi dan langkah `Enter` pertama pada pengiriman dua tahap.
- **Jendela Animations** (Settings → Animations): enam gaya, pratinjau langsung, tiga kecepatan, dan sakelar aktif/nonaktif. Jika sistem meminta pengurangan gerakan, animasi dinonaktifkan.
- `Enter` dan `Esc` juga berfungsi saat tombol radio putusan sedang fokus.

- **Tugas satu pertanyaan.** VACNet terkadang menampilkan “Is the Subject cheating beyond a reasonable doubt?” dengan jawaban Cheating / Uncertain / No cheats seen. DemoScope mengenalinya dan beralih ke tata letak ringkas tanpa putusan cepat, kombinasi lanjutan, atau pengacak.
- Label putusan dengan bahasa DemoScope, lencana tombol `1–3`, dan pintasan terkait.
- **Indikator terkunci.** Uncertain dan No cheats seen terbuka setelah klip selesai. Kartu menampilkan waktu tersisa dan progres; opsi terkunci diredupkan, dan menekan tombolnya memutar bunyi kesalahan serta menggoyangkan kartu.
- Petunjuk di bawah video berubah menjadi `Enter` dan `1–3`; tombol putusan dibuat lebih tinggi.

- **Penjelasan bawaan DemoScope** untuk empat kategori putusan dalam seluruh 29 bahasa. Popover “?” kini tidak bergantung pada teks pertanyaan VACNet berbahasa Inggris yang muncul pada beberapa bahasa, misalnya Ukraina.

- **Tombol bantuan “?”** di samping AIM ASSIST, WALL HACK, AUTO BHOP, dan BOT membuka penjelasan. Tutup dengan mengeklik di luar, mengeklik lagi, atau menekan `Esc`. Tombol tidak menerima fokus keyboard agar `Enter` dan `Space` tetap berfungsi untuk peninjauan.

### Diubah

- **Jendela pengaturan didesain ulang.** Bagian diurutkan berdasarkan frekuensi penggunaan: Hotkeys, Animations, Sound effects, Local history, Footer, Diagnostics (ditambahkan di v1.2.0), Reset. Hotkeys dan Animations menampilkan ringkasan yang diperbarui saat pengaturan berubah.
- **Satu reset untuk semua.** Memulihkan suara, volume, pintasan, dan animasi; riwayat tetap disimpan.
- Tombol untuk membuka pengaturan kini diubah dari jendela Hotkeys.
- **Angka tombol dihapus dari teks konfirmasi putusan.** Ini mencegah teks seperti “2Not sure” dan “3No cheats seen”; lencana tombol kini digambar dengan CSS.
- Opsi 2 pada tugas satu pertanyaan kini berbunyi “Not sure” dengan sudut pandang orang pertama seperti kalimat VACNet.

- **Penyorotan frasa kunci dikembalikan** pada tombol putusan: frasa yang dicari dicetak tebal warna oranye, sedangkan “not” pada jawaban negatif berwarna biru lembut. Tombol terpilih tetap mudah dibaca.
- `normalizeVerdictLabels` kini hanya membuka pembungkus b sehingga markup penyorotan tetap ada.

Elemen HTML: `<b>`.

- Header portal dan kartu instruksi disembunyikan; penghitung klip disalin ke lencana header.
- Tombol Continue melekat di bawah panel agar tetap terlihat saat terjemahan panjang memperbesar daftar.

Selektor teknis: `.verdicts-container-inner`, `#submitbuttons`.

### Diperbaiki

- **“loading next clip” berlangsung lama** setelah pengiriman pada tugas satu pertanyaan: pemeriksaan kesiapan tidak lagi menunggu kolom `aimassist` yang tidak ada, menerima formulir putusan dan metadata media, dimulai lebih awal, serta menutup overlay secara senyap setelah 3 detik di halaman tanpa klip.
- Pintasan halaman (`Space`, `Enter`, dll.) tidak lagi memengaruhi halaman di balik dialog terbuka.

- Tombol Local history kini berukuran seperti lencana di sebelahnya, tidak membungkus teks, memendekkan label panjang, dan baris lencana membungkus alih-alih menyempit.

- **Teks putusan tetap menggunakan bahasa browser** setelah bahasa diubah di DemoScope. VACNet menggunakan parameter Steam `?l=`, sementara DemoScope sebelumnya hanya mengubah labelnya sendiri. Halaman peninjauan kini dibuka dengan `?l=` pilihan; halaman tanpa parameter diminta ulang sekali. Bahasa yang dipakai VACNet dibaca dari `l=` pada URL CSS dan skrip; batas satu percobaan mencegah loop pengalihan jika bahasanya tidak didukung.

- **`Space`, `M`, dan `F` tampak tidak berfungsi** karena VACNet / Video.js memproses tombol yang sama sekali lagi. DemoScope kini menangani tombol tersebut.
- Di Firefox, melepas `Space` tidak lagi mengeklik tombol pemutar yang sedang fokus.
- Pintasan pemutar tetap aktif saat radio putusan sedang fokus.

- **Panel hanya terbentuk sebagian** setelah perubahan VACNet: header portal, kartu instruksi, tata letak grid, hilangnya verdicts-container-inner, serta pemindahan submitbuttons memicu kesalahan `insertBefore`. Langkah `ensureReviewStructure` menormalkan markup agar tata letak lama dan baru berfungsi.

### Lokalisasi

- 6 string baru untuk diagnostik, hasil penyalinan, dan pemberitahuan penonaktifan dalam seluruh 29 bahasa.

- 12 string baru untuk ringkasan, reset, tindakan halaman undangan, dan “Not sure” dalam seluruh 29 bahasa.

Pengaturan CSS: `color-scheme: dark`.

Tombol “Done” juga menampilkan tombol yang ditetapkan.

- Jendela Hotkeys dan Animations (77 string per bahasa) kini diterjemahkan ke 27 bahasa lainnya; sebelumnya hanya tersedia dalam bahasa Inggris dan Rusia.

- Hotkeys dan Animations awalnya dibuat dalam bahasa Inggris dan Rusia; terjemahan lain ditambahkan di v1.2.0.

Enam gaya tersebut adalah pulse, breathe, ripple, heartbeat, orbit, dan blink.

- 5 string baru (label, judul, penjelasan, pesan terkunci) dalam seluruh 29 bahasa.

# DemoScope v1.0.0

Rilis publik pertama userscript DemoScope untuk halaman peninjauan CS2 VACNet.

### Ditambahkan
- Antarmuka 29 bahasa, pilihan bahasa otomatis, lima preset putusan cepat, dan 15 kombinasi lanjutan.
- Kontrol video per segmen, langkah per bingkai, akselerasi `Shift`, `Space` putar/jeda, `M` senyap, `F` layar penuh, dan pengiriman putusan dua tahap dengan `Enter`.
- Riwayat tinjauan lokal yang dapat diatur, impor/ekspor JSON, laporan HTML, dan penggabungan beberapa cadangan JSON.
- Halaman undangan yang ditingkatkan, pengaturan suara, pintasan pengaturan, penyembunyian nama akun, dialog aturan tinjauan, dan pengacak putusan opsional (nonaktif secara default).

### Privasi
- Tidak ada telemetri; pengaturan dan riwayat lokal tidak diunggah. Putusan dikirim ke VACNet melalui formulir situs biasa.
