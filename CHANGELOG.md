# Changelog

Semua perubahan penting pada project PawnStudio dicatat di file ini.

## [1.21.14] - 2026-12-04

### Diperbaiki

- Klik item PROBLEMS dari file di folder include project kini benar-benar membuka file itu (pencarian memakai path relatif workspace, lalu cadangan pencarian berdasarkan nama file), lalu lompat ke barisnya.

## [1.21.13] - 2026-12-04

### Diperbaiki

- Klik item PROBLEMS dari file lain (mis. file di folder include project) sekarang membuka file itu lalu lompat ke barisnya, tidak lagi lompat ke baris yang sama di file aktif. File yang tidak ditemukan menampilkan pesan singkat.

## [1.21.12] - 2026-12-04

### Diperbaiki

- Status bar lebih padat sehingga "PAWN" di kanan tidak terpotong. Di layar sempit, label indentasi/akhir baris disembunyikan.
- Ikon folder di tombol nama workspace diganti SVG supaya tampil di semua perangkat.

## [1.21.11] - 2026-12-04

### Diperbaiki

- Label indentasi/akhir baris di status bar tidak lagi terpotong dan "PAWN" di kanan selalu terlihat.

### Diubah

- Tombol nama workspace di bar atas berbentuk pill dengan ikon folder.

## [1.21.10] - 2026-12-04

### Diperbaiki

- Pill status compile kini berwarna sesuai hasil (hijau sukses, merah gagal) dan baris file terpilih di Explorer berlatar biru lembut, karena selector diselaraskan dengan gaya lama yang menimpanya.

## [1.21.9] - 2026-12-04

### Diperbaiki

- Urutan pemuatan CSS: tema modern sekarang dimuat paling akhir sehingga status bar, Explorer, tab, dan bar atas tidak lagi tertimpa gaya lama.

## [1.21.8] - 2026-12-04

### Diperbaiki

- Status bar dan baris file terpilih di Explorer sekarang benar-benar memakai tampilan modern (sebelumnya tertimpa gaya lama).

## [1.21.7] - 2026-12-04

### Diubah

- Explorer lebih modern: baris file dan folder membulat, file aktif berlatar biru lembut dengan garis di kiri, garis panduan di dalam folder, header Explorer dan Open Editors lebih rapi.

## [1.21.6] - 2026-12-04

### Diubah

- Status bar dibuat gelap dan tipis, status compile berupa pill berwarna (hijau sukses, merah gagal).
- Tampilan bar atas, activity bar, dan tab editor dikuatkan supaya tidak tertimpa gaya lama.

### Diperbaiki

- Label tab TERMINAL tidak lagi terpotong tombol Salin, tombol tutup panel lebih ringkas.

## [1.21.5] - 2026-12-04

### Diubah

- Tampilan aplikasi lebih modern: bar atas dengan tombol membulat, tab editor berbentuk kartu dengan garis biru di tab aktif, activity bar dengan ikon aktif berlatar lembut, breadcrumb dan status bar yang lebih tipis dan gelap.

## [1.21.4] - 2026-12-04

### Diubah

- Tampilan panel bawah dibuat lebih modern: tab berbentuk pill, item PROBLEMS berupa kartu, input terminal membulat, sudut panel membulat.

### Diperbaiki

- PROBLEMS tidak lagi freeze dan sekarang membaca daftar lengkap hasil compile (200 teratas ditampilkan, error lebih dulu).
- Label tab TERMINAL tidak lagi terpotong tombol Salin.

## [1.21.3] - 2026-12-04

### Ditambah

- Panel bawah ala VS Code dengan tab PROBLEMS, OUTPUT, dan TERMINAL.
- Tab PROBLEMS: daftar error/warning dari marker Monaco dan output pawncc, klik item untuk lompat ke baris. Badge error/warning di status bar membuka tab ini.
- Tab TERMINAL: shell interaktif (/system/bin/sh) lewat plugin native Shell, dengan riwayat perintah (panah atas/bawah), tombol ^C (restart shell) dan Clear. Tanpa PTY, jadi program interaktif penuh seperti vim belum didukung.

## [1.21.2] - 2026-11-29

### Dihapus

- Fitur Model Viewer dan Model Builder (render dan penyusun model 3D) beserta pustaka three.js dihapus dari aplikasi.

### Diubah

- Versi aplikasi naik ke 1.21.2.

## [1.21.1] - 2026-11-29

### Diperbaiki

- Model Builder: panel (Atur, Warna, Ekspor, dll) tidak lagi menutupi model. Tampilan kamera otomatis bergeser ke area yang tidak tertutup panel, dan ketukan untuk memilih bagian tetap akurat.
- Bar bawah Model Builder sekarang muat satu layar (7 tombol), dan label Wireframe dipersingkat menjadi Wire.

### Diubah

- Garis kuning penanda bagian terpilih lebih bersih (tidak lagi menampilkan semua segmen pada bentuk melengkung seperti torus).
- Panel Atur dibuat lebih ringkas.
- Versi aplikasi naik ke 1.21.1 (versionCode 72).

## [1.21.0] - 2026-11-28

### Ditambahkan

- Model Builder: tombol baru di Explorer untuk menyusun objek 3D dari bentuk dasar (cube, sphere, cylinder, cone, plane, torus). Bisa mengatur posisi, putaran, dan ukuran (tombol +/- atau ketik angka), mengganti warna, menggandakan atau menghapus bagian, memilih bagian dengan ketukan, wireframe, grid, serta undo dan redo. Sumbu mengikuti GTA SA (Z ke atas).
- Project Model Builder tersimpan otomatis di HP (buat, buka, hapus), dan bisa disimpan ke workspace sebagai file .psmodel.json.
- Generator kode AddSimpleModel (objek) dan AddCharModel (skin) dengan pengecekan batas ID. Ekspor .dff/.txd dan kirim ke server menyusul.

### Diubah

- Versi aplikasi naik ke 1.21.0 (versionCode 71).

## [1.20.2] - 2026-11-28

### Diperbaiki

- Model Viewer gagal terus dengan error "WebGL nggak tersedia" / "Cannot read properties of undefined (reading 'WebGLRenderer')". Penyebabnya three.js bentrok dengan loader AMD milik Monaco sehingga window.THREE tidak terpasang. Loader AMD sekarang dimatikan sementara saat three.js dimuat, dan kalau THREE tetap tidak terpasang, pesan errornya jelas.

### Diubah

- Versi aplikasi naik ke 1.20.2 (versionCode 70).

## [1.20.1] - 2026-11-28

### Diperbaiki

- Model Viewer gagal dengan pesan "WebGL nggak tersedia" di sebagian HP. Konteks WebGL sekarang dibuat sendiri secara bertahap (WebGL2 lalu WebGL1) tanpa atribut tambahan bawaan three.js. Kalau tetap gagal, pesan error menampilkan hasil pengecekan webgl2/webgl, versi WebView, dan error tiap percobaan.

### Diubah

- Versi aplikasi naik ke 1.20.1 (versionCode 69).

## [1.20.0] - 2026-11-28

### Ditambahkan

- Model Viewer: tombol baru di Explorer (ikon kubus) untuk membuka model 3D berformat .glb atau .gltf. Bisa diputar dan di-zoom dengan sentuhan, ada tombol Reset kamera, Wireframe, Grid, dan Putar otomatis, serta info jumlah mesh, triangle, vertex, dan dimensi. three.js dimuat hanya saat viewer dibuka dan dibundel di www/vendor/three, jadi tetap jalan offline. Dukungan file .dff dan .txd (model GTA SA) menyusul di versi berikutnya.

### Diubah

- Versi aplikasi naik ke 1.20.0 (versionCode 68).

## [1.19.6] - 2026-11-27

### Ditambahkan

