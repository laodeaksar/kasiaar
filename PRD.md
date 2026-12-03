# PRD: Aplikasi Web Administrasi Guru

*Dokumen spesifikasi untuk AI Coding Builder (Cursor, Bolt.new, Lovable). Bagian bertanda `[...]` belum diinformasikan dan perlu dilengkapi oleh Project Owner. Jangan mengarang isinya.*

## 1. Ringkasan Produk

Aplikasi web administrasi guru yang membantu perencanaan pembelajaran, pelaksanaan kelas harian, dan pengolahan nilai siswa, dengan acuan **Kurikulum Merdeka**.

- **Jenjang pendidikan:** diisi Admin lewat halaman Pengaturan Sekolah (`/pengaturan/sekolah`).
- **Masalah yang diselesaikan:** `[Masalah utama belum dijelaskan]`
- **Platform:** Web (bisa dibuka lewat browser di HP maupun laptop).
- **Peran pengguna:** Guru, Wali Kelas, Kepala Sekolah, Admin, dan Siswa.
- **Perkiraan pengguna:** sekitar 20 orang, sudah termasuk siswa.

## 2. Target Pengguna

### Guru
- Mengelola kelas dan mata pelajaran yang diampu sendiri: jurnal, absensi, dan nilai.

### Wali Kelas
- Guru yang juga bisa melihat rekap nilai dan absensi **lintas mata pelajaran** untuk kelas perwaliannya.

### Kepala Sekolah
- Peran terpisah dari Admin. Memantau kelengkapan administrasi guru dan melihat data (hanya membaca).

### Admin
- Peran terpisah dari Kepala Sekolah. Mengelola data dasar (kelas, siswa, mata pelajaran, penugasan guru) dan membuat akun Guru dan Siswa beserta kata sandinya.
- Admin juga boleh **melihat** jurnal, presensi, dan nilai.
- Akun Admin **pertama** dibuat lewat *seed* (skrip yang dijalankan sekali untuk mengisi data awal ke database). Setelah itu Admin membuat akun Admin lain dan akun Kepala Sekolah. Email dan kata sandi awal diambil dari pengaturan lingkungan, tidak ditulis di dalam kode. `[Usulan, perlu konfirmasi]`

### Siswa
- Hanya **melihat** nilai dan absensi miliknya sendiri.
- Akun dibuat oleh Admin, bukan mendaftar sendiri (lihat bagian 5).
- Login memakai **NISN** dan kata sandi dari Admin.

## 3. User Flow

### Alur Guru
1. Guru **login** (masuk dengan email dan kata sandi dari Admin).
2. Guru melihat Dashboard berisi jadwal mengajar hari ini.
3. Guru memilih jadwal atau kelas yang sedang berlangsung.
4. Guru mengisi **jurnal mengajar**, mencatat **presensi** siswa, lalu menekan **Simpan**.
5. Di akhir penilaian, guru menginput nilai siswa dan melihat rekapnya.
6. Bila perlu, guru mengunduh laporan dalam format PDF atau Excel.

### Alur Wali Kelas
1. Wali kelas login lalu membuka menu **Kelas Perwalian**.
2. Wali kelas melihat rekap nilai dan absensi semua mata pelajaran di kelasnya (hanya membaca).

### Alur Kepala Sekolah
1. Login lalu membuka Dashboard pemantauan.
2. Melihat guru mana yang sudah dan belum mengisi jurnal, absensi, dan nilai.
3. Melihat data (hanya membaca).

### Alur Admin
1. Login lalu membuka menu pengelolaan.
2. Mengelola data dasar kelas, siswa, mata pelajaran, dan penugasan guru.
3. Membuat akun Guru dan Siswa, lalu men-generate kata sandinya.

### Alur Siswa
1. Siswa login dengan **NISN** dan kata sandi dari Admin.
2. Siswa membuka menu Nilai atau Absensi miliknya.
3. Siswa tidak bisa mengubah data dan tidak bisa melihat data siswa lain.