- Pilihan bahasa English sekarang menerjemahkan hampir semua teks app: Pengaturan Lanjutan, panel Git, Cari & Ganti, Ekstensi, Cek HP, toolbar seleksi, dialog konfirmasi, serta pesan compile, upload, Python, dan Node.js. Pesan yang muncul belakangan (toast, output) ikut diterjemahkan otomatis. Dokumentasi autocomplete dan menu bawaan Monaco belum diterjemahkan.

### Diubah

- Tampilan Pengaturan Lanjutan dibuat senada dengan Pengaturan: bottom sheet dengan kartu per bagian, toggle bulat pengganti checkbox, dan dropdown bergaya baru.
- Versi aplikasi naik ke 1.19.6 (versionCode 67).

## [1.19.5] - 2026-11-27

### Ditambahkan

- Pilihan bahasa Indonesia dan English di Pengaturan, tersimpan otomatis (bawaan Indonesia). Terjemahan mencakup halaman Pengaturan serta tombol dan tooltip di title bar, Explorer, status bar, dan layar sambutan. Panel lain (Git, Python, Cari & Ganti, Cek HP) menyusul.

### Diubah

- Tampilan Pengaturan lebih modern: kartu per bagian (Tampilan, Bahasa, Compiler, Tentang), toggle Word Wrap, pilihan bahasa berbentuk tombol segmented, dan dropdown bergaya baru.
- Versi aplikasi naik ke 1.19.5 (versionCode 66).

## [1.19.4] - 2026-11-25

### Diperbaiki

- Cari di semua file sekarang membaca isi folder tanpa batas. Sebelumnya folder dengan lebih dari 3000 entri (misalnya scriptfiles atau models) dipotong diam-diam, sehingga file di dalamnya tidak ikut dicari dan tidak ikut diganti. Explorer tetap memakai batas 3000 supaya HP tidak kehabisan memori.
- Status pencarian sekarang memberi tahu kalau ada folder yang gagal dibaca atau batas 6000 file tercapai, bukan lewat diam-diam.

### Diubah

- Versi aplikasi naik ke 1.19.4 (versionCode 65).

## [1.19.3] - 2026-11-25

### Diperbaiki

- Cari di semua file tidak lagi melewatkan file besar secara diam-diam. Batas ukuran file dinaikkan dari 1 MB ke 20 MB, sehingga file seperti DIALOG.pwn (18.000+ baris) sekarang ikut dicari.
- Ganti Semua tidak lagi berhenti di file-file pertama saja. Batas 1000 hasil kini hanya membatasi tampilan daftar, sedangkan semua file yang cocok tetap ikut diganti.
- Status pencarian sekarang menampilkan jumlah file yang dilewati (gagal dibaca, biner, atau terlalu besar) dan jumlah file tambahan yang tidak tampil di daftar. Angka "file diperiksa" kini hanya menghitung file yang benar-benar dipindai.

### Diubah

- Tampilan HUD ala VS Code Dark Modern: warna sidebar dan editor, nama project sebagai pil di tengah title bar, activity bar lebih ramping dengan item aktif berkotak membulat, dan indikator compile sebagai badge di pojok kiri status bar.
- Panel Cari & Ganti ala VS Code: opsi Aa, ab, dan .* ada di dalam kotak input, tombol AB di kotak Ganti untuk Ganti Semua, dan filter ekstensi disembunyikan di balik tombol ⋯.
- Versi aplikasi naik ke 1.19.3 (versionCode 64).

## [1.19.2] - 2026-11-24

### Ditambahkan

- Toolbar seleksi mengambang: Potong, Salin, Tempel, Semua, Hapus baris, tombol tutup, dan jumlah baris terpilih. Muncul saat teks dipilih, atau saat tekan lama di editor tanpa seleksi.
- Handle seleksi bulat hijau di awal dan akhir teks terpilih, bisa digeser untuk menambah atau mengurangi seleksi. Editor ikut scroll saat handle ditarik ke tepi atas atau bawah.

### Diperbaiki

- Potong, Salin, dan Tempel sekarang benar-benar berfungsi di APK (lewat plugin Clipboard Capacitor).
- Tombol toolbar tidak lagi macet karena gesture scroll, dan toolbar tidak kelebaran di layar sempit.

### Diubah

- Menu konteks bawaan Monaco (Change All Occurrences, Cut, Copy, Paste, Command Palette) dihapus, diganti toolbar seleksi.
- Versi aplikasi naik ke 1.19.2 (versionCode 63).

## [1.19.1] - 2026-11-22

### Ditambahkan

- Tema editor baru "VS Code Dark Modern" (latar `#1f1f1f`), jadi pilihan teratas di Settings dan default untuk instalasi baru.
- Minimap di kanan editor dan nomor baris abu (baris aktif putih).

### Diubah

- Tampilan APK diperbarui ala VS Code Dark Modern: activity bar, Explorer + Open Editors, tab, breadcrumbs, dan status bar biru.
- Mode padat ala VS Code: top bar, activity bar, tab, breadcrumbs, dan status bar dikecilkan, font editor default 12px, biar area editor lebih luas.
- Titik spasi di editor sekarang hanya muncul saat teks dipilih (sebelumnya selalu tampil).
- Minimap tidak lagi dimatikan otomatis di layar sempit (HP portrait).
- Versi aplikasi naik ke 1.19.1 (versionCode 62).

### Diperbaiki

- Build APK tidak jalan karena `continue-on-error` dobel di `build.yml` (YAML tidak valid).

## [1.19.0] - 2026-11-19

### Ditambahkan

- PawnStudio versi PC/laptop (Windows): app desktop berbasis Electron yang memakai kode `www/` yang sama dengan APK. Rilis berupa ZIP (extract lalu jalankan) dan installer.
- Di versi PC: compile PAWN lewat `pawncc.exe` 3.10.10 yang dibundel, Git (MinGit dibundel), runtime Node.js dan npm dibundel (PC tidak perlu install Node), Python pakai Python 3 di PC, Library Manager, dan buka folder project langsung dari lokasi aslinya.
- Di versi PC: kalau jendela ditutup saat bot/proses masih jalan, app sembunyi ke tray dan proses lanjut.

### Diubah

- Workflow build desktop terpisah (`build-desktop.yml`), tidak mengganggu build APK.
- Versi aplikasi naik ke 1.19.0 (versionCode 61).

## [1.18.1] - 2026-11-15

### Diperbaiki

- Teks versi di dalam app (About dan `APP_VERSION`) sekarang ikut versi rilis, sebelumnya masih tertulis 1.18.0.
- Runner Python native: `sys.stdout` sekarang punya `encoding` dan `reconfigure()`, jadi script yang memanggilnya tidak crash lagi.
- `input()` di runner native sekarang menampilkan pesan yang jelas sebelum `EOFError`, bukan gagal tanpa keterangan.
- Versi Python dan tag wheel di pip app sekarang mengikuti interpreter yang berjalan, tidak lagi dikunci ke 3.11. Ini syarat supaya upgrade Python berikutnya tidak membuat `pip install` menolak semua paket.

### Diubah

- Paket bawaan APK diberi batas versi mayor (`discord.py<3`, `aiohttp<4`, `requests<3`) supaya build tidak pecah gara-gara rilis mayor baru.
- Versi aplikasi naik ke 1.18.1 (versionCode 59).

## [1.18.0] - 2026-11-13

### Ditambahkan

- pip di dalam app. Tombol npm di Explorer sekarang juga menerima `pip install nama_paket`, `pip uninstall`, `pip list`, dan `pip install -r requirements.txt`. Paket dipasang ke folder privat app dan langsung bisa di-import.
- Yang bisa dipasang: paket Python murni dari PyPI dan paket native yang punya wheel Android arm64 (Python 3.11) di repo Chaquopy. Paket yang butuh kompilasi tidak didukung.
- Script yang meng-import paket hasil pip otomatis jalan lewat Python native.

### Diubah

- Versi aplikasi naik ke 1.18.0 (versionCode 58). `packaging` ikut dibundel buat resolver pip.

## [1.17.0] - 2026-11-13

### Ditambahkan

- Python native di dalam APK (Chaquopy, Python 3.11). Script yang `import discord`, `aiohttp`, atau `requests` sekarang jalan native, jadi bot Discord (`discord.py`) bisa dijalankan langsung dari app. Kode Python lain tetap jalan lewat Pyodide seperti biasa.
- `discord.py`, `aiohttp`, `requests`, dan `certifi` ikut dibundel di APK.
- Script Python native jalan di proses terpisah (`:py`) lewat foreground service, dengan notifikasi dan tombol Stop. Stop mematikan prosesnya, jadi bot yang nge-block tetap berhenti.
- Output live di panel Output, log tersimpan, dan UI tersambung lagi ke proses yang masih jalan setelah app dibuka ulang.
- Paksa mode manual dengan komentar `# ps:native` atau `# ps:web` di file Python.
- Contoh bot Discord di `docs/examples/discord_bot.py`.

### Diubah

- Versi aplikasi naik ke 1.17.0 (versionCode 57). Ukuran APK bertambah karena runtime Python ikut dibundel.
- Workflow build memasang Python 3.11 (dipakai Chaquopy waktu build).

## [1.16.7] - 2026-11-01

### Diperbaiki

- Cari & Ganti semua file (mode regex): pola dengan `^` atau `$` sekarang ketemu di baris mana pun, tidak cuma di awal atau akhir file.
- Ganti Semua sekarang bekerja per baris, sama seperti Cari, jadi pola `^` dan `$` ikut terganti dan pola seperti `\s` tidak lagi menyambung antar baris.
- Daftar RECENT di layar awal: nama file dengan karakter `<`, `>` atau `&` tidak lagi merusak tampilan.
- Membuka file: isi dibaca apa adanya. Sebelumnya semua baris dipaksa jadi LF dan newline ditambahkan di akhir file, jadi file CRLF (mis. gamemode dari Windows) berubah seluruhnya saat disimpan dan muncul di Git sebagai perubahan penuh.
- package-lock.json ikut sinkron ke versi aplikasi (sebelumnya tertinggal di 1.16.1).

### Diubah

- Versi aplikasi naik ke 1.16.7 (versionCode 56).

## [1.16.6] - 2026-10-26

### Diperbaiki

- Cari & Ganti semua file: file .py (juga .ts, .tsx, .jsx, .java, .kt, .gradle, .properties, .toml, .csv) sekarang ikut dicari saat kolom ekstensi kosong.
- Hasil pencarian tidak lagi basi: cache isi file dibatasi 30 detik dan daftar file 60 detik.
- Ganti per baris di mode regex sekarang benar untuk pola dengan lookahead atau anchor, dan mendukung $1, $& serta $<nama>.
- Pola regex yang cocok dengan teks kosong ditolak sebelum mencari.
- Mengganti isi file yang sedang terbuka di editor sekarang bisa di-undo, dan cache yang melewati batas tidak lagi menyisakan isi lama.
- Ganti Semua memberi peringatan bila hasil dibatasi, menampilkan progres, dan melaporkan file yang gagal.

### Diubah

- Tampilan panel: opsi berlabel jelas, kolom ekstensi di baris sendiri, tombol Ganti Semua nonaktif sampai ada hasil, panah buka/tutup per file, hasil terurut per path, dan teks petunjuk di awal.
- Ganti per baris hanya memindai ulang file itu, jadi daftar hasil tidak lagi kembali ke atas.
- Versi aplikasi naik ke 1.16.6 (versionCode 55).

## [1.16.5] - 2026-10-26

### Diubah

- Python: tombol Run langsung menjalankan kode tanpa dialog.
- Python: `input()` sekarang interaktif lewat kolom isian di panel Python Output. Program meminta nilai satu per satu dan dijalankan ulang dari awal setiap nilai dikirim, jadi kode yang memakai random atau waktu bisa menghasilkan keluaran berbeda di tiap pengulangan.
- Versi aplikasi naik ke 1.16.5 (versionCode 54).

## [1.16.4] - 2026-10-26

### Diubah

- Python: tombol Run langsung menjalankan kode tanpa dialog input. Dialog "Program ini pakai input()" dari 1.16.3 dihapus.
- Python: program yang memanggil `input()` berhenti dengan EOFError dan pesan penjelasan, karena input interaktif belum didukung.
- Versi aplikasi naik ke 1.16.4 (versionCode 53).

## [1.16.3] - 2026-10-26

### Diperbaiki

- Python: `input()` sekarang berhenti dengan EOFError saat nilai input habis, tidak lagi berputar tanpa akhir.
- Python: setiap run memakai namespace baru, jadi variabel dan import dari run sebelumnya tidak bocor ke run berikutnya.

### Ditambahkan

- Python: dialog input muncul sebelum run bila kode memakai `input()` (nilai dipisahkan dengan |).
- Git: daftar cabang, buat cabang baru, dan pindah cabang. Ketuk nama cabang di header panel Git.
- Git: tombol Buang untuk membatalkan perubahan file terpilih (file yang belum dilacak dihapus permanen, dengan konfirmasi).
- Versi aplikasi naik ke 1.16.3 (versionCode 52).

## [1.16.2] - 2026-10-26

### Diperbaiki

- Status bar di layar portrait tidak lagi saling tumpuk (badge warning dan info indentasi); sekarang tampil dalam dua baris.
- Activity bar di layar landscape: scrollbar dan efek overscroll/refresh dihilangkan, dan tombol dikecilkan supaya muat.
- Chip nama project di header mengikuti lebar teks dan dipotong dengan ellipsis bila terlalu panjang; tanda "—" di depan nama dihapus.
- Sidebar yang ditutup tidak lagi membocorkan tombol refresh/collapse ke atas activity bar di layar landscape.
- Tinggi status bar di layar portrait dikunci untuk dua baris sehingga teks tidak terpotong.
- Versi aplikasi naik ke 1.16.2 (versionCode 51).

## [1.16.1] - 2026-10-23

### Diubah

- Layar awal: logo PawnStudio menggantikan ikon file generik, plus tombol baru "Buka Folder" dan "Git".
- Explorer: file aktif di OPEN EDITORS sekarang abu-abu halus, sehingga sorotan biru tebal hanya ada di pohon file (WORKSPACE) dan tidak lagi dobel.
- Status bar: menampilkan indentasi (Spasi/Tab) dan akhir baris (LF/CRLF) file aktif. Di layar sempit (maks 480 px) nama file di status bar disembunyikan karena sudah ada di tab.
- Minimap otomatis dimatikan di layar sempit (di bawah 480 px) walau diaktifkan di Pengaturan, dan dinyalakan lagi saat layar melebar, supaya area kode lebih luas.
- Versi aplikasi naik ke 1.16.1 (versionCode 50).

## [1.16.0] - 2026-10-22

### Ditambahkan

- Preview HTML: hot-reload CSS. Mengedit atau menyimpan file CSS yang dipasang lewat `<link>` langsung mengganti gayanya di preview tanpa memuat ulang halaman, jadi state JavaScript, isi form, dan posisi scroll tetap. Perubahan HTML, file `@import`, atau `<style>` inline tetap memuat ulang penuh.
- Preview HTML: `localStorage` dan `sessionStorage` sekarang jalan di preview. `localStorage` disimpan per folder halaman dan tetap ada setelah preview dimuat ulang atau aplikasi ditutup (maks 1 MB); `sessionStorage` direset setiap preview dibuka.
- Preview HTML: tombol menu (⋯) untuk memilih ukuran layar (Otomatis, HP 375 px, Tablet 768 px, Desktop 1280 px, diskala agar muat), plus "Reset localStorage & sessionStorage".

### Diperbaiki