## 4. Fitur

> Pembagian MVP dan fitur masa depan di bawah adalah **usulan** agar AI Builder fokus pada alur inti terlebih dahulu. `[Perlu konfirmasi Project Owner]`

### 4.1 Fitur MVP (Wajib ada di rilis pertama)

1. **Login dan hak akses per peran**: Guru, Wali Kelas, Kepala Sekolah, Admin, dan Siswa melihat menu dan data sesuai perannya (disebut *Role-Based Access*, yaitu pembagian hak akses berdasarkan peran). Pengguna bisa mengganti kata sandi sendiri, dan **wajib** menggantinya saat login pertama.
2. **Data dasar**: Admin mengelola daftar kelas, siswa, mata pelajaran, dan penugasan guru ke kelas (*CRUD*, yaitu tambah, lihat, ubah, hapus). Admin juga membuat akun Guru dan Siswa serta men-**generate** kata sandinya.
3. **Jadwal mengajar mingguan sederhana**: guru melihat jadwal mengajarnya per hari.
4. **Jurnal mengajar harian**: form cepat berisi tanggal, kelas, materi yang diajarkan, catatan kejadian khusus, dan refleksi pembelajaran.
5. **Presensi siswa**: pencatatan Hadir, Sakit, Izin, Alpa per mata pelajaran, dengan persentase kehadiran bulanan dan per semester dihitung otomatis.
6. **Input dan rekap nilai**: nilai formatif (tugas harian, kuis) dan sumatif (tengah dan akhir semester) dengan pembobotan otomatis.
7. **Ekspor PDF/Excel**: jurnal mengajar, rekap absensi, dan daftar nilai siap cetak.
8. **Dashboard ringkasan**: jadwal hari ini dan grafik kehadiran siswa.
9. **Pengaturan**: halaman pengaturan sesuai peran (lihat bagian 4.3).

### 4.2 Fitur Masa Depan (JANGAN dikerjakan dulu)

**Tahap 2**

- Catatan sikap dan konseling (karakter, pelanggaran tata tertib, prestasi non-akademik)
- Kalender akademik dengan hari efektif sekolah dan hari libur nasional
- Bank materi ajar (presentasi, modul PDF, tautan video, LKPD)
- Dashboard progres ketercapaian materi

**Tahap 3**

- Penyusunan perangkat ajar: Capaian Pembelajaran (CP), Alur Tujuan Pembelajaran (ATP), Modul Ajar, Program Semester dan Tahunan
- Bank soal dan kisi-kisi
- Analisis butir soal (tingkat kesukaran dan daya pembeda) serta daftar siswa untuk remedial atau pengayaan
- Supervisi digital yang lebih lengkap untuk Kepala Sekolah/pengawas
- `[Fitur lain yang Anda inginkan]`

> **Instruksi untuk AI Builder:** Kerjakan hanya Fitur MVP. Jangan membuat fitur dari daftar Masa Depan.

### 4.3 Pengaturan (Routes)

Nilai yang bisa berbeda antar sekolah dibuat sebagai **pengaturan di dalam aplikasi**, bukan ditulis tetap di kode. Dengan begitu Admin atau Guru bisa mengaturnya sendiri tanpa menunggu programmer.

| Route | Pengguna | Isi |
| --- | --- | --- |
| `/pengaturan` | Semua peran | Menu pengaturan. Hanya menampilkan menu yang boleh dibuka oleh perannya |
| `/pengaturan/akun` | Semua peran | Profil (nama, email atau NISN, peran; hanya dibaca), tombol menuju `/ganti-kata-sandi`, dan Theme toggle |
| `/pengaturan/sekolah` | Admin | Nama sekolah dan jenjang pendidikan |
| `/pengaturan/tahun-ajaran` | Admin | Tambah, ubah, hapus tahun ajaran dan semester, serta tandai satu yang **aktif** (hanya boleh satu) |
| `/pengaturan/penilaian` | Admin | Rentang nilai (terendah dan tertinggi), batas ketuntasan, dan aturan nilai remedial (menggantikan nilai awal, atau dibatasi nilai maksimal) |
| `/pengaturan/presensi` | Admin | Apakah status Sakit dihitung hadir, dan apakah status Izin dihitung hadir |
| `/pengaturan/pengguna` | Admin | Daftar akun, membuat akun (Guru, Siswa, Kepala Sekolah, Admin), generate dan generate ulang kata sandi |
| `/pengaturan/kategori-penilaian` | Guru (termasuk Wali Kelas) | Kelola kategori penilaian dan bobot persen untuk tiap kelas dan mata pelajaran yang diampu. Total bobot wajib 100 persen |