- Preview HTML: `<link rel="stylesheet">` yang dijadikan `<style>` tidak lagi kehilangan atribut `media`, `id`, dan `data-*`.
- Preview HTML: `<script nomodule>` tidak lagi ikut berjalan, dan `id`/`data-*` pada script ikut terbawa.
- Preview HTML: `@import` lokal di CSS sekarang dimuat (maks 5 tingkat, termasuk `@import ... media`), dengan peringatan jika berputar atau file tidak ditemukan.
- Preview HTML: `srcset`, `poster` video, dan `style="...url()..."` lokal sekarang ikut dimuat, sehingga gambar tidak rusak di layar berdensitas tinggi.
- Preview HTML: form yang dikirim tanpa `preventDefault()` tidak lagi membuat preview kosong atau ter-reset diam-diam; pengiriman diblokir dengan pesan di panel Output.

### Diubah

- Versi aplikasi naik ke 1.16.0 (versionCode 49).

## [1.15.2] - 2026-10-21

### Diperbaiki

- Mode open.mp: kode yang memakai `<open.mp>` atau `<omp_*>` di modul gamemode (bukan di file utama) sekarang ikut dikenali, jadi compile tidak lagi salah mode. Pemindaian hanya mencakup folder file yang dicompile, bukan folder library.
- Preflight: string yang bersambung ke baris berikutnya dengan backslash di ujung baris tidak lagi dilaporkan "belum ditutup", sehingga laporan palsu berantai (kurung tidak cocok) ikut hilang.

### Diubah

- Rapikan indentasi baris `-i` include di jalur compile SA-MP klasik (perilaku tidak berubah).
- Versi aplikasi naik ke 1.15.2 (versionCode 48).

## [1.15.1] - 2026-10-16

### Ditambahkan

- Dukungan Python (.py): file .py dikenali sebagai bahasa Python di editor lengkap dengan syntax highlighting dan indentasi 4 spasi.
- Jalankan Python langsung di app (Python 3.12 lewat Pyodide 0.26.4, tanpa internet) dengan tombol Run di top bar.
- Panel Python Output: hasil print, error berwarna merah, tombol Stop, Clear, dan tutup. Menampilkan durasi eksekusi di akhir.
- Python berjalan di Web Worker, jadi editor tidak macet dan kode yang menggantung (misalnya while True) bisa dihentikan dengan Stop.
- Tombol Run langsung menjalankan kode tanpa dialog. input() menerima baris kosong, jadi program tidak berhenti dengan EOFError.
- Pesan error yang jelas saat import library non-stdlib (hanya modul bawaan Python yang tersedia offline).
- Pyodide ikut dibundel ke APK otomatis lewat GitHub Actions (ukuran APK bertambah sekitar 10 MB).

### Diubah

- Traceback Python hanya menampilkan baris dari kode pengguna, tanpa baris internal Pyodide.
- Tombol Run Python mengambang dihapus; Run lewat tombol di top bar. Tombol Stop nonaktif kalau tidak ada proses berjalan.
- README: tambah fitur Python dan item roadmap Python.
- Versi aplikasi naik ke 1.15.1 (versionCode 47).

## [1.15.0] - 2026-10-13

### Ditambahkan
- Include bawaan APK (tanpa perlu memasang): sscanf2, YSI, streamer, a_mysql, zcmd, I-ZCMD, Pawn.CMD, Pawn.RakNet, crashdetect, amx_assembly, weapon-config. Otomatis masuk jalur include compiler dengan prioritas paling bawah, jadi versi milik proyek tetap menang.
- Panel Ekstensi (ikon puzzle di activity bar): snippet, tema editor, dan paket include dalam format JSON. Pasang dari file atau repo GitHub (`pawnstudio-extension.json`), aktif/nonaktif, hapus. Ekstensi hanya berisi data dan tidak menjalankan kode.
- Ekstensi bawaan: SA-MP Snippets dan Tema Tambahan (Nord, Tokyo Night, Solarized Dark, GitHub Dark).
- Dokumentasi format ekstensi: `docs/EXTENSIONS.md`.
- Panel Ekstensi: kolom pencarian "Cari ekstensi" yang menyaring daftar saat mengetik, dan ikon kotak berwarna per ekstensi (`www/ext-vscode.js`).

### Diubah
- Katalog Manajer Library: zcmd dan crashdetect memakai repo yang masih ada, I-ZCMD ditambahkan, a_mysql dipindah ke bawaan APK.
- Backslash pada `#include` di library bawaan dinormalisasi agar YSI dkk compile di Android.
- Tampilan seluruh app dibuat mirip VS Code (Dark+) lewat `www/vscode-theme.css`: warna editor, sidebar, activity bar, tab, breadcrumb, dan status bar biru.
- Top bar: tombol jadi ikon polos tanpa kotak dan lebih rapat. Activity bar: penanda aktif berupa garis putih di kiri.
- Explorer: header seksi bergaya VS Code, baris lebih rapat, garis panduan indentasi folder, tombol aksi baru muncul saat disentuh.
- Tab: titik putih untuk file yang belum disimpan, tombol tutup lebih rapi.
- Welcome screen: tombol bergaya link biru rata kiri, daftar Recent bergaya VS Code.
- Panel Ekstensi, Pengaturan, dan panel Output mengikuti gaya VS Code (baris rapat, tombol biru kecil, tag berbentuk pil).

## [1.14.3] - 2026-10-13

### Ditambahkan
- Manajer Library / Include: tombol buku di header Explorer. Pasang include dari GitHub langsung ke `pawno/include` proyek aktif (SA-MP stdlib, sscanf2, YSI, Streamer, MySQL, zcmd, Pawn.CMD, Pawn.RakNet, crashdetect, amx_assembly, weapon-config).
- Repo kustom (`owner/repo`) untuk memasang include dari repo mana pun.
- Cek pembaruan dan Hapus per library; versi tercatat di `pawno/.pawnstudio-libs.json`.
- Hanya file `.inc` yang diekstrak (folder test/example/docs dilewati) dan struktur folder library dipertahankan.

## [1.14.2] - 2026-10-13

### Fixed
- Cek HP: tips merek HP (Samsung, Xiaomi, dan lainnya) sekarang berupa info biasa dan tidak dihitung sebagai catatan. Sebelumnya ringkasan di HP merek itu selalu "Sebagian fitur terbatas" walau semua izin sudah aktif.
- Cek HP: nama merek ditulis dengan huruf awal besar (Samsung, bukan samsung).

## [1.14.1] - 2026-10-13

### Added
- **Cek Kompatibilitas HP** (Pengaturan, tombol **Cek HP**). Menampilkan info HP (merek, model, versi Android, arsitektur CPU, RAM, sisa penyimpanan) dan status tiap fitur: compiler PAWN, Node.js, Git, serta izin akses semua file, notifikasi, dan penghematan baterai. Setiap izin yang belum aktif punya tombol langsung ke pengaturan sistemnya.
- Compiler PAWN dan Node.js benar-benar dijalankan sebentar saat pengecekan, jadi hasilnya menunjukkan apakah binary-nya bisa jalan di HP itu, bukan sekadar file-nya ada.
- Tombol **Salin laporan** untuk membagikan hasil pengecekan, misalnya saat melapor bug.
- Tips khusus untuk merek HP yang sering mematikan aplikasi di latar belakang (Xiaomi, Oppo, Vivo, Samsung, dan lainnya).

## [1.14.0] - 2026-10-13

### Fixed
- **Tema tambahan (Monokai, Dracula, One Dark, AMOLED Black, Light) tidak lagi kembali ke bawaan setelah app ditutup dan dibuka lagi.** Pilihan tema sekarang tetap menang walau Pengaturan app menerapkan ulang tema bawaan.
- Memilih **Bawaan app** di tema tambahan sekarang langsung berlaku, tanpa restart.
- **Git: commit hanya memasukkan file yang dicentang.** Sebelumnya file lain yang sudah ter-stage ikut masuk ke commit.
- **Git: Push dan Pull punya timeout 60 detik** dan jalan di thread terpisah, jadi koneksi yang macet tidak lagi menggantung dan menahan fitur lain (simpan file, compile).
- Git: nama file yang mengandung `..` (mis. `a..b.pwn`) tidak lagi ditolak saat commit.

### Changed
- Tema tambahan sekarang mengubah seluruh tampilan app (top bar, sidebar, bar kiri, tab, breadcrumb, status bar, panel output, pengaturan), bukan hanya editor.
- Warna editor lebih lengkap: nomor baris, kursor, gutter, minimap, panel saran, dan garis indent mengikuti tema.

## [1.13.0] - 2026-10-12

### Added
- **Node.js tetap jalan di latar belakang**. Bot atau script yang dijalankan dari PawnStudio tidak lagi mati waktu app ditutup, di-swipe dari recent apps, atau layar mati.
  - Berjalan lewat foreground service dengan notifikasi permanen **"Node.js berjalan"** dan tombol **Stop** langsung di notifikasi.
  - Memakai wake lock supaya CPU tidak tidur selama proses berjalan.
  - Buka app lagi: UI tersambung ulang ke proses yang masih jalan dan menampilkan log yang sudah lewat (sampai 64 KB terakhir). Kalau prosesnya sudah selesai selagi app ditutup, hasilnya (kode keluar dan durasi) ikut ditampilkan.
  - Saat pertama kali menjalankan Node, app menawarkan izin **abaikan optimasi baterai** supaya Samsung, Xiaomi, dan merek lain tidak mematikan prosesnya.
  - Android 13 ke atas meminta izin notifikasi.

### Changed
- Proses Node/npm sekarang dipegang `NodeSession` (tidak lagi terikat ke Activity), jadi menutup app tidak menghentikannya. Hentikan lewat tombol Stop di app atau di notifikasi.

## [1.12.0] - 2026-10-12

### Added
- **Pilihan Versi SA-MP** di Pengaturan: `0.3.DL-R1` (bawaan), `0.3.7-R2-1`, dan `0.3.7-R3`. Untuk 0.3.7, fungsi khusus 0.3.DL (`AddCharModel`, `AddSimpleModel`, `AddSimpleModelTimed`, `FindModelFileNameFromCRC`, `FindTextureFileNameFromCRC`, `RedirectDownload`) dianggap tidak ada, sehingga pemakaiannya langsung error saat compile, bukan baru bermasalah di server. Tidak berlaku di mode open.mp.

## [1.11.0] - 2026-10-12

### Added
- **Emmet** untuk file HTML dan CSS. Ketik singkatan seperti `ul>li*3` lalu expand untuk menghasilkan struktur otomatis.
- Tombol **Fmt** di toolbar simbol untuk merapikan kode.
- **Auto-complete PAWN** dari isi project: `native`, `stock`, `define`, dan `enum` ikut disarankan saat mengetik.
- **Git di dalam aplikasi** (JGit):
  - Baca saja: status file, cabang, dan riwayat commit.
  - Akun, inisialisasi repo, dan commit file yang dipilih.
  - Atur remote, push, dan pull dengan token GitHub.
- **Cari & Ganti di semua file**, dibuka lewat ikon 🔍 di bar kiri:
  - Cari kata atau kalimat di seluruh file project, hasil dikelompokkan per file dengan nomor baris. Ketuk hasil untuk langsung membuka file dan lompat ke barisnya.
  - Opsi huruf besar/kecil (Aa), kata utuh (ab), dan regex (.*), serta filter ekstensi (contoh `.pwn,.inc`, atau `*` untuk semua tipe file).
  - **Ganti** per hasil dan **Ganti Semua** dengan konfirmasi sebelum diubah.
  - Pencarian berjalan paralel, hasil muncul langsung selagi mencari, ada tombol **Stop** dan indikator progres. Isi file di-cache sementara supaya pencarian berikutnya lebih cepat.
  - Folder `.git`, `node_modules`, dan file biner dilewati.
- **Flag compiler tambahan** di Pengaturan (contoh `-d3 -;+ -(+`). Hanya flag aman yang diteruskan ke compiler: `-d0..3`, `-;`, `-(`, `-O0..3`, `-v0..2`, `-w<nomor>`, dan `-E`. Flag lain, termasuk `-i` dan `-o`, diabaikan.

### Changed
- Mode SA-MP/DL: include milik project sekarang didahulukan atas include bawaan aplikasi, sama seperti mode open.mp. Gamemode yang membawa include sendiri tidak lagi tertimpa.

## [1.10.0] - 2026-10-11

### Added
- Preview untuk project HTML. Buka file `.html`, lalu ketuk tombol Preview (ikon mata) atau tombol ▶. File `style.css` dan `script.js` yang di-link dengan `<link href>` dan `<script src>` otomatis digabung, dan isi editor yang belum disimpan ikut terpakai.
- Mode **Split**: editor di atas, preview di bawah. Editor menyusut mengikuti preview, sehingga kursor tidak tertutup. Tombol **Penuh** / **Split** untuk berpindah mode, dan pilihan terakhir diingat.
- Preview live: berubah otomatis sekitar 0,7 detik setelah berhenti mengetik, tanpa perlu menyimpan. Posisi scroll dipertahankan. Hanya file yang dipakai halaman tersebut yang memicu muat ulang.
- Gambar lokal tampil di preview, baik lewat `<img src>` maupun `url()` di CSS (PNG, JPG, GIF, WebP, SVG, ICO, BMP, AVIF; maksimal 4 MB per gambar).
- Navigasi antar-halaman HTML: link seperti `<a href="about.html">` dibuka di dalam preview, dengan tombol **‹** untuk kembali.
- Tombol **Output** di bar preview untuk menampilkan atau menyembunyikan panel Output. Preview menyesuaikan tingginya dan tidak lagi tertutup panel.
- `console.log`, `console.warn`, `console.error`, dan error JavaScript dari preview tampil di panel Output (bisa disalin dengan tombol Salin).
- Native: metode `readFileBase64` di `NativeStoragePlugin`, dibatasi di dalam folder workspace dan maksimal 4 MB.
- Ekstensi `.htm` dikenali sebagai HTML.

### Changed
- `console.log` biasa dari preview tidak lagi memunculkan panel Output sendiri. Hanya error yang membukanya.
- Tombol ▶ pada file `.js`, `.pwn`, dan file lain tetap menjalankan Node atau compiler seperti sebelumnya. Hanya file `.html` yang diarahkan ke preview.

### Fixed
- CSS yang berisi teks `</style>` di dalam string tidak lagi memotong blok style saat preview.

### Catatan
- Preview berjalan di iframe sandbox tanpa akses ke file maupun plugin aplikasi, sehingga `localStorage` dan `fetch` ke file lokal tidak tersedia di dalam preview.
- Link ke situs luar tidak dibuka, hanya dicatat di panel Output. Form yang dikirim ke halaman lain belum didukung.
- Setiap muat ulang mengulang halaman dari awal, jadi isi form dan state JavaScript di dalam preview ikut tereset.
- Library dari internet (CDN, Google Fonts) hanya termuat kalau HP sedang online.

## [1.9.0] - 2026-10-10

### Added
- Tombol "Salin" di header panel Output untuk menyalin seluruh isi output sekaligus, berguna untuk menempel error ke chat. Tombol berubah jadi "Tersalin ✓" saat berhasil. Baris lama yang sudah terbuang karena batas panel tidak ikut tersalin.

### Changed
- Teks di panel Output dipaksa bisa di-select (`user-select: text`).
- Nomor versi diperbarui ke 1.9.0 di Pengaturan, Pengaturan Lanjutan, `package.json`, dan `build.gradle`.

## [1.8.9] - 2026-10-10

### Fixed
- Addon native Node (misalnya `@napi-rs/canvas`) gagal dimuat dengan `cannot locate symbol "napi_unwrap"`. `libnode.so` sekarang di-preload secara global saat Node diluncurkan, sehingga addon bisa menemukan simbol Node-API.

## [1.8.8] - 2026-10-10

### Fixed
- Nomor versi di Pengaturan sekarang sesuai dengan versi APK.

## [1.8.7] - 2026-10-10