**Aturan menu:** Wali Kelas memakai menu yang sama dengan Guru. Kepala Sekolah dan Siswa hanya melihat `/pengaturan/akun`. Jika pengguna membuka route yang bukan haknya, tampilkan halaman tanpa akses. Pemeriksaan juga dilakukan di server.

> **Instruksi untuk AI Builder:**
> - Semua pengaturan Admin disimpan di tabel `pengaturan_sekolah` (satu baris), kecuali tahun ajaran yang memakai tabel `tahun_ajaran`.
> - **Jangan mengisi nilai bawaan sendiri** untuk rentang nilai, batas ketuntasan, aturan remedial, dan aturan Sakit/Izin. Biarkan kosong sampai Admin mengisinya.
> - Selama pengaturan yang dibutuhkan belum diisi, fitur terkait (input nilai, persentase kehadiran) menampilkan empty state dengan tombol menuju halaman pengaturan yang tepat.
> - Fitur Guru tidak bisa dipakai sebelum ada tahun ajaran yang aktif.

## 5. Panduan Logika Aplikasi

- **Login:** Staf (Guru, Kepala Sekolah, Admin) masuk dengan **email** dan kata sandi. Siswa masuk dengan **NISN** dan kata sandi. Saat tombol Masuk ditekan, cocokkan dengan data akun. Jika cocok, arahkan ke Dashboard sesuai peran. Jika tidak cocok, tampilkan pesan "Email/NISN atau kata sandi salah". `[Usulan: satu kolom isian berlabel Email atau NISN untuk semua pengguna]`
- **Akun dan kata sandi:** Tidak ada pendaftaran mandiri. Akun Guru dan Siswa dibuat oleh Admin. Saat Admin menekan tombol Generate, sistem membuat kata sandi acak yang memenuhi semua syarat pada bagian 7.5, menampilkannya **satu kali** beserta tombol Salin, lalu menyimpannya dalam bentuk terenkripsi. Jika pengguna lupa kata sandi, Admin men-generate kata sandi baru. `[Usulan, perlu konfirmasi: tampil satu kali dan reset lewat generate ulang]`
- **Ganti kata sandi:** Semua pengguna boleh mengganti kata sandinya sendiri lewat halaman Ganti Kata Sandi (`/ganti-kata-sandi`). Kata sandi hasil generate **wajib diganti saat login pertama**: sistem mencatat status wajib ganti, dan selama status itu aktif pengguna hanya bisa membuka halaman Ganti Kata Sandi. Form berisi kata sandi lama, kata sandi baru, dan konfirmasi kata sandi baru, dengan Password strength indicator dan Password requirements popover. Setelah berhasil, status wajib ganti dicabut dan pengguna masuk ke Dashboard. Status wajib ganti juga berlaku setelah Admin men-generate ulang kata sandi, dan untuk akun Admin dari seed. `[Usulan, perlu konfirmasi]`
- **Pembatasan akses:** Guru hanya melihat dan mengubah data kelas dan mata pelajaran yang ia ampu. Wali Kelas hanya **membaca** data kelas perwaliannya. Kepala Sekolah **membaca** semua data dan memantau kelengkapan. Admin mengelola data dasar dan akun pengguna. Admin juga boleh melihat jurnal, presensi, dan nilai. Siswa hanya membaca data dirinya sendiri.
- **Jurnal mengajar:** Saat guru memilih jadwal dan menekan Simpan, simpan tanggal, kelas, mata pelajaran, materi, catatan kejadian, dan refleksi sebagai satu entri jurnal.
- **Presensi:** Saat guru memilih kelas, mata pelajaran, dan tanggal, tampilkan daftar siswa. Saat Simpan ditekan, simpan status tiap siswa. Jika presensi tanggal itu sudah ada, perbarui, jangan buat data ganda.
- **Persentase kehadiran:** Jumlah pertemuan siswa berstatus Hadir dibagi total pertemuan, dikali 100 persen, dihitung per bulan dan per semester. Apakah Sakit dan Izin dihitung hadir mengikuti `/pengaturan/presensi`.
- **Pembobotan nilai:** Nilai akhir adalah jumlah dari nilai tiap komponen dikali bobotnya. Bobot mengikuti kategori penilaian yang diatur Guru di `/pengaturan/kategori-penilaian`. Tolak nilai kosong atau di luar rentang yang diatur di `/pengaturan/penilaian`.
- **Ekspor:** Saat tombol Unduh ditekan, buat file PDF atau Excel dari data yang sedang ditampilkan, memakai pustaka gratis (tanpa layanan berbayar).
- **Pemantauan Kepala Sekolah:** Tampilkan status kelengkapan per guru: sudah atau belum mengisi jurnal, presensi, dan nilai pada periode yang dipilih.
- **Konfirmasi hapus:** Sebelum menghapus data apa pun, tampilkan pesan konfirmasi.
- **Tampilan:** Harus nyaman dipakai di layar HP.
- **Setelah Simpan:** Saat data berhasil disimpan, tampilkan toast berhasil lalu kembalikan pengguna ke **halaman sebelumnya**, lengkap dengan pencarian, filter, dan nomor halaman yang tadi dipakai. Jika gagal, tetap di form, tampilkan toast gagal, dan jangan hapus isian pengguna. Pengecualian: setelah ganti kata sandi wajib saat login pertama, pengguna masuk ke Dashboard.

## 6. Struktur Data (Database)

Database menyimpan semua data aplikasi dalam tabel-tabel yang saling terhubung (disebut *database relasional*, memakai PostgreSQL). Berikut daftar tabel dan tahap pengerjaannya.

| Tabel | Isi data | Tahap |
| --- | --- | --- |
| users | Akun pengguna: NIP (boleh kosong), nama, email, kata sandi terenkripsi, peran | MVP |
| tahun_ajaran | Tahun ajaran dan semester, dengan penanda yang sedang aktif | MVP |
| kelas | Nama kelas, tingkat, tahun ajaran, dan wali kelasnya | MVP |
| mata_pelajaran | Kode dan nama mata pelajaran | MVP |
| siswa | NISN, nama, jenis kelamin, status aktif | MVP |
| anggota_kelas | Siswa mana berada di kelas mana pada tahun ajaran tertentu | MVP |
| pengampu_mapel | Guru mana mengajar mata pelajaran apa di kelas mana | MVP |
| jadwal_mengajar | Hari, jam mulai, dan jam selesai untuk tiap penugasan mengajar | MVP |
| jurnal_mengajar | Tanggal, pertemuan ke berapa, materi, catatan kejadian, refleksi | MVP |
| presensi_siswa | Status Hadir, Sakit, Izin, Alpa per siswa di tiap jurnal | MVP |
| kategori_penilaian | Jenis penilaian (misalnya Tugas Harian, SAS) beserta bobot persennya | MVP |
| asesmen | Satu sesi ulangan atau tugas: judul, tanggal, batas ketercapaian | MVP |
| nilai_siswa | Nilai awal, nilai remedial, nilai akhir, dan catatan per siswa | MVP |
| pengaturan_sekolah | Satu baris berisi nama sekolah, jenjang, rentang nilai, batas ketuntasan, aturan nilai remedial, serta apakah Sakit dan Izin dihitung hadir `[Usulan tabel baru]` | MVP |
| catatan_sikap | Catatan positif, pelanggaran, atau konseling siswa | Tahap 2 |
| perangkat_ajar | CP/ATP, Modul Ajar, Prota, Prosem, LKPD beserta status review | Tahap 3 |