### Fixed
- Modul native (file `.node`, misalnya `@napi-rs/canvas`) yang berada di storage bersama (`/storage/emulated/0/...`) sekarang bisa dimuat. Android menolak `dlopen` dari lokasi itu, jadi file `.node` otomatis disalin sekali ke folder internal app lalu dimuat dari sana.

## [1.8.6] - 2026-10-10

### Fixed
- Bot discord.js yang memakai `@discordjs/builders` tidak lagi crash dengan `Invalid regular expression ... Invalid property name in character class`. Preload shim sekarang mengganti semua Unicode property escape (`\p{L}`, `\p{Ll}`, `\p{Lm}`, `\p{Lo}`, `\p{N}`, `\p{Nd}`, script Devanagari/Thai, dan sejenisnya) di semua modul, bukan cuma beberapa yang ketemu sebelumnya.

## [1.8.5] - 2026-10-10

### Fixed
- Lanjutan 1.8.4: runtime Node di APK tidak mendukung `\p{...}` sama sekali, jadi `\p{Letter}` dan `\p{Number}` di `discord-api-types` juga ikut diganti ke range Unicode setara. Bot discord.js sekarang bisa dimuat tanpa `Invalid regular expression`.

## [1.8.4] - 2026-10-10

### Fixed
- Bot discord.js tidak lagi crash dengan `SyntaxError: Invalid regular expression ... Invalid property name in character class` saat memuat `discord-api-types`. Runtime Node di APK tidak mendukung Unicode script property `\p{sc=Deva}` dan `\p{sc=Thai}`, jadi regex itu otomatis diganti ke range Unicode setara sebelum modul dikompilasi (lewat preload shim).

## [1.8.3] - 2026-10-10

### Fixed
- Error Node.js yang tidak tertangkap (misalnya modul tidak ditemukan, atau promise ditolak tanpa catch) sekarang tampil di panel Output. Sebelumnya prosesnya keluar dengan kode 1 tanpa pesan apa pun.
- Pesan stderr (console.error) tidak lagi hilang kalau stderr tidak tersambung ke panel Output.

## [1.8.2] - 2026-10-10

### Fixed
- Petunjuk "Tidak ada output sama sekali" sekarang menghitung baris output yang tidak kosong, jadi tetap muncul walau Node hanya mengeluarkan spasi atau baris kosong.

## [1.8.1] - 2026-10-10

### Added
- Diagnostik exit Node.js: kalau script keluar lewat process.exit(kode) dengan kode bukan 0, panel Output menampilkan dari file dan baris mana process.exit() dipanggil. Berguna buat nemuin script yang keluar diam-diam (misalnya validasi config tanpa pesan).
- Petunjuk di panel Output kalau Node keluar dengan error tanpa output sama sekali.

## [1.8.0] - 2026-10-10

### Added
- npm di dalam app. Tombol npm di header Explorer: ketik perintah, contoh `install discord.js`, `uninstall express`, `ls`, `init`. npm 10 (JavaScript murni) dibundel di APK dan dijalankan lewat runtime Node.js yang sama, jadi tidak perlu Termux. Paket masuk ke node_modules di folder project aktif dan langsung bisa di-require dari file .js. Explorer dimuat ulang otomatis setelah npm selesai.
- package.json dibuat otomatis kalau belum ada, supaya paket tidak terpasang di folder induk.
- Workflow build.yml membundel npm ke assets APK saat build.

### Changed
- Perintah npm dibatasi: install, i, add, uninstall, remove, rm, update, ls, list, init. Nama paket hanya dari registry npm (tanpa URL atau path). Script lifecycle (preinstall/postinstall) dimatikan dan symlink .bin tidak dibuat, karena Android tidak punya /bin/sh dan penyimpanan eksternal tidak mendukung symlink.
- Label status bar untuk Node/npm dipersingkat (contoh: "✓ Node OK (0.7s)") supaya tidak memotong nama file dan bahasa.
- Tombol di header Explorer diperkecil sedikit supaya kelima tombol (termasuk npm) muat.

### Known Issues
- Paket yang butuh kompilasi native (node-gyp) tidak bisa dipasang. Paket JavaScript murni seperti discord.js dan express adalah target utamanya.
- Butuh internet saat npm install. Belum diuji di perangkat.

## [1.7.0] - 2026-10-09

### Added
- Menjalankan Node.js langsung di dalam app. Runtime Node.js 18 (nodejs-mobile, arm64-v8a) ikut tertanam di APK, jadi tidak perlu Termux atau setup apa pun. Tekan Run di file .js/.mjs/.cjs, output tampil live di panel Output, tekan tombol yang sama lagi (berubah jadi Stop) untuk menghentikan. Proses jalan di folder project aktif.
- Plugin native NodeRunner (status, run, stop) dan launcher android/native/nodeexec.c.
- Workflow build.yml menyiapkan runtime Node.js otomatis saat build (unduh libnode.so, strip, build launcher dengan NDK).

### Changed
- Tombol Run di file Node.js sekarang benar-benar menjalankan file, bukan lagi menampilkan petunjuk. File .ts tetap menampilkan petunjuk (compile ke .js dulu).
- Ukuran APK bertambah karena runtime Node.js ikut dibundel.

### Known Issues
- Hanya arm64-v8a dan Node.js 18; npm belum tersedia (node_modules yang sudah ada di folder project tetap bisa di-require).
- Sebagian modul bawaan yang butuh akses sistem Android (misalnya os.networkInterfaces) bisa gagal. Belum diuji di perangkat.

## [1.6.0] - 2026-10-09

### Added
- Icon folder & file berwarna ala Material Icon Theme (icons.js): gamemodes, filterscripts, plugins, scriptfiles, npcmodes, database, logs, compiled, dan lainnya punya warna + simbol sendiri. File .pwn, .inc, .amx, .dll, .so, .bat, .cfg, .json, .zip, .png juga punya icon sendiri.
- Tombol "..." di tiap item Explorer buat nampilin Rename dan Hapus.
- Dukungan penulisan Node.js: file .mjs, .cjs, dan .ts dikenali. Auto-complete dan hover untuk require/process/Buffer dan modul bawaan Node (fs, path, os, http, https, events, util, child_process, url, crypto, readline), termasuk alias node:. Tipe dimuat hanya saat file JS/TS dibuka.
- Snippet Node.js: req, reqfs, readfile, httpserver, express, discordbot, asyncfn, trycatch.
- Tombol Run di file .js/.mjs/.cjs/.ts menampilkan petunjuk, tidak lagi dikirim ke compiler PAWN. Menjalankan Node.js di dalam app direncanakan untuk versi berikutnya.

### Changed
- Tombol Rename/Hapus di Explorer disembunyikan secara default, cuma tampil di file yang lagi aktif atau item yang diketuk tombol "...". Daftar file jadi lebih rapi dan nama file lebih lega.
- File binary (.dll, .amx, .so) tidak lagi diabu-abukan, icon tetap berwarna dengan opacity 0.85.
- Versi APK dinaikkan ke 1.6.0 (versionCode 25).

## [1.5.9] - 2026-10-09

### Added
- Auto-complete konstanta SA-MP (234 nama, mis. INVALID_PLAYER_ID, DIALOG_STYLE_*, WEAPON_*, KEY_*) lengkap dengan keterangan grup.
- Petunjuk parameter saat kursor di dalam kurung fungsi, parameter yang sedang diisi disorot.
- Hover di nama fungsi dan konstanta.

## [1.5.8] - 2026-10-09

### Added
- Dukungan include open.mp: kode yang memakai <open.mp> atau <omp_*> dicompile dengan include open.mp bawaan (omp-stdlib, MPL-2.0). Kode SA-MP klasik tidak berubah.

## [1.5.7] - 2026-10-08

### Fixed
- Tombol Cari / Ganti: coba beberapa aksi Monaco dan tampilkan pesan jika panel pencarian tidak bisa dibuka.

## [1.5.6] - 2026-10-08

### Added
- Tombol Cari / Ganti di header dan di ikon pencarian sidebar (memakai panel Find/Replace bawaan Monaco).