### Hubungan Antar Tabel

- **pengampu_mapel adalah pusat relasi.** Jadwal, jurnal, dan kategori penilaian semuanya merujuk ke satu penugasan mengajar (guru + kelas + mata pelajaran + tahun ajaran), sehingga data tidak diulang di setiap catatan harian.
- **Siswa dan kelas dipisah lewat anggota_kelas.** Saat kenaikan kelas, data siswa tidak tertimpa dan arsip nilai serta absensi tahun lalu tetap utuh.
- **Presensi menempel pada jurnal.** Setiap pertemuan punya satu jurnal, dan presensi tiap siswa disimpan di bawah jurnal itu.
- **Nilai mengikuti rantai:** penugasan mengajar → kategori penilaian → asesmen → nilai siswa.
- **Kolom perangkat_ajar di jurnal dibiarkan kosong** pada MVP, karena tabel perangkat_ajar baru dibuat di Tahap 3.

### Catatan untuk AI Builder

- Gunakan database **PostgreSQL** (tersedia gratis di Supabase, lihat bagian 7).
- Buat hanya tabel yang bertanda **MVP**. Tabel Tahap 2 dan 3 jangan dibuat dulu.
- Pastikan bobot semua kategori penilaian dalam satu penugasan mengajar berjumlah 100 persen.
- Peran **Wali Kelas** tidak disimpan sebagai peran akun, melainkan ditentukan dari kolom wali kelas di tabel kelas.
- Peran akun: admin, kepala_sekolah, guru, dan **siswa** (tambahkan peran siswa ke daftar peran pada ERD). Akun siswa dihubungkan ke tabel `siswa` lewat **NISN**, dan NISN dipakai sebagai pengenal login siswa. Cara teknis agar siswa bisa login dengan NISN (bukan email) ditentukan AI Builder, tetap memakai Better Auth.

## 7. Tech-Stack dan Komponen

### 7.1 Tech-Stack Gratis (Rp0)

| Kebutuhan | Teknologi | Keterangan |
| --- | --- | --- |
| Dasar aplikasi | TanStack Start + TanStack Redact | Redact adalah versi React yang lebih ringan, sehingga aplikasi lebih cepat dimuat |
| Halaman dan navigasi | TanStack Router (mode SSR) | SSR = halaman disiapkan di server sebelum dikirim ke browser |
| Penghubung SSR dan data | TanStack React Router SSR Query | Menghubungkan Router yang dirender di server dengan React Query |
| Pengambilan data | TanStack React Query | Mengambil dan menyimpan sementara (cache) data dari server |
| Formulir | TanStack React Form | Mengelola isian dan pemeriksaan form |
| Tabel data | TanStack React Table | Tabel dengan urutan, pencarian, dan halaman |
| State bersama | TanStack React Store | Menyimpan data yang dipakai banyak halaman, misalnya tema |
| Grafik | TanStack Charts | Untuk grafik kehadiran di Dashboard |
| Server API | Hono | Kerangka server yang ringan |
| Akses database | Drizzle | Penghubung antara aplikasi dan database (disebut *ORM*) |
| Database | PostgreSQL | Tersedia gratis di Supabase (free tier) |
| Login | Better Auth | Menangani akun, kata sandi, dan sesi login |
| Validasi data | Zod + @hono/zod-validator | Memeriksa data yang masuk sebelum disimpan |
| Tampilan | Tailwind CSS + DaisyUI | Gaya dan komponen siap pakai |
| Ikon | Lucide | Kumpulan ikon |
| Hosting | Vercel | Tersedia gratis (free tier) untuk proyek kecil |

> **Catatan:** Supabase hanya dipakai sebagai tempat PostgreSQL. Login ditangani Better Auth, bukan Supabase Auth. Perkiraan pengguna sekitar **20 orang, sudah termasuk siswa**, sehingga paket gratis seharusnya cukup. Batasnya bisa berubah, jadi cek halaman resmi tiap layanan.

> **Instruksi untuk AI Builder:** Tabel `users` pada Struktur Data **digabung** dengan tabel pengguna milik Better Auth, jadi hanya ada satu sistem akun. Kolom tambahan dari ERD (NIP dan peran) ditambahkan ke tabel pengguna tersebut, sedangkan kata sandi dikelola Better Auth sehingga tidak perlu kolom kata sandi sendiri.

**Aturan:** Jangan memakai layanan berbayar tanpa persetujuan Project Owner.

### 7.2 Komponen Reusable (dipakai ulang di semua halaman)

| Komponen | Perilaku |
| --- | --- |
| Modal | Di HP muncul dari bawah layar, di desktop muncul di tengah layar |
| use-confirm | Dialog konfirmasi dari Modal, **selalu di tengah** layar baik di HP maupun desktop. Ikon, warna, dan teks menyesuaikan kondisi: hapus data (ikon sampah, tombol merah), peringatan (ikon peringatan), atau konfirmasi biasa (ikon info) |
| Toast | Notifikasi singkat setelah aksi (berhasil atau gagal). Di HP muncul di tengah atas layar, di desktop di pojok kanan atas |
| Page header dan header button | Judul halaman beserta tombol aksi di sampingnya, misalnya Tambah atau Unduh |
| Data table | Tabel standar dengan pencarian, urutan, dan pembagian halaman. Otomatis menampilkan empty state saat kosong dan loading state saat memuat |
| Empty state | Ikon dan pesan singkat saat data masih kosong |
| Loading state | Tampilan kerangka abu-abu (skeleton) saat data sedang dimuat |
| Form fields | Kolom isian standar (teks, angka, tanggal, pilihan) dengan label dan pesan error yang seragam |
| Password strength indicator | Batang kekuatan kata sandi di bawah kolom password, dengan label tingkat (Lemah, Sedang, Kuat). Warnanya mengikuti tema: merah, kuning, hijau. Berubah langsung saat pengguna mengetik |
| Password requirements popover | Kotak kecil berisi daftar syarat kata sandi, muncul saat kolom password dipilih. Syarat yang **belum terpenuhi** memakai ikon bulat kosong. Syarat yang **sudah terpenuhi** memakai ikon bulat dengan tanda centang berwarna hijau. Berubah langsung saat pengguna mengetik |
| Theme toggle | Tombol ganti tema terang atau gelap |

> **Instruksi untuk AI Builder:** Buat komponen ini lebih dulu, lalu pakai di semua halaman. Jangan membuat versi tersendiri di tiap halaman.

### 7.3 Status Halaman di Alamat URL

Pencarian, urutan, nomor halaman, dan filter (misalnya kelas, mata pelajaran, tanggal, atau semester) disimpan di bagian akhir alamat halaman (disebut *search params*, yaitu bagian setelah tanda tanya di URL). Dengan begitu halaman tetap sama setelah di-refresh, bisa di-bookmark, dan tombol Kembali di browser berfungsi.

> **Instruksi untuk AI Builder:** Setiap halaman yang punya pencarian, filter, atau pembagian halaman wajib memakai `validateSearch` dari TanStack Router dengan Zod untuk memeriksa nilai di URL. Nilai yang tidak valid (misalnya halaman minus atau tanggal rusak) diganti dengan nilai bawaan, bukan menampilkan error. Data table membaca dan menulis kondisinya lewat URL ini.

### 7.4 Data Bersama Lewat Router Context