## [1.5.5] - 2026-10-08

### Fixed
- Label versi di Settings dan Pengaturan Lanjutan sekarang sesuai versi rilis (sebelumnya masih menampilkan v1.5.2 di build 1.5.3 dan 1.5.4).

## [1.5.4] - 2026-10-08

### Added
- Snippet callback baru: OnGameModeExit, OnPlayerDeath, OnPlayerText, OnDialogResponse, OnPlayerEnterVehicle, OnPlayerKeyStateChange.

## [1.5.3] - 2026-10-08

### Changed
- Auto-complete: daftar fungsi SA-MP diperlengkap (player, kendaraan, textdraw, object, server, string, float, PVar, file).

## [1.5.2] - 2026-10-07

### Fixed
- Toolbar simbol numpuk: sebelumnya ada dua bar sekaligus di atas keyboard (`#symbol-bar` lama dan `#v151-bar`), sehingga baris simbol kepotong. Sekarang tinggal satu bar.
- Ikon Settings (gear) di activity bar dan daftar file paling bawah di explorer tidak lagi ketutup toolbar saat toolbar tampil.

### Changed
- Bar simbol lama (`#symbol-bar`) dinonaktifkan, semua simbolnya dipakai lewat `#v151-bar`.
- Toolbar ditambah simbol `_` dan `:`.

## [1.5.1] - 2026-10-07

### Removed
- Fitur Git di dalam app (init, commit, push, pull) beserta plugin native GitPlugin dan dependensi JGit, karena APK dirilis publik.

### Added
- Lisensi MIT (LICENSE.md).
- **Pengecekan pra-compile (preflight)**: sebelum pawncc jalan, app mengecek kurung `{ }` `( )` `[ ]` yang tidak seimbang, pola karakter nyasar seperti `}(;`, dan karakter aneh di nama `#include`. Temuan muncul di panel Output lengkap dengan nomor baris. Pengecekan ini cuma peringatan, compile tetap dijalankan

### Fixed
- Error "Binary compiler tidak ditemukan" saat compile: native library (libpawncc.so) sekarang di-extract ke disk lewat useLegacyPackaging = true.
- Bar simbol: karakter tidak lagi ter-insert saat bar digeser, insert hanya saat tap (sebelumnya bisa menyelipkan `}`, `(`, `;` ke kode dan bikin compile gagal)

### Changed
- Preflight sekarang mendeteksi string/karakter yang belum ditutup.
- Bar simbol: ditambah simbol `" % = / \ , & | ! + - * _ : ' @` dan bisa digeser
- README: fitur dan roadmap disamakan dengan kondisi app

## [1.5.0] - HUD Overhaul (Header, Explorer, Status Bar, Symbol Bar)

### Added
- **Bar simbol di atas keyboard**: tombol cepat `Tab` `{` `}` `;` `(` `)` `[` `]` `#` `<` `>` yang muncul otomatis saat editor difokus. Tombol tidak menutup keyboard, dan simbol diketik lewat Monaco sehingga auto-close bracket tetap jalan
- **Status compile** di status bar: Siap / Compiling... / Compile OK / Compile gagal, lengkap dengan durasi compile
- **Tombol toggle Word Wrap** di status bar (`Wrap: On/Off`), sinkron dengan pengaturan di Settings
- Versi aplikasi ditampilkan di Settings
- Ikon file baru yang lebih jelas per tipe: kode (`.pwn`, `.inc`, `.js`, dll), teks, dan binary

### Changed
- **Word Wrap sekarang mati secara default** (termasuk untuk user lama, lewat migrasi pengaturan satu kali). Baris panjang seperti `#include` tidak lagi terpotong jadi beberapa baris; geser horizontal untuk melihat sisanya
- Header: nama workspace tampil sebagai badge, tombol aksi dirapikan dan rata kanan, tombol Run diberi warna aksen
- Explorer: tombol aksi di header jadi satu baris dengan area tap lebih besar, item file/folder lebih lega, ikon folder berwarna, garis indentasi pada isi folder
- File binary (`.dll`, `.exe`, `.so`, `.amx`, dan sejenisnya) diredupkan agar file kode lebih menonjol
- Badge error/warning di status bar ditampilkan sebagai pill berwarna (merah/kuning) dan bisa diketuk untuk membuka Output Panel
- `windowSoftInputMode` diset `adjustResize` agar layout (termasuk bar simbol) naik mengikuti keyboard
- Versi APK dinaikkan ke `1.5.0` (`versionName` 1.5.0, `versionCode` 15); sebelumnya `versionName` masih `1.0`

## [1.4.0] - Bulk Import & Compiler Include Path

### Added
- Plugin `BulkImport` baru: import folder besar/kompleks pakai izin "All Files Access" (`MANAGE_EXTERNAL_STORAGE`) + `java.io.File` murni, tanpa lewat SAF/DocumentFile yang terbukti tidak reliable untuk folder dengan ribuan entry (misal folder `pawno` penuh)
- Compiler sekarang otomatis mencari folder `include/` dan `pawno/include/` di dalam project sendiri, selain include bawaan PawnStudio — memperbaiki error "cannot read from file" untuk include pihak ketiga (contoh: `a_mysql.inc`)
- Log persisten (`_upload_log.txt`) selama proses extract `.zip`, ditulis per-item dan di-flush langsung ke disk — tetap bisa dibaca walau proses crash di tengah jalan
- Baris `CMD:` di Output Panel menampilkan command compiler lengkap (termasuk semua flag `-i`) untuk memudahkan debug masalah include path

### Fixed
- `FolderPickerPlugin` sekarang copy file byte-per-byte (bukan mode teks), menghilangkan kebutuhan menebak binary/teks dan risiko file ter-corrupt
- Proses extract `.zip` tidak lagi berhenti total kalau 1 file gagal ditulis — lanjut ke file berikutnya dan dicatat sebagai gagal di log

### Known Issues
- Folder dengan ribuan entry kecil (misal folder `pawno` penuh berisi seluruh aplikasi editor Windows) sebaiknya diimport lewat `BulkImport`, bukan upload folder berbasis SAF/zip biasa
- GitHub Actions storage quota bisa penuh kalau build terlalu sering dalam waktu singkat; penghitungan ulang kuota oleh GitHub butuh 6-12 jam setelah menghapus artifact/release lama

## [1.3.0] - Welcome Screen & Problems Indicator

### Added
- Welcome Screen yang muncul saat tidak ada file terbuka: tombol File Baru/Folder Baru, dan daftar Recent Files (5 terakhir)
- Badge jumlah error/warning di status bar, update otomatis setiap kali compile
- Filter ekstensi file di FolderPicker dihapus — sekarang semua jenis file bisa diupload lewat folder picker native (dengan catatan file binary dibaca sebagai teks)


## [1.2.0] - Native Storage Plugin (Major Stability Fix)

### Fixed
- **Bug kritis**: file/folder yang dihapus muncul kembali secara misterius, bahkan setelah uninstall total aplikasi. Setelah investigasi panjang (cek race condition, cek Android Auto Backup, cek Google/Samsung Cloud backup), akar masalah dilacak ke plugin resmi `@capacitor/filesystem` yang tidak konsisten pada operasi delete+recreate+list secara berurutan di Android.

### Changed
- **BREAKING:** Seluruh lapisan penyimpanan file dipindah dari `@capacitor/filesystem` ke plugin native custom (`NativeStoragePlugin.java`) yang menggunakan `java.io.File` secara langsung — tanpa lapisan abstraksi tambahan yang berpotensi menyimpan bug
- `fileManager.js` ditulis ulang total untuk memanggil plugin native ini, dengan signature fungsi yang tetap sama persis (tidak ada perubahan di `main.js`)
- `android:allowBackup` dinonaktifkan di `AndroidManifest.xml` sebagai langkah pencegahan tambahan

### Added
- `data_extraction_rules.xml` untuk mengunci aturan no-backup secara eksplisit di Android 12+


## [1.1.0] - VSCode-style Sidebar & Filesystem Fixes

### Added
- Section "OPEN EDITORS" di sidebar, menampilkan daftar tab yang sedang terbuka (mirror dari tab bar), bisa switch/close langsung dari situ
- Root project folder ("PAWNSTUDIO") kini collapsible dengan chevron, konsisten dengan pola VSCode desktop

### Fixed
- Error `FILE_NOTCREATED` saat upload/extract folder `.zip` — ditambahkan flag `recursive: true` langsung pada setiap pemanggilan `Filesystem.writeFile`, karena `mkdir` saja tidak selalu cukup untuk memastikan direktori induk tersedia saat file ditulis
- Callback inisialisasi utama kini benar-benar `async`/`await` mengikuti Filesystem API, memperbaiki potential race condition yang tersisa dari migrasi storage sebelumnya

## [1.0.0] - Real Filesystem Storage & Full File Management

### Added
- Tombol Upload File dan Upload Folder di File Explorer
- Rename dan delete kini tersedia untuk folder juga, tidak hanya file
- Upload folder mendukung struktur bersarang (nested) lewat ekstraksi `.zip` menggunakan JSZip

### Changed
- **BREAKING:** Storage project dimigrasikan total dari `localStorage` ke `@capacitor/filesystem` — file kini disimpan sebagai file asli di `Documents/PawnStudio/` pada penyimpanan perangkat, bukan lagi terbatas kuota browser (~5-10MB)
- Seluruh fungsi di `fileManager.js` diubah menjadi asynchronous (Promise-based) mengikuti Filesystem API
- JSZip dimuat sebelum AMD loader Monaco untuk mencegah konflik sistem modul

### Fixed
- Error `Setting the value of 'pawnstudio_vfs' exceeded the quota` saat upload folder besar
- Error `Directory is not defined` — enum `Directory`/`Encoding` Capacitor di-hardcode karena tidak tersedia di runtime tanpa bundler
- Error install "Aplikasi tidak terinstal" akibat perbedaan debug signing key antar build CI (workaround: uninstall versi lama sebelum install baru)

### Known Issues
- Upload folder masih memerlukan format `.zip`, belum bisa langsung pilih folder mentah (keterbatasan `webkitdirectory` pada WebView Android)
- Signing key debug build belum konsisten antar build CI — kadang perlu uninstall manual sebelum update

## [0.9.0] - Fully Offline

### Changed
- Monaco Editor dibundel langsung ke dalam APK (folder `www/vs/`), tidak lagi di-load dari CDN eksternal
- App sekarang bisa dibuka dan dipakai 100% offline dari awal — editor, syntax highlighting, auto-complete, hingga compiler — tanpa membutuhkan koneksi internet sama sekali, tervalidasi lewat pengujian Airplane Mode penuh

### Removed
- Dependency ke `cdnjs.cloudflare.com` untuk loading Monaco Editor

## [0.8.0] - VSCode-style UI Overhaul

### Added
- Activity Bar di sisi kiri (ikon Explorer, Search, Settings) — layout makin mirip VSCode asli
- Breadcrumb path di atas editor (`PawnStudio › nama_file.pwn`)
- Indikator posisi cursor live di status bar (`Ln X, Col Y`)
- Warna ikon file berbeda per tipe ekstensi (`.pwn` ungu sesuai brand, `.inc` biru muda, `.js`/`.json` kuning, `.css` biru, `.html` oranye) — di file explorer maupun tab
- Ikon file kecil di setiap tab, konsisten dengan warna di file explorer

### Changed
- Status bar dipecah jadi grup kiri (info file) dan kanan (cursor position, bahasa) agar lebih rapi
- Tombol Settings kini juga bisa diakses dari Activity Bar, selain dari topbar

## [0.7.0] - Branding & Polish

### Added
- App icon custom (pawn chess piece + curly braces) untuk semua densitas layar Android
- Splash screen custom sesuai branding PawnStudio
- Icon Play Store (512×512) untuk keperluan publish nanti

### Changed
- Seluruh icon UI (topbar, sidebar, tab) diganti dari emoji menjadi SVG custom — tampilan lebih konsisten dan tajam di semua ukuran layar
- Nama file APK hasil build diseragamkan menjadi `PawnStudio.apk` (sebelumnya `app-debug.apk` di dalam `PawnStudio-debug-apk.zip`)

## [0.6.0] - Settings Panel

### Added
- Panel Settings (ikon gear di topbar) dengan opsi:
  - Font size editor (Kecil/Sedang/Besar/Extra Besar)
  - Tema editor (Dark/Light/High Contrast)
  - Toggle Word Wrap
- Preferensi settings tersimpan permanen di `localStorage`, otomatis diterapkan ulang tiap app dibuka

## [0.5.0] - Compiler Integration (Native, Offline)

### Added
- Integrasi compiler PAWN asli (`pawn-lang/compiler`), di-cross-compile khusus untuk Android arm64-v8a menggunakan Android NDK
- Workflow GitHub Actions terpisah (`build-pawncc-arm64.yml`) untuk build binary compiler dari source
- Custom Capacitor plugin (`PawnCompilerPlugin`) yang menjalankan compiler sebagai native process dari dalam app
- Bundle include standar PAWN (`core.inc`, `float.inc`, `string.inc`, dll) dan SA-MP (`a_samp.inc` dan seluruh `a_*.inc`) langsung di dalam APK
- Tombol ▶ Run sekarang benar-benar meng-compile kode `.pwn` menjadi `.amx`, 100% offline tanpa server
- Output panel dengan pewarnaan pesan (error merah, warning kuning, sukses hijau)
- Fitur jump-to-line: tap pesan error/warning di output panel langsung melompat dan menyorot baris terkait di editor
- Hasil compile (`.amx`) disimpan ke penyimpanan permanen (`Android/data/.../files/compiled/`), tidak lagi ke cache yang bisa terhapus otomatis

### Fixed
- Linker error `-lpthread` saat cross-compile ke Android (dengan stub library kosong)
- Error `cannot find symbol` karena mismatch bahasa plugin (Kotlin vs Java project)
- Error `Permission denied` saat eksekusi binary dari `filesDir` — dipindah ke `jniLibs` sesuai kebijakan W^X Android modern
- Path checkout CMake yang salah pada workflow cross-compile

## [0.4.0] - CI/CD Setup

### Added
- Konfigurasi Capacitor (`capacitor.config.json`, `package.json`)
- GitHub Actions workflow (`build.yml`) untuk build APK otomatis tiap push ke `main`
- Auto-create GitHub Release berisi APK debug tiap build sukses

### Fixed
- Permission `contents: write` pada workflow agar step pembuatan Release tidak gagal dengan error 403

## [0.3.0] - Syntax Highlighting & Auto-complete

### Added
- Syntax highlighting PAWN custom (`pawnLanguage.js`) — keyword, tipe data, string, comment, angka, dan function call
- Auto-complete/IntelliSense (`pawnCompletion.js`) — 30+ fungsi umum SA-MP/Open.MP beserta deskripsi parameter, dan snippet struktur kode (`if`, `for`, callback `OnPlayer*`, dll)

## [0.2.0] - File Management System

### Added
- Sidebar File Explorer — buat, buka, dan hapus file/folder
- Sistem multi-tab dengan indikator unsaved changes (dirty state)
- `fileManager.js` — modul abstraksi storage berbasis `localStorage`, didesain agar mudah diganti ke `@capacitor/filesystem` tanpa mengubah `main.js`
- Keyboard shortcut Ctrl+S untuk save

### Changed
- `index.html` dan `style.css` dirombak untuk mendukung layout sidebar + tab bar

## [0.1.0] - Initial Setup

### Added
- Struktur dasar `index.html`, `style.css`, `main.js`
- Integrasi Monaco Editor via CDN (AMD loader)
- Tema gelap ala VSCode, full-screen layout
- Auto-restore draft terakhir dari `localStorage`