Data yang dibutuhkan banyak halaman disediakan **sekali** di akar aplikasi lewat `createRootRouteWithContext` dari TanStack Router, lalu bisa dipakai semua halaman tanpa diambil berulang. Isinya antara lain:

- **Session**: data login saat ini, yaitu siapa yang sedang masuk beserta perannya (dari Better Auth).
- **queryClient**: pengelola data milik React Query, dibutuhkan agar data bisa disiapkan di server (SSR).
- `[Data bersama lain bila ada]`

> **Instruksi untuk AI Builder:** Ambil session satu kali saat halaman dibuka, lalu teruskan lewat context. Jangan mengambil session ulang di tiap halaman. Halaman yang butuh login memeriksa session dari context sebelum tampil: jika belum login, arahkan ke halaman Masuk. Jika perannya tidak berhak, tampilkan halaman tanpa akses. Menu dan tombol juga membaca peran dari context agar tampilannya sesuai peran (Guru, Wali Kelas, Kepala Sekolah, Admin, Siswa).

### 7.5 Aturan Kata Sandi

Syarat kata sandi ditampilkan lewat Password requirements popover dan Password strength indicator. Syarat yang berlaku:

- Minimal 8 karakter
- Mengandung huruf besar
- Mengandung huruf kecil
- Mengandung angka
- Mengandung simbol

> **Instruksi untuk AI Builder:** Daftar syarat di popover dan penilaian di indicator harus memakai aturan yang sama. Aturan yang sama juga diperiksa di server dengan Zod, karena pemeriksaan di layar saja bisa dilewati. Komponen ini dipakai di semua form yang mengisi kata sandi, yaitu form Ganti Kata Sandi. Kata sandi hasil generate oleh Admin juga **harus memenuhi semua syarat** di atas.

### 7.6 Tema Tampilan

Aplikasi memiliki dua tema DaisyUI, yaitu terang dan gelap.

- **Terang** adalah tema bawaan. **Gelap** dipakai otomatis jika perangkat pengguna diatur ke mode gelap, dan bisa diganti manual lewat Theme toggle.
- Warna utama bernuansa **biru**. Status memakai hijau (berhasil), kuning (peringatan), merah (error), dan biru muda (info).
- Sudut komponen membulat, tampilan datar tanpa bayangan dan tanpa efek tekstur.

> **Instruksi untuk AI Builder:** Pakai file `theme.css` yang dilampirkan bersama dokumen ini apa adanya. Jangan mengubah nilai warna atau menambah tema lain. Semua warna komponen (termasuk indicator kata sandi dan toast) harus mengambil dari warna tema, bukan warna yang ditulis langsung.

### 7.7 React Query sebagai Jembatan Data

TanStack React Query menjadi satu-satunya jalur antara layar dan server. Istilah sederhananya: *query* adalah cara aplikasi **mengambil** data (misalnya daftar siswa), dan *mutation* adalah cara aplikasi **mengubah** data (misalnya menyimpan nilai atau menghapus jurnal).

> **Instruksi untuk AI Builder:**
> - Komponen dan halaman tidak boleh memanggil server sendiri. Semua lewat query dan mutation milik fitur masing-masing.
> - Setelah mutation berhasil: segarkan data terkait, tampilkan toast berhasil, lalu kembali ke halaman sebelumnya.
> - Jika gagal: tampilkan toast gagal, tetap di form, jangan hapus isian pengguna.
> - Saat memuat tampilkan Loading state, saat kosong tampilkan Empty state, dan nonaktifkan tombol Simpan selama proses berjalan.
> - Pencarian, urutan, halaman, dan filter dari URL ikut menjadi bagian kunci query.

## 8. Hal yang Masih Perlu Dilengkapi

- `[Masalah utama yang ingin diselesaikan]`
- `[Konfirmasi pembagian MVP, Tahap 2, dan Tahap 3]`
- `[Siapa yang mengisi jadwal mengajar: Admin atau Guru]`
- `[Aturan pemetaan jumlah syarat kata sandi ke tingkat Lemah, Sedang, Kuat]`
